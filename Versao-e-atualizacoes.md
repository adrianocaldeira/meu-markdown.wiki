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

## Verificar atualizações (a partir da v1.3.0)

O app consulta a release mais recente no GitHub em três momentos:

1. **Automaticamente no startup** (a partir da v1.4.0 — silencioso, ~10s depois de abrir). Se houver versão nova, um toast discreto aparece no canto inferior direito com os botões "Atualizar agora" / "Mais tarde". Dispensar fecha o toast só pra sessão atual.
2. **Diálogo no fechar** — se há versão nova pendente e você fecha o app sem ter atualizado, ele pergunta "Atualizar antes de sair?". As opções são *Sim* (atualiza), *Não* (sai e marca a versão como dispensada — não pergunta de novo até sair uma versão maior) e *Cancelar* (não fecha).
3. **Manual via menu** (Ajuda → Verificar atualizações) — sempre disponível, mesmo se você dispensou as outras duas formas.

### Versão instalada (via instalador)

Quando há uma versão nova, o botão **"Atualizar agora"** baixa o novo `MeuMarkdown-Setup-vX.Y.Z.exe` direto do release, valida a integridade via SHA-256, fecha o app e executa o instalador silenciosamente. O app reabre na nova versão.

- **Per-user** (default — instalado pra você só, sem UAC): atualização totalmente silenciosa.
- **Per-machine** (você escolheu "Instalar pra todos os usuários" no wizard): a janela mostra um aviso "vai pedir permissão de administrador (UAC)" antes de prosseguir.
- Se você tem abas com mudanças não salvas, o app pergunta antes de fechar — você pode cancelar a atualização.

### Versão portable

Não tem auto-update — o app não foi "instalado", então não há setup pra executar. O botão **"Baixar instalador"** abre a página do release no browser pra você baixar a nova versão do `MeuMarkdown.exe` portable manualmente.

### Diagnóstico

Eventos de atualização ficam em `%LocalAppData%\MeuMarkdown\update.log` (append-only, sem rotação). Útil se algo der errado durante a atualização.

### Quero saber de novas versões antes mesmo de abrir o app

Recomendamos **Watch the repo** no GitHub (Settings → Notifications → Watching → "Releases only"). Ou consulte a [página de releases](https://github.com/adrianocaldeira/meu-markdown/releases) periodicamente.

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
