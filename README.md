# My Daily Tasks

A clean, responsive, static single-page Todo Application built with **HTML5** and **CSS3** for **DigiSkills 3.0 Batch-05 — Full Stack Development with MERN (FSD404), Hands-on Exercise No. 1**.

## Project Description

**My Daily Tasks** helps users organize their daily work in one structured, easy-to-read interface. It demonstrates semantic HTML5 markup, custom CSS3 layout and visual design, color-coded task priorities, completed task styling, responsive media queries across desktop/tablet/mobile viewports, and Git version control best practices.

This project intentionally uses **no JavaScript, no CSS frameworks, and no frontend libraries**.

## Technologies Used

- **HTML5** — Semantic structure (`header`, `main`, `section`, `form`, `ul`, `li`, `footer`, `time`)
- **CSS3** — Custom properties, Flexbox, CSS Grid, priority/completed classes, and responsive media queries
- **Git** — Version control with separate, meaningful commits
- **GitHub** — Public repository hosting

## Features

- **Header**: Displays the **My Daily Tasks** heading and subtitle (*Organize your day, one task at a time.*).
- **Add a New Task Form**: Includes Task Title text input, Due Date picker, Priority dropdown (`Low`, `Medium`, `High`), and **Add Task** button.
- **Filter Tasks**: Includes `All`, `Active`, and `Completed` filter buttons.
- **My Tasks List**: Includes five sample tasks:
  1. Complete HTML Assignment *(High — Completed sample)*
  2. Practice CSS Styling *(Medium)*
  3. Read JavaScript Notes *(Low)*
  4. Complete Git Practice *(High)*
  5. Upload Project to GitHub *(Medium)*
- **Task Item Details**: Each task includes a checkbox, task title, color-coded priority label, due date, **Edit** button, and **Delete** button.
- **Color-Coded Priority Labels**:
  - **High** = Red
  - **Medium** = Orange
  - **Low** = Green
- **Completed Task Styling**: Applies `line-through` text decoration and muted text color via both the `.completed` class and the pure-CSS `:checked` selector so checking any box previews the completed state immediately.
- **Responsive Design**: Tested for smooth layout and zero horizontal overflow at:
  - Desktop: `1366px`
  - Tablet: `768px`
  - Mobile: `375px`
- **Footer**: Displays `© 2026 My Daily Tasks. All rights reserved.`

## Project Folder Structure

```text
todo-application/
│
├── index.html
│
├── css/
│   └── style.css
│
└── README.md
```

## How to Run Locally

1. Clone or download the repository:
   ```bash
   git clone https://github.com/asifshahkhanshah448-w/todo-application.git
   ```
2. Open the project folder:
   ```bash
   cd todo-application
   ```
3. Double-click `index.html` or open it with any modern web browser (Google Chrome, Microsoft Edge, Firefox, or Safari).
   - Optionally, in VS Code, right-click `index.html` and select **Open with Live Server**.
4. To preview responsive layouts, open Chrome DevTools (`F12` or `Ctrl+Shift+I`), toggle the Device Toolbar (`Ctrl+Shift+M`), and test widths `1366px`, `768px`, and `375px`.

## Git Version Control

The repository was initialized and built using three separate meaningful commits:

```bash
git init
git status

git add index.html
git commit -m "Create HTML structure"

git add css/style.css
git commit -m "Add CSS styling"

git add css/style.css
git commit -m "Add responsive design"

git log --oneline
```

### Target GitHub Repository

- **Username**: `asifshahkhanshah448-w`
- **Repository**: `todo-application` (Public)
- **URL**: `https://github.com/asifshahkhanshah448-w/todo-application`

## Developer

**Asif Shah**  
DigiSkills 3.0 — Batch 05 (FSD404: Full Stack Development with MERN)
