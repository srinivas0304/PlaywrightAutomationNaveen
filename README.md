# PlaywrightNaveen

This project is a Playwright + TypeScript automation suite for SauceDemo, built to demonstrate page-object-based UI testing with reusable fixtures and test data.

## Overview

The suite validates the login flow and page navigation using a structured automation design:

- Page Object Model (POM) for maintainable selectors and actions
- Shared fixture layer for test setup
- External JSON test data for credentials
- Browser coverage across Chromium, Firefox, and WebKit
- HTML reporting out of the box

## Tech Stack

- Node.js 20+
- Playwright 1.62+
- TypeScript
- @playwright/test

## Prerequisites

Before running the tests, make sure you have the following installed:

- Node.js 20 or later
- npm

## Installation

From the project root, install dependencies:

```bash
npm install
```

## Browser Setup

Playwright will download the required browsers the first time you run a test. If needed, you can install them manually:

```bash
npx playwright install
```

## Running Tests

Run the full suite:

```bash
npx playwright test
```

Run a single spec file:

```bash
npx playwright test tests/auth/standard-login.spec.ts
```

Run a single browser project:

```bash
npx playwright test --project=chromium
```

Run in headed mode for local debugging:

```bash
npx playwright test --headed
```

Open the HTML report:

```bash
npx playwright show-report
```

## Project Structure

```text
PlaywrightNaveen/
├── .github/
│   └── copilot-instructions.md
├── src/
│   ├── fixtures/
│   │   └── base.ts
│   ├── pages/
│   │   ├── BasePage.ts
│   │   ├── InventoryPage.ts
│   │   └── LoginPage.ts
│   └── utils/
├── tests/
│   ├── auth/
│   │   └── standard-login.spec.ts
│   ├── data/
│   │   └── users.json
│   └── seed.spec.ts
├── specs/
│   ├── README.md
│   └── saucedemo-login.md
├── package.json
├── playwright.config.ts
├── README.md
├── playwright-report/
└── test-results/
```

## Key Files

### `playwright.config.ts`

This file defines the test directory, browser projects, reporting configuration, retries, and default Playwright settings.

### `src/fixtures/base.ts`

The base fixture is the shared entry point for Playwright test execution. It extends the base Playwright test with a custom fixture layer.

### `src/pages/BasePage.ts`

Contains common page functionality, such as the shared page object contract and a `waitForReady()` helper.

### `src/pages/LoginPage.ts`

Encapsulates Login page actions:

- open SauceDemo
- fill Username and Password
- click Login
- return the inventory page object

### `src/pages/InventoryPage.ts`

Represents the inventory page and exposes key selectors, such as the `Products` title.

### `tests/data/users.json`

Contains credential data used by tests, such as valid standard user credentials.

### `tests/auth/standard-login.spec.ts`

The first functional automation test verifies that a standard user can sign in successfully and land on the inventory page.

## Current Test Coverage

### Standard login

- Validates that `standard_user` can log in with `secret_sauce`
- Confirms the `Products` heading is visible after login
- Tagged as:
  - `@smoke`
  - `@critical`

## Test Design Conventions

This project follows a structured Playwright pattern:

- Use `test.describe` for feature grouping
- One logical assertion group per test
- Prefer `getByRole` / `getByLabel` locators over CSS selectors
- Keep test logic in specs and action logic in page objects
- Store test data outside the spec in `tests/data/`

## Reporting

The suite uses the default Playwright HTML reporter configured in `playwright.config.ts`.

To view the latest report:

```bash
npx playwright show-report
```

## Useful Commands

```bash
# install dependencies
npm install

# run all tests
npx playwright test

# run only Chromium
npx playwright test --project=chromium

# run a specific file
npx playwright test tests/auth/standard-login.spec.ts

# open report
npx playwright show-report
```

## Notes

- The suite currently targets the public SauceDemo login page.
- This project is intended as a clean and extensible foundation for additional browser automation scenarios.
- For more planning documents and test strategies, check the `specs/` folder.
