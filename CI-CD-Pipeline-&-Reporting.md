
This document describes the continuous integration and delivery (CI/CD) process used in the Stellar Burgers project.  
The pipeline ensures that every change is automatically tested, validated, and reported before merging into the main branch.


## Overview

CI/CD is implemented using **GitHub Actions** and provides:

- Automated test execution (unit, UI, API)
- Coverage reporting
- Static analysis and quality checks
- Allure test reporting
- Automatic deployment of the frontend to GitHub Pages
- Branch and merge protection rules


## Workflows

The project uses multiple workflows, each focused on a specific type of validation.

### **1. Unit Tests & Coverage (Jest)**

Triggered on:

- Pull requests to `main` and `develop`
- Direct pushes to feature branches

The workflow includes:

- Install dependencies  
- Run Jest tests  
- Export coverage report  
- Upload coverage artifacts to CI  

This ensures frontend logic remains stable and regression-safe.

### **2. E2E Tests (Cypress)**

Runs inside a headless browser environment.

Workflow steps:

- Install dependencies  
- Start the development server  
- Execute Cypress E2E suite  
- Generate videos/screenshots on failure  
- Upload artifacts for debugging  

Cypress tests verify full user flows and catch end-to-end regressions early.

### **3. API Tests (REST Assured)**

API tests run independently of the UI pipeline.

The workflow:

- Builds Maven project  
- Runs REST Assured test suite  
- Generates Allure results  
- Uploads reports to CI as artifacts  

This validates backend behavior and prevents breaking changes from affecting the frontend.

### **4. Allure Reporting**

Each pipeline that runs tests (Jest, Cypress, REST Assured) also:

- Generates **Allure results**  
- Uploads them as artifacts  
- Optionally publishes an **Allure report page** using GitHub Pages or a workflow artifact viewer  

This provides a clean, visual history of test runs.


### **5. Frontend Deployment (GitHub Pages)**

After passing all required checks, the `main` branch is automatically deployed to:

- **GitHub Pages** (public build)

Deployment workflow includes:

- Build with production configuration  
- Upload `dist/` directory as a Pages artifact  
- Publish site automatically  

This enables instant preview and access to the latest stable version.

## Branching & Status Checks

To maintain high quality, the following gates are enforced:

### **Protected Branches**
- `main`  
- `develop`  

### **Required Checks Before Merge**
- Jest unit tests  
- Cypress E2E tests  
- REST Assured API tests  
- Coverage workflow  
- Lint checks  
- Build validation  

A pull request cannot be merged unless **all checks pass**.

## Artifact Management

Each workflow uploads relevant artifacts:

- Jest coverage reports  
- Cypress screenshots  
- Allure test results  
- Build artifacts (production build for Pages)

These artifacts allow developers and QA engineers to quickly inspect failures and ensure reproducibility.


## Release Readiness

A branch is considered release-ready when:

- All CI workflows pass  
- Coverage thresholds meet minimum requirements  
- Allure reports show no critical failures  
- Manual smoke via Selenium (optional for major releases) is passed  
- Reviewers approve changes  


## Summary

The CI/CD pipeline ensures:

- **Fast feedback**  
- **Stable tests**  
- **Automatic deployment**  
- **High confidence in merges**  
- **Visibility through Allure reports and artifacts**