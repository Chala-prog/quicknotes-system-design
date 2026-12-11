# QuickNotes - System Design (Project 2)

This repository contains the QuickNotes API client and the system
design documents for scaling QuickNotes from a browser-only app to an
online service for 1 million users.

## API client

A small page that talks to the JSONPlaceholder practice API. It loads
notes (GET), creates notes (POST) and deletes notes (DELETE), with
loading, success, error and empty states.

**Run it:**

```bash
git clone https://github.com/Chala-prog/quicknotes-system-design.git
cd quicknotes-system-design
```

Open the folder in VS Code, then right-click `index.html` →
**Open with Live Server** (or open `index.html` directly in a browser).

> **Note:** JSONPlaceholder is a fake API. Created notes are not really
> saved on the server, so the client marks them as local
> (see the comments in `api.js`).

## Project structure

```
.
├── index.html     # page structure
├── style.css      # styling and status colours
├── api.js         # fetch calls, rendering, state handling
└── docs/          # design documents
```

## Design documents

- [API design](docs/api-design.md) - endpoints, validation, error format
- [Data model](docs/data-model.md) - PostgreSQL schema, indexes, SQL vs NoSQL
- [Architecture](docs/architecture.md) - load estimate, diagram, request flows, trade-offs

## What I Learned

- How HTTP methods, status codes and JSON work together in a REST API
- How to use `fetch` with async/await, and why to check `response.ok`
- How to model users, notes and tags with primary and foreign keys
- Why caching, load balancers and read replicas help a read-heavy app
- That every design decision is a trade-off that should be explained
