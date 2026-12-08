# Lume — Fintech de organização e controle financeiro

Tela **Visão geral** (dashboard) do projeto Fintech Lume, recriada a partir do protótipo da Fase 2 (Figma) com **HTML, CSS e Tailwind CSS**.

A tela atende à user story **2.4 – Visualizar situação financeira**: mostra o total de receitas, o total de despesas e o saldo do período, o gráfico receitas x despesas, o índice de saúde financeira, o histórico de movimentações recentes e atalhos para os outros casos de uso (registrar receita, registrar despesa, gerir dívidas e criar meta).

🔗 **Ver o site no ar:** https://lukassales-exe.github.io/lume-fintech/

## Prints da tela

**Desktop**

![Tela Visão geral do Lume no desktop](img/screenshots/desktop.png)

**Celular**

<img src="img/screenshots/mobile.png" alt="Tela Visão geral do Lume no celular" width="320">

## Como abrir

- **Online:** acesse https://lukassales-exe.github.io/lume-fintech/
- **No computador:** abra o arquivo `index.html` no navegador (duplo clique). Não precisa de servidor nem de internet: o Tailwind já está compilado em `css/tailwind.css`.

## Estrutura

```
lume-fintech/
├── index.html          → estrutura da tela (HTML)
├── css/
│   ├── tailwind.css    → Tailwind CSS compilado (layout e utilitários)
│   └── style.css       → identidade visual Lume (cores, cards, gráfico)
├── img/
│   ├── logo-lume.svg   → logo e favicon
│   └── screenshots/    → prints da tela (desktop e celular)
├── src/
│   └── input.css       → arquivo de entrada do Tailwind
└── tailwind.config.js  → configuração do Tailwind
```

## Responsividade

- **Desktop (≥ 1024px):** menu lateral fixo, indicadores em 4 colunas, gráfico e índice lado a lado.
- **Tablet:** indicadores em 2 colunas, menu vira barra de navegação inferior.
- **Celular:** tudo em uma coluna, com barra de navegação inferior.

## Gerar o Tailwind novamente (opcional)

```
tailwindcss -c ./tailwind.config.js -i ./src/input.css -o ./css/tailwind.css --minify
```

## Tecnologias

HTML5 · CSS3 · Tailwind CSS 3.4
