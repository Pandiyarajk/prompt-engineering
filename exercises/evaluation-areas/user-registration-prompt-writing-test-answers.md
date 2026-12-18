# User Registration — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `user-registration-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Registration page with Email, Password, Confirm Password, Full Name (required), Phone (optional), "I agree to Terms" (required); client-side validation (password strength, match); duplicate email error; email verification sent after submit; React frontend, POST `/api/register`.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):**

```
Act as a Senior QA Engineer. Generate comprehensive test cases for a web application Registration (sign-up) page with the following specification:

**Page details:**
- Fields: Email (required), Password (required), Confirm Password (required), Full Name (required), Phone (optional), "I agree to the Terms and Conditions" checkbox (required)
- Behavior: Client-side validation (password strength, password match); duplicate email returns clear error; after successful submit, email verification is sent (link or code); POST /api/register
- Tech: React frontend, responsive design

**Requirements:**
- Include at least 3 positive test cases (valid sign-up with all required fields; valid sign-up with optional phone empty; success message or redirect after submit)
- Include at least 3 negative test cases (duplicate email, password mismatch, weak password, terms not checked, invalid email format, empty required fields)
- Include at least 2 boundary cases (e.g., password at minimum length, confirm password exact match, terms checked then unchecked)
- Cover validation messages, submit button state, and duplicate-email handling where relevant

**Output format:** A markdown table with columns: Test ID, Type (Positive/Negative/Boundary), Description, Preconditions, Steps, Expected Result, Priority (High/Medium/Low).
```

**Why this works:** Role and full context (fields, password match, terms, duplicate email, verification) are explicit; scenario types and table format yield consistent test cases.

---

### Q1.2 – Prompt improvement (Improve)

**Original prompt:** `Make test cases for the sign-up form.`

**Detailed improved prompt:**

```
Act as a QA Engineer. Create detailed test cases for a Registration (sign-up) page with these details:

**Registration form:**
- Email (required, valid format)
- Password (required, strength rules apply)
- Confirm Password (required, must match Password)
- Full Name (required)
- Phone (optional)
- "I agree to the Terms and Conditions" (required checkbox)
- Submit button

**Behavior:** Client-side validation for password strength and match; duplicate email returns error (e.g., "Email already registered"); after success, email verification is sent. Form posts to POST /api/register.

**Include:**
- Positive scenarios (valid sign-up; valid sign-up without phone)
- Negative scenarios (duplicate email, password mismatch, weak password, terms unchecked, invalid email, empty required fields)
- Boundary scenarios (password at min length, confirm password exact match)

**Output format:** For each test case provide: Test ID, Summary, Steps (numbered), Expected Result, Priority (High/Medium/Low). Use a markdown table.
```

**Why this is better:** Replaces vague "sign-up form" with fields, validation rules, duplicate handling, and output structure.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):**

```
Act as a QA Engineer with expertise in edge-case and accessibility testing. For a web Registration page with Email, Password, Confirm Password, Full Name, optional Phone, and required Terms checkbox, with client-side validation (password strength, match):

**Part 1 – Edge cases:** List edge cases to test. Include: password and confirm password mismatch (with/without spaces), weak vs strong password boundaries, duplicate email submission, terms unchecked at submit, copy-paste into confirm password (match and mismatch), very long name, special characters in name, existing email format with new password, submitting twice quickly (idempotency or duplicate error).

**Part 2 – Accessibility:** List accessibility checks. Include: keyboard navigation (tab order, Enter to submit), focus visibility, screen reader labels for all fields and terms link, password visibility toggle and labels, error message association with fields (especially password match and terms), required field indicators, color contrast for errors and buttons.

**Output format:** Two sections with headers "Edge Cases" and "Accessibility". Under each, use a table with columns: Check ID, Check Description, How to Verify / Test Approach.
```

**Why this works:** Separates edge cases (duplicate, match, terms) from accessibility; verification column makes output actionable.

---

### Q1.4 – Bug report (Write)

**Bug:** Submitting with an already registered email returns 500 and "Something went wrong" instead of 409 and "Email already registered."

**Detailed answer (prompt):**

```
Act as a QA Engineer. I need a concise, professional bug report for the following issue:

**Observed behavior:** When a user submits the registration form with an email address that is already registered, the server returns HTTP 500 and the UI shows a generic "Something went wrong" message instead of returning HTTP 409 Conflict with a user-friendly message such as "Email already registered" or "This email is already in use."

**Registration page context:** Email, Password, Confirm Password, Full Name, optional Phone, Terms checkbox; POST /api/register; React frontend.

**Required format:** Produce a bug report with these sections:
1. **Title** – Short, descriptive (e.g., "[Registration] Duplicate email returns 500 and generic error instead of 409")
2. **Steps to Reproduce** – Numbered steps (include registering once, then attempting again with same email)
3. **Expected Result** – HTTP 409 (or 422) and clear "Email already registered" message
4. **Actual Result** – HTTP 500 and "Something went wrong"
5. **Environment** – Browser(s), OS, device type (if applicable)
6. **Severity** – Critical/High/Medium/Low with one-sentence justification
7. **Additional notes** – Any extra observations (e.g., API response body, logs)
```

**Why this works:** Full bug and API context; fixed structure for tracker-ready report.

---

### Q1.5 – Test strategy (Concept + prompt)

**1. Extra context (one sentence):**  
I would give the AI context on data privacy and compliance (e.g., personal data handling, consent), scope (registration only vs registration + verification flow), and risks (duplicate email, weak passwords, terms consent) so the strategy is prioritised.

**2. Detailed prompt:**

```
Act as a Senior QA Engineer. Create a short test strategy for our User Registration page.

**Context:**
- Registration collects PII (email, name, phone); terms consent and duplicate-email handling are critical for compliance and UX.
- Fields: Email, Password, Confirm Password, Full Name, optional Phone, Terms (required); password strength and match validation; POST /api/register; email verification sent after success.
- We have 1–2 weeks for testing. Manual testing plus plans for automation.

**Deliverables:** Provide a brief test strategy that includes:
1. **Scope** – In scope (e.g., form validation, duplicate email, terms, verification trigger) and out of scope (e.g., full verification flow if separate).
2. **Risks** – Top 2–3 risks (e.g., duplicate email not handled, weak password accepted, terms not enforced) and how testing will address them.
3. **Testing types** – Functional, validation, accessibility, data privacy considerations, and priority.
4. **Approach** – Requirements-based and risk-based; test data needs (unique emails, terms acceptance).
5. **Exit criteria** – When testing is complete (e.g., all P1/P2 passed, no critical bugs in validation or duplicate handling).

Format as clear sections with bullet points. Keep total length to one page.
```

**Why this works:** Data privacy and duplicate/terms risks are explicit; sections produce a usable strategy.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Generate one end-to-end automated test for our Registration page using the following stack:

**Tech stack:** Python 3.10+, pytest, Playwright (sync API). Use data-testid or id for selectors (e.g., registration-email, registration-password, registration-confirm-password, registration-full-name, registration-terms, registration-submit). State your assumption if not present.

**Registration page:** Email, Password, Confirm Password, Full Name, optional Phone, Terms checkbox (required). Submit via POST /api/register; on success, show verification message or redirect.

**Test scenario – Happy path:**
1. Navigate to the Registration page (base URL configurable).
2. Generate a unique email for this run (e.g., timestamp or uuid + @example.com) to avoid duplicate-email failures. Fill Password, Confirm Password (same value), Full Name; check Terms. Leave Phone empty or fill optionally.
3. Click Submit.
4. Assert success: verification message (e.g., "Check your email") or redirect to verification/thank-you page. State which you assumed.

**Deliverables:** One pytest test function (e.g. test_registration_success). Include imports and a short comment on unique-email strategy and selector approach. Use fixture or config for base URL.
```

**Why this works:** Unique email strategy and success criterion are explicit so the test is repeatable and CI-friendly.

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Create a Page Object class for our Registration page using the following:

**Stack:** Python 3.10+, Selenium WebDriver (latest). Use explicit waits (WebDriverWait).

**Registration page structure:**
- Email, Password, Confirm Password: inputs
- Full Name: input
- Phone: optional input
- Terms and Conditions: checkbox (required)
- Submit button

**Requirements:**
1. **Locators:** Define locators for each element (prefer id, data-testid, then CSS). Class attributes or dict at top.
2. **Methods:** fill_email(value), fill_password(value), fill_confirm_password(value), fill_full_name(value), fill_phone(value) [optional], check_terms(), submit(), and optionally fill_form(email, password, full_name, phone=None, check_terms=True) that fills and optionally submits. Document whether fill_form submits.
3. **Initialization:** Constructor accepts WebDriver and optional base URL; provide open() or navigate_to_register() (e.g., /register).
4. Brief docstrings for the class and each method.
```

**Why this works:** Methods map to fields and terms; navigation and submit behavior are clear.

---

### Q2.3 – Prompt improvement (Improve)

**Original prompt:** `Write automated tests for the registration form using Selenium.`

**Detailed improved prompt:**

```
Act as an automation engineer. Write automated tests for our Registration page using this stack and structure:

**Tech:** Python 3.x, pytest, Selenium WebDriver. Use a Page Object for the Registration page (all fields and Terms checkbox).

**Registration page:** Email, Password, Confirm Password, Full Name, optional Phone, Terms (required); password strength and match validation; duplicate email returns error; POST /api/register.

**Scenarios to automate:**
1. **Happy path:** Unique email (e.g., generated per run), valid password, match confirm, full name, terms checked; submit; assert success message or redirect.
2. **Validation – password mismatch:** Fill password and different confirm password; submit; assert validation error.
3. **Validation – terms unchecked:** Valid data but terms unchecked; assert submit disabled or error on submit.
4. **Duplicate email (if feasible):** Use a known already-registered email; submit; assert 409 or "Email already registered" message. Document how test data is set up or cleaned.

**Structure:** One test file; one Page Object (same file or separate). One pytest test per scenario. Explicit waits; base URL and unique-email strategy configurable. Short comment or README on how to run and env vars.
```

**Why this is better:** Adds language, Page Object, concrete scenarios (happy path, mismatch, terms, duplicate), and unique-email strategy.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Generate API tests for the registration endpoint using Python and the requests library.

**Endpoint:** POST /api/register  
**Base URL:** Configurable (env or constant).  
**Request body (JSON):** email (string, required), password (string, required), confirmPassword (string, required), fullName (string, required), termsAccepted (boolean, required), phone (string, optional).

**Tests to implement:**
1. **Valid registration:** Send all required fields with valid values; use unique email (e.g., timestamp + @test.com). Assert status 201 (or 200). Assert response indicates success (e.g., "success": true or "verification sent"). Document expected response shape in a comment.
2. **Duplicate email:** Send same email as an existing user (pre-set test data or first call then second). Assert status 409 (or 422). Assert response contains message like "Email already registered."
3. **Password mismatch:** Send password and confirmPassword with different values. Assert status 400 (or 422) and validation error for confirmPassword or password match.
4. **Terms not accepted:** Send termsAccepted: false. Assert status 400 (or 422) and validation error for terms.

Use pytest. One test function per case. Fixture for base URL; helper to build valid payload with unique email. Brief comment at top with endpoint and request/response assumptions.
```

**Why this works:** Request body and status codes (201, 409, 400) are explicit; positive and negative cases are clearly scoped.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**1. CI consideration (one sentence):**  
Each run must use a unique email (e.g., timestamp or UUID) so duplicate-email tests don’t fail and no shared test account is locked or polluted; document cleanup or use of a dedicated test domain if needed.

**2. Detailed prompt:**

```
Act as an automation engineer. Generate a small CI-friendly test suite for our Registration page (happy path plus one validation case: password mismatch).

**CI requirements:**
- Unique email per test run: generate email dynamically (e.g., f"test_{timestamp}@example.com" or UUID) so duplicate-email failures do not occur across runs. Document the strategy in a comment.
- Base URL from environment variable (e.g., BASE_URL). No hardcoded URLs.
- Use explicit waits or auto-wait; avoid fixed sleep. Tests must be repeatable.

**Registration page:** Email, Password, Confirm Password, Full Name, Terms (required); POST /api/register; success message or redirect on success.

**Deliverables:** (1) Valid registration test with generated unique email; assert success. (2) Password mismatch test; assert 400 or validation error. One Page Object or inline locators; Python, pytest, Playwright or Selenium. Short "Running in CI" section with command and env vars (e.g., BASE_URL).
```

**Why this works:** Unique email and no hardcoded URL are baked in for CI repeatability.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):**

```
Act as a backend developer. Implement the server-side handler for POST /api/register.

**Tech stack:** Node.js with Express (or Python with Flask/FastAPI—state your choice). Use a validation library (e.g., express-validator or Joi for Node; pydantic for Python). Assume password hashing (e.g., bcrypt) before storing; do not implement actual email sending—use a stub or TODO for "send verification email."

**Request body (JSON):** email (string, required, valid format), password (string, required), confirmPassword (string, required), fullName (string, required, trim, max length), termsAccepted (boolean, required, must be true), phone (string, optional, max length).

**Validation rules:** Enforce required fields; email format; password strength (e.g., min 8 chars, one number, one letter); password must equal confirmPassword; termsAccepted must be true. Return 400 with structured errors (e.g., { "errors": [{ "field": "confirmPassword", "message": "Passwords must match" }] }) if validation fails.

**Business logic:** If email already exists, return 409 with message (e.g., "Email already registered"). On success, create user (stub or DB), trigger verification email (stub/TODO), return 201 with body e.g. { "success": true, "message": "Registration successful. Please check your email to verify." }.

**Deliverables:** One route/handler with validation, duplicate-email check, user creation stub, and verification-email stub. Short comment at top describing the contract.
```

**Why this works:** Stack, validation (including password match and terms), and responses (400, 409, 201) are explicit; email sending is stubbed.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):**

```
Act as a security-conscious developer. For a User Registration flow (Email, Password, Confirm Password, Full Name, optional Phone, Terms checkbox; POST /api/register) with client-side validation, list validation and security measures we should implement.

**Scope:** Both client (e.g., React) and server. Include:
- Input validation (required fields, email format, password strength, password match, terms accepted)
- Password hashing and storage (never store plain text; use bcrypt or equivalent)
- Duplicate email check and idempotency considerations
- XSS prevention (sanitize/escape name and any displayed user input)
- Consent (terms) storage and audit
- Any other relevant measures (e.g., rate limiting, HTTPS, CSRF if using cookies)

**Output format:** A markdown table with columns: Category, Location (Client/Server/Both), Measure, Brief Recommendation (1–2 sentences). Group by category. Actionable only.
```

**Why this works:** Covers client and server, validation, hashing, duplicate check, and consent; table format supports implementation.

---

### Q3.3 – Prompt improvement (Improve)

**Original prompt:** `Add validation to the registration form.`

**Detailed improved prompt:**

```
We have a Registration form (React) and a backend POST /api/register (Node/Express or Python). Add validation in both places:

**Client (React):**
- Email: required, valid format; inline error on blur or submit.
- Password: required, strength rules (e.g., min 8 chars, one number, one letter); show strength hint or error.
- Confirm Password: required, must match Password; show error if mismatch.
- Full Name: required, max length; inline error.
- Terms: must be checked to submit; show error if unchecked.
- Do not submit until client validation passes. Display server errors (e.g., 400 validation, 409 duplicate email) clearly per field or as summary.

**Server:**
- Validate: email (required, format), password (required, strength), confirmPassword (required, must equal password), fullName (required, max length), termsAccepted (required, must be true), phone (optional, max length).
- On validation failure: return 400 with { "errors": [{ "field": "...", "message": "..." }] }.
- On duplicate email: return 409 with { "success": false, "message": "Email already registered" }.
- Hash password before storing; never return or log password.

**Deliverables:** (1) List validation rules and error messages per field. (2) Server: validation middleware and error response format. (3) Client: when validation runs and how server errors are displayed. TypeScript for types if generating code.
```

**Why this is better:** Specifies client vs server, per-field rules (including password match and terms), and status codes (400, 409).

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):**

```
I will paste our current registration handler (POST /api/register) in the next message. Please refactor it for readability and maintainability with these constraints:

**Preserve:**
- Exact API contract: request body (email, password, confirmPassword, fullName, termsAccepted, phone), validation rules, and response formats (201 success, 400 validation errors, 409 duplicate email). No change in behavior or status codes.
- Existing framework and validation approach.

**Improve:**
- Naming: clear names for validation, duplicate check, and user creation (e.g., validateRegistrationRequest, checkEmailExists, createUser).
- Structure: separate validation, duplicate-email check, and user creation into distinct functions or steps. One concern per function where possible.
- Readability: short functions, constants for password rules and max lengths, no magic numbers.
- Error handling: consistent error response shape; avoid deep nesting.

**Do not:** Change the API contract or add new features. Output refactored code with a short summary of changes at the top.
```

**Why this works:** Preserve vs improve is explicit; naming and structure focus on validation, duplicate check, and user creation.

---

### Q3.5 – API contract (Concept + prompt)

**1. Why define API contract (one sentence):**  
Defining request and response shapes ensures the backend returns correct status codes (201, 400, 409) and error formats so the frontend and tests can rely on consistent behavior and the duplicate-email case is unambiguous.

**2. Detailed prompt:**

```
Act as a backend developer. Implement the POST /api/register handler with the following exact contract.

**Request (JSON body):** email (string, required, valid email), password (string, required), confirmPassword (string, required), fullName (string, required, max 200), termsAccepted (boolean, required), phone (string, optional, max 50).

**Success response:** HTTP 201. Body: { "success": true, "message": "Registration successful. Please check your email to verify." }

**Validation error response:** HTTP 400. Body: { "success": false, "errors": [{ "field": "<fieldName>", "message": "<human-readable message>" }] }. Example: password mismatch → "field": "confirmPassword", "message": "Passwords must match."

**Duplicate email response:** HTTP 409. Body: { "success": false, "message": "Email already registered." }

**Tech:** [Choose: Node/Express with express-validator, or Python/Flask with pydantic.] Validate per contract; check duplicate email; on success create user (stub) and trigger verification email (stub/TODO). Add a 1–2 line comment at top repeating this contract.
```

**Why this works:** Full request and all response variants (201, 400, 409) are explicit for consistent implementation and integration.

---

## Summary

| Path       | Question | Focus of detailed answer |
|------------|----------|---------------------------|
| QA         | Q1.1     | Role, registration fields, password match, terms, duplicate, table format |
| QA         | Q1.2     | Fields, validation, duplicate, output structure |
| QA         | Q1.3     | Edge cases (match, terms, duplicate) + accessibility |
| QA         | Q1.4     | Bug (500 vs 409), report structure |
| QA         | Q1.5     | Data privacy/scope, strategy sections |
| Automation | Q2.1     | Unique email strategy, success assertion |
| Automation | Q2.2     | Locators, methods, terms, navigation |
| Automation | Q2.3     | Scenarios (happy path, mismatch, terms, duplicate), Page Object |
| Automation | Q2.4     | Request shape, 201/409/400 cases |
| Automation | Q2.5     | Unique email per run, CI instructions |
| Dev        | Q3.1     | Stack, validation (match, terms), 201/400/409, verification stub |
| Dev        | Q3.2     | Client + server, table, hashing, duplicate, consent |
| Dev        | Q3.3     | Client vs server, per-field rules, 409 |
| Dev        | Q3.4     | Preserve contract and duplicate handling, improve structure |
| Dev        | Q3.5     | Contract with 201/400/409 |

Use these answers to grade submissions or to teach strong prompt patterns for registration flows.
