# Smart Student Planner

A clean, lightweight, and responsive **Smart Student Planner** web application built with **HTML, CSS, and vanilla JavaScript**. It helps students organize study tasks by subject, plan a daily study timetable, track completion statistics, and save everything automatically in the browser using `localStorage`—with zero external dependencies.

## Features

- **Modern Student Dashboard:** View live totals for total tasks, pending tasks, completed tasks, and overall completion rate, plus upcoming priority tasks and today's timetable snapshot.
- **Full Task Management:** Add, edit, delete, and mark study tasks as completed with due dates, priority levels (`High`, `Medium`, `Low`), and optional notes.
- **Subject Organization:** Group tasks by subject or switch to a flat list view, filter by subject/status/priority, search instantly, and create or delete custom color-coded subjects.
- **Daily Study Timetable:** Plan study sessions across all seven days (Monday–Sunday) with start/end times, duration calculation, topic notes, location, and session completion toggles.
- **Automatic Persistence:** Saves subjects, tasks, and timetable data locally using `localStorage` (includes demo data on first load and a one-click reset option).
- **Responsive Design:** Adapts smoothly from laptops to tablets and mobile phones with a collapsible navigation drawer.
- **Zero Dependencies:** Pure HTML, CSS, and vanilla JavaScript—ideal for free static hosting.

## Project Structure

```text
Smart-Student-Planner/
├── index.html      # App layout, navigation, views, and modals
├── style.css       # Responsive styling, theme variables, and cards
├── script.js       # State management, DOM rendering, and localStorage logic
├── README.md       # Project documentation
├── .gitignore      # Ignored OS/editor files
└── LICENSE         # MIT License
```

## Getting Started

### Run Locally

1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<25A31A05EE>/Smart-Student-Planner.git
   ```
2. Open the project folder:
   ```bash
   cd Smart-Student-Planner
   ```
3. Double-click `index.html` (or open it with a local server such as VS Code Live Server) in your browser.

No build step, Node.js, or package installation is required.

## Deploy on GitHub Pages (Free)

1. Push your project files to a public GitHub repository.
2. Go to your repository's **Settings** → **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select the **`main`** branch and **`/ (root)`** folder, then click **Save**.
5. After a minute, your site will be live at:
   `https://<25A31A05EE>.github.io/Smart-Student-Planner/`

## License

This project is licensed under the [MIT License](LICENSE).
