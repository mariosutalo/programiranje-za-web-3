# AGENTS.md

## Project Overview

Server-rendered web shop (PC parts), built as a college course project.
Stack: Node.js (ES modules), Express 5, MySQL via `mysql2/promise`, EJS templates, plain CSS.
No frontend framework, no build step, no tests, no linter.
Server listens on port 3000.

## Architecture

- `index.js` — single entry point. Creates and exports the shared `dbConnection`, sets up middleware, and mounts all routers.
- `routes/*Route.js` — one router per feature. Each file exports an `express.Router` named `router`, which is mounted in `index.js` (`/`, `/product`, `/blog`, `/about`, `/cart`).
- `views/` — one EJS template per page; shared partials live in `views/shared/` (`head.ejs`, `header.ejs`, `footer.ejs`).
- `public/` — static assets served at the URL root by `express.static("public")`.
- `config/appConstants.js` — shared constants in an exported `appConstants` object (e.g. `productsPerPage`).

## Conventions

- ESM throughout (`"type": "module"` in `package.json`). Use `import`/`export`, never `require`.
- Route files reuse the shared connection: `import { dbConnection } from "../index.js";` — never open a new connection.
- Page-specific CSS: push the stylesheet path into `locals.pageStyles` at the top of the view, *before* including `head.ejs`:
  `<% locals.pageStyles.push("/styles/pages/cart.css") %>`
- Page title comes from `locals.pageName` (rendered in `head.ejs`), passed via `res.render`.
- CSS structure in `public/styles/`: shared styles (`global.css`, `header.css`, `footer.css`) at the top level, page styles in `public/styles/pages/`.
- DB columns are snake_case; alias them to camelCase in SQL for use in templates (`image_path as imagePath`).
- Validate route input with Zod (see `productIdSchema` in `routes/productRoute.js`).
- Wrap DB operations in try/catch and render `server-error.ejs` on failure (see `routes/indexRoute.js`).
- View filenames are kebab-case and match the name passed to `res.render`.
- Reference assets from the URL root: `/assets/...`, `/styles/...`.
- Existing comments are written in Croatian; match the language of the file you are editing.

## Database

- Database name: `shop` (MySQL, localhost:3306, user/password `root`/`root`).
- Always use parameterized queries: `dbConnection.execute(sql, [values])` with `?` placeholders — never string-interpolate user input into SQL.
- Backup and restore: `db backup/webshop-backup-2026-12-16.sql` + instructions in `db backup/upute za restore baze.txt`.

## Commands

- Install dependencies: `npm i`
- Run with watch mode: `node --inspect --watch-path=./ ./index.js`
- Alternative: `nodemon index`

## Gotchas

- Middleware in `index.js` resets `res.app.locals.pageStyles` and assigns `res.app.locals.cartItemsCount` on every request; templates rely on both.
- The `sessionId` cookie is created by middleware on the first request — routes can safely read `req.cookies.sessionId`.
- Pagination logic lives in `routes/indexRoute.js`; page size is `appConstants.productsPerPage`.
