# ANSWERS.md

## 1. How to Run

No installation required. Just open `index.html` in any modern browser:

```
double-click index.html
```

Or serve it locally:
```bash
python3 -m http.server 8080
# Open: http://localhost:8080
```

That's it. Single file, zero dependencies.

---

## 2. Stack Choice

**Chosen stack:** Vanilla HTML + CSS + JavaScript, `localStorage` for persistence.

**Why this stack?**
- Zero setup — works by double-clicking. Anyone evaluating this can run it instantly on a fresh machine with no installs.
- `localStorage` is genuinely persistent across page refreshes and browser restarts, which satisfies the "close and reopen" requirement exactly.
- A single-file web app is the fastest way to ship a polished, cross-platform UI with no build toolchain.
- No framework overhead means the code is transparent — every line is readable without knowing React/Vue/Svelte.

**What would have been a worse choice?**
A Python Flask app with SQLite. It's a reasonable choice for persistence, but it introduces Python version requirements, a `pip install`, a running server process, and port conflicts — all friction for a grader on a fresh machine. SQLite is more "real" storage, but for this scope it's over-engineering. The evaluator has to *run* it, not deploy it.

---

## 3. One Real Edge Case

**Edge case: localStorage quota exceeded**

**File:** `index.html`  
**Line:** Inside the `saveToStorage()` function (~line 220):

```js
} catch (e) {
  if (e.name === 'QuotaExceededError') {
    showToast('⚠️ Storage full! Consider deleting old notes.');
  } else {
    console.error('Failed to save:', e);
  }
}
```

**What happens without this handling:**  
`localStorage` has a ~5MB limit per origin. If a user has hundreds of large notes, `localStorage.setItem()` throws a `QuotaExceededError`. Without the catch, this silently fails — the user sees no error, believes their note is saved, but it isn't. Data is lost invisibly.

With the handling: the user sees a toast warning and knows to clean up. The app doesn't crash.

---

## 4. AI Usage

**Tool used:** Claude (Anthropic)

**What I asked:**
- Initial prompt: design and build a persistent notes web app with CRUD, priority tags, search, and a dark aesthetic. Single HTML file, localStorage-backed.
- Follow-up: asked for keyboard shortcut handling (Ctrl+S to save) and an unsaved-changes guard before switching notes.

**What the AI gave me:**
A working single-file HTML app with the core structure, localStorage read/write, priority filtering, and the dark theme.

**What I changed and why:**

1. **Highlight search results in rendered cards** — The AI returned cards that showed matching notes but didn't visually highlight the matched text. I added the `highlightText()` function that wraps matched substrings in `<mark>` tags, making it obvious *why* a note is in the results. This is a real usability improvement, not just aesthetic.

2. **Unsaved changes guard** — The original didn't warn when switching away from a dirty (modified, unsaved) note. I added the `isDirty` flag and the `confirm()` dialog in `selectNote()`. Without this, users lose edits silently when clicking a different note.

3. **Storage quota error handling** — The AI's `saveToStorage()` had no error handling. I wrapped it in try/catch and added the `QuotaExceededError` branch (see Q3).

---

## 5. Honest Gap

**The gap:** Search is real-time but not fuzzy. If you type "ntifcation" instead of "notification", you get zero results. The search only does a simple `string.includes()` check.

**What I'd do with another day:**
Implement a basic fuzzy search using the Levenshtein distance algorithm, or integrate a small library like `fuse.js` (2KB). I'd also move storage from `localStorage` to `IndexedDB` via a small wrapper — IndexedDB supports much larger datasets, works asynchronously (no UI blocking), and handles binary data for future features like file attachments. With another day I'd also add a proper tag system where tags are chips you can click to filter, not just a free-text field.
