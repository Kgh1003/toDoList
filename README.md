# To-Do List

A simple, browser-based to-do list for adding, completing, and removing tasks.

![To-Do List preview](images/icon.png)

## Features

- Add tasks with the text field or Add button
- Mark tasks as completed
- Delete individual tasks
- Automatically save tasks in browser `localStorage`
- Restore saved tasks when the page is reopened

## Getting Started

No dependencies or build steps are required.

1. Clone or download this project.
2. Open `index.html` in a web browser.

You can also serve the project locally for a more typical browser setup:

```bash
cd toDoList
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Usage

1. Enter a task in the input field.
2. Select **Add** to add it to the list.
3. Select a task to toggle its completed state.
4. Select the `×` beside a task to remove it.

Tasks are stored in the browser where the app is running. Clearing browser site data will remove the saved tasks.

## Project Structure

```text
.
├── index.html
├── script.js
├── styles.css
└── images/
    ├── checked.png
    ├── icon.png
    └── unchecked.png
```

## Technologies

- HTML5
- CSS3
- JavaScript
- Browser `localStorage`

## Project URL
https://roadmap.sh/projects/task-tracker-js