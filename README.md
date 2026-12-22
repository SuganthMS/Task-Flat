# TaskFlow — Interactive To-Do List

A responsive, client-side task manager built with HTML5, CSS3, and vanilla JavaScript.

## Features

- **Create:** Add a task using the input field or Enter key.
- **Read:** Display tasks and live task statistics.
- **Update:** Edit a task name in the edit dialog.
- **Delete:** Remove an individual task or clear all completed tasks.
- **Complete / reactivate:** Toggle a task's completion state.
- **Filters:** View All, Active, or Completed tasks.
- **Search:** Find tasks by their text.
- **Persistence:** Automatically saves task data to `window.localStorage`.
- **Delegated events:** Task-row edit/delete actions use a delegated click listener; checkbox changes use a delegated change listener.
- Responsive layout and accessible labels / keyboard-friendly controls.

## Project structure

```text
advanced-todo-list/
├── index.html
├── styles.css
├── app.js
└── README.md
```

## Run in VS Code

1. Extract `advanced-todo-list.zip`.
2. Open VS Code.
3. Select **File → Open Folder...** and choose the extracted `advanced-todo-list` folder.
4. Open `index.html`.
5. Run the page using the **Live Server** extension:
   - If Live Server is not installed, open Extensions (`Ctrl + Shift + X`).
   - Search for **Live Server** by Ritwick Dey and install it.
   - Right-click `index.html` and choose **Open with Live Server**.
6. The app opens in your browser. Add tasks and refresh the page to verify persistence.

You can also double-click `index.html` to open it directly in a browser. Live Server is recommended while developing.

## How to test the required operations

1. **Create:** Enter `Complete JavaScript assignment` and click **Add task**.
2. **Read:** Confirm the task appears in the list and the Total / In progress counts update.
3. **Update:** Click the pencil icon, change the task text, and select **Save changes**.
4. **Complete:** Tick the checkbox. The task becomes crossed out and the Completed count increases.
5. **Filter:** Choose **Active** and **Completed**, then return to **All**.
6. **Search:** Type a word from a task in the search box.
7. **Delete:** Click the bin icon on a task.
8. **Clear completed:** Complete one or more tasks and click **Clear completed**.
9. **Persistence:** Add a task, refresh the browser, and confirm it remains.

## Data persistence

Tasks are stored in the browser under this key:

```js
taskflow.tasks.v1
```

The application uses:

```js
localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
JSON.parse(localStorage.getItem(STORAGE_KEY));
```

Data is stored locally in the current browser profile. It is not uploaded to a server. Clearing browser site data may remove saved tasks.

## Main JavaScript concepts demonstrated

- DOM selection and dynamic rendering with `innerHTML`
- Event handling with `addEventListener`
- Event delegation using `event.target.closest()`
- Array methods: `filter`, `find`, `unshift`
- State management using a `tasks` array
- JSON serialization and browser `localStorage`
- Form submission and validation
- Search and filtering
- Template literals and safe text escaping

## Submission note

Submit the extracted project folder or the ZIP file according to your instructor's instructions. The project runs entirely in the browser and does not require Node.js, npm, a database, or an API key.
