# Instalação

Três caminhos. Escolha o que mais combina com você.

## ✅ Requisitos

- **Windows 10** (build 1809 ou superior) ou **Windows 11**
- Arquitetura **x64**
- **WebView2 Runtime** (já vem pré-instalado no Windows 11; no Windows 10 mais antigo, [baixe aqui](https://developer.microsoft.com/microsoft-edge/webview2/))

> [!NOTE]
> Não precisa instalar o .NET. O Meu Markdown vem **self-contained** — o runtime está empacotado no `.exe`.

---

## 1. Instalador (recomendado)

A maneira mais comum.

1. Acesse https://github.com/adrianocaldeira/meu-markdown/releases/latest
2. Baixe `MeuMarkdown-Setup-vX.Y.Z.exe`
3. Execute. O wizard pergunta:
   - Pasta de instalação (default: `%LocalAppData%\Meu Markdown` ou `Program Files`, depende dos privilégios)
   - Criar ícone na área de trabalho (opcional)
   - Associar `.md` e `.markdown` ao Meu Markdown (recomendado)

> [!IMPORTANT]
> Na primeira execução o **Windows SmartScreen** pode bloquear (o `.exe` não tem assinatura comercial). Clique em **"Mais informações" → "Executar assim mesmo"**. Veja [[FAQ]] para detalhes.

### Desinstalar

Configurações do Windows → Aplicativos → "Meu Markdown" → Desinstalar.

---

## 2. Portable (sem instalar)

Para quem prefere não instalar nada ou quer rodar em pen drive.

1. Baixe `MeuMarkdown.exe` (single-file, ~165 MB) na [página de releases](https://github.com/adrianocaldeira/meu-markdown/releases/latest)
2. Salve onde quiser
3. Execute com duplo clique

Vantagens:
- Sem mexer no registro do Windows
- Sem associação automática de `.md`
- Apaga apagando

Desvantagens:
- Sem ícone no Menu Iniciar
- Sem auto-update — a versão instalada (via instalador) tem botão "Atualizar agora" em Ajuda → Verificar atualizações; o portable só consegue abrir a página do release no browser. Veja [[Versao-e-atualizacoes]].

---

## 3. Compilar do código-fonte

Para quem vai contribuir ou quer customizar.

```powershell
# Requisitos: .NET 10 SDK (https://dotnet.microsoft.com/download/dotnet/10.0)
git clone https://github.com/adrianocaldeira/meu-markdown.git
cd meu-markdown

# Rodar em modo dev
dotnet run --project src/MeuMarkdown/MeuMarkdown.csproj

# Publicar single-file (~165 MB)
dotnet publish src/MeuMarkdown/MeuMarkdown.csproj -c Release
# Output: src/MeuMarkdown/bin/Release/net10.0-windows/win-x64/publish/MeuMarkdown.exe
```

Para gerar o instalador `.exe` localmente, instale o [Inno Setup 6](https://jrsoftware.org/isinfo.php) e rode:

```powershell
.\installer\build-installer.bat
```

O instalador sai em `installer/dist/`.

---

## Onde o Meu Markdown grava dados

- Estado da janela, abas e preferências: `%AppData%\MeuMarkdown\state.json`
- Cache do WebView2: `%LocalAppData%\MeuMarkdown\WebView2\`
- Log de atualizações: `%LocalAppData%\MeuMarkdown\update.log`
- Lista de arquivos recentes: dentro de `state.json`

Pra **resetar tudo**: feche o app e apague essas pastas.

---

## Problemas comuns

- **Preview em branco** → WebView2 Runtime ausente. [Baixe aqui](https://developer.microsoft.com/microsoft-edge/webview2/).
- **SmartScreen bloqueia** → "Mais informações" → "Executar assim mesmo".
- **`.md` não abre com Meu Markdown** → reexecute o instalador marcando a associação ou troque manualmente: clique direito em um `.md` → Abrir com → Escolher outro app.

Outros, veja [[FAQ]].
