# AR_MENU

A React/Vite starter for an AR restaurant-menu concept. The repository currently contains the initial `ar-restaurant` interface rather than a completed AR ordering application.

> **Current implementation status:** The repository README describes an “AR Bites” WebAR menu with 3D food models, cart/order flows, QR access, and related features. However, the checked-in application entry point is still the standard React + Vite starter: it renders a “Get started” page, a local counter, and links to React/Vite documentation and communities. The implementation should be treated as an early prototype or scaffold until the advertised AR features are added.

## What is included

The current app provides:

- A React 19 application mounted from `src/main.jsx`.
- A Vite development and production build setup.
- A starter screen with a working incrementing counter.
- Starter visual assets and CSS in `src/assets`, `src/App.css`, and `src/index.css`.
- ESLint configuration for JavaScript/JSX files.

The repository also contains a large `model-viewer-master` tree, including a vendored `model-viewer` project and its own Apache License 2.0 file. The active app is located at `model-viewer-master/ar-restaurant`.

## Technology

- React 19
- Vite 8
- JavaScript/JSX (the GitHub language summary reports TypeScript, but the active app source is `.jsx`)
- ESLint 10
- `@vitejs/plugin-react`

The active app manifest currently declares only `react` and `react-dom` as runtime dependencies. It does not currently declare the AR, routing, state-management, Tailwind, Framer Motion, or QR-code packages listed in the top-level project description.

## Prerequisites

- Node.js 24, matching the repository’s `.nvmrc` file in `model-viewer-master/`.
- npm.

No environment variables are referenced by the active app, so no `.env` file is required for the current implementation.

## Getting started

Clone the repository and enter the active Vite app directory:

```bash
git clone https://github.com/adithya6845/AR_MENU.git
cd AR_MENU/model-viewer-master/ar-restaurant
npm install
```

Start the development server:

```bash
npm run dev
```

Vite will print the local URL, normally `http://localhost:5173`.

## Available commands

Run these commands from `model-viewer-master/ar-restaurant`:

```bash
npm run dev       # Start the Vite development server
npm run build     # Create a production build in dist/
npm run lint      # Run ESLint
npm run preview   # Preview the production build locally
```

There is no test script in the active app’s `package.json`, and no repository-level GitHub Actions workflow is configured for this project. Deployment is not defined in repository configuration. GitHub metadata lists `https://ar-menu-lemon.vercel.app` as the project homepage, but the public deployment could not be verified during this review.

## Project structure

```text
AR_MENU/
├── README.md
└── model-viewer-master/
    ├── .nvmrc
    └── ar-restaurant/
        ├── package.json
        ├── package-lock.json
        ├── vite.config.js
        ├── eslint.config.js
        ├── index.html
        ├── public/
        └── src/
            ├── App.jsx
            ├── main.jsx
            ├── App.css
            ├── index.css
            └── assets/
```

## License

The repository has no root-level `LICENSE` file, and GitHub reports no repository license. The top-level README says “MIT License,” but that statement is not backed by a root license file, so the project’s own license status is currently **unspecified / unverified**. The nested `model-viewer-master/LICENSE` file contains the Apache License 2.0 text for that vendored tree; review third-party licensing separately before redistributing it.

## Contributing

Changes can be proposed through a fork and pull request. Before opening a pull request, run `npm run lint` and `npm run build` from `model-viewer-master/ar-restaurant`.

## Repository maintenance notes

- Add a root `.gitignore` if repository-level generated files or editor files are expected outside the nested app; the current ignore rules exist only under `model-viewer-master/ar-restaurant` and its vendored content.
- Add a small CI workflow that installs dependencies, runs `npm run lint`, and runs `npm run build` from the nested app directory if automated verification is desired.
- Replace the placeholder clone path and the advertised feature list in the existing documentation once the implementation and deployment match the AR menu concept.
