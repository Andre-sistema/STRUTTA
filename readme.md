# STRUTTA — Engenharia, BIM e Tecnologia

Projeto institucional desenvolvido para apresentar serviços de engenharia civil, BIM e tecnologia aplicada à construção civil, com foco em organização, performance e escalabilidade.

---

## 🚀 Visão Geral

O STRUTTA é um site institucional moderno, desenvolvido com arquitetura Sass modular, seguindo boas práticas de organização de código, design system e responsividade.

O projeto inclui uma página dedicada para solicitação de orçamento, com integração direta ao WhatsApp, facilitando o contato com clientes.

---

## 🛠️ Tecnologias Utilizadas

- HTML5 semântico
- CSS3
- Sass (arquitetura modular com `@use`)
- JavaScript (integração com WhatsApp)
- Git (versionamento)

---

## 📁 Estrutura de Pastas

````text
├── assets
│   ├── images
│   └── icons
├── css
│   └── style.css
├── sass
│   ├── abstracts
│   │   ├── _variables.scss
│   │   ├── _mixins.scss
│   │   └── _functions.scss
│   ├── base
│   │   ├── _reset.scss
│   │   ├── _typography.scss
│   │   └── _animations.scss
│   ├── components
│   │   ├── _buttons.scss
│   │   ├── _cards.scss
│   │   └── _forms.scss
│   ├── layout
│   │   ├── _header.scss
│   │   ├── _grid.scss
│   │   └── _footer.scss
│   ├── pages
│   │   ├── _home.scss
│   │   └── _orcamento.scss
│   └── main.scss
├── index.html
├── orcamento.html
└── README.md


## 🎨 Arquitetura Sass

O projeto utiliza o padrão **Sass modular**, com separação clara de responsabilidades:

- `abstracts`: variáveis, mixins e funções
- `base`: estilos globais e resets
- `layout`: estrutura do site
- `components`: componentes reutilizáveis
- `pages`: estilos específicos por página

O arquivo `main.scss` é responsável apenas por importar os módulos.

---

## ▶️ Como Rodar o Projeto

### 1️⃣ Instalar dependências

É necessário ter o Node.js instalado.

### 2️⃣ Compilar o Sass

```bash
sass.cmd sass/main.scss css/style.css
````
