# ✓ My To-Do List

A simple, clean to-do list web app built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies.

---

## Preview

The app features a purple gradient background with a centered white card, smooth animations, and a responsive layout that works on all screen sizes.

---

## Features

- **Add tasks** — type and press Enter or click Add
- **Complete tasks** — check the checkbox to mark as done (with strikethrough)
- **Delete tasks** — remove individual tasks with the Delete button
- **Filter view** — switch between All, Active, and Completed tasks
- **Clear completed** — bulk-remove all finished tasks at once
- **Persistent storage** — tasks are saved to `localStorage` and survive page refreshes
- **Responsive design** — stacks gracefully on mobile screens
- **XSS-safe** — user input is escaped before rendering

---

## File Structure

```
To do list/
├── index.html   # App structure and markup
├── style.css    # Styling, animations, and responsive layout
└── script.js    # App logic, state management, and localStorage
```

---

## Getting Started

No build tools or installs needed. Just open the file:

```bash
# Open directly in your browser
open index.html
```

Or serve it locally to avoid any browser file-protocol quirks:

```bash
npx serve .
# or
python3 -m http.server 3000
```

Then visit `http://localhost:3000`.

---

## How It Works

| Action | How |
|---|---|
| Add a task | Type in the input and press **Enter** or click **Add** |
| Complete a task | Tick the checkbox on the left |
| Delete a task | Click the red **Delete** button |
| Filter tasks | Click **All**, **Active**, or **Completed** |
| Remove done tasks | Click **Clear Completed** at the bottom |

Tasks are stored as a JSON array in `localStorage` under the key `tasks`, so your list is always there when you come back.

---

## Tech Stack

- **HTML5** — semantic structure
- **CSS3** — gradients, transitions, keyframe animations, flexbox, media queries
- **Vanilla JavaScript** — DOM manipulation, event listeners, localStorage API

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Requires `localStorage` support.

---

## License

MIT — free to use and modify.