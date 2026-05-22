# QAA Learning Plan: Playwright + TypeScript + AI
### Goal: Unlock Strong Middle eligibility in 8–10 weeks
**Stack:** Playwright · TypeScript · GitHub Actions · Claude/Copilot AI assist  
**Target:** DataArt Strong Middle gate — *"Can plan QA activities for manual and automated QA"*

---

## 🎮 Gamification System

Track your progress. Every completed item earns XP. Unlock ranks as you level up.

### XP Table

| Action | XP |
|---|---|
| Weekly checklist item completed | +10 XP |
| Self-check question answered confidently | +15 XP |
| GitHub commit pushed | +20 XP |
| Test suite runs green | +30 XP |
| CI/CD pipeline passing | +50 XP |
| Weekly Boss Challenge completed | +75 XP |
| Bonus achievement unlocked | +25–50 XP |

### Rank Ladder

| Rank | XP Required | Title |
|---|---|---|
| 🥚 Egg | 0 | Manual Tester with Ambitions |
| 🐣 Hatching | 100 | Codegen Survivor |
| 🐥 Chick | 250 | POM Apprentice |
| 🐦 Bird | 450 | AI-Assisted Tester |
| 🦅 Hawk | 700 | Framework Builder |
| 🚀 Rocket | 1000+ | Strong Middle Unlocked |

> **Track your XP** in a Notion page, Obsidian note, or just a sticky on your monitor. Screenshot your rank on LinkedIn when you hit 🦅 Hawk.

---

## Phase 1 — Foundation
### Weeks 1–2: First Tests + Page Object Model

**Goal:** Write real tests, understand POM, push first commit to GitHub.

**Setup (do this on Day 1):**
- Install Node.js (v18+)
- Run `npm init playwright@latest` in a new folder
- Install VS Code + Playwright Test extension
- Create public GitHub repo: `qa-automation-portfolio`

**Practice target:** [qa-practice.netlify.app](https://qa-practice.netlify.app) — covers alerts, dropdowns, file uploads, tables, login flows. No setup needed.

**Reference repo to study:** `github.com/NarendraCodeHub/QA-Practice-Playwright-Automation`

---

### Week 1 Checklist

- [ ] Node.js installed, `npx playwright --version` returns a version
- [ ] GitHub repo `qa-automation-portfolio` created and cloned locally
- [ ] First test recorded using `npx playwright codegen qa-practice.netlify.app`
- [ ] Recorded test cleaned up and saved as `tests/login.spec.ts`
- [ ] Test runs green with `npx playwright test`
- [ ] Understood what `page.goto()`, `page.click()`, `page.fill()`, `expect()` do
- [ ] Read: what is a locator and why `getByRole` is better than CSS selectors
- [ ] Wrote a second test manually (no codegen) for a form or dropdown
- [ ] Both tests pushed to GitHub

**Week 1 XP available: 260 XP**

---

### Week 1 Self-Check Questions

Answer these out loud or in writing. If you can't — go back to the material.

1. **What is Playwright and how is it different from Testim?**
   > Expected answer covers: Playwright = code-based framework by Microsoft, supports JS/TS/Python, runs in Chromium/Firefox/WebKit. Testim = recording tool, low-code, less flexible for complex logic.

2. **What is a locator in Playwright? Name 3 types.**
   > `getByRole`, `getByText`, `getByPlaceholder`, `getByLabel`, `locator('css')`. Preferred: role-based and semantic locators over CSS/XPath.

3. **What does `await` mean and why do you need it in Playwright tests?**
   > Playwright is async. `await` pauses execution until the browser action completes. Without it, assertions fire before the page responds.

4. **What is `expect(locator).toBeVisible()` checking exactly?**
   > It asserts the element exists in DOM AND is visible to the user (not hidden, not `display:none`). Playwright auto-retries until timeout.

5. **Where do test files live by default and how does Playwright know which files to run?**
   > `tests/` folder, files matching `*.spec.ts` pattern. Configured in `playwright.config.ts` via `testDir` and `testMatch`.

---

### Week 2 Checklist

- [ ] Created a `pages/` folder in the project
- [ ] Refactored `login.spec.ts` to use a `LoginPage` class (Page Object Model)
- [ ] `LoginPage` has at least: constructor, `navigate()`, `login(user, pass)`, `getErrorMessage()`
- [ ] Test file imports `LoginPage` and calls its methods — no raw locators in the spec
- [ ] Written a second Page Object for another page (e.g. `FormPage`)
- [ ] Tests still run green after refactoring
- [ ] Understood: why POM exists and what problem it solves
- [ ] Pushed updated structure to GitHub with a meaningful commit message

**Week 2 XP available: 220 XP**

---

### Week 2 Self-Check Questions

1. **What is the Page Object Model and why do QA teams use it?**
   > POM separates test logic from page interaction. Locators and actions live in Page classes. Tests become readable. When UI changes, you update one class — not every spec file.

2. **Where should locators live — in the spec file or in the Page Object? Why?**
   > In the Page Object. Centralizes maintenance. If a button changes its label, you fix it in one place.

3. **What would you put in a `LoginPage` class?**
   > Constructor with `page` param. Properties for locators (`usernameField`, `passwordField`, `submitButton`). Methods: `navigate()`, `login()`, `getErrorMessage()`, maybe `isLoggedIn()`.

4. **What's the difference between `page.locator()` and `page.getByRole()`?**
   > `locator()` accepts CSS/XPath — brittle. `getByRole()` queries by ARIA role — more resilient to styling changes, closer to how real users interact.

5. **If a test fails because a locator changed in the UI, what's the fastest fix with POM?**
   > Update the selector in one place inside the Page Object class. All tests using that class automatically use the fixed selector.

---

### 🏆 Week 1–2 Boss Challenge

**Task:** Write a test suite for the login page of `qa-practice.netlify.app` that covers:
- Successful login
- Wrong password error
- Empty field validation
- Using Page Object Model throughout

All 3 tests must pass. Push to GitHub with a proper README section describing what you built.

**Reward: +75 XP + 🐥 Chick rank if total XP ≥ 250**

---

### 🏅 Bonus Achievements (Weeks 1–2)

| Achievement | Condition | XP |
|---|---|---|
| **"First Blood"** | First green test run | +25 |
| **"Commit Early, Commit Often"** | 5+ commits in one week | +25 |
| **"No Codegen Crutch"** | Week 2 tests written 100% manually | +50 |

---

## Phase 2 — AI-Assisted Test Writing
### Weeks 3–4: Claude/Copilot as Your Pair Programmer

**Goal:** Use AI to accelerate test creation. Build the habit of reviewing, not accepting blindly.

**Setup:**
- Install GitHub Copilot in VS Code (free trial available) OR use Claude in browser
- Workflow: write test scenario as a comment → let AI generate → you review + fix + commit

---

### Week 3 Checklist

- [ ] GitHub Copilot or Claude set up in VS Code
- [ ] Used AI to generate at least 3 test cases from plain-English descriptions
- [ ] Reviewed every AI suggestion before accepting — noted at least 1 mistake it made
- [ ] Used Claude/ChatGPT to generate test data (edge cases for a form — emails, passwords, names)
- [ ] Added those edge case inputs as a `fixtures/testData.ts` file in your project
- [ ] Written a test that loops over multiple data inputs (data-driven testing basics)
- [ ] Understood: what `test.each` does in Playwright
- [ ] Added a comment to each AI-generated test explaining what you changed and why
- [ ] Pushed to GitHub

**Week 3 XP available: 230 XP**

---

### Week 3 Self-Check Questions

1. **What is data-driven testing and when does it make sense?**
   > Running the same test logic with multiple input sets. Makes sense for forms, validation rules, boundary values — avoids copy-pasting test cases.

2. **How does `test.each` work in Playwright?**
   > Accepts an array of input sets. Runs the test function once per set. Each run is a separate test in the report. Example: `test.each([['valid@email.com', 'pass'], ['bad-email', 'pass']])`.

3. **What's the risk of using AI-generated test code without reviewing it?**
   > AI can use deprecated APIs, prefer CSS selectors over semantic ones, miss business logic, generate generic assertions that always pass. Review is mandatory.

4. **What is a test fixture in Playwright? (not test data — the Playwright concept)**
   > A reusable setup/teardown mechanism. `test.extend()` lets you define fixtures that run before/after tests — e.g. logged-in state, API-created user, seeded data.

5. **Name 3 types of test data edge cases you'd generate for an email field.**
   > Missing `@`, multiple `@`, local part too long, international characters, empty string, whitespace only, valid but unusual TLD (`.museum`), SQL injection attempt.

---

### Week 4 Checklist

- [ ] Learned Playwright API testing: `request` context to hit a REST endpoint
- [ ] Written at least 2 API tests that validate: status code, response body field, schema basics
- [ ] Connected an API test to a UI test (e.g. create user via API → verify in UI)
- [ ] Added `allure-playwright` or Playwright's built-in HTML reporter — reports generate after test run
- [ ] Understood: what a test report should communicate to a non-technical stakeholder
- [ ] Written a README section: "How I use AI in this project" (3–5 sentences, honest and specific)
- [ ] Pushed everything to GitHub

**Week 4 XP available: 230 XP**

---

### Week 4 Self-Check Questions

1. **How do you make an API request in Playwright without opening a browser?**
   > Use `request` fixture: `const response = await request.get('https://api.example.com/users')`. Returns a response object with `.status()`, `.json()`, `.text()`.

2. **What's the difference between UI testing and API testing? When do you use each?**
   > UI: tests user-facing behavior through the browser — slow but realistic. API: tests backend contracts directly — fast, stable, no rendering. API tests cover business logic; UI tests cover user flows.

3. **What should a good test report show?**
   > Pass/fail per test, test name that describes the scenario, duration, failure reason + screenshot/trace for failures, overall pass rate. Stakeholders should understand it without reading code.

4. **What is schema validation in API testing?**
   > Verifying that the API response matches an expected structure — correct field names, correct types (string vs number), required fields present. Catches breaking API changes before they hit the UI.

5. **How would you explain your AI-assisted workflow to a CTO in 30 seconds?**
   > "I describe the test scenario in plain English as a comment, let Copilot/Claude generate a first draft, then I review it for correctness, update locators to use semantic selectors, and add proper assertions. The AI handles boilerplate; I handle the QA judgment."

---

### 🏆 Week 3–4 Boss Challenge

**Task:** Pick a public API (e.g. `reqres.in` or `jsonplaceholder.typicode.com`) and build:
- 3 API tests (GET, POST, error case)
- 1 combined test: create a resource via API, verify it appears in a mocked/demo UI
- A generated HTML report committed to the repo

All tests green. Report readable.

**Reward: +75 XP + 🐦 Bird rank if total XP ≥ 450**

---

### 🏅 Bonus Achievements (Weeks 3–4)

| Achievement | Condition | XP |
|---|---|---|
| **"AI Whisperer"** | Caught and documented 3+ AI mistakes in one week | +50 |
| **"Data Hoarder"** | Test data file has 10+ edge cases | +25 |
| **"API First"** | API test written before the UI test for the same feature | +25 |

---

## Phase 3 — Real Portfolio Project
### Weeks 5–7: OrangeHRM Automation Framework

**Goal:** Build a production-style framework on a real demo app. This becomes your CV portfolio piece.

**Target app:** [opensource-demo.orangehrmlive.com](https://opensource-demo.orangehrmlive.com)  
Login: `Admin` / `admin123`

**Why OrangeHRM:** Full HR system with auth, employee management, leave flows, dashboards — mirrors enterprise app complexity without needing a real client system.

**Framework structure to build:**
```
qa-automation-portfolio/
├── pages/
│   ├── LoginPage.ts
│   ├── DashboardPage.ts
│   ├── EmployeePage.ts
│   └── LeavePage.ts
├── tests/
│   ├── auth/
│   │   └── login.spec.ts
│   ├── employees/
│   │   └── employee-management.spec.ts
│   └── leave/
│       └── leave-request.spec.ts
├── fixtures/
│   └── testData.ts
├── utils/
│   └── helpers.ts
├── playwright.config.ts
└── README.md
```

---

### Week 5 Checklist

- [ ] OrangeHRM project folder set up with the structure above
- [ ] `LoginPage` built with POM — login, logout, error state
- [ ] `DashboardPage` built — verify landing after login, main nav elements present
- [ ] Login test suite: valid login, invalid credentials, empty fields (minimum 3 tests)
- [ ] Tests run in at least 2 browsers (Chromium + Firefox) — configured in `playwright.config.ts`
- [ ] Screenshots on failure configured in `playwright.config.ts`
- [ ] Pushed to GitHub with a proper commit message per feature area

**Week 5 XP available: 220 XP**

---

### Week 5 Self-Check Questions

1. **What is `playwright.config.ts` and what are its most important settings?**
   > Central config file. Key settings: `testDir`, `baseURL`, `timeout`, `retries`, `use` (browser options, screenshots, video), `projects` for multi-browser runs, `reporter`.

2. **How do you run tests in multiple browsers simultaneously?**
   > Define `projects` array in config, each with a `name` and `use: { ...devices['Desktop Chrome'] }`. Run with `npx playwright test` — Playwright runs all projects.

3. **What is `baseURL` and why is it useful?**
   > Sets a root URL so tests can use relative paths: `page.goto('/login')` instead of the full URL. Easy to switch environments (staging vs production) by changing one config value.

4. **What does `retries: 2` in config do? Is it always a good idea?**
   > Reruns failed tests up to 2 times before marking as failed. Good for CI where flakiness happens. Bad habit locally — masks unstable tests that should be fixed instead.

5. **What should go in a `README.md` for an automation project?**
   > What the project tests, how to install and run it, project structure explanation, how to view reports, which browsers are covered, any known limitations.

---

### Week 6 Checklist

- [ ] `EmployeePage` POM built — add employee, search employee, verify employee details
- [ ] Employee test suite: add new employee, verify in list, edit details (minimum 4 tests)
- [ ] `testData.ts` has employee test data — names, IDs, job titles as typed constants
- [ ] At least 1 test uses `test.beforeEach` to set up state (e.g. navigate to employees section)
- [ ] At least 1 test uses `test.afterEach` or `test.afterAll` to clean up
- [ ] Understood: test isolation and why tests should not depend on each other
- [ ] Pushed to GitHub

**Week 6 XP available: 220 XP**

---

### Week 6 Self-Check Questions

1. **What is test isolation and why is it critical in automation?**
   > Each test should set up its own state and not rely on another test running first. Isolated tests can run in any order or in parallel. Dependent tests create fragile suites where one failure cascades.

2. **What is `test.beforeEach` and when do you use it?**
   > Runs setup code before every test in the block — e.g. navigate to a page, log in, seed data. Avoids repeating setup in every test. Applies to all tests in the same `describe` block.

3. **What's the difference between `beforeEach` and `beforeAll`?**
   > `beforeEach` runs before every single test. `beforeAll` runs once before the entire suite. Use `beforeAll` for expensive setup (DB seed, API auth token) that's safe to share across tests.

4. **Why shouldn't Test B depend on data created by Test A?**
   > If Test A fails or runs in a different order, Test B breaks for the wrong reason. In parallel execution, Test A might not have run yet. Each test must own its prerequisites.

5. **How do you create a new employee via API in Playwright to avoid UI setup in every test?**
   > Use Playwright's `request` fixture in `beforeEach` or a custom fixture to POST to the OrangeHRM API, creating the employee programmatically. Much faster than navigating the UI form.

---

### Week 7 Checklist

- [ ] `LeavePage` POM built — apply for leave, check status, cancel leave
- [ ] Leave test suite written (minimum 3 tests)
- [ ] Total test count in project: 15+ tests across all suites
- [ ] All tests green with `npx playwright test`
- [ ] HTML report generated and reviewed — screenshots present for any failures
- [ ] `README.md` complete: setup instructions, folder structure, how to run, what's covered
- [ ] Recorded a 2-minute screen share (Loom or similar) of your tests running — keep it, you'll reference this in interviews
- [ ] Pushed final version to GitHub

**Week 7 XP available: 250 XP**

---

### Week 7 Self-Check Questions

1. **How would you explain this project to a CTO in a technical interview?**
   > "I built a Playwright TypeScript framework for OrangeHRM using Page Object Model. It covers auth, employee management, and leave flows — 15+ tests across Chromium and Firefox. I used AI to accelerate test writing and reviewed all generated code. The suite runs in CI via GitHub Actions with HTML reports published to GitHub Pages."

2. **What would you add next to make this framework more production-ready?**
   > Good answers: API-level test data setup/teardown, environment config per stage (dev/staging/prod), parallel execution tuning, Allure reporting, visual regression tests, accessibility checks.

3. **How do you decide what to automate vs what to test manually?**
   > Automate: stable, high-frequency, regression-prone flows — login, core user journeys, API contracts. Manual: exploratory, UX judgment calls, one-off edge cases, areas changing rapidly.

4. **A test was passing for 2 weeks and suddenly fails in CI but passes locally. What do you do?**
   > Check CI logs for timing/environment differences. Add `--headed` locally to mimic CI conditions. Look for hardcoded waits, timezone issues, test data conflicts, browser version differences. Check if the test is truly flaky or if the app changed.

5. **What is a flaky test and how do you fix it?**
   > A test that sometimes passes and sometimes fails without code changes. Causes: race conditions, missing `await`, dynamic content without proper assertions, test order dependency. Fix: use `waitFor` assertions, eliminate timing hacks, ensure test isolation.

---

### 🏆 Week 5–7 Boss Challenge

**Task:** Full OrangeHRM suite — 15+ tests, POM throughout, cross-browser, HTML report, README. Then: record yourself explaining the framework architecture in 3 minutes as if you're in a technical interview.

**Reward: +75 XP + 🦅 Hawk rank if total XP ≥ 700**

---

### 🏅 Bonus Achievements (Weeks 5–7)

| Achievement | Condition | XP |
|---|---|---|
| **"Architect"** | Framework structure matches the template exactly | +25 |
| **"The Explainer"** | README rated "clear" by a non-QA colleague | +25 |
| **"Zero Red"** | All 15+ tests pass on first full run | +50 |
| **"API Shortcut"** | At least 3 tests use API setup instead of UI setup | +50 |

---

## Phase 4 — CI/CD Integration
### Week 8: GitHub Actions + Published Reports

**Goal:** Make your automation run automatically. This is what separates "I wrote tests" from "I run automation in production."

---

### Week 8 Checklist

- [ ] Created `.github/workflows/playwright.yml` in the repo
- [ ] Workflow triggers on: push to `main`, pull request
- [ ] Workflow installs Node.js, installs dependencies, installs Playwright browsers, runs tests
- [ ] Workflow uploads HTML report as an artifact (downloadable from GitHub Actions tab)
- [ ] CI badge added to README: `![Tests](https://github.com/YOUR_USERNAME/qa-automation-portfolio/actions/workflows/playwright.yml/badge.svg)`
- [ ] At least one successful pipeline run visible in GitHub Actions tab
- [ ] Understood: what GitHub Actions YAML structure means (trigger, jobs, steps)
- [ ] Pushed final version — repo is public and presentable

**Week 8 XP available: 240 XP**

---

### Week 8 Self-Check Questions

1. **What is CI/CD and why does it matter for QA automation?**
   > Continuous Integration/Continuous Delivery. CI runs tests automatically on every code change — catches regressions before they reach production. QA automation in CI means quality gates are enforced, not optional.

2. **What does a GitHub Actions workflow file consist of?**
   > `name` (workflow name), `on` (trigger events), `jobs` (named jobs to run), each job has `runs-on` (OS), `steps` (sequence of actions — checkout, setup-node, install, run tests).

3. **Why run tests on pull requests specifically?**
   > Catches failures before code is merged to main. Developer gets feedback immediately. Protects the main branch from broken code reaching other team members or deployment.

4. **A test passes locally but fails in CI. What are the top 3 things to check?**
   > (1) Missing environment variables/secrets in CI config. (2) Browser not installed — need `npx playwright install` step. (3) Timing — CI machines are slower, may need higher timeouts or proper `waitFor`.

5. **How would you explain CI/CD test integration to a non-technical product owner?**
   > "Every time a developer saves new code, our tests run automatically. If anything breaks, we know within minutes — before it reaches users. It's like an automatic quality check on every change."

---

### 🏆 Final Boss Challenge

**Task:** Everything live and working:
- Public GitHub repo with 15+ tests
- GitHub Actions CI badge showing ✅ on README
- HTML report downloadable from Actions
- You can explain every part of the repo in an interview without opening notes

**Reward: +75 XP + 🚀 Rocket rank if total XP ≥ 1000**

---

### 🏅 Final Bonus Achievements

| Achievement | Condition | XP |
|---|---|---|
| **"Ship It"** | CI pipeline green on first try | +50 |
| **"Portfolio Ready"** | LinkedIn updated with GitHub link and "Playwright" in skills | +25 |
| **"Full Stack QA"** | API tests + UI tests + CI all in one repo | +50 |
| **"Level Up"** | DataArt matrix self-assessment: Strong Middle on automation criteria | +100 |

---

## What Goes on the CV After Completion

### Skills section — add:
```
Playwright (TypeScript), Page Object Model, GitHub Actions CI/CD, AI-assisted test generation (Claude, Copilot)
```

### Experience bullet at TestFort — add:
> *"Initiated QA automation upskilling: built an end-to-end Playwright framework with POM architecture, API + UI test coverage, CI/CD integration via GitHub Actions, and AI-assisted test authoring using Claude/Copilot"*

### GitHub profile:
- Repo must be **public**
- Pinned as top repository
- README must have the CI badge, setup instructions, and a clear description

---

## Quick Reference: Total XP Budget

| Phase | Weeks | Max XP |
|---|---|---|
| Phase 1 — Foundation | 1–2 | ~580 XP |
| Phase 2 — AI Assist | 3–4 | ~580 XP |
| Phase 3 — Real Project | 5–7 | ~720 XP |
| Phase 4 — CI/CD | 8 | ~390 XP |
| **Total possible** | **8 weeks** | **~2,270 XP** |

> You need **1,000 XP** to hit 🚀 Rocket. That's less than half the available XP — you have room to miss things and still win.

---

## Interview Cheat Sheet: 5 Questions Every CTO Will Ask

| Question | What They're Testing |
|---|---|
| "Walk me through your framework architecture." | Do you understand POM and why it exists? |
| "Do you write automation code or use recording tools?" | Can you actually code vs click-record? |
| "How do your tests run in CI?" | Do you understand the full delivery pipeline? |
| "A test was green yesterday, red today. What do you do?" | Debugging mindset and process maturity |
| "How do you decide what to automate?" | QA strategy thinking, not just execution |

---

*Last updated: May 2026 | Framework: Playwright v1.x + TypeScript | CI: GitHub Actions*
