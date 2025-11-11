# Frontend Test Automation Guide (Selenium & Jest)

This document explains how the Affordable and Healthy Hub frontend project approaches automation with Selenium (end-to-end) and Jest (component/unit). It doubles as onboarding material for contributors who want to extend or maintain the suites.

---

## 1. Strategy Overview
- **Layered coverage**: Selenium validates critical user journeys across the full React → Django → MySQL stack, while Jest guards component logic, hooks, and utilities inside the React/TypeScript codebase.
- **Shift-left mindset**: Jest runs in watch mode during development and on every pull request, catching regressions quickly. Selenium smoke suites run before merges or on a nightly cadence to guard against integration drift.
- **Traceability**: Each automated scenario maps to a real user goal (sign-up, meal logging, advanced search) so failing tests produce actionable information rather than noise.

---

## 2. Canonical Folder Layout

```text
frontend/
├── src/
│   └── components/
│       └── __tests__/          # Jest unit/component tests
├── tests/
│   └── e2e/
│       ├── specs/              # *.spec.ts Selenium scenarios
│       ├── pages/              # Page Object classes (shared locators & actions)
│       ├── fixtures/           # Test data, API seeding helpers
│       └── utils/              # Driver bootstrap, wait helpers, reporters
└── jest.config.ts
```

Keep this structure consistent; utilities (auth helpers, FatSecret stubs) should live under `tests/e2e/utils` so they can be imported across specs.

---

## 3. Environment Setup

| Requirement | Version / Notes |
|-------------|-----------------|
| Node.js     | v20.x (matches project) |
| Package manager | npm 10+ or pnpm 9+ |
| Browsers    | Chrome/Chromium 121+ (headless supported) |
| Browser drivers | ChromeDriver matching the installed browser (managed automatically by `selenium-webdriver` when possible) |
| OS deps     | `zip`, `unzip`, `jq` (for logs/artifacts) |
| Env vars    | `BASE_URL` (defaults to `http://localhost:8080`), `SELENIUM_GRID_URL` if using a remote grid |

Setup steps:
1. `cd frontend`
2. `npm install`
3. Install Chrome/Chromium (or Firefox + GeckoDriver if required).
4. For deterministic data, run `docker-compose up backend db` or execute the backend fixture script (`backend/scripts/seed_test_data.py`).
5. Optional: `npm run test:e2e:drivers` to verify driver versions (script can wrap `npx chromedriver --version`).

---

## 4. Selenium End-to-End Suite

### 4.1 Working Principles
- **WebDriver protocol**: The JS client issues W3C WebDriver commands to ChromeDriver/GeckoDriver; the driver carries out DOM interactions, navigation, and screenshot capture.
- **Imperative flow**: Specs open a session via `Builder`, exercise a scenario with `findElement`, `click`, `sendKeys`, and assert DOM/URL/API side effects before closing the session in `afterAll`.
- **Synchronization**: Prefer explicit waits (`driver.wait(until.elementLocated(...))`) or helper wrappers in `tests/e2e/utils/waits.ts`. Avoid implicit waits—they mask latency issues and can produce flakes when React re-renders.
- **Page Object Model**: Classes inside `tests/e2e/pages` expose semantic methods (e.g., `LoginPage.loginAs(email, password)`) so selectors live in one place and survive UI refactors.
- **Data/control reset**: Hooks like `beforeEach` should clear cookies/localStorage or call backend reset endpoints to keep runs deterministic.

### 4.2 Running Tests Locally
1. Ensure the backend/API (and FatSecret mocks) are running: `docker-compose up backend frontend db`.
2. In another terminal: `cd frontend`.
3. Run the suite with UI: `npm run test:e2e`.
4. For headless mode (CI parity): `npm run test:e2e -- --headless`.
5. Optional filters: `npm run test:e2e -- --spec tests/e2e/specs/login.spec.ts`.

Outputs:
- Console logs per spec.
- `tests/e2e/artifacts/<timestamp>/` containing screenshots, HTML dumps, and HAR files when `ARTIFACTS=1` is set.

### 4.3 Running Tests in CI
- Use GitHub Actions with the `selenium/standalone-chrome` service container.
- Example job (condensed):

```yaml
- name: Run Selenium smoke tests
  run: |
    cd frontend
    npm ci
    npm run build
    BASE_URL=http://localhost:8080 npm run test:e2e -- --headless --retries=1
  env:
    ARTIFACTS: 1
```

- Upload `tests/e2e/artifacts` as workflow artifacts on failure; reviewers can inspect screenshots and HAR files.
- Seed data via a CI step (`python backend/scripts/seed_test_data.py --fixture smoke`) before running specs.

### 4.4 Example Scenario & Expected Outcome

```ts
// frontend/tests/e2e/specs/login.spec.ts
import { Builder, By, until } from 'selenium-webdriver';

describe('Login flow', () => {
  let driver;

  beforeAll(async () => {
    driver = await new Builder().forBrowser('chrome').build();
  });

  afterAll(async () => {
    await driver.quit();
  });

  it('allows a seeded user to access the dashboard', async () => {
    await driver.get(process.env.BASE_URL ?? 'http://localhost:8080/');
    await driver.findElement(By.id('login-email')).sendKeys('demo@nutrihub.fit');
    await driver.findElement(By.id('login-password')).sendKeys('DemoPass123!');
    await driver.findElement(By.css('button[type=submit]')).click();
    await driver.wait(until.elementLocated(By.xpath("//h1[contains(.,'Daily Summary')]")), 5000);
  });
});
```

**Expected outcome**
- Browser lands on `/dashboard` within 5 seconds.
- `Daily Summary` header is visible and matches seeded nutrition data.
- Cookies contain a valid session token; screenshot saved only on failure.

### 4.5 Debugging & Practicality
- **Strengths**: Captures true user behavior (routing, API calls, multilingual layouts) and validates integrations like FatSecret.
- **Costs/Risks**: Slower feedback (5–20 s per flow), brittle selectors if UI churns, and requires driver maintenance plus seeded data.
- **Operational tips**:
  - Turn on verbose logging: `SELENIUM_LOG_LEVEL=DEBUG npm run test:e2e`.
  - Use `driver.manage().logs().get('browser')` to print console errors when assertions fail.
  - Reproduce a failing CI run locally by exporting the same `BASE_URL` and dataset snapshot.
- **Adoption effort**: Medium. Initial investment covers Page Objects, fixtures, npm scripts, and CI wiring, after which adding scenarios becomes incremental.
- **Best-fit coverage**: Enrollment/login, profile updates, nutrition logging, meal recommendation filters, uploads.
- **When to defer**: Pure styling checks or hook-level logic—use Jest/RTL there.

---

## 5. Jest Component & Utility Suite

### 5.1 Working Principles
- **All-in-one runner**: Jest bundles the runner, assertion library, mocking, and snapshot tooling; jsdom simulates a browser DOM.
- **Isolation model**: Each spec gets its own module registry and fake timers, making results deterministic and fast (<100 ms).
- **Mocking & dependency control**: `jest.mock`, `jest.spyOn`, and manual mocks let us replace FatSecret adapters, Context providers, or `localStorage` helpers.
- **Feedback loops**: `jest --watch` reruns only affected specs; `jest --coverage` highlights untested reducers or calculation utilities before reviews.

### 5.2 Running & CI Commands
- Local development:
  - `npm test` → single run with reporters.
  - `npm test -- --watch` → reruns changed specs.
  - `npm test -- --coverage` → generates coverage summary at `coverage/lcov-report/index.html`.
- CI:
  - `npm ci && npm test -- --runInBand` for deterministic output.
  - Fail the workflow if coverage on critical directories (`src/hooks`, `src/utils`) drops below the configured threshold (set in `jest.config.ts`).

### 5.3 Practicality
- **Strengths**: Zero browser dependencies, blazing-fast feedback, ideal for validation-heavy forms, hook logic, Redux/Context providers, and shared UI primitives (cards, charts).
- **Costs/Risks**: Cannot surface browser-specific issues (service workers, cookie policies) or backend integration bugs.
- **Best-fit coverage**: Form validation, nutrition calculations, UI state machines, custom hooks, and data formatting utilities.
- **When to escalate to Selenium**: Anything requiring a true browser engine, cross-tab interactions, storage quirks, or validation of backend-rendered data.

Example component test:

```tsx
// frontend/src/components/__tests__/NutritionCard.test.tsx
import { render, screen } from '@testing-library/react';
import NutritionCard from '../NutritionCard';

test('shows macro totals', () => {
  render(<NutritionCard carbs={45} protein={30} fat={20} />);
  expect(screen.getByText(/45 g carbs/i)).toBeInTheDocument();
  expect(screen.getByText(/30 g protein/i)).toBeInTheDocument();
  expect(screen.getByText(/20 g fat/i)).toBeInTheDocument();
});
```

---

## 6. Adding & Maintaining Selenium Tests

### 6.1 Standard Workflow
1. **Identify the journey**: open an issue referencing the user story plus acceptance criteria.
2. **Update fixtures**: extend `tests/e2e/fixtures/seed.ts` or backend seed scripts so deterministic data exists.
3. **Extend Page Objects**: add selectors/methods under `tests/e2e/pages`. Keep locators semantic (data-testid, aria labels).
4. **Create the spec**: scaffold `tests/e2e/specs/<feature>.spec.ts`, import the relevant Page Objects/utilities, and write assertions that mirror the acceptance criteria.
5. **Run locally**: `npm run test:e2e -- --spec ...`.
6. **Capture artifacts** on failure and attach them to the pull request for easier review.
7. **Request review** from @y4z1c1 or @onurkck928 as listed in the issue.

### 6.2 Best Practices
- Prefer `data-testid` attributes over brittle CSS chains.
- Keep each spec focused on one user journey; cross-feature dependencies inflate debugging time.
- Use helper wrappers for waits/retries (e.g., `waitForText('Daily Summary')`) instead of scattering raw `until` calls.
- Always clean up sessions (`afterAll`) and reset backend state if the scenario mutates data.
- Document new utilities directly in this file (wiki) so newcomers understand how to reuse them.

### 6.3 Contribution Checklist
- [ ] Scenario linked to a tracked issue/user story.
- [ ] Page Objects/fixtures updated with descriptive names.
- [ ] Spec passes locally in headless mode.
- [ ] Artifacts + logs included for reviewers when failures occur.
- [ ] README/wiki references updated if commands or structure changed.

---

## 7. Quick Reference
- Run Jest fast, often; it guards ~70% of frontend logic.
- Reserve Selenium for 5–10 high-value smoke paths that must work across the stack.
- Keep CI lean by running Jest on every push and Selenium on merge/nightly or behind a label.
- Use this wiki entry as the single source of truth for environment requirements, commands, and contribution etiquette.

This approach delivers practical automation coverage: Selenium proves that browser journeys succeed end-to-end, while Jest keeps day-to-day development velocity high by catching logic regressions immediately.
