# LN2 Inventory

A web app for tracking cryopreserved samples in liquid nitrogen storage. It records what is
stored where (dewar → rack → box → position), so you can find a vial quickly and keep the
inventory accurate as samples go in and out.

## Features

- [Visual box map showing occupied and empty positions]
- [Add, move, and remove vials with date and user logged]
- [Search by cell line, passage, freeze date, or owner]
- [Export inventory to CSV]

## Tech stack

- [React](https://react.dev) + [Vite](https://vite.dev)
- [Data storage: e.g. localStorage / JSON file / backend API]

## Getting started

Requires [Node.js](https://nodejs.org) 18 or later.

    git clone https://github.com/laurelstokely/[repo-name].git
    cd [repo-name]
    npm install
    npm run dev

Then open the local URL shown in the terminal (usually http://localhost:5173).

## Scripts

| Command           | What it does                              |
|-------------------|-------------------------------------------|
| `npm run dev`     | Start the dev server with hot reload      |
| `npm run build`   | Build for production into `dist/`         |
| `npm run preview` | Serve the production build locally        |
| `npm run lint`    | Run ESLint                                |

## Storage hierarchy

[Briefly explain how locations are modeled, e.g. Dewar → Rack → Box (9×9) → Position A1–I9.]

## Roadmap

- [ ] [Planned feature]

## Author

Laurel Stokely · [GitHub](https://github.com/laurelstokely) · [LinkedIn](https://www.linkedin.com/in/laurel-stokely-streamlining/)
