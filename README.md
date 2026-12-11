# EmployeeHub

An employee management dashboard built with React, React Router and a JSON Server mock API. Browse, search, add, edit and delete employees, and manage organisation settings.

## Features

- Dashboard overview with employee stats
- Employee list with search, department and status filters, and delete
- Add, view and edit employee records
- Settings page for organisation and notification options
- Log out button at the bottom of the sidebar, which takes you out of the dashboard to a standalone logout screen
- Responsive layout with a slide-in mobile menu

> This is a demo. There is no real authentication: the app opens straight on the dashboard.

## Tech stack

- React 19
- React Router 7
- Vite
- JSON Server (mock REST API)
- Plain CSS

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm

### Installation

```bash
git clone https://github.com/<your-username>/employeehub.git
cd employeehub
npm install
```

### Run the app

Open two terminals in the project folder and keep both running.

```bash
# Terminal 1: mock API at http://localhost:3001
npm run api

# Terminal 2: web app at http://localhost:5173
npm run dev
```

Then open http://localhost:5173 in your browser. Fonts and icons load from Google Fonts, so you need an internet connection.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run api` | Start JSON Server on port 3001 |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Lint the code with oxlint |

## Pages

| Route | Page |
|---|---|
| `/` | Dashboard overview |
| `/employees` | Employee list |
| `/employees/new` | Add employee |
| `/employees/:id` | Employee details |
| `/employees/:id/edit` | Edit employee |
| `/settings` | Settings |
| `/logout` | Log out (outside the dashboard layout) |

## Project structure

```
src/
  components/   Reusable UI and layout (Sidebar, Topbar, EmployeeTable, ...)
  context/      Admin context provider
  hooks/        Data hooks (useEmployees, useEmployee, useAdmin)
  pages/        One file per route
  services/     API calls to JSON Server
  utils/        Helpers and constants
db.json         Sample data (10 employees)
```

## Data

`db.json` is the database. JSON Server rewrites it whenever you add, edit or delete an employee.

## Troubleshooting

- **`EADDRINUSE` on port 3001:** an old `npm run api` is still running. Close that terminal or stop the process, then start it again.
- **"Found another Vite dev process":** an old `npm run dev` is still running. Stop it with `taskkill /PID <pid> /F` on Windows, or close its terminal.

## Author

Ubani Precious
