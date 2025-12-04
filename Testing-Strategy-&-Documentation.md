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

