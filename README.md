# 📋 Join

A Kanban task manager built with **Angular and Supabase** as a team project at the [Developer Akademie](https://developerakademie.com/). Create tasks, assign them to contacts, set priorities and move them across the board with drag and drop.

**🔗 Live demo:** under construction &nbsp;·&nbsp; use **Guest login** to try it without an account

<p align="center">
  <img src="public/screenshots/board.jpg" alt="Join Kanban board" width="85%" />
</p>
<p align="center">
  <img src="public/screenshots/summary.jpg" alt="Join summary page" width="42%" />
  &nbsp;
  <img src="public/screenshots/add-task.jpg" alt="Join add task form" width="42%" />
</p>

## ✨ Features

- **Board:** Kanban columns *To do*, *In progress*, *Await feedback* and *Done* with drag and drop (Angular CDK) and task search
- **Add Task:** title, description, due date, priority, category, assigned contacts and subtasks – with form validation
- **Summary:** task counts per status, urgent tasks, next deadline and a personal greeting
- **Contacts:** create, edit and delete contacts with colored initial avatars
- **Accounts:** sign up and login with Supabase Auth, plus guest login
- **Light / dark theme** and responsive design for desktop and mobile

## 🙋‍♂️ My part in the team

- **Add Task** page and dialog: form logic, validation, subtasks, category dropdown, minimum due date and success toast
- **Contacts:** add and edit contact dialogs
- **Summary:** logic for the task overview and the personalized greeting
- **Responsive navigation:** reworked nav bar and header for mobile

## 🛠 Tech stack

| Area | Used |
|---|---|
| Frontend | Angular 22 (standalone components, signals), TypeScript, SCSS |
| Drag & drop | Angular CDK |
| Backend | Supabase (Auth + PostgreSQL) |
| Workflow | Git & GitHub (feature branches, pull requests), Prettier |

## 🚀 Run locally

```bash
git clone https://github.com/ChristianScherlipp/Join.git
cd Join
npm install
```

Add your Supabase credentials in `src/enviroments/enviroments.ts`:

```ts
export const environment = {
  production: false,
  supabaseUrl: 'YOUR_SUPABASE_URL',
  supabaseKey: 'YOUR_SUPABASE_PUBLISHABLE_KEY'
};
```

Then start the dev server with `ng serve` and open http://localhost:4200/.

## 👥 Team

Anastasiia Preuß · [Christian Scherlipp](https://github.com/ChristianScherlipp) · **Cristian Jaraba** · [Kevin Pomian](https://github.com/Kevinpomian-ops)
