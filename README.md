# Employee-management-system.# EmployeeHub – Employee Management System

A responsive web dashboard for managing employee records. HR staff can see headcount numbers, search and filter employees, view full employee profiles, add new employees, edit or delete existing ones, and change a few directory settings.

Built with **React**, **React Router** and plain **CSS**, using a **JSON Server** mock REST API as the backend.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Features](#features)
4. [Technologies Used](#technologies-used)
5. [Project Folder Structure](#project-folder-structure)
6. [Installation Requirements](#installation-requirements)
7. [How to Clone the Repository](#how-to-clone-the-repository)
8. [How to Install Dependencies](#how-to-install-dependencies)
9. [How to Run the Project](#how-to-run-the-project)
10. [How to Run the Mock API (Backend)](#how-to-run-the-mock-api-backend)
11. [Environment Variables](#environment-variables)
12. [Screenshots](#screenshots)
13. [Testing Instructions](#testing-instructions)
14. [Deployment Link](#deployment-link)
15. [Author](#author)

---

## Project Overview

EmployeeHub is a front-end application where an HR administrator can manage a company's employee directory.

- The **interface** is built with React components and pages, and moves between pages with React Router.
- The **data** (employees, settings and the administrator profile) is stored in a file called `db.json`.
- **JSON Server** turns `db.json` into a working REST API, so the app can read, create, update and delete data with normal HTTP requests, just like it would with a real backend.

`db.json` contains 120 sample employees (98 Active and 22 Inactive) across 8 departments.

There is **no login page**: the app opens directly on the Dashboard.

---

## Project Objectives

- Build a multi-page React application using **React Hooks** and **React Router**.
- Practise full **CRUD** (Create, Read, Update, Delete) by talking to a REST API.
- Keep the code organised into **components, pages, hooks and services**.
- Show data in a clear interface with **search and filters**.
- Validate form input before saving.
- Provide a layout that works on both **desktop and mobile screens**.

---

## Features

### Dashboard
- Four summary cards: **Total Employees**, **Active Employees**, **Inactive Employees** and **Departments**. The numbers are calculated from the real data.
- A **Recently Added Employees** list showing the 6 newest employees.
- Quick links: **View All Employees** and **Add Employee**.

### Employee Management (list page)
- Shows **all employees on one page** (there is no pagination).
- **Search** by name or email.
- **Filter** by department and by status (Active / Inactive). Search and filters work together.
- **Desktop:** a table with View and Edit icons on every row.
- **Mobile:** each employee is shown as a card with **View**, **Edit** and **Delete** buttons.
- **Delete** asks for confirmation before removing the employee.
- Shows a success message after adding, updating or deleting, and a "No employees match" message when a search finds nothing.

### Employee Details
- Profile card with name, status badge, position, department and employee ID.
- **Employment Information:** employee ID, department, position, employment type, date added, reporting manager, work location.
- **Contact Information:** work email, phone number, home address, emergency contact.
- **Edit Employee** and **Delete** buttons (delete asks for confirmation).

### Add / Edit Employee
- One form is used for both adding and editing.
- Fields: full name, work email, phone number, emergency contact, home address, employee ID, department, position / job title, employment status, employment type, start / date added, reporting manager, work location.
- **Validation** with error messages under the fields:
  - Full name is required (at least 2 characters).
  - Work email is required and must be a valid email format.
  - Phone number is optional, but if typed it must look like a phone number.
  - Employee ID, department, position, status and date are required.
- The **Employee ID is generated automatically** (the next number after the newest employee, using the prefix from Settings, e.g. `EMP-1043`). It is read-only when editing, and also while "Auto-generate Employee IDs" is switched on in Settings.

### Settings
- **Administrator Profile:** full name, work email, role title and timezone. **Save Profile** saves them through the API. The name and role also appear in the top bar.
- **Directory Preferences:** organization name, Employee ID prefix, and the switches *Auto-generate Employee IDs* and *Require Transfer Approval*.
- **Notifications:** switches for *New Hire Onboarding Alerts*, *Weekly Headcount Digest* and *Status Change Alerts*.
- Switches and text settings are **saved to the API** (`db.json`).
- The **Change Password** and **Revoke All Sessions** buttons only show an information message. They do not perform any action.

### Layout and Usability
- Navy sidebar with Dashboard, Employees and Settings links.
- On screens narrower than 1024px the sidebar becomes a slide-out menu opened with the menu button.
- Loading messages while data is fetched, and a clear message if the API is not running.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| **JavaScript (ES6+)** | Application code |
| **React 19** (`react`, `react-dom`) | User interface and Hooks (`useState`, `useEffect`, `useMemo`, `useContext`) |
| **React Router DOM 7** | Page navigation and routes |
| **CSS** (plain, no framework) | All styling, including the mobile layout |
| **Vite 8** | Development server and production build |
| **JSON Server 0.17** | Mock REST API that reads and writes `db.json` |
| **Fetch API** | Sending requests from the app to the API |
| **oxlint** | Code linting (`npm run lint`) |
| **Google Fonts** | Mulish, Instrument Sans and Source Code Pro fonts, plus the Material Symbols icon font (loaded from the internet in `index.html`) |
| **Vercel** | Hosting for the deployed front-end |

---

## Project Folder Structure

```
employeehub/
├── db.json                      # Mock database (users, settings, employees)
├── index.html                   # The single HTML page; loads fonts and src/main.jsx
├── package.json                 # Dependencies and npm scripts
├── package-lock.json
├── vite.config.js               # Vite configuration (React plugin)
├── .oxlintrc.json               # Linter configuration
├── .gitignore
├── README.md
├── public/
└── src/
    ├── main.jsx                 # App entry point (Router + admin provider)
    ├── App.jsx                  # All routes
    ├── index.css                # Colours, fonts and shared styles
    ├── components/
    │   ├── Avatar.jsx
    │   ├── ConfirmDialog.jsx    # "Are you sure?" delete pop-up
    │   ├── EmployeeCard.jsx     # Mobile version of a table row
    │   ├── EmployeeForm.jsx     # Add / Edit form with validation
    │   ├── EmployeeForm.css
    │   ├── EmployeeList.jsx     # Shows the table on desktop, cards on mobile
    │   ├── EmployeeList.css
    │   ├── EmployeeTable.jsx
    │   ├── FormField.jsx
    │   ├── Icon.jsx
    │   ├── StatCard.jsx
    │   ├── StatusBadge.jsx
    │   ├── ToggleRow.jsx        # On/off switch row used in Settings
    │   └── layout/
    │       ├── AppLayout.jsx    # Sidebar + page area
    │       ├── AppLayout.css
    │       ├── Sidebar.jsx
    │       └── Topbar.jsx
    ├── context/
    │   ├── AdminContext.js
    │   └── AdminProvider.jsx    # Loads and shares the administrator profile
    ├── hooks/
    │   ├── useAdmin.js
    │   ├── useEmployee.js       # Loads one employee
    │   └── useEmployees.js      # Loads the full employee list
    ├── pages/
    │   ├── DashboardPage.jsx / .css
    │   ├── EmployeesPage.jsx / .css
    │   ├── EmployeeDetailsPage.jsx / .css
    │   ├── EmployeeFormPage.js
            LogoutPage.css
            LogoutPage.jsx
    │   └── SettingsPage.jsx / .css
    ├── services/
    │   ├── api.js               # Shared fetch helper
    │   ├── employeeService.js   # Employee API calls
    │   ├── settingsService.js   # Settings API calls
    │   └── adminService.js      # Administrator profile API calls
    └── utils/
        ├── constants.js         # API address, departments, statuses, timezones
        ├── formatDate.js
        └── getInitials.js
```

### Pages (routes)

| Address | Page |
|---|---|
| `/` | Dashboard Overview |
| `/employees` | Employee Management (list) |
| `/employees/new` | Add Employee |
| `/employees/:id` | Employee Details |
| `/employees/:id/edit` | Edit Employee |
| `/settings` | Settings |

Any unknown address redirects to `/`.

---

## Installation Requirements

Install these before you start:

1. **Node.js** version **20.19 or newer** (or 22.12 or newer). This is required by Vite 8. Download the **LTS** version from <https://nodejs.org>.
   Check your version in a terminal:
   ```bash
   node -v
   ```
2. **npm**. It is installed automatically with Node.js. Check it with:
   ```bash
   npm -v
   ```
3. **Git**, to clone the repository: <https://git-scm.com>
4. A code editor such as **Visual Studio Code** (recommended).
5. An **internet connection**, because the fonts and icons load from Google Fonts.

> If a terminal says `'node' is not recognized` or `'npm' is not recognized`, Node.js is not installed yet. Install it, then **close and reopen** your terminal or VS Code.

---

## How to Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
cd YOUR-REPOSITORY-NAME
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY-NAME` with the real GitHub details. Make sure the folder you are in contains `package.json`.

---

## How to Install Dependencies

Run this once, inside the project folder:

```bash
npm install
```

This reads `package.json` and downloads everything the project needs into a `node_modules` folder.

---

## How to Run the Project

The app needs **two terminals running at the same time**: one for the mock API and one for the React app.

**Terminal 1 – start the mock API:**

```bash
npm run api
```

**Terminal 2 – start the React app:**

```bash
npm run dev
```

Then open the address printed in the terminal, normally:

```
http://localhost:5173
```

Keep both terminals open while you use the app.

### Other available commands

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run api` | Starts the JSON Server mock API |
| `npm run build` | Creates the production build in the `dist` folder |
| `npm run preview` | Serves the production build locally to check it |
| `npm run lint` | Checks the code with oxlint |

### Common problems

| Problem | Solution |
|---|---|
| Page shows "Could not reach the API. Start it with: npm run api" | The mock API is not running. Start it with `npm run api`. |
| "Port 3001 is already in use" | Another program is using that port. Close it, or change the port in the `api` script in `package.json` **and** `API_URL` in `src/utils/constants.js`. |
| "Found another Vite dev process" | The app is already running in another terminal. Open the address shown in the message, or stop the old process. |

---

## How to Run the Mock API (Backend)

The backend is **JSON Server**. It is started with:

```bash
npm run api
```

This runs `json-server --watch db.json --port 3001`, which:

- reads the `db.json` file,
- serves it as a REST API at **http://localhost:3001**,
- saves any change (add, edit, delete) back into `db.json`.

Successful output ends with `Watching...` and lists these resources:

```
http://localhost:3001/users
http://localhost:3001/settings
http://localhost:3001/employees
```

### What is inside `db.json`

| Collection | Contents |
|---|---|
| `employees` | 120 sample employee records |
| `settings` | Directory and notification settings used by the Settings page |
| `users` | The administrator profile shown in the top bar and Settings |

Each employee has these fields: `id`, `employeeCode`, `fullName`, `email`, `phone`, `emergencyContact`, `address`, `department`, `position`, `status`, `employmentType`, `dateAdded`, `reportingManager`, `workLocation`.

> `id` is the database number (1, 2, 3...). `employeeCode` is the HR code shown on screen (for example `EMP-1042`). It is deliberately **not** called `employeeId`, because JSON Server treats fields ending in `Id` as links between collections and a delete could then remove other records.

### API requests used by the app

| Action | Request |
|---|---|
| Load all employees (newest first) | `GET /employees?_sort=dateAdded,id&_order=desc,desc` |
| Load one employee | `GET /employees/:id` |
| Add an employee | `POST /employees` |
| Update an employee | `PUT /employees/:id` |
| Delete an employee | `DELETE /employees/:id` |
| Find the newest employee (to create the next Employee ID) | `GET /employees?_sort=id&_order=desc&_limit=1` |
| Load settings | `GET /settings` |
| Save settings | `PATCH /settings` |
| Load the administrator profile | `GET /users?_limit=1` |
| Create a default administrator (only if no user exists) | `POST /users` |
| Save the administrator profile | `PATCH /users/:id` |

You can also test the API in your browser, for example: <http://localhost:3001/employees>

### Resetting the data

Because JSON Server writes changes into `db.json`, your test data stays after you stop the server. To go back to the original data, restore the file from Git:

```bash
git checkout -- db.json
```

---

## Environment Variables

**This project does not use environment variables**, and no `.env` file is needed.

The API address is written directly in the code, in `src/utils/constants.js`:

```js
export const API_URL = 'http://localhost:3001'
```

If you change the port in the `api` script of `package.json`, change this value too.

---

## Screenshots

> Add your own screenshots to a `docs/screenshots/` folder in the repository using the file names below. Delete this note afterwards.

| Page | Screenshot |
|---|---|
| Dashboard (desktop) | ![Dashboard](docs/screenshots/dashboard.png) |
| Employee list (desktop) | ![Employee list](docs/screenshots/employees.png) |
| Employee details | ![Employee details](docs/screenshots/employee-details.png) |
| Add / Edit employee | ![Add or edit employee](docs/screenshots/add-edit-employee.png) |
| Settings | ![Settings](docs/screenshots/settings.png) |
| Mobile view | ![Mobile view](docs/screenshots/mobile.png) |

---

## Testing Instructions

This project has **no automated test suite** (there is no `test` script in `package.json`). It can be checked with the commands and the manual checklist below.

### 1. Code checks

```bash
npm run lint
npm run build
```

Both should finish without errors.

### 2. Manual testing checklist

Start both terminals first (`npm run api` and `npm run dev`), then check:

**Dashboard**
- [ ] The cards show 120 total, 98 active, 22 inactive and 8 departments (with the original `db.json`).
- [ ] "Recently Added Employees" shows 6 employees, newest first.

**Employee list**
- [ ] All employees are listed on one page.
- [ ] Typing a name or email in the search box narrows the list.
- [ ] The department and status filters narrow the list, and can be combined with search.
- [ ] Searching for something that does not exist shows "No employees match your search or filters."

**Add employee**
- [ ] Click **Add Employee**. The Employee ID is filled in automatically (`EMP-1043` with the original data) and cannot be typed in.
- [ ] Click **Save Employee** with an empty form. Error messages appear.
- [ ] Fill in a valid employee and save. A success message appears and the new employee is at the top of the list.

**View and edit**
- [ ] The eye icon opens the details page showing all the information.
- [ ] **Edit Employee** opens the form filled with the employee's data.
- [ ] Change something, save, and check the change on the details page.

**Delete**
- [ ] Click **Delete** on the details page. A confirmation pop-up appears.
- [ ] **Cancel** keeps the employee; **Delete** removes the employee and returns to the list with a message.

**Settings**
- [ ] Change the role title and click **Save Profile**. A success message appears and the top bar shows the new role.
- [ ] Switch a toggle, refresh the page, and check it kept its new position.

**Responsive layout**
- [ ] Make the browser window narrow (or use the browser's device toolbar). The sidebar hides, a menu button appears, and the list changes from a table to cards.

**Error handling**
- [ ] Stop the API terminal (Ctrl + C) and refresh. The app shows a message that the API could not be reached.

---

## Deployment Link

**Live site:** <https://employee-management-system-sigma-sand.vercel.app/>

> **Important:** the app reads its data from a JSON Server API at `http://localhost:3001`. Vercel hosts only the React front-end, so the mock API is **not** part of the deployment. Without the API running, the app shows the message "Could not reach the API". To use all features with data, run the project locally as described above.

---

## Author

**[Your Name]**

- GitHub: [@your-github-username](https://github.com/your-github-username)
- Email: your.email@example.com
