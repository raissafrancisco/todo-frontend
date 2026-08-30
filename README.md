# To-Do List — Frontend (React)

Interface em React para consumir a API de tarefas, construída como projeto de estudo para praticar os fundamentos de front-end antes do MBA em Engenharia de Software (Impacta).

🔗 Backend deste projeto: [todo-crud](https://github.com/raissafrancisco/todo-crud)

## Tecnologias

- React
- Vite

## Funcionalidades

- Listar tarefas existentes
- Criar uma nova tarefa
- Marcar/desmarcar tarefa como concluída
- Excluir tarefa

## Como rodar

Este frontend depende da API do backend rodando em paralelo.

1. Suba o backend primeiro (veja o [repositório da API](https://github.com/raissafrancisco/todo-crud))
2. Depois, neste projeto:

\`\`\`bash
npm install
npm run dev
\`\`\`

A aplicação roda em `http://localhost:5173`.

## Aprendizados deste projeto

- Consumo de uma API REST com `fetch` (GET, POST, PUT, DELETE)
- Gerenciamento de estado com `useState` e `useEffect`
- Comunicação entre dois projetos separados (frontend e backend) via CORS