# Architecture Overview

This document describes the high-level architecture of the Stellar Burgers frontend application, including the technology stack, project structure, state management, and build/deployment setup.

---

## Tech Stack

- **React** (SPA, component-based UI)
- **TypeScript** (static typing)
- **Redux Toolkit** (global state management)
- **React Router** (client-side routing)
- **Jest** (unit / integration tests)
- **Cypress** (end-to-end tests)
- **Webpack** (bundler / build pipeline)
- **GitHub Actions** (CI/CD)
- **GitHub Pages** (static hosting)

Key config files:

- `webpack.config.js` – Webpack build configuration
- `tsconfig.json` – TypeScript configuration
- `jest.config.ts` – Jest test configuration
- `cypress.config.ts` – Cypress E2E configuration
- `package.json` – dependencies, scripts, tooling

---

## Folder Structure

Only the relevant top-level folders are listed here (implementation-focused, not tooling):

```txt
.
├── public/          # Static assets served as-is
│   ├── index.html   # HTML template for the SPA
│   ├── favicon.ico
│   ├── manifest.json
│   └── robots.txt
├── src/             # Application source code
│   ├── components/  # Reusable UI components
│   ├── pages/       # Route-level page components
│   ├── services/    # API clients, Redux slices, async logic
│   ├── utils/       # Helpers, types, constants
│   ├── images/      # Static images used in the UI
│   ├── stories/     # Storybook stories for components
│   ├── index.tsx    # Application entry point
│   └── index.css    # Global styles
├── cypress/         # E2E test suite (Cypress)
│   ├── e2e/         # Test specs
│   ├── fixtures/    # Test data fixtures
│   ├── support/     # Custom commands, hooks
│   └── downloads/   # Downloaded files during tests
├── coverage/        # Jest coverage output (generated)
├── dist/            # Production build output (generated)
├── reports/
│   └── junit.xml    # Jest JUnit test report (CI artifact)
└── README.md
```

### Notes

- `node_modules/`, `coverage/`, and `dist/` are generated or dependency folders and are not part of the authored source, but `coverage/` and `reports/` are used as CI artifacts.
- `dist/` is the build output that gets deployed to GitHub Pages.

---

## State Management

State management is handled via **Redux Toolkit** under `src/services/`:

- Slices encapsulate domain-specific state (e.g., ingredients, constructor, user).
- Async operations (e.g., fetching ingredients, creating orders) are implemented using `createAsyncThunk`.
- Selectors are used to map Redux state to React components.
- React components connect to the store via hooks such as `useSelector` and `useDispatch`.

Typical data flow:

1. UI component dispatches an action or thunk.  
2. Thunk performs an API call (Stellar Burgers backend).  
3. Slice reducer updates the store with the result.  
4. Components subscribe to the updated state via selectors.

This approach keeps business logic centralized, makes state predictable, and improves testability.

---

## Build & Deploy Setup

### Build

The application is bundled using **Webpack**:

- Entry point: `src/index.tsx`
- Output: static assets in `/dist`
- Handles:
  - TypeScript compilation
  - CSS import and bundling
  - Asset loading (images, fonts, SVGs)

Build command (example):

```bash
npm run build
# or
yarn build

This produces an optimized production build in the dist/ directory.
------

## Deployment

Deployment is performed via **GitHub Actions** and **GitHub Pages**.

A CI workflow:

- Installs dependencies  
- Runs Jest tests (and collects coverage / JUnit report)  
- Builds the application with Webpack  

The contents of the `dist/` directory are then published to GitHub Pages.

The site is served from:

https://reginaniko.github.io/stellar-burgers

### Branch Strategy (High-Level)

- **develop** – main integration branch for ongoing work  
- **main** – production branch; changes merged here are built and deployed to GitHub Pages  