# Claude Project Instructions

This is a small Express API starter for the Claude Code course, backed by an in-memory data store.

## Commands

- `npm run dev` — start the API with Node watch mode at `http://localhost:3000`
- `npm start` — start the API normally with Node
- `npm test` — run the Node test suite
- `npm run lint` — lint JavaScript files with ESLint

## Conventions

- Keep route handlers in `routes/<resource>.js` and one resource per file.
- Use CommonJS for modules: `require()` for imports and `module.exports` for exports.

## Architecture

- `server.js` creates and configures the Express app; it starts listening only when run directly.
- `routes/` contains resource routers mounted by `server.js`.
- `db/store.js` owns the in-memory data; persistence is intentionally out of scope.
