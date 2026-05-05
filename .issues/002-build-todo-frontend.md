# Build the TODO Frontend

Project: swarm-test-todo
Priority: medium
Status: open

## Description

Create a clean, functional frontend for the TODO application. The UI should be a single-page app served as static files from the Express backend's `public/` directory. It communicates with the API endpoints built in issue #001.

## Requirements

- Create `public/index.html` — the main page
- Create `public/style.css` — all styles
- Create `public/app.js` — all client-side logic
- Use vanilla HTML, CSS, and JavaScript (no frameworks or build tools)

## Features

1. **Add Todo** — Input field + button to create a new todo via `POST /api/todos`
2. **List Todos** — Display all todos fetched from `GET /api/todos`
3. **Toggle Complete** — Click a todo to toggle its `completed` status via `PUT /api/todos/:id`
4. **Delete Todo** — Button to remove a todo via `DELETE /api/todos/:id`
5. **Visual Feedback** — Completed todos should have a strikethrough style

## UI Layout

```
┌─────────────────────────────────────┐
│         📝 TODO App                 │
├─────────────────────────────────────┤
│  [ Enter a new todo...    ] [Add]   │
├─────────────────────────────────────┤
│  ☐ Buy groceries              [×]   │
│  ☑ Walk the dog  (struck)     [×]   │
│  ☐ Read a book                [×]   │
└─────────────────────────────────────┘
```

## Acceptance Criteria
- [ ] Page loads and displays existing todos from the API
- [ ] User can add a new todo and it appears in the list immediately
- [ ] User can click a todo to toggle its completed state
- [ ] User can delete a todo and it disappears from the list
- [ ] Completed todos are visually distinct (strikethrough)
- [ ] Clean, readable styling (not raw unstyled HTML)
- [ ] No console errors in the browser

## Notes
- Depends on issue #001 (the backend API must exist first).
- Use `fetch()` for all API calls.
- The frontend is served by Express from `public/`, so no separate dev server is needed.
