# Kineo Fintech — Gestão de Finanças Pessoais

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

**Kineo** é uma aplicação web em **Dark Mode** para organizar as finanças pessoais do cliente da **Kineo Fintech**, de transações a investimentos. Este repositório reúne o **módulo de Investimentos**: um painel responsivo que consolida o patrimônio aplicado e mostra cada classe de ativo em cards claros e escaneáveis. Projeto acadêmico proposto pela FIAP, **em desenvolvimento**.

> 🇺🇸 **English summary:** Dark-mode personal finance web app (in progress). This repo holds the investments module: a responsive static front-end built with HTML5 and Tailwind CSS v4, as an academic project proposed by FIAP.


---

## Status do projeto

🚧 **Em desenvolvimento.** A tela de investimentos ("Meus investimentos") já está implementada. As demais telas do fluxo estão listadas em [Evolução prevista](#evolução-prevista).

---

## Funcionalidades implementadas

- **Resumo patrimonial:** saldo total investido em destaque, com tipografia tabular (`tabular-nums`) para manter os números alinhados, e acesso rápido para novos aportes.
- **Carteira de ativos:** cards individuais para **Tesouro Selic**, **CDB**, **Ações** e **Criptomoedas**, cada um com valor alocado, categoria (*Renda Fixa* ou *Renda Variável*), botão de aporte e indicador de rentabilidade (alta em verde e queda em vermelho, com ícones vetoriais).
- **Layout responsivo:** grid 2x2 que se adapta de celular a desktop, com abordagem *mobile-first*.
- **Dark Mode com hierarquia visual:** fundo escuro em gradiente, contêineres elevados e bordas sutis para separar as camadas da interface e manter a legibilidade.

> Os valores exibidos são ilustrativos: o projeto foca na construção da interface, e não na integração com dados reais.

---

## Decisões técnicas

- **HTML semântico:** estrutura com `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<table>` e `<footer>`, para melhorar a acessibilidade e a leitura do código.
- **Tailwind CSS v4 via CLI:** estilização utilitária com grid responsivo *mobile-first* e tokens de tema definidos com `@theme`, mantendo cores e espaçamentos consistentes.
- **CSS customizado onde o utilitário não basta:** variáveis globais em `:root`, gradientes e efeitos de profundidade.
- **Sem JavaScript em tempo de execução (na versão atual):** o CSS é compilado antecipadamente, então a página abre direto em qualquer navegador, sem servidor e sem build no cliente.
- **Ícones em SVG:** vetoriais e leves, nítidos em qualquer resolução.

---

## Stack

| Camada | Tecnologia |
| --- | --- |
| Estrutura | HTML5 |
| Estilos | CSS3 (variáveis, gradientes) |
| Framework de estilos | Tailwind CSS v4 (CLI) |

---

## Como rodar

O CSS compilado (`css/output.css`) já está no repositório, então basta abrir o `index.html` no navegador.

Para alterar os estilos:

```bash
# 1. Instale as dependências
npm install

# 2. Compile o CSS e acompanhe as alterações
npx @tailwindcss/cli -i ./css/styles.css -o ./css/output.css --watch
```

---

## Arquitetura

O projeto separa a marcação estrutural, os estilos de entrada e a folha de estilos compilada:

```text
Kineo Fintech/
├── assets/                  # Ícones vetoriais e identidade visual (.svg)
│   ├── Kineo-Fintech.svg
│   ├── increasing-arrow.svg
│   └── decreasing-arrow.svg
├── css/
│   ├── styles.css           # Arquivo fonte com @import, @theme e camadas customizadas
│   └── output.css           # CSS final compilado pelo Tailwind CLI (vinculado ao HTML)
├── index.html               # Página principal da tela de investimentos
├── package.json             # Dependências de desenvolvimento e scripts de build
├── .gitignore               # Exclusão da pasta node_modules do versionamento
└── README.md                # Documentação do projeto
```

---

## Evolução prevista

Telas e recursos planejados para o fluxo completo do Kineo:

- **Login:** acesso por e-mail ou usuário e senha.
- **Página inicial:** cards de entradas, saídas e saldo total, lista de transações com busca e gráfico comparando gastos, investimentos e dívidas.
- **Nova transação:** cadastro com descrição, valor, categoria e tipo (entrada, saída ou investimento).
- **Dados dinâmicos:** conectar os cards de investimentos a dados reais, com JavaScript ou TypeScript consumindo uma API.

---

## Autor

**Guilherme Borges** — [GitHub](https://github.com/guiborgesw) · [LinkedIn](https://linkedin.com/in/guiborgesw)