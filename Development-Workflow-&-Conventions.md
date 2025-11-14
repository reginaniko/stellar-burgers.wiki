This document describes the development workflow, branch strategy, and naming conventions used in the Stellar Burgers project.  
It helps maintain consistency across feature work, bug fixes, automation updates, and CI/CD enhancements.


## Branch Strategy

The project follows a simplified Git branching model:

- **main**  
  Production branch.  
  Deployments to GitHub Pages are triggered when changes are merged here.

- **develop**  
  Integration branch for ongoing work.  
  Feature branches and automation-related branches are merged into develop after review.

Short-lived feature branches are created for all work and removed after merging.


## Branch Naming Convention

Branches follow a structured format:
`<type>(SB-###):short-description`

Where:

- **type** indicates the category of work  
- **SB-###** corresponds to the project ticket ID  
- **short-description** is a concise, lowercase, hyphen-separated summary

### Accepted types

| Type | Usage |
|------|-------|
| `feat` | New features / enhancements |
| `fix` | Bug fixes and issue resolution |
| `refactor` | Code restructuring without behavior changes |
| `docs` | Documentation updates |
| `test-infra` | Test infrastructure, coverage, mocks, reporting |
| `cicd` | CI/CD pipeline changes |
| `chore` | Maintenance, tooling updates |

### Examples
* `feat(SB-012):add-order-history`
* `fix(SB-034):fix-login-validation`
* `refactor(SB-021):improve-constructor-logic`
* `docs(SB-045):update-readme`
* `test-infra(SB-033):setup-jest-report`
* `cicd(SB-008):update-pages-workflow`

## Commit Message Convention

Commit messages follow a consistent structure:
`<type>(SB-###): short imperative description`

### Examples

* `feat(SB-012): add order history page`
* `fix(SB-034): correct login response handling`
* `test-infra(SB-033): publish jest html report`
* `cicd(SB-008): update pages deploy workflow`

### Guidelines:

- Use **present tense** ("add", not "added").  
- Keep the summary short and specific.  
- One logical change per commit.

## Pull Requests

All work is delivered through pull requests:

- PRs target **develop**  
- PRs to **main** are only for releases  
- Keep PRs small and focused  
- Include a short description of the change  
- Ensure tests pass before merging  
- If applicable, include screenshots for UI changes  
- Delete feature branches after merging


## Required Status Checks

Before merging, the following checks must pass:

- **Jest test workflow**  
- **Coverage workflow** (if required)  
- Optional future: **Cypress E2E workflow**  
- Lint and formatting checks (if enabled)

Branch protection rules enforce required checks on `main` and `develop`.


## Local Development

### Install dependencies:

```bash
npm install
# or
yarn
```

### Start development server:
```bash
npm start
# or
yarn start
```

### Run unit tests:

```bash
npm test
# or
yarn test
```
### Run Cypress locally:

```bash
npm test
# or
yarn test
```

### Build production bundle:

```bash
npm run build
# or
yarn build
```


## Versioning

This project uses standard semantic versioning on release tags:

v1.0.0
v1.1.0
v1.1.1


Release tags correspond to deployments from the main branch.