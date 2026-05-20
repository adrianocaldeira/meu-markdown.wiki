# Wiki-Links

Wiki-links permitem linkar entre arquivos `.md` do seu workspace **pelo nome**, sem precisar do path completo. Sintaxe inspirada no Obsidian, mas adaptada pro fluxo de arquivos locais sem vault.

## Sintaxe

| Forma | Resultado |
|---|---|
| `[[NomeArquivo]]` | Resolve `NomeArquivo.md` no workspace |
| `[[NomeArquivo\|Texto alternativo]]` | Resolve `NomeArquivo.md`, exibe "Texto alternativo" |
| `[[NomeArquivo#secao]]` | Resolve + scrolla até o heading "secao" |
| `[[NomeArquivo#secao\|Alias]]` | Combinação completa |
| `[[Pasta/Arquivo]]` ou `[[Pasta/Arquivo.md]]` | Path relativo ao arquivo atual (não busca por nome) |

## Resolução por nome

O Meu Markdown indexa todos os arquivos `.md` do workspace e resolve o link comparando pelo nome do arquivo (case-insensitive, sem extensão).

Quando vários arquivos têm o mesmo nome no workspace, o app escolhe o **mais próximo do arquivo atual**, calculando a distância LCA (lowest common ancestor) entre os diretórios. Em caso de empate, vence o path em ordem alfabética.

### Exemplo de ranking

Estrutura:

```
workspace/
├── area-a/
│   ├── sub/
│   │   └── current.md  ← arquivo aberto agora
│   └── Foo.md          ← venceu (distância 1)
└── area-b/
    └── Foo.md          ← perdeu (distância 3)
```

`[[Foo]]` em `current.md` resolve pra `area-a/Foo.md`.

## Sem workspace aberto

Se você abriu apenas um arquivo solto (sem `Arquivo → Abrir pasta`), todos os wiki-links viram **broken** (renderizados riscados em vermelho) — não há índice pra consultar.

## Autocomplete

Digite `[[` no editor — abre um popup com até 50 arquivos `.md` do workspace. Tab/Enter completa, Esc cancela. Dentro de blocos de código (` ``` `) o popup não aparece.

## Diferenças vs. Obsidian

Não suportamos (ainda):

- Embeds `![[Arquivo]]` (transclusion)
- Backlinks panel (arquivos que linkam pro atual)
- Graph view

Suportamos:

- Resolução por nome com ranking LCA
- Alias (`|`)
- Heading anchor (`#`)
- Autocomplete contextual
