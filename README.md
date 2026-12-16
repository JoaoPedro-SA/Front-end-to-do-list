# Front-end — Gerenciador de Tarefas

Front-end do sistema Gerenciador de Tarefas, desenvolvido em Next.js. A aplicação consome a API do projeto [Back-end-To-do-List](https://github.com/JoaoPedro-SA/Back-end-To-do-List) (Flask), permitindo criar, listar, editar e excluir tarefas pela interface web.

## Tecnologias

- Next.js
- React
- JavaScript/TypeScript
- Docker

## Como rodar localmente

Pré-requisito: Node.js instalado.

```bash
npm install
npm run dev
```

Depois abra [http://localhost:3000](http://localhost:3000) no navegador.

## Como rodar com Docker

```bash
docker build -t meu-next-app .
docker run -p 3000:3000 meu-next-app
```

## Projeto relacionado

- Back-end (Flask): https://github.com/JoaoPedro-SA/Back-end-To-do-List
