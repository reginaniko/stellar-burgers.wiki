
This document outlines **how Stellar Burgers is tested**, which tools are used at each layer, and how quality is ensured throughout development and CI/CD.  
Detailed test cases live separately under **Test Cases**.

---

## Testing Overview

The testing approach follows modern QA engineering practices focused on:

- Fast feedback from **unit & component tests**
- Stable **E2E testing** with Cypress
- Browser-level reliability with **Selenium**
- Backend validation with **REST Assured**
- Automated CI quality gates (coverage, reporting)

Each layer serves a distinct purpose while avoiding duplication.

---

## Test Pyramid & Coverage

The project follows a balanced test pyramid:

- **Bottom layer (Jest):** wide coverage of UI components, reducers, utilities  
- **Middle layer (REST Assured):** API contract + behavior validation  
- **Top layer (Cypress):** full workflow testing with mocks + real API where relevant  
- **Cross-browser layer (Selenium):** critical-path UI flows only  

This ensures fast execution, stability, and maintainability.

---

## UI Automation (Selenium)

Selenium WebDriver is used for **critical-path UI validation** and **cross-browser checks**.

Focus areas:

- Smoke checks (page rendering, navigation)
- Basic user flows (auth, profile, routing)
- Critical burger constructor and order flows
- Chrome + Firefox coverage

Selenium is intentionally small, complementing broader Cypress coverage.

---

## E2E Tests (Cypress)

Cypress is used for **all primary interactive flows**:

- Constructor behavior (add/remove/reorder ingredients)
- Modal windows
- Auth flows (mocked or real)
- Order creation scenarios
- Error handling via `cy.intercept()`
- Fixture-driven stable test data

Most UI functional coverage lives here, where execution is fastest and most reliable.

---

## API Tests (REST Assured)

REST Assured validates backend correctness independently of the UI:

- Registration, login, profile update
- User orders
- Order creation (auth vs no-auth)
- Negative validation (missing fields, invalid credentials)
- Test data isolation and cleanup per run

API tests double as integration and contract checks.

---

## Unit & Component Tests (Jest)

Jest provides breadth across frontend logic:

- Reducers  
- UI components  
- Utility functions  
- Hooks  

These tests support refactoring and catch regressions early.

---

## Test Data Strategy

All automated tests use **unique, isolated test data**:

- Randomized Faker values  
- Per-test-run unique IDs  
- Automatic test-user cleanup after execution  
- Cypress fixtures for predictable UI behavior  
- Stubbing strategies for unreliable services

This ensures tests remain deterministic and environment-independent.

---

## Environments & Configuration

The test stack supports:

- **Local development**  
- **CI environment** via GitHub Actions  
- Automatic base URL switching  
- Environment variables for tokens & secrets  
- Fixture-based fallback for unstable endpoints  

---

## Quality Gates & Release Readiness

Quality is enforced through:

- Required CI workflows (unit + E2E + API)  
- Coverage thresholds  
- Allure reporting  
- Status checks for pull requests  
- Blocking merges on failing tests  
- Manual smoke validation in cross-browser Selenium  

This guarantees consistent, verifiable quality across releases.
