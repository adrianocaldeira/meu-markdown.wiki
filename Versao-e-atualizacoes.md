# Versão e atualizações

## Política de versionamento

Seguimos [Semantic Versioning](https://semver.org/lang/pt-BR/) (SemVer): `MAJOR.MINOR.PATCH`.

| Tipo | Quando subir | Exemplo |
|---|---|---|
| **MAJOR** (`2.0.0`) | Quebra de compatibilidade real | Mudar formato do `state.json` sem migração automática |
| **MINOR** (`1.2.0`) | Nova feature compatível | Adicionar painel de Bookmarks |
| **PATCH** (`1.1.1`) | Bugfix | Corrigir crash ao maximizar em monitor secundário |

### Cadência

- **PATCH** — a qualquer momento, sem aviso prévio
- **MINOR** — quando há feature destacável estabilizada
- **MAJOR** — raro e deliberado

## Como saber qual versão você tem

- **Splash screen** ao iniciar (badge "v1.X.Y" no canto)
- **Ajuda → Sobre** (AboutWindow)
- **Painel inferior** do app (status bar)

## Onde baixar releases

Todas as releases ficam em https://github.com/adrianocaldeira/meu-markdown/releases.

Cada release inclui:
- `MeuMarkdown-Setup-vX.Y.Z.exe` — instalador
- `MeuMarkdown.exe` — single-file portable
- **Release notes** geradas automaticamente a partir dos commits

## Notificação de novas versões

> [!NOTE]
> O Meu Markdown **não tem auto-update**. Para saber de releases novas:
> - **Watch the repo** no GitHub (Settings → Notifications → Watching → "Releases only")
> - Ou consulte a [página de releases](https://github.com/adrianocaldeira/meu-markdown/releases) manualmente

Atualizar é simples: baixe o novo instalador e execute por cima do existente. Suas preferências (`state.json`) são preservadas.

## Para devs — bumpar versão

A fonte única de versão é `Directory.Build.props`. Para subir:

```powershell
.\scripts\bump-version.ps1 1.2.0
```

O script:
1. Atualiza `<Version>` em `Directory.Build.props` (csproj + AssemblyVersion + FileVersion herdam)
2. Cria commit `chore: bump version → 1.2.0`
3. Cria tag local `v1.2.0`

Depois:

```powershell
git push origin main
git push origin v1.2.0
```

O push da tag dispara `.github/workflows/release.yml`, que:
1. Faz `dotnet publish` (single-file)
2. Instala Inno Setup e gera o instalador
3. Cria a GitHub Release com release notes geradas dos commits
4. Anexa o `.exe` instalador e o `.exe` portable

## Histórico de versões

Resumo no [CHANGELOG.md](https://github.com/adrianocaldeira/meu-markdown/blob/main/CHANGELOG.md). Detalhes commit a commit nas [releases](https://github.com/adrianocaldeira/meu-markdown/releases).
