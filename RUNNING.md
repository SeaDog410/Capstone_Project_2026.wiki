# Running The Nest

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later

## Setup

1. Clone or download the repository.
2. Open a terminal in the project root and install dependencies:

```bash
npm install
```

## Starting the Server

**Production mode:**
```bash
npm start
```

**Development mode** (auto-restarts on file changes):
```bash
npm run dev
```

The app will be available at [http://localhost:3000](http://localhost:3000).

## First Use

On first run the SQLite database is created automatically — no manual setup required. Open the app in your browser and register an account to get started.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT`   | `3000`  | Port the server listens on |

To use a different port:
```bash
PORT=8080 npm start
```

## Project Structure

| Path | Description |
|------|-------------|
| `server.js` | Express entry point |
| `db/schema.js` | SQLite database initialization |
| `routes/` | API route handlers (auth, athletes, encounters, rehab, inventory, voice) |
| `middleware/auth.js` | JWT authentication middleware |
| `index.html` | Frontend SPA entry point |
