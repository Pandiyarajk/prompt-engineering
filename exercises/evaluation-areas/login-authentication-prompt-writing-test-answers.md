# Login / Authentication — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `login-authentication-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Login page with Email (required), Password (required), "Remember me" checkbox; "Forgot password" link; lockout after 5 failed attempts (e.g., 15 min); JWT or session on success; React frontend, POST `/api/auth/login`.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):**

```
Act as a Senior QA Engineer. Generate comprehensive test cases for a web application Login page with the following specification:

**Page details:**
- Fields: Email (required), Password (required), "Remember me" checkbox (optional)
- Links: "Forgot password" linking to password-reset flow
- Behavior: Client-side validation; account lockout after 5 failed login attempts (e.g., 15-minute lockout); on success, JWT or session issued and user redirected to dashboard
- Tech: React frontend, REST API POST /api/auth/login, responsive design

**Requirements:**
- Include at least 3 positive test cases (valid login with/without remember me, redirect to dashboard)
- Include at least 3 negative test cases (invalid email format, wrong password, empty fields, locked account)
- Include at least 2 boundary/security cases (e.g., exactly 5 failed attempts triggering lockout, session persistence with "Remember me")
- Cover validation messages, lockout messaging, and success redirect where relevant

**Output format:** A markdown table with columns: Test ID, Type (Positive/Negative/Boundary), Description, Preconditions, Steps, Expected Result, Priority (High/Medium/Low).
```

**Why this works:** Role and full context (fields, lockout, success behavior) are explicit; scenario types and table format yield consistent, usable test cases.

---

### Q1.2 – Prompt improvement (Improve)

**Original prompt:** `Make test cases for the login form.`

**Detailed improved prompt:**

```
Act as a QA Engineer. Create detailed test cases for a Login page with these details:

**Login form:**
- Email (required, valid email format)
- Password (required)
- "Remember me" checkbox (optional)
- "Forgot password" link
- Submit button

**Behavior:** Client-side validation; after 5 failed attempts the account is locked (e.g., 15 minutes); on success, JWT or session and redirect to dashboard. Form posts to POST /api/auth/login.

**Include:**
- Positive scenarios (valid login; valid login with "Remember me" checked)
- Negative scenarios (invalid email, wrong password, empty email or password, locked account)
- Boundary/security scenarios (5th failed attempt triggers lockout; correct message shown when locked)

**Output format:** For each test case provide: Test ID, Summary, Steps (numbered), Expected Result, Priority (High/Medium/Low). Use a markdown table.
```

**Why this is better:** Replaces vague "login form" with fields, lockout, and success behavior; defines scenario types and output structure.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):**

```
Act as a QA Engineer with expertise in edge-case and accessibility testing. For a web Login page with Email (required), Password (required), "Remember me" checkbox, "Forgot password" link, and submit button, with client-side validation and account lockout after 5 failed attempts:

**Part 1 – Edge cases:** List edge cases to test. Include: empty vs whitespace-only email/password, invalid email format, wrong password, exactly 5 failed attempts and lockout message, login during lockout, "Remember me" persistence, browser back after login, session expiry, copy-paste into password field.

**Part 2 – Accessibility:** List accessibility checks. Include: keyboard navigation (tab order, Enter to submit), focus visibility, screen reader labels for email and password, password visibility toggle (if any) and its label, error message association with fields, lockout message announced, color contrast for errors and buttons.

**Output format:** Two sections with headers "Edge Cases" and "Accessibility". Under each, use a table with columns: Check ID, Check Description, How to Verify / Test Approach.
```

**Why this works:** Separates edge cases from accessibility; gives concrete examples (lockout, remember me, screen reader) and a verification column.

---

### Q1.4 – Bug report (Write)

**Bug:** After 5 failed attempts the user is locked out but the error message still says "Invalid email or password" instead of "Account temporarily locked."

**Detailed answer (prompt):**

```
Act as a QA Engineer. I need a concise, professional bug report for the following issue:

**Observed behavior:** After 5 failed login attempts the user account is correctly locked, but the error message displayed still says "Invalid email or password" instead of a lockout-specific message such as "Account temporarily locked. Try again in 15 minutes."

**Login page context:** Email and Password fields, "Remember me" checkbox, "Forgot password" link; lockout after 5 failed attempts; POST /api/auth/login; React frontend.

**Required format:** Produce a bug report with these sections:
1. **Title** – Short, descriptive (e.g., "[Login] Lockout message shows generic error instead of lockout message")
2. **Steps to Reproduce** – Numbered steps including triggering 5 failed attempts
3. **Expected Result** – Message shown when account is locked
4. **Actual Result** – Message currently shown
5. **Environment** – Browser(s), OS, device type (if applicable)
6. **Severity** – Critical/High/Medium/Low with one-sentence justification
7. **Additional notes** – Any extra observations (e.g., API response vs UI message)
```

**Why this works:** Full bug and page context; fixed structure so the report is tracker-ready.

---

### Q1.5 – Test strategy (Concept + prompt)

**1. Extra context (one sentence):**  
I would give the AI context on security and compliance (e.g., authentication is critical, any lockout/session requirements), scope (login only vs login + forgot password), and which testing types we care about (functional, security, accessibility, cross-browser) so the strategy is prioritised.

**2. Detailed prompt:**

```
Act as a Senior QA Engineer. Create a short test strategy for our Login page.

**Context:**
- Login is the main entry point; security and correct lockout/session behavior are critical.
- Fields: Email, Password, "Remember me"; "Forgot password" link; lockout after 5 failed attempts; JWT/session on success; POST /api/auth/login.
- We have 1–2 weeks for testing before release. Manual testing plus plans for automation.

**Deliverables:** Provide a brief test strategy that includes:
1. **Scope** – In scope (e.g., login flow, validation, lockout, session, forgot password link) and out of scope (e.g., full password reset flow if separate).
2. **Risks** – Top 2–3 risks (e.g., lockout bypass, session fixation) and how testing will address them.
3. **Testing types** – Functional, security, accessibility, cross-browser and priority.
4. **Approach** – Risk-based focus on auth and lockout; test data needs (e.g., test accounts, locked state).
5. **Exit criteria** – When testing is complete (e.g., all P1/P2 passed, no critical auth bugs).

Format as clear sections with bullet points. Keep total length to one page.
```

**Why this works:** Security and scope are explicit; sections (scope, risks, types, approach, exit criteria) produce a usable strategy.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Generate one end-to-end automated test for our Login page using the following stack:

**Tech stack:** Python 3.10+, pytest, Playwright (sync API). Use data-testid attributes for selectors where possible (e.g., data-testid="login-email", "login-password", "login-submit"). If not present, use id or name; state your assumption.

**Login page:** Email (required), Password (required), "Remember me" checkbox; submit via POST /api/auth/login; on success, redirect to dashboard or show user menu.

**Test scenario – Happy path:**
1. Navigate to the Login page (base URL configurable via env or constant).
2. Fill Email and Password with valid test credentials (assume env vars or fixture for credentials).
3. Click Submit.
4. Assert success: redirect to URL containing "dashboard" or presence of a user menu / logout element. State which you assumed.

**Deliverables:** One pytest test function (e.g. test_login_success). Include imports and a short comment on selector strategy and where to set test credentials (e.g., BASE_URL, TEST_EMAIL, TEST_PASSWORD). No hardcoded credentials in code.
```

**Why this works:** Stack and selectors specified; success criterion (redirect or user menu) and credential handling are clear for CI.

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Create a Page Object class for our Login page using the following:

**Stack:** Python 3.10+, Selenium WebDriver (latest). Use explicit waits (WebDriverWait) for stability.

**Login page structure:**
- Email: required text/email input
- Password: required password input
- Remember me: checkbox
- Submit button
- Forgot password: link

**Requirements:**
1. **Locators:** Define locators for each element (prefer id, data-testid, then CSS). Class attributes or small dict at top of class.
2. **Methods:** fill_email(self, value), fill_password(self, value), check_remember_me(self), submit(self), click_forgot_password(self), and optionally login(self, email, password, remember_me=False) that fills and submits. Document whether login() submits or only fills.
3. **Initialization:** Constructor accepts WebDriver instance and optional base URL; provide open() or navigate_to_login() to open the login page (e.g., /login).
4. Brief docstrings for the class and each method.
```

**Why this works:** Framework, locators, and methods map to user actions; navigation is explicit.

---

### Q2.3 – Prompt improvement (Improve)

**Original prompt:** `Write automated tests for the login form using Selenium.`

**Detailed improved prompt:**

```
Act as an automation engineer. Write automated tests for our Login page using this stack and structure:

**Tech:** Python 3.x, pytest, Selenium WebDriver. Use a Page Object for the Login page (email, password, remember me, submit, forgot password link).

**Login page:** Email (required), Password (required), "Remember me" checkbox; lockout after 5 failed attempts; on success, redirect to dashboard. POST /api/auth/login.

**Scenarios to automate:**
1. **Happy path:** Valid email and password; submit; assert redirect to dashboard or user menu visible.
2. **Invalid credentials:** Wrong password; assert error message (e.g., "Invalid email or password") and no redirect.
3. **Validation:** Empty email or password; assert validation error and submit disabled or inline error.
4. **Lockout (optional):** After 5 failed attempts, assert lockout message and non-200 or specific error. Use a dedicated test account or reset state if needed; document assumption.

**Structure:** One test file; one Page Object class (same file or separate module). One pytest test function per scenario. Explicit waits; base URL and test credentials configurable (fixture or env). Short comment or README on how to run and required env vars.
```

**Why this is better:** Adds language, framework, Page Object, concrete scenarios (happy path, invalid, validation, lockout), and configurable credentials/URL.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Generate API tests for the login endpoint using Python and the requests library.

**Endpoint:** POST /api/auth/login  
**Base URL:** Configurable (env or constant).  
**Request body (JSON):** email (string, required), password (string, required), rememberMe (boolean, optional).

**Tests to implement:**
1. **Valid login:** Send correct email and password. Assert status 200. Assert response contains token or session indicator (e.g., token in body or Set-Cookie). Document expected response shape in a comment.
2. **Invalid credentials:** Send valid email but wrong password. Assert status 401. Assert response indicates authentication failure (e.g., error message or code).
3. **Missing field:** Omit password. Assert status 400 (or 422). Assert validation error in response.
4. **Lockout (optional):** After 5 failed attempts for same email, next request returns 429 or 403 with lockout message. Document how to reset or use test account; if not feasible, skip and document.

Use pytest. One test function per case. Fixture or constant for base URL; helper for valid payload. Brief comment at top with endpoint and request/response assumptions.
```

**Why this works:** Request body and status codes (200, 401, 400, 429/403) are explicit; positive and negative cases are clearly scoped.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**1. CI consideration (one sentence):**  
Tests must use dedicated test credentials (env vars or secrets), run headless, and avoid depending on real user accounts or shared state (e.g., lockout) so the suite is repeatable and safe in CI.

**2. Detailed prompt:**

```
Act as an automation engineer. Generate a small CI-friendly test suite for our Login page (happy path plus one negative case: invalid password).

**CI requirements:**
- No hardcoded credentials: use environment variables (e.g., BASE_URL, TEST_LOGIN_EMAIL, TEST_LOGIN_PASSWORD) or pytest config; document variable names.
- Run headless (Playwright or Selenium headless); document how to enable.
- Use explicit waits or auto-wait; avoid fixed sleep. Tests must be repeatable (e.g., use test accounts that are not locked or reset state between runs).

**Login page:** Email, Password, "Remember me"; POST /api/auth/login; redirect or user menu on success.

**Deliverables:** (1) Valid login test: assert success (redirect or user menu). (2) Invalid password test: assert 401 or error message and no redirect. One Page Object or inline locators; Python, pytest, Playwright or Selenium. Short "Running in CI" section with command and required env vars.
```

**Why this works:** CI constraints (credentials, headless, repeatability) are baked into the prompt.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):**

```
Act as a backend developer. Implement the server-side handler for POST /api/auth/login.

**Tech stack:** Node.js with Express (or Python with Flask/FastAPI—state your choice). Use a validation library (e.g., express-validator or Joi for Node; pydantic for Python). Assume password comparison via bcrypt or equivalent; JWT issuance via a library (e.g., jsonwebtoken or PyJWT).

**Request body (JSON):** email (string, required, valid format), password (string, required), rememberMe (boolean, optional).

**Validation:** Enforce required email and password; email format. Return 400 with structured validation errors if invalid.

**Business logic:**
- If credentials are invalid: return 401 with message (e.g., "Invalid email or password"). Do not reveal whether email exists.
- If account is locked (e.g., after 5 failed attempts within 15 minutes): return 429 (or 403) with message (e.g., "Account temporarily locked. Try again in X minutes.").
- On success: issue JWT (or set session cookie); return 200 with body e.g. { "token": "<jwt>", "expiresIn": 3600 } or { "success": true }. If rememberMe is true, use longer expiry; document the difference.

**Deliverables:** One route/handler with validation, credential check, lockout check (stub or simple in-memory counter for illustration), and JWT issuance. Stub the user lookup and password compare; add TODO for real DB. Short comment at top describing the contract.
```

**Why this works:** Stack, validation, and responses (400, 401, 429, 200) are explicit; lockout and rememberMe are specified so behavior is clear.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):**

```
Act as a security-conscious developer. For a Login flow (Email, Password, "Remember me"; POST /api/auth/login) with client-side validation and server-side authentication, list validation and security measures we should implement.

**Scope:** Both client (e.g., React) and server. Include:
- Input validation (required fields, email format; no detailed password rules in response)
- Rate limiting and account lockout (why and how)
- Password handling (hashing, never log or return password)
- Session/JWT (secure cookie or token storage, expiry, remember me implications)
- Brute-force protection and generic error messages (do not reveal whether email exists)
- Any other relevant measures (e.g., HTTPS, CSRF if using cookies)

**Output format:** A markdown table with columns: Category, Location (Client/Server/Both), Measure, Brief Recommendation (1–2 sentences). Group by category. Actionable recommendations only.
```

**Why this works:** Covers client and server; table format with category and location supports implementation and review.

---

### Q3.3 – Prompt improvement (Improve)

**Original prompt:** `Add validation to the login form.`

**Detailed improved prompt:**

```
We have a Login form (React) and a backend POST /api/auth/login (Node/Express or Python). Add validation in both places:

**Client (React):**
- Email: required, valid email format; show inline error on blur or submit.
- Password: required; show inline error if empty.
- Do not submit until client validation passes. Show generic error (e.g., "Invalid email or password") from server on 401; show lockout-specific message on 429/403 if applicable.

**Server:**
- Validate: email (required, valid format), password (required).
- On validation failure: return 400 with structured errors (e.g., { "errors": [{ "field": "email", "message": "Valid email required" }] }).
- On invalid credentials: return 401 with generic message (do not reveal if email exists).
- On lockout: return 429 or 403 with message like "Account temporarily locked. Try again in X minutes."
- Never log or return the password.

**Deliverables:** (1) List validation rules and error messages per field. (2) Server: validation middleware and error response format. (3) Client: when validation runs (onChange, onBlur, onSubmit) and how server errors are displayed. If you generate code, use TypeScript where applicable.
```

**Why this is better:** Specifies client vs server, per-field rules, and status codes (400, 401, 429/403) for validation, invalid credentials, and lockout.

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):**

```
I will paste our current login handler (POST /api/auth/login) in the next message. Please refactor it for readability and maintainability with these constraints:

**Preserve:**
- Exact API contract: request (email, password, rememberMe), validation rules, and response formats (200 with token, 401 invalid credentials, 429/403 lockout, 400 validation). No change in behavior or status codes.
- Existing framework and auth approach (JWT or session).

**Improve:**
- Naming: clear names for validation, credential check, lockout check, and token issuance (e.g., validateLoginRequest, checkLockout, issueToken).
- Structure: separate validation, credential verification, lockout check, and token issuance into distinct functions or steps. One concern per function where possible.
- Readability: short functions, clear flow, constants for lockout threshold and duration. No magic numbers in the main flow.
- Error handling: consistent error response shape; avoid deep nesting.

**Do not:** Change the API contract, add new features (e.g., 2FA), or switch framework. Output refactored code with a short summary of changes at the top.
```

**Why this works:** Preserve vs improve is explicit; naming, structure, and constants are called out so the refactor stays behavior-preserving.

---

### Q3.5 – API contract (Concept + prompt)

**1. Why define API contract (one sentence):**  
Defining request and response shapes removes ambiguity so the AI generates code that matches the frontend and other clients, uses correct status codes (401 vs 429), and is easier to test and document.

**2. Detailed prompt:**

```
Act as a backend developer. Implement the POST /api/auth/login handler with the following exact contract.

**Request (JSON body):** email (string, required, valid email), password (string, required), rememberMe (boolean, optional, default false).

**Success response:** HTTP 200. Body example: { "success": true, "token": "<JWT>", "expiresIn": 3600 }. (Adjust key names if your stack uses different conventions; keep structure clear.)

**Error responses:**
- Validation error: HTTP 400. Body: { "success": false, "errors": [{ "field": "email", "message": "Valid email required" }] }.
- Invalid credentials: HTTP 401. Body: { "success": false, "message": "Invalid email or password" }.
- Account locked: HTTP 429. Body: { "success": false, "message": "Account temporarily locked. Try again in 15 minutes." }.

**Tech:** [Choose: Node/Express with express-validator and jsonwebtoken, or Python/Flask with pydantic and PyJWT.] Validate per contract; implement credential check and lockout check (stub or simple in-memory); issue JWT on success. Add a 1–2 line comment at top repeating this contract.
```

**Why this works:** Full request and error response examples lock the contract for consistent implementation and integration.

---

## Summary

| Path        | Question | Focus of detailed answer |
|-------------|----------|---------------------------|
| QA          | Q1.1     | Role, login fields, lockout, scenario types, table format |
| QA          | Q1.2     | Fields, lockout, output structure |
| QA          | Q1.3     | Edge cases (lockout, remember me) + accessibility, verification column |
| QA          | Q1.4     | Bug context (wrong message when locked), report structure |
| QA          | Q1.5     | Security/scope context, strategy sections |
| Automation  | Q2.1     | Stack, selectors, success assertion, credential config |
| Automation  | Q2.2     | Locators, methods (including forgot password), navigation |
| Automation  | Q2.3     | Scenarios (happy path, invalid, validation, lockout), Page Object, credentials |
| Automation  | Q2.4     | Request shape, 200/401/400 (and optional 429) |
| Automation  | Q2.5     | Env-based credentials, headless, repeatability, CI instructions |
| Dev         | Q3.1     | Stack, validation, 401/429, JWT, lockout stub |
| Dev         | Q3.2     | Client + server, table, security and lockout |
| Dev         | Q3.3     | Client vs server, per-field rules, 401 vs 429 |
| Dev         | Q3.4     | Preserve contract and lockout, improve structure and naming |
| Dev         | Q3.5     | Contract in prompt, request/response and error formats |

Use these answers to grade submissions or to teach strong prompt patterns for login and authentication flows.
