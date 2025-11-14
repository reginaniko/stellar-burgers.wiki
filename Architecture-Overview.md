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