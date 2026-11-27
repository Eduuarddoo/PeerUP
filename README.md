# Flowchart Design Process

Aplicação web interativa desenvolvida para visualização e documentação de fluxogramas e processos de design. O projeto inclui também o material de apresentação (`Apresentação-a3.pptx`) referente à entrega acadêmica/A3.

## Sobre o Projeto

Este repositório contém uma aplicação front-end construída com **React**, **TypeScript** e **Vite**, estruturada com suporte ao fluxo do **Figma Make**.

> **Nota:** Personalize esta seção com uma breve descrição do problema resolvido, o objetivo do fluxograma e os principais conceitos abordados na apresentação A3.

## Tecnologias Utilizadas

- **[React](https://react.dev/)** — Biblioteca para construção da interface de usuário
- **[TypeScript](https://www.typescriptlang.org/)** — Tipagem estática para JavaScript
- **[Vite](https://vite.dev/)** — Bundler e servidor de desenvolvimento rápido
- **[pnpm](https://pnpm.io/)** — Gerenciador de pacotes
- **Figma Make** — Integração e automação de design/deploy (`.figma/make/`)

## Estrutura do Repositório

```text
flowchartdesignprocess/
├── .figma/make/            # Configurações e scripts de ambiente/deploy do Figma Make
├── public/                 # Arquivos estáticos públicos (ex: favicon.svg)
├── src/
│   ├── App.tsx             # Componente principal e lógica do fluxograma
│   ├── index.css           # Estilização global da aplicação
│   ├── main.tsx            # Ponto de entrada do React
│   └── vite-env.d.ts       # Definições de tipos do Vite
├── Apresentação-a3.pptx    # Slides da apresentação do projeto (A3)
├── index.html              # Template HTML principal
├── package.json            # Dependências e scripts do projeto
├── pnpm-lock.yaml          # Lockfile de dependências do pnpm
├── tsconfig.json           # Configurações do TypeScript
└── vite.config.ts          # Configurações do Vite
```

## Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

- [Node.js](https://nodejs.org/) (versão LTS recomendada)
- [pnpm](https://pnpm.io/installation)

## Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/eduuarddoo/flowchartdesignprocess.git
   cd flowchartdesignprocess
   ```

2. **Instale as dependências:**
   ```bash
   pnpm install
   ```

3. **Inicie o servidor de desenvolvimento:**
   ```bash
   pnpm dev
   ```

4. **Acesse no navegador:**
   Abra o endereço exibido no terminal (geralmente `http://localhost:5173`).

## Build para Produção

Para gerar a versão otimizada para produção:

```bash
pnpm build
```

Para pré-visualizar o build localmente:

```bash
pnpm preview
```

## Apresentação

O arquivo `Apresentação-a3.pptx` na raiz do repositório contém os slides completos com a contextualização, metodologia e resultados do projeto.

## Autor

- **Eduardo** — [@eduuarddoo](https://github.com/eduuarddoo)

---

*Projeto desenvolvido como parte da avaliação A3.*