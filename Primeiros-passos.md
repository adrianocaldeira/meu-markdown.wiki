# Primeiros passos

Cinco minutos pra dominar o básico.

## 1. Abrir um arquivo

Três jeitos:

- **`Ctrl+O`** abre o seletor
- **Arrastar** um `.md` pra dentro da janela
- **Clique duplo** num `.md` no Explorer do Windows (se a associação está ativa)

O editor aparece à esquerda, o preview à direita.

## 2. Abrir uma pasta como workspace

Para trabalhar com vários arquivos:

1. Menu **Arquivo → Abrir pasta**
2. A pasta vira raiz no painel **Explorer** (sidebar à esquerda)
3. Clique em qualquer `.md` da árvore — abre em nova aba

> [!TIP]
> Pastas grandes funcionam — o Explorer só carrega o nível visível.

## 3. Editar com preview ao vivo

Digite no editor. O preview atualiza em ~300 ms — debounce evita re-render a cada tecla.

**Atalhos de formatação úteis** (lista completa em [[Atalhos-de-teclado|Atalhos de teclado]]):

- `Ctrl+B` — **negrito**
- `Ctrl+I` — *itálico*
- `Ctrl+K` — adicionar link (selecione o texto primeiro)
- `Ctrl+E` — `código inline`
- `Ctrl+1`, `Ctrl+2`, `Ctrl+3` — heading H1/H2/H3

## 4. Navegar entre arquivos `.md`

Esse é o diferencial do Meu Markdown.

- **Links `.md` no preview** abrem em nova aba ao clicar (ex: `[outro](outro.md)`)
- **Histórico back/forward** com `Alt+←` e `Alt+→` (estilo browser)
- **Quick Switcher** com `Ctrl+P` — busca fuzzy entre arquivos do workspace

Demonstração:

```markdown
Veja mais em [outro arquivo](outro.md).
```

Clicar nesse link no preview abre `outro.md` em nova aba, sem sair do app.

## 5. Salvar

`Ctrl+S` salva. Aba com mudanças não salvas tem indicador visual (●).

## Próximos passos

- [[Funcionalidades]] — tudo que o app faz, com explicação
- [[Atalhos-de-teclado|Atalhos de teclado]] — referência rápida
- [[FAQ]] — soluções para problemas comuns
