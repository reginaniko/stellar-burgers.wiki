## Testing Overview

Testing is distributed across four layers:

**Unit & Component Tests (Jest)**
Validate UI logic, reducers, components, hooks, and utility functions.

**API Automation (REST Assured)**
Ensures backend endpoints behave consistently and follow contract rules.

**End-to-End Functional Tests (Cypress)**
Covers full user flows using real API responses or fixtures for speed.

**UI Cross-Browser Automation (Selenium WebDriver)**
Validates critical flows and navigation across Chrome, Firefox, and Yandex.


## Test Pyramid & Coverage
1. Unit & Component Layer (Jest) — Broad & Fast:

* Reducers & state logic
* UI components
* Hooks
* Utility functions

Purpose:
Catch logic regressions early, keep UI behavior predictable, support refactoring.

2. API Layer (REST Assured) — Contract Reliability:

* Endpoint correctness
* Positive & negative flows
* Auth scenarios
* Schema validation

Purpose:
Guarantee backend stability and detect breaking API changes before UI is impacted.

3. E2E Functional Layer (Cypress) — Main User Flows:

* Full journeys such as login, registration, burger creation, order flow
* Behavior with and without stubbing
* Error states and edge cases

Purpose:
Validate the system end-to-end with quick feedback and stable mocks.

4. UI Cross-Browser Layer (Selenium) — Critical UX & Compatibility

* Smoke & critical-path interactions
* Cross-browser behavior
* Navigation, modals, protected routes
* Core flows only (kept intentionally small)

Purpose:
Verify that essential functionality works consistently in real browsers.

## UI Automation (Selenium)

Selenium is used in this project to validate critical user flows in real browsers and to catch issues that unit, API, or headless E2E tests might miss.

* Selenium is implemented using:
* Java + Selenium WebDriver
* JUnit
* Maven
* Page Object Model (POM)
* Allure reports for execution visibility

All test cases are documented in detail on the dedicated page:
[UI Test Cases (Selenium)](/reginaniko/stellar-burgers/wiki/UI-Test-Cases)

### Selenium Test Cases

The Selenium suite focuses on:

* Authentication flows
* Sign up / login from multiple entry points
* Logout
* Negative login scenarios
* Critical burger constructor behavior
* Adding ingredients (bun, sauces, mains)
* Basic validation before placing an order
* Order placement
* Guest user redirected to login
* Authenticated user successfully placing an order
* Profile & routing
* Access control for protected routes
* Viewing / editing basic profile data

Each test case has an ID (e.g., A1, O2, R1) and is mapped to specific user stories and flows in the UI Test Cases page.

Selenium is intentionally not used to cover every corner case or variation – those are delegated to Cypress and API tests.

### Cross-Browser Scope 

The following browsers are in scope:

* Chrome (primary)
* Firefox
* Yandex Browser

What we validate with cross-browser runs:

* Successful execution of critical user flows
* Basic layout / element availability (buttons, inputs, modals)
* Clickability of key controls and navigation

What we do not target with Selenium:

* Pixel-perfect visual layouts
* Detailed responsive design checks
* Full accessibility audits

Those concerns are either handled manually, via other tools, or considered out of scope for this project.

### Smoke & Regression Suites
Selenium tests are grouped into two logical suites:

**Smoke Suite (fast, CI-friendly):**

* Home page availability
* Basic navigation
* Core authentication flows (login / logout)
* Sanity check for order placement

**Regression Suite (broader coverage):**

* All smoke tests
* Additional edge flows (negative login, protected routes)
* Constructor and profile-related scenarios

**Execution strategy:**

Smoke suite → runs on every pull request (Chrome)

Regression suite → runs on a schedule or before releases (Chrome + selected cross-browser runs)


E2E Tests (Cypress)

Cypress is used to validate full end-to-end user flows in a fast, reliable, and developer-friendly environment.
While Selenium focuses on critical cross-browser coverage, Cypress provides broader functional coverage using both real API calls and controlled mocks.

Cypress Test Cases

Cypress covers the following main areas:

Home page rendering

Constructor sections (buns, mains, sauces)

Basic navigation

Ingredient modal

Opening by clicking an ingredient card

Closing via “X” button or overlay

Burger constructor interactions

Adding bun, mains, sauces

Removing ingredients

Total price recalculation

Order placement flows

Using real API or fixture responses

Handling authenticated vs guest scenarios

Authentication flows

Login and registration (where appropriate)

Session persistence and redirects

Full test case list:
/reginaniko/stellar-burgers/wiki/Cypress-Test-Cases

Mocking & Intercepts

Cypress uses cy.intercept() to stabilize and speed up tests:

Mocking ingredients data
Ensures consistency and isolates UI behavior.

Stubbing user sessions
Allows tests to run without performing login every time.

Controlling responses for order creation
Useful for testing error states and unusual conditions.

This approach reduces flakiness and enables testing scenarios that are hard to reproduce with real API calls.

Fixtures & Test Data

Fixtures provide predictable test inputs:

Ingredients list

Authenticated user profile

Order responses (success & failure)

Benefits:

Faster execution

Repeatable outcomes

Easier debugging

Better separation of FE tests from backend instability

Cypress tests may run with real API calls during final regression, but daily CI typically uses fixtures for speed and reliability.