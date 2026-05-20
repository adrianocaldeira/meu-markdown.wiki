# Diagramas e Fórmulas

A partir da v1.8.0, o preview renderiza diagramas Mermaid e fórmulas matemáticas em KaTeX. Tudo embutido — sem internet, sem CDN.

## Diagramas Mermaid

Blocos fenced com a linguagem `mermaid` viram diagramas. Tipos suportados pela biblioteca Mermaid 11+: flowchart, sequence, class, state, gantt, ERD, pie, mind map, e outros.

### Flowchart

````
```mermaid
graph TD
    A[Início] --> B{Decisão?}
    B -->|Sim| C[Faz]
    B -->|Não| D[Pula]
    C --> E[Fim]
    D --> E
```
````

### Sequence

````
```mermaid
sequenceDiagram
    User->>Editor: Digita texto
    Editor->>Preview: TextChanged
    Preview->>WebView2: updateContent(html)
    WebView2-->>User: Renderiza
```
````

### Tema escuro

Ao alternar pro tema escuro (F6), os diagramas re-renderizam com paleta dark automaticamente — sem precisar recarregar.

### Erros

Sintaxe Mermaid inválida exibe uma caixa de erro inline no preview. O app continua funcionando normalmente.

## Fórmulas matemáticas (KaTeX)

Use `$inline$` para fórmulas embutidas e `$$bloco$$` para fórmulas em destaque.

### Inline

A famosa equação $E = mc^2$ no meio do texto.

### Bloco

```
$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
```

Renderiza centralizada.

### Erros

Fórmulas inválidas (comandos desconhecidos, parênteses não pareados) aparecem em vermelho com tooltip explicativo. Não travam o app.

## Export PDF e HTML

Diagramas e fórmulas funcionam também no export PDF e HTML — o pipeline aguarda Mermaid e KaTeX terminarem de renderizar antes de gerar o snapshot.

- **HTML**: arquivo standalone, pode ser aberto em qualquer browser sem dependências externas (JS+CSS embutidos).
- **PDF**: snapshot da renderização final, incluindo diagramas como vetores e fórmulas como texto.

## Segurança

Mermaid roda em modo `securityLevel: 'strict'` — labels com HTML são tratadas como texto, prevenindo injeção via markdown malicioso.
