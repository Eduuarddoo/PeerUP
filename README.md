# 📊 Flowchart Design Process

Aplicação web interativa desenvolvida para visualização e apresentação de fluxogramas de processos de design. Este projeto faz parte da entrega acadêmica (**Apresentação A3**) e foi estruturado com tecnologias modernas de front-end.

## 🎨 Protótipo e Projeto no Figma

Você pode visualizar e explorar o projeto diretamente no Figma Make através do link abaixo:

* 🔗 [**Flowchart Design Process — Figma Make**](https://www.figma.com/make/aetLTg3zl66l7TViuODxYL/Flowchart-Design-Process?p=f&t=XFUwLi66i45F1KmV-0)

## 🚀 Tecnologias Utilizadas

* [**React**](https://react.dev/) — Biblioteca para construção de interfaces de usuário.
* [**TypeScript**](https://www.typescriptlang.org/) — Tipagem estática para maior segurança e manutenibilidade do código.
* [**Vite**](https://vitejs.dev/) — Ferramenta de build e servidor de desenvolvimento de alta performance.
* [**pnpm**](https://pnpm.io/) — Gerenciador de pacotes rápido e eficiente em espaço em disco.
* **CSS3** — Estilização customizada (`src/index.css`).

## 📁 Estrutura do Projeto

```text
FlowchartDesignProcess/
├── .figma/make/           # Configurações de integração e deploy via Figma Make
├── public/                # Arquivos estáticos públicos (favicon, etc.)
├── src/                   # Código-fonte da aplicação
│   ├── App.tsx            # Componente principal com a lógica e interface do fluxograma
│   ├── index.css          # Estilos globais e layout da aplicação
│   ├── main.tsx           # Ponto de entrada do React
│   └── vite-env.d.ts      # Definições de tipos do Vite
├── Apresentação-a3.pptx   # Slides da apresentação acadêmica (Avaliação A3)
├── index.html             # Arquivo HTML raiz
├── package.json           # Dependências e scripts do projeto
├── pnpm-lock.yaml         # Lockfile de dependências
├── tsconfig.json          # Configurações do TypeScript
└── vite.config.ts         # Configurações do Vite
```

## 🛠️ Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

* [**Node.js**](https://nodejs.org/) (versão LTS recomendada)
* [**pnpm**](https://pnpm.io/installation) (ou `npm`/`yarn`, caso prefira)

## ⚙️ Como Executar Localmente

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/eduuarddoo/flowchartdesignprocess.git
   ```

2. **Acesse a pasta do projeto:**

   ```bash
   cd flowchartdesignprocess
   ```

3. **Instale as dependências:**

   ```bash
   pnpm install
   ```

4. **Inicie o servidor de desenvolvimento:**

   ```bash
   pnpm dev
   ```

5. **Acesse no navegador:**
   Abra o endereço exibido no terminal (geralmente `http://localhost:5173`).

## 📦 Build para Produção

Para gerar a versão otimizada para produção, execute:

```bash
pnpm build
```

Os arquivos compilados serão gerados na pasta `dist/`. Para pré-visualizar o build localmente:

```bash
pnpm preview
```

## 📑 Apresentação

O repositório também inclui o arquivo `Apresentação-a3.pptx`, contendo o material de apoio visual e a documentação conceitual apresentada para a avaliação A3.

## 👨‍💻 Autor

Desenvolvido por [**eduuarddoo**](https://github.com/eduuarddoo).

## 📄 Licença

Este projeto é de uso acadêmico/educacional. Sinta-se à vontade para consultar e adaptar conforme necessário.