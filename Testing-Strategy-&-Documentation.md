## Testing Overview

The Stellar Burgers project uses a layered, automation-first testing strategy aligned with modern QA engineering practices.
The goal is to ensure functional correctness, UI stability, API reliability, and predictable releases through fast and maintainable test suites.

Testing is distributed across four layers:

Unit & Component Tests (Jest)
Validate UI logic, reducers, components, hooks, and utility functions.

API Automation (REST Assured)
Ensures backend endpoints behave consistently and follow contract rules.

End-to-End Functional Tests (Cypress)
Covers full user flows using real API responses or fixtures for speed.

UI Cross-Browser Automation (Selenium WebDriver)
Validates critical flows and navigation across Chrome, Firefox, and Yandex.

This multi-layer approach minimizes duplication, reduces flakiness, improves feedback speed, and provides strong coverage across the entire system.