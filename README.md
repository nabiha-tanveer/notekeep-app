# NoteKeep — Persistent Notes App

A minimal, fast, dark-themed notes app with full CRUD, priority tagging, search, and persistent storage.

## How to Run

**Option 1 — Open directly in browser (zero install):**
```
Just double-click index.html
```

**Option 2 — Serve locally (recommended):**
```bash
# Python 3
python3 -m http.server 8080

# Then open: http://localhost:8080
```

**Option 3 — Node.js:**
```bash
npx serve .
```

No npm install, no build step, no dependencies. It's a single HTML file.

## Features

- ✅ Create, View, Update, Delete notes (full CRUD)
- ✅ Persistent storage — notes survive page refresh and browser restarts (localStorage)
- ✅ Priority tagging — High / Medium / Low with color-coded badges
- ✅ Real-time search — searches title, content, and tags simultaneously
- ✅ Filter by priority
- ✅ Timestamps — created & last updated on every note
- ✅ Keyboard shortcut: `Ctrl+S` / `Cmd+S` to save
- ✅ Unsaved-changes guard — warns before discarding edits
- ✅ Delete confirmation dialog
- ✅ Storage quota error handling

## Stack

- Vanilla HTML/CSS/JS (single file)
- `localStorage` for persistence
- No frameworks, no build tools, no dependencies
