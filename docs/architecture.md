# Arquitetura

> Referência estática conferida em 2026-09-30 (inclui a camada CLI headless,
> validada contra SAP GUI real). Versão/entrypoint e limites de execução
> estão no [README](https://github.com/rinaldops/saptracker#readme). Compatibilidade com uma versão de SAP GUI exige teste no ambiente.

Este documento resume as decisões de design da SAP GUI Scripting Tool.

## Camadas

```
┌─────────────────────────────────────────────────────────┐
│                    Interface (PyQt6)                     │
│   Conexão · Analisador · Gravador · Código ·            │
│   Referência da API · Notas                              │
├─────────────────────────────────────────────────────────┤
│                         Core                             │
│   analyser  ·  recorder (com / polling / win32)         │
│   shell_handlers (registry + handlers por GuiShell)     │
├─────────────────────────────────────────────────────────┤
│                  Integração (COM/Win32)                  │
│   SAP GUI COM (pywin32) · win32gui · AutoItX            │
└─────────────────────────────────────────────────────────┘
```

## Decisões de design

### CLI headless (`src/cli.py`, `sap-scripting-tool-cli`)

Segunda interface sobre o mesmo `Core`, sem abrir `QApplication` — pensada
para agentes de IA/automação lerem a tela do SAP GUI como JSON estruturado em
vez de captura de tela. Decisões:

- **Zero duplicação de lógica.** Cada comando (`snapshot`, `inspect`,
  `highlight`, `select-node`, `select-row`, `copy-table`) é um `argparse`
  fino sobre métodos que já existiam (ou foram adicionados) em `Analyser` —
  a UI e a CLI compartilham exatamente o mesmo código de introspecção COM.
- **UTF-8 forçado em stdout/stderr** (`_ensure_utf8_stdio`). O codepage do
  console do Windows (cp1252) não é UTF-8 por padrão; sem isso, texto
  acentuado (nomes/textos de tela SAP) sai corrompido de forma irrecuperável
  ao capturar/redirecionar a saída — só apareceu num teste real com o SAP GUI
  aberto, não nos testes com fakes (que não passam pelo console de verdade).
- **`highlight` cobre campos simples; `select-node`/`select-row` cobrem
  `GuiTree`/`GuiGridView`.** Nenhum dos dois controles expõe `Visualize` por
  nó/linha — só o controle inteiro tem posição própria. `select-node`
  (`SelectNode`) e `select-row` (`SetCurrentCell` + `SelectedRows`) são o
  equivalente real da API para apontar um nó/linha específico.
- **`copy-table` e `full_grid_data` são ações explícitas, nunca automáticas
  no caminho de *polling*.** Ver "Colunas incompletas em GuiGridView" abaixo.

### Motores de gravação (COM primário, polling como *fallback*)

O Recorder usa três motores independentes que empurram `Acao` para um buffer
único e cronológico:

- **`recorder_com`** — conecta-se diretamente ao *connection point*
  `ISapSessionEvents` com `Record = True` e traduz o `CommandArray` oficial do
  SAP (o mesmo do gravador nativo). Captura tanto objetos normais quanto as
  interações com `GuiShell` — inclusive ações transitórias (`doubleClickCurrentCell`,
  `pressButton`, `expandNode`) que o snapshot/diff **não** observa.
- **`recorder_polling`** — *fallback* por *snapshots*/`diffs` (intervalo padrão
  200 ms, alvo &lt; 3% de CPU). Quando o motor COM está ativo, a captura de
  campos e de `GuiShell` é desligada (o `CommandArray` já as grava, e duplicaria);
  o *thread* permanece vivo apenas para detectar troca de tela e manter o flag
  de janela modal SAP. Historicamente o *polling* era a única via para
  `GuiShell` (*SAP Note 587202* — sem eventos COM no modelo antigo).
- **`recorder_win32`** — *thread* `win32gui` que detecta diálogos `#32770`
  nativos e injeta blocos AutoItX. Para **não** capturar janelas do próprio SAP
  GUI (que surgem como `#32770` mas são dirigidas via COM), casa o **título** do
  diálogo com as janelas SAP atuais (`ActiveWindow` + filhas) — sinal confiável
  que cobre tanto modais `wnd[1+]` quanto popups de sistema (SAPMSSY0, ex.:
  "Exibir logs") cujo `Children.Count` não os conta. Combina o conjunto de
  títulos do *polling*, o flag de modal e uma leitura síncrona própria, com
  adiamento de um ciclo. O AutoItX fica reservado a janelas do SO externas ao SAP.

### Thread safety

Toda atualização de *widget* PyQt6 ocorre na *thread* principal via
`signals/slots`; *threads* de background nunca tocam *widgets* diretamente.
Cada *thread* que usa COM chama `pythoncom.CoInitialize()`/`CoUninitialize()`.

### Tolerância a falhas COM

Chamadas ao SAP GUI são encapsuladas em utilitários seguros
(`src/core/com_utils.py`) que registram falhas em DEBUG e retornam um valor
padrão. A conexão tenta **reconexão automática por 30 s**
(`SapConnection.ensure_connected`) antes de exibir erro.

As coleções retornadas pelo SAP não têm uma representação única no
pywin32. Os helpers `com_len` e `com_item` aceitam `Count`, `Length`,
`ElementAt`, `Item`, indexadores Python e `SAFEARRAY` convertidos em listas ou
tuplas. Essa normalização é usada pelos handlers de `GuiGridView` e `GuiTree`.

### Análise e destaque

O `Analyser` faz uma contagem leve da hierarquia COM antes do percurso completo
para alimentar a barra de progresso com objetos processados/total. O destaque
usa `Visualize(True)` enquanto o botão direito permanece pressionado sobre uma
linha da árvore e `Visualize(False)` quando o botão é solto.

### Codegen extensível

`CodeGenerator` é uma classe abstrata; cada linguagem é uma subclasse
registrada em `src/codegen/__init__.py`. Adicionar uma linguagem não exige
alterar código existente — basta criar o gerador e registrá-lo. O gerador
**VBA** é prioritário (público-alvo principal) e aparece primeiro na UI.

## Limitações conhecidas

- **Colunas incompletas em `GuiGridView`:** alguns grids ALV não implementam
  `GetColumnOrder()`/`GetColumnNames()`. O handler sinaliza a lacuna em
  `colunas_completas`/`total_colunas`; os dados continuam recuperáveis por
  "Selecionar tudo → Copiar" (`full_grid_data`).
- **Paginação de ALV Grids:** o SAP GUI carrega poucas páginas por vez;
  `ensure_grid_rows_loaded` rola o grid antes de ler ou copiar.
- **Efeitos colaterais:** paginação e uso da área de transferência só ocorrem
  em ações explícitas, nunca no *polling* da gravação.
- **Busca:** a árvore indexa `id`/`type`/`name`/`text`; um novo handler deve
  levar todo dado pesquisável ao `text` do nó.

<a id="contratos-de-gravacao-e-manutencao"></a>
## Contratos de gravação e manutenção

Estes contratos complementam os motores de gravação e a geração de código;
não são um registro de releases nem evidência de teste atual no SAP.

- **CommandArray:** tratar `str`, `bytes`, números e `bool` como argumentos
  atômicos, não coleções. Iterar uma string já truncou textos ao primeiro
  caractere. Aceitar métodos sem argumento (`("M", "nome")`, dois elementos),
  sem exigir um terceiro; ignorar `caretPosition`, que só movimenta o cursor.
- **Deduplicação:** colapsar somente ações consecutivas de efeito idêntico,
  normalizando `property_set` com `set_text`, `set_combo_key` e `set_checkbox`.
  Não eliminar ações iguais separadas por outra ação relevante. COM e polling
  não devem gravar simultaneamente os mesmos campos/controles.
- **Identidade e contexto:** `Acao.obj_id` interno permanece absoluto para
  consulta/deduplicação/destaque. Só a renderização remove o prefixo de sessão,
  gerando IDs relativos a `wnd[N]`. `Acao.label` preserva rótulos de aba/menu;
  navegação por okcd, troca de aba e menu viram comentários neutros de linguagem.
- **Resolução GuiShell:** `Type == "GuiShell"` pode ter `SubType` sem prefixo
  `Gui` (`Tree`, `GridView`); usar `normalize_shell_type` no Analyser e no
  registry, sem cair silenciosamente no handler genérico. Conteúdo aparece em
  nós-filhos pesquisáveis; a árvore amostra até 50 itens por shell, enquanto
  o painel/`inspect` expõe os detalhes disponíveis. Isso não remove lazy-load.
- **Referência da API e notas:** manter busca por objetos e múltiplos exemplos
  rotulados em `ApiEntry.examples`, com escape HTML dos blocos de código.
  A aba Notas permite copiar/abrir/salvar anotações; não guardar segredos.
- **Diagnóstico:** arquivo DEBUG em
  `%LOCALAPPDATA%/SAPScriptingTool/logs/sap_tool.log`; nível do console via
  `SAPTOOL_LOG_LEVEL`. Logs do Analyser registram Type/SubType/resolução,
  suporte, resumo da árvore e contagem de conteúdo. Logs podem conter dados
  corporativos: guardar localmente e revisar antes de compartilhar.
- **Manutenção:** preservar thread safety, isolamento de recursos externos nos
  testes e os limites de introspecção descritos acima. Usar versionamento
  semântico nos metadados; atualizar README/arquitetura e docstrings
  quando um contrato mudar, em vez de recriar changelog narrativo.

## Exportacao TextEdit AutoItX

### Quando usar

Em algumas telas o editor aparece como `GuiShell`, `SubType = TextEdit`, e usa
janela nativa classe `SAP TextEdit`. IDs que incluem subscreens/programas
variam com a tela e não devem ser tratados como contrato universal.
Prefira ler `GuiTextEdit.Text` diretamente, **sem TXT nem AutoIt**. A sequência
abaixo documenta a exportação nativa, para quando a leitura direta não serve.

### Sequência e falhas conhecidas

1. Localizar o editor nativo e executar clique direito em `SAP TextEdit`.
   O menu contextual é Win32, normalmente classe `#32768`, não botão SAP.
2. Selecionar a última opção com `End`; aguardar 0,3–0,5 s e enviar `Enter`
   em **chamada separada**. `End`+`Enter` juntos falharam; contagem fixa de
   `Down` não é resiliente a release, idioma ou permissões.
3. Aguardar o diálogo **Salvar como**; preencher explicitamente `Edit1` com
   o destino autorizado. `Button2` é ClassNN observado, não garantia geral;
   preferir localizar o botão pelo texto `Salvar`/`Save` quando disponível.
4. Confirmar existência e tamanho do arquivo por polling com timeout.
   Retorno do clique não prova gravação concluída. Registrar as etapas editor,
   menu, End, Enter, diálogo, preenchimento, salvamento e verificação.

`SetSelectionIndexes` só posiciona o cursor; não exporta. Procurar o menu na
árvore SAP ou depender de `ShowContextMenu()` não foi confiável. A edição de
`Edit1` ocorre fora da árvore SAP, portanto o gravador COM não captura o caminho
literal digitado; a reprodução deve defini-lo, não reutilizar o caminho do
operador. Captura COM SAP e detecção Win32 permanecem separadas; adiar a
classificação do diálogo evita confundir modais SAP com janelas externas.

### AutoItX sem registro COM

A alternativa manual usa `ctypes.WinDLL` com DLL AutoItX local e arquitetura
igual à do Python/processo hospedeiro (por exemplo x64 com x64), inicializada
por `AU3_Init` e assinaturas corretas das funções `AU3_Send`,
`AU3_ControlSetText` e `AU3_ControlClick`. Essa alternativa **não exige registro
COM nem instalação administrativa**; não confundi-la com a integração COM do
gravador. O caminho da DLL e do arquivo devem ser configuráveis e autorizados,
sem caminhos pessoais/credenciais em fontes versionadas. Arquivos locais ficam
em `tmp/` do projeto. Atenção ao handle de `ATL:SAP TextEditBody`, à
ambiguidade do ID numérico 1 e ao encoding do arquivo gerado.

## Gui Table Control Paginacao

### Seleção de colunas sem recaptura

`GuiTableColumn` é um nó sintético com o ID da tabela-pai. Reinspecionar
`inspect(table_id)` ao selecioná-lo relia filhos e já causou latência de cerca
de 10 s, embora `Columns.ElementAt(i).Selected = True` e `Visualize(True)`
respondessem rapidamente. Usar nome/texto já capturados para os detalhes do
nó sintético; preservar a seleção COM e a piscada, removendo o destaque ao
soltar o botão. Separar captura, detalhes e seleção: uma ação de seleção não
deve disparar nova captura completa.

### Viewport e captura completa explícita

`GuiTableControlHandler.inspecionar()` lê apenas células vivas da viewport e
nomes/títulos disponíveis. Não pagina. `inspecionar_completo()` é opt-in e usa
`capture_table_pages` (`src/core/table_capture.py`), também reutilizado por
`scripts/export_table.py`. O tamanho da viewport não é constante; o algoritmo usa `VisibleRowCount`/`RowCount` e limite da
barra para definir os passos.

- A captura completa rola páginas e reobtém a tabela via `session.FindById`
  quando possível. O leitor prefere `SPXLSAP.GuiMainWindow.GuiTable`; se não
  puder usá-lo, recorre ao COM direto. `GetCell` pode falhar durante a troca
  assíncrona de viewport: há até três tentativas por célula; quando não existe
  `GetCell`, a leitura usa `Children` da página disponível.
- A chave física `__sap_absolute_row` evita dupla contagem por sobreposição
  de páginas, **preservando linhas de conteúdo idêntico e linhas vazias**.
  Não deduplicar conteúdo de negócio; a chave auxiliar sai do resultado final.
- `paginas` registra quantidades físicas por página; `linhas_acumuladas` é a
  soma antes da deduplicação, `capturadas` é o total final e `completa` compara
  esse total com `RowCount`. Captura parcial não equivale a tabela vazia nem
  prova completude de dados; examinar esses indicadores e mensagens.
- **Efeito visual:** a captura muda a posição da tabela. No caminho SPXLSAP,
  não restaurar a scrollbar COM antiga: essa escrita já provocou queda do
  SAP GUI. No fallback COM/fakes a restauração é best-effort. Não prometer
  que a tela ficará intacta nem ativar paginação completa no polling.

