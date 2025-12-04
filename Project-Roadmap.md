
The Stellar Burgers roadmap outlines completed work, current priorities, and planned improvements.  
It serves as a high-level guide for ongoing development, testing expansion, and future enhancements.


## Completed Work

These items represent all major features and infrastructure already implemented:

### **Core Application**
- React-based UI with burger constructor
- Ingredient cards + modal system
- User authentication (register, login, logout)
- Profile page + protected routes
- Order creation flow (API integration)
- Real-time order feed (WebSocket-ready)

### **Testing & QA**
- REST Assured API test suite (auth, orders, users)
- Cypress E2E tests (constructor, modals, auth, orders)
- Jest unit tests for components, reducers, utilities
- Selenium UI smoke suite (navigation, auth, constructor)

### **CI/CD & Tooling**
- GitHub Actions workflows (unit, E2E, API)
- Allure reporting for all test layers
- Automated GitHub Pages deployment
- Branch protection + required status checks
- Clean architecture & Wiki documentation


## Current Focus (Active Work)

These items are in progress or prioritized for the next development cycle:

### **Testing Expansion**
- Increase Selenium coverage for critical UI flows  
- Strengthen negative tests across API & UI  
- Improve test data strategy (fixtures, randomization, cleanup)

### **Stability & Maintainability**
- Reduce Cypress flakiness with intercept tuning  
- Improve consistency in Page Object structures  
- Add missing loaders/loading-state tests  

### **Documentation**
- Finalizing clean Wiki structure (architecture, strategy, roadmap)
- Adding a coverage matrix for all test layers


## Short-Term Plan (Next 1–3 Months)

### **Quality & Testing**
- Add API schema validation (JSON Schema)
- Add component tests with React Testing Library
- Increase Jest coverage target to **≥ 80%**
- Add regression test suite grouping (Cypress + Selenium)

### **Infrastructure**
- Introduce environment switcher (local / CI / prod)
- Add Docker support for API tests
- Add Lighthouse performance checks to CI

### **Features & Improvements**
- Improve order feed UI and interactions
- Add mobile responsiveness tests (Cypress viewports)
- Add error boundary + fallback UI tests


## 🚀 Long-Term Vision (Future Enhancements)

These items represent advanced or larger-scope improvements that strengthen long-term quality and scalability.

### **Advanced Testing**
- Integrate visual regression testing (Chromatic / Percy / Cypress plugin)
- Add contract testing with Pact
- Add accessibility tests (axe-core)
- Introduce cloud cross-browser testing (BrowserStack / SauceLabs)

### **Architecture & Performance**
- Migrate Redux setup to Redux Toolkit for cleaner patterns
- Implement caching strategies for ingredients & user data
- Add WebSocket tests once real-time feed is enabled

### **CI/CD Enhancements**
- Allure historical trends dashboard
- ReportPortal integration for centralized test analytics
- Fully automated versioning & release pipeline

