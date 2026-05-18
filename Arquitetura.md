# Arquitetura

Para devs interessados em contribuir ou só curiosos sobre como o app funciona.

## Visão geral

App WPF nativo Windows com padrão **MVVM**. Compilado para .NET 10 self-contained single-file.

```mermaid
graph TB
    subgraph "View (WPF/XAML)"
        MainWindow
        Sidebar[SidebarHost + 4 painéis]
        Editor[AvalonEdit]
        Preview[MarkdownPreview WebView2]
    end

    subgraph "ViewModels"
        MainVM[MainViewModel]
        TabVM[DocumentTabViewModel]
    end

    subgraph "Services"
        Markdown[MarkdownService<br/>Markdig pipeline]
        Nav[NavigationService<br/>resolução de links .md]
        Workspace[WorkspaceService<br/>FileSystemWatcher]
        State[AppStateService<br/>persistência JSON]
        Search[WorkspaceSearchService]
        Recent[RecentFilesService]
    end

    subgraph "Models"
        Doc[MarkdownDocument]
        History[NavigationHistory]
        AppState[AppState]
    end

    MainWindow --> MainVM
    Editor --> TabVM
    Preview --> TabVM
    Sidebar --> MainVM
    MainVM --> TabVM
    TabVM --> Markdown
    TabVM --> Nav
    MainVM --> Workspace
    MainVM --> State
    MainVM --> Search
    MainVM --> Recent
    Nav --> History
    State --> AppState
    TabVM --> Doc
```

## Padrões adotados

- **MVVM** via [CommunityToolkit.Mvvm](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/) (source generators: `[ObservableProperty]`, `[RelayCommand]`)
- **Theme** via `DynamicResource` + `ResourceDictionary` (Light/Dark trocáveis em runtime)
- **Comandos roteados** via `RoutedCommand` para atalhos globais

## Fluxo do live preview

```mermaid
sequenceDiagram
    participant U as Usuário
    participant E as AvalonEdit
    participant VM as DocumentTabViewModel
    participant MS as MarkdownService (Markdig)
    participant WV as WebView2

    U->>E: digita
    E->>VM: TextChanged
    VM->>VM: debounce 300ms
    VM->>MS: ConvertToHtml(texto)
    MS->>MS: pipeline Markdig (GFM)
    MS->>MS: reescreve links .md →<br/>mdnav://open?path=...
    MS->>VM: HTML pronto
    VM->>WV: NavigateToString(html)
    WV->>U: renderiza
```

**Por que `mdnav://`?** Permite interceptar links `.md` em `NavigationStarting` do WebView2 antes da requisição real, traduzir pra navegação interna entre abas. Links HTTP/HTTPS comuns abrem no browser padrão; links `mdnav://` abrem em nova aba do Meu Markdown.

## Estrutura de pastas

```
src/MeuMarkdown/
├── Models/                 — POCOs (MarkdownDocument, NavigationHistory, AppState, FileNode, Heading)
├── ViewModels/             — MainViewModel, DocumentTabViewModel
├── Services/               — MarkdownService, NavigationService, WorkspaceService, AppStateService,
│                             FileService, FileAssociationService, RecentFilesService,
│                             WorkspaceSearchService, EditorSearchService, ExportService, FuzzyMatcher,
│                             UpdateService, AutoUpdateService, InstallContext, IRegistryReader,
│                             UpdateLogger, VersionInfo
├── Controls/               — UserControls (MarkdownPreview, ActivityBar, FindReplaceBar,
│   ├── Panels/             SidebarHost, QuickSwitcherPopup, e Panels: Explorer, Outline,
│                             Search, Settings)
├── EditorBehaviors/        — AutoPair, ListContinuation, FencedCodeDetector,
│                             ImagePasteHandler, TypewriterScrollManager, FindResultsRenderer
├── Themes/                 — Theme.Common, Theme.Light, Theme.Dark, Icons, ThemeManager
├── Resources/              — preview-template.html, github-markdown.css,
│                             markdown-syntax.xshd, app-icon.ico
├── MainWindow.xaml(.cs)    — janela principal com WindowChrome custom
└── SplashWindow.xaml(.cs)  — splash inicial
```

## Persistência

`%AppData%\MeuMarkdown\state.json` — JSON único com todo o estado da app. Carregado no startup, salvo em mudanças críticas (close, change tab, change workspace).

Resiliência: se o JSON corromper, `AppStateService.Load()` retorna defaults sem crashar.

## Dependências externas

| Pacote | Uso |
|---|---|
| [Markdig](https://github.com/xoofx/markdig) | Markdown → HTML (GFM completo) |
| [AvalonEdit](https://github.com/icsharpcode/AvalonEdit) | Editor WPF com syntax highlighting |
| [Microsoft.Web.WebView2](https://learn.microsoft.com/microsoft-edge/webview2/) | Renderização do preview |
| [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) | Source generators MVVM |

## Versionamento

Fonte única em `Directory.Build.props` (`<Version>`). Lida em:
- Build (csproj propaga para AssemblyVersion/FileVersion)
- Runtime (SplashWindow e AboutWindow via `Assembly.GetName().Version`)
- Instalador (`build-installer.bat` extrai e passa `/DAppVersion=` ao ISCC)

Para bumpar: `scripts/bump-version.ps1 X.Y.Z`.

## Auto-update (v1.3.0+)

Três serviços coordenam o fluxo de atualização do app instalado:

| Serviço | Responsabilidade |
|---|---|
| `UpdateService` | Consulta `releases/latest` da API do GitHub. Retorna `UpdateInfo` com versão remota, URL do `.exe`, SHA-256 digest e tamanho do asset. Não baixa nada. |
| `InstallContext` | Detecta se o app foi instalado per-user, per-machine, ou está rodando portable. Lê a chave `Software\MeuMarkdown\InstallScope` no registro (gravada pelo Inno Setup); cai em heurística por path quando a chave não existe (compat com instalações ≤ v1.2.1). |
| `AutoUpdateService` | Orquestra o fluxo completo quando o usuário clica "Atualizar agora": cleanup de downloads antigos → download streaming com progresso → validação de tamanho → validação SHA-256 → coordena fechamento via `MainWindow.TryShutdownForUpdate()` → executa `Setup.exe /SILENT /NORESTART` → encerra o app. O relaunch após o install vem do `[Run] Check: WizardSilent` do próprio Inno Setup (`MeuMarkdown.iss`). |

`UpdateWindow` é puramente UI — instancia o serviço, reflete `IProgress<AutoUpdateProgress>` na barra de progresso e trata os estados de resultado (`Completed`, `IntegrityError`, `NetworkError`, `UserCancelled`, `LaunchError`).

Eventos importantes vão pra `%LocalAppData%\MeuMarkdown\update.log` via `UpdateLogger` (append-only).

Todo o stack é unit-testável: `HttpClient` é injetável (via `StubHttpHandler` nos testes), `IRegistryReader` tem fake em memória, e `AutoUpdateService` aceita um `launcher: Func<string, bool>` pros testes não executarem binários reais.

## Testes

`tests/MeuMarkdown.Tests/` — xUnit. Cobertura focada em:

- Services puros (MarkdownService, FuzzyMatcher, WorkspaceService, AppStateService, RecentFilesService, EditorSearchService, WorkspaceSearchService, InstallContext, AutoUpdateService, UpdateService)
- Comportamentos do editor (AutoPair, ListContinuation, FencedCodeDetector)

Rodar: `dotnet test`.
