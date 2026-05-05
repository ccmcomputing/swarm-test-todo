# Build the TODO API Backend

Project: swarm-test-todo
Priority: high
Status: open

## Description

Create a Node.js + Express REST API for a TODO application. The API should provide full CRUD operations for todo items and persist data to a local JSON file (no external database).

The server should serve the frontend static files from a `public/` directory.

## Requirements

- Initialize a `package.json` with `express` as a dependency.
- Create `server.js` as the application entry point.
- Store todos in `data/todos.json` (auto-created if missing).
- Add a `start` script to `package.json`: `"start": "node server.js"`

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/todos` | List all todos |
| `POST` | `/api/todos` | Create a new todo |
| `PUT` | `/api/todos/:id` | Update a todo (title, completed) |
| `DELETE` | `/api/todos/:id` | Delete a todo |

## Todo Object Shape

```json
{
  "id": "uuid-string",
  "title": "Buy groceries",
  "completed": false,
  "createdAt": "2026-05-04T12:00:00Z"
}
```

## Acceptance Criteria
- [ ] `npm install && npm start` launches the server on port 3000
- [ ] All four CRUD endpoints work and return proper JSON responses
- [ ] Todos persist across server restarts (saved to `data/todos.json`)
- [ ] Express serves static files from `public/` directory
- [ ] Proper error handling with appropriate HTTP status codes

## Notes
- This issue must be completed BEFORE issue #002 (frontend depends on the API).
- Keep dependencies minimal — only `express` and `uuid` are needed.
