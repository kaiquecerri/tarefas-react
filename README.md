# ⚛️ React Tasks App

A simple **task manager** built with React while following a React course. Add tasks with a title and a description, mark them as done, open a details page and delete them. Tasks are saved in the browser, so they are still there when you come back.

**Live demo:** https://kaiquecerri.github.io/tarefas-react/
> The interface is in Portuguese.

| Task list | Task details |
|---|---|
| ![Task list](docs/screenshots/01-tasks.png) | ![Task details](docs/screenshots/02-details.png) |

## 🎯 Purpose

A learning project to practice:

- React fundamentals and component structure
- State management with `useState` and `useEffect`
- Event handling and lifting state up
- Routing with React Router (query string between pages)
- Persisting data in `localStorage`

## 🚀 Features

- Add a task with a title and a description (both are required)
- Click a task to mark it as completed (strikethrough)
- Open a **details page** for any task
- Delete tasks
- Tasks persist in the browser through `localStorage`

## 🛠️ Technologies

React 18, Vite, React Router (hash routes), Tailwind CSS 4, lucide-react (icons), uuid (task ids) and prop-types.

## ▶️ Running locally

Requirements: Node.js 20+.

```powershell
git clone https://github.com/kaiquecerri/tarefas-react.git
cd tarefas-react
npm install
npm run dev
```

Open the address Vite prints (note the `/tarefas-react/` path). Other scripts: `npm run build`, `npm run preview` and `npm run lint`.

## 📂 Project structure

```text
src/
├── main.jsx               routes (hash router)
├── App.jsx                task state, localStorage and handlers
├── Pages/
│   └── TaskPage.jsx       task details page
└── components/
    ├── AddTask.jsx        form to create a task
    ├── Input.jsx          styled input
    └── Tasks.jsx          task list
```

## 🚢 Deploy

Every push to `main` runs lint, builds the app and publishes it to GitHub Pages (`.github/workflows/deploy.yml`). Hash routes (`#/task`) are used because GitHub Pages cannot serve client-side routes otherwise.

## 👤 Author

Developed by **Kaique Cerri**.
Based on the original project: https://www.youtube.com/watch?v=2RWsLmu8yVc
