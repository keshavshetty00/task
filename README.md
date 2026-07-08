# Playwright QA Assignment

Small Playwright + TypeScript test suite covering SauceDemo UI flows and ReqRes API checks.

## What is included

- UI tests for login, cart, sorting, and checkout on SauceDemo
- API tests using Playwright's request fixture for ReqRes
- Small page object layer to keep selectors and actions readable

## Project structure

```text
pages/
  CheckoutPage.ts
  LoginPage.ts
  ProductsPage.ts
tests/
  api/
    users.spec.ts
  ui/
    cart.spec.ts
    checkout.spec.ts
    login.spec.ts
playwright.config.ts
package.json
README.md
```

## Install

```bash
npm install
npx playwright install
```

## Run the tests

Run everything:

```bash
npm test
```

Run only UI tests:

```bash
npm run test:ui
```

Run only API tests:

```bash
npm run test:api
```


Command Prompt:

```cmd
npm run test:api
```


## Notes and trade-offs

- Kept the suite small and readable for the time-box.
- Used `data-test` selectors on SauceDemo through Playwright's `getByTestId` support.
- Limited the Playwright config to Chromium because cross-browser setup was out of scope for the assignment.