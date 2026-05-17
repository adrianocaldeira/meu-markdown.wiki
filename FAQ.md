# FAQ — perguntas frequentes

## Instalação e primeira execução

### O Windows SmartScreen bloqueia o instalador

**Sintoma:** "O Windows protegeu seu computador" ao tentar executar.

**Causa:** o `.exe` não tem assinatura comercial (certificado de code-signing custa caro pra projeto pessoal).

**Solução:** clique em **"Mais informações"** → **"Executar assim mesmo"**.

Para verificar a autenticidade, compare o `SHA256` do `.exe` baixado com o publicado na página da release.

### Erro "WebView2 Runtime não encontrado" ou preview em branco

**Solução:** baixe e instale o [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (versão Evergreen Bootstrapper). No Windows 11 já vem; no Windows 10 antigo, pode estar ausente.

### `.md` ainda abre no editor antigo

**Solução:**
1. Clique direito num `.md` → **Abrir com** → **Escolher outro app**
2. Marque **"Sempre usar este app"**
3. Selecione **Meu Markdown**

Se Meu Markdown não aparece na lista, navegue até o `MeuMarkdown.exe` instalado.

---

## Uso

### Como salvar com outro nome?

Não há atalho dedicado a "Salvar como" ainda. Workaround: copie o arquivo no Explorer, abra a cópia, edite.

> Roadmap: feature "Save as" planejada para próxima minor.

### Como mudar o tema do app inteiro?

`F6` alterna claro/escuro. A configuração persiste em `state.json`.

### O preview não atualiza ao colar imagem

O preview renderiza imagens via path no markdown:

```markdown
![alt](caminho/imagem.png)
```

Imagens **locais** funcionam se o caminho é relativo ao arquivo `.md` aberto.

> Roadmap: paste de imagem do clipboard salvando automaticamente em `assets/`.

### Como exportar para PDF?

Não há exportação PDF nativa ainda. Workaround:

1. Exporte como **HTML** (Arquivo → Exportar → HTML)
2. Abra o HTML no Edge/Chrome
3. **Ctrl+P → Salvar como PDF**

> Roadmap: exportação PDF nativa planejada.

### Posso usar Mermaid ou diagramas?

Ainda não. Markdig suporta extensões mas o pipeline padrão é GFM puro.

> Roadmap: extensões opcionais (Mermaid, math via KaTeX, footnotes).

---

## Workspace

### Por que só vejo arquivos `.md` no Explorer?

Por design — o foco é Markdown. Painel **Settings** tem toggle **"Mostrar todos os arquivos"** se preferir ver tudo.

### O Explorer não atualiza quando crio arquivo fora do app

Atualiza via `FileSystemWatcher` automaticamente. Se não atualizar, clique no ícone de refresh no topo do painel.

### Workspaces ficam salvos?

Sim — o último workspace é restaurado ao reabrir o app (`state.json`).

---

## Performance

### Arquivo muito grande trava

O debounce de 300 ms ajuda mas re-renderizar 50.000 linhas de Markdown sempre vai ser lento. Para arquivos enormes:

- Divida em arquivos menores (linkados via Markdown — é exatamente o caso de uso ideal do Meu Markdown)
- Use modo só-editor (F5) para esconder o preview

### O app ocupa muita RAM

WebView2 (motor Edge) é responsável pela maior parte. Esperado: ~150-300 MB. Se passar muito disso de forma consistente, abra issue.

---

## Dados e privacidade

### O app envia dados pra algum lugar?

**Não.** Sem telemetria, sem analytics, sem login. Tudo local.

### Onde ficam os meus dados?

- Estado e preferências: `%AppData%\MeuMarkdown\state.json`
- Cache do WebView2: `%LocalAppData%\MeuMarkdown\WebView2UserData\`
- Seus arquivos `.md`: onde você os salva

### Como resetar tudo?

Feche o app, apague as duas pastas acima, reinicie.

---

## Bug encontrado?

Antes de abrir issue:

1. Confirme se está na **última versão** (https://github.com/adrianocaldeira/meu-markdown/releases)
2. Tente **resetar o `state.json`** se for comportamento estranho na UI
3. Veja se já existe [issue aberta sobre o mesmo](https://github.com/adrianocaldeira/meu-markdown/issues)

Pra reportar: [nova issue de bug](https://github.com/adrianocaldeira/meu-markdown/issues/new?template=bug_report.yml).
