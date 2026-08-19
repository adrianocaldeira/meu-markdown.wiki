# Funcionalidades

Todos os recursos do Meu Markdown organizados por categoria.

## Sumário

- [Editor](#editor)
- [Preview ao vivo](#preview-ao-vivo)
- [Múltiplas abas](#múltiplas-abas)
- [Navegação entre arquivos](#navegação-entre-arquivos)
- [Workspace e Explorer](#workspace-e-explorer)
- [Outline](#outline)
- [Busca no workspace](#busca-no-workspace)
- [Quick Switcher](#quick-switcher)
- [Find & Replace](#find--replace)
- [Temas claro e escuro](#temas-claro-e-escuro)
- [Zen mode e Typewriter mode](#zen-mode-e-typewriter-mode)
- [Exportação](#exportação)
- [Associação de arquivos](#associação-de-arquivos)
- [Verificar atualizações](#verificar-atualizações)
- [Persistência de estado](#persistência-de-estado)

---

## Editor

Baseado em [AvalonEdit](https://github.com/icsharpcode/AvalonEdit) — editor maduro do projeto SharpDevelop.

- **Syntax highlighting** customizada para Markdown (com cores warm para headings/code/quote)
- **Auto-pair** de delimitadores: `*`, `_`, `` ` ``, `(`, `[`, `{`, `"`
- **Continuação automática de listas** — pressionar Enter numa linha `- item` cria `- ` na próxima; linha em branco encerra
- **Detecção de bloco de código** — atalhos de formatação não disparam dentro de ``` fenced code ``
- **Linha ativa** destacada
- **Numeração de linhas** opcional (Settings)

## Preview ao vivo

Conversão Markdown → HTML via [Markdig](https://github.com/xoofx/markdig) (suporte completo a **GitHub Flavored Markdown**: tabelas, task lists, strikethrough, autolinks, code fenced com language hint).

- Renderização em **WebView2** (motor Edge)
- **Debounce de 300 ms** — não re-renderiza a cada tecla
- **CSS GitHub-flavored** alinhado ao tema do app (claro/escuro)
- **Imagens locais** funcionam via scheme `https://local.assets/`
- **Clique direito no preview** abre menu de contexto com **Copiar** (seleção), **Copiar endereço do link**, **Copiar imagem** — sem opções intrusivas do Edge (print, reload, etc). Em área vazia (sem seleção), o menu mostra **Exportar para HTML…** e **Exportar para PDF…** como atalho.

## Múltiplas abas

- Cada arquivo aberto vira uma aba
- Aba com mudanças não salvas tem indicador (●)
- `Ctrl+W` fecha a aba ativa
- Drag-and-drop reordena: clique e arraste uma aba pra trocar de posição
- Clicar em link `.md` no preview abre nova aba automaticamente
- **Clique direito na aba** abre menu de contexto com: fechar esta aba, fixar/desafixar, fechar todas exceto esta, fechar todas exceto fixadas, fechar à esquerda, fechar à direita, fechar inalteradas
- Abas fixadas mostram um ícone de pin antes do nome e são preservadas entre sessões (`pinnedTabs` em `state.json`)

## Navegação entre arquivos

O diferencial. Links Markdown relativos a outros `.md` são interceptados:

```markdown
Veja [outro arquivo](outro.md).
```

Internamente, esses links viram `mdnav://open?path=...`. O WebView2 intercepta o scheme em `NavigationStarting`, o app resolve o caminho relativo ao arquivo atual, e abre/foca a aba correspondente.

**Histórico back/forward**: cada navegação empilha. `Alt+←` volta, `Alt+→` avança — funciona dentro do app, independente da aba ativa.

## Workspace e Explorer

**Abrir pasta** (Arquivo → Abrir pasta) define um workspace.

- Painel **Explorer** mostra árvore de arquivos
- Apenas `.md`/`.markdown` por padrão; toggle "Mostrar todos os arquivos" disponível
- Clicar em arquivo abre em nova aba
- Atualização ao vivo (FileSystemWatcher)
- **Ordenação** (menu de 3 pontinhos → Ordenar por): **Nome** (natural sort — entende números, então `pbi-31` vem antes de `pbi-292` como o Windows Explorer) ou **Data de modificação** (mais recente primeiro). Preferência persistida.

## Outline

Painel que mostra os headings (H1-H6) do arquivo ativo em árvore.

- Indentação por nível
- Clicar pula pra linha do heading no editor
- Atualização ao vivo enquanto edita
- Abre com `Ctrl+Shift+O`

## Busca no workspace

Busca conteúdo em **todos os `.md`** do workspace.

- Suporta **regex** e **case sensitive** (toggles)
- **Whole word** opcional
- Match agrupado por arquivo com preview de contexto
- Clicar pula pro match no editor

## Quick Switcher

`Ctrl+P` — popup central com busca **fuzzy** entre arquivos do workspace.

- Fuzzy match com scoring por proximidade e prefix bonus
- Mostra caminho relativo + ícone
- Seleção com setas, Enter abre (em nova aba se ainda não estiver aberto)

## Find & Replace

Bar de busca dentro da aba ativa.

- `Ctrl+F` — buscar
- `Ctrl+H` — buscar/substituir
- `F3` / `Shift+F3` — próximo / anterior
- Toggles: case sensitive, whole word, regex
- Substituição individual ou em todos

## Temas claro e escuro

Tema escuro com paleta warm (inspirada em Claude.ai). Tema claro polido sem ofuscamento.

- `F6` alterna
- Todo o app responde via `DynamicResource` (incluindo menus, popups, scrollbars)
- CSS do preview muda junto

## Zen mode e Typewriter mode

- **`F11`** — Zen mode: tela cheia minimalista, sem sidebar nem menu
- **`F10`** — Zen Solo: foco no editor, esconde sidebar
- **`Ctrl+Shift+T`** — Typewriter mode: a linha sendo editada fica sempre centralizada verticalmente

## Exportação

Menu Arquivo → Exportar → HTML standalone.

- Inclui CSS inline
- Funciona offline
- Preserva tema usado no preview

> [!NOTE]
> Export PDF está no [roadmap](https://github.com/adrianocaldeira/meu-markdown#%EF%B8%8F-roadmap).

## Associação de arquivos

O instalador (opcional) registra:

- `.md` e `.markdown` → Meu Markdown
- Ícone do app no Explorer pra esses arquivos
- "Abrir com Meu Markdown" no menu de contexto

Reversível: desinstale o app ou re-associe via Configurações do Windows → Aplicativos padrão.

**Definir como padrão pelo app**: o menu **Ferramentas → "Definir .md como padrão"**
fixa o Meu Markdown como programa padrão de `.md`. A escolha é gravada de forma
assinada (o mesmo mecanismo que o Windows usa quando você escolhe pelas Configurações),
então **fica fixada e não se perde**. Se o Windows recusar por proteção do sistema, o
app oferece abrir as Configurações de aplicativos padrão para você concluir.

**Instância única**: abrir um arquivo `.md` com o Meu Markdown já aberto não cria
uma segunda janela — o arquivo entra como nova aba na janela existente, que é
trazida para frente. Vale para duplo clique no Explorer, "Abrir com" e linha de comando.

## Verificar atualizações

A partir da **v1.3.0**, o menu **Ajuda → Verificar atualizações** abre uma janela que consulta a release mais recente no GitHub.

Quando há versão nova:

- **Instalação per-user** (default): botão **"Atualizar agora"** baixa o instalador novo, valida SHA-256, fecha o app e executa o setup silenciosamente. App reabre na nova versão. Sem prompt de UAC.
- **Instalação per-machine** ("para todos os usuários"): mesmo fluxo, mas com aviso prévio de que o Windows vai pedir permissão de administrador.
- **Versão portable**: botão muda pra **"Baixar instalador"** e abre a página do release no browser pra baixa manual.

Se você está editando arquivos sem salvar quando clica em "Atualizar agora", o app pergunta antes de fechar — você pode cancelar.

A partir da v1.4.0, o app verifica atualizações automaticamente em background no startup e depois a cada 30 minutos enquanto fica aberto. Se houver versão nova, um toast aparece no canto inferior direito e fica visível até você clicar. Verificação manual continua disponível via Ajuda → Verificar atualizações. Detalhes em [[Versao-e-atualizacoes]].

## Persistência de estado

Tudo armazenado em `%AppData%\MeuMarkdown\state.json`:

- Posição e tamanho da janela, estado maximizado
- Largura/visibilidade da sidebar
- Painel ativo (Explorer/Outline/Search/Settings)
- Workspace ativo
- Lista de abas abertas + aba ativa
- Lista de abas fixadas (pinned)
- Arquivos recentes (até 10)
- Preferências (typewriter, sync scroll, modo de visualização, tema override, etc.)
- Versão dispensada do checker de atualização (pra não perguntar de novo até sair uma maior)

Apagar o `state.json` reseta tudo (mas mantém o app instalado).
