# Contact Page Prompt Writing Test — Detailed Answers

This document provides detailed, ready-to-use answers for every question in `contact-page-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Contact page with Full Name (required), Email (required), Subject (dropdown: General, Support, Sales, Other), Message (required, max 1000 chars), optional Phone; client-side validation, optional reCAPTCHA; React frontend, REST API POST `/api/contact`.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):**

```
Act as a Senior QA Engineer. Generate comprehensive test cases for a web application Contact page with the following specification:

**Page details:**
- Fields: Full Name (required), Email (required), Subject (dropdown: General, Support, Sales, Other), Message (required, max 1000 characters), Phone (optional)
- Behavior: Client-side validation, optional reCAPTCHA, success/error messages after submit, email sent to support
- Tech: React frontend, form submits via REST API POST to /api/contact, responsive design

**Requirements:**
- Include at least 3 positive (happy path) test cases
- Include at least 3 negative test cases (invalid email, empty required fields, invalid subject, message over limit)
- Include at least 2 boundary test cases (e.g., message exactly 1000 chars, empty optional phone)
- Cover validation messages, submit button state, and success/error feedback where relevant

**Output format:** A markdown table with columns: Test ID, Type (Positive/Negative/Boundary), Description, Preconditions, Steps, Expected Result, Priority (High/Medium/Low).
```

**Why this works:**
- **Role:** "Act as a Senior QA Engineer" sets context.
- **Context:** Full page spec (fields, behavior, tech) so the AI doesn’t guess.
- **Task:** Explicit counts for positive, negative, and boundary cases.
- **Format:** Table with concrete column names so output is consistent and usable in test docs.

---

### Q1.2 – Prompt improvement (Improve)

**Original prompt:**  
`Make test cases for the contact form.`

**Detailed improved prompt:**

```
Act as a QA Engineer. Create detailed test cases for a Contact page with these details:

**Contact form fields:**
- Full Name (required)
- Email (required, must be valid email format)
- Subject (required dropdown: General, Support, Sales, Other)
- Message (required, maximum 1000 characters)
- Phone (optional)

**Behavior:** Client-side validation, optional reCAPTCHA, success and error messages after submit. Form posts to /api/contact.

**Include:**
- Positive scenarios (valid submission, all fields; valid submission with optional phone empty)
- Negative scenarios (missing required fields, invalid email, message over 1000 chars, invalid subject)
- Boundary scenarios (message exactly 1000 chars, email at min valid length)

**Output format:** For each test case provide: Test ID, Summary, Steps (numbered), Expected Result, Priority (High/Medium/Low). Use a markdown table.
```

**Why this is better:**
- Replaces vague "contact form" with concrete fields and rules.
- Adds behavior (validation, reCAPTCHA, API) and scenario types.
- Defines exact output structure (table + columns), so results are directly usable.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):**

```
Act as a QA Engineer with expertise in edge-case and accessibility testing. For a web Contact page with fields Full Name (required), Email (required), Subject (dropdown), Message (required, max 1000 chars), and optional Phone, with client-side validation and a submit button:

**Part 1 – Edge cases:** List edge cases to test. Include: empty vs whitespace-only inputs, copy-paste of invalid data, message at exactly 0 and 1000 characters, special characters and scripts in name/message, very long name, dropdown not changed from default (if applicable), duplicate rapid submits, browser back after success.

**Part 2 – Accessibility:** List accessibility checks for this form. Include: keyboard navigation (tab order, Enter to submit), focus visibility, screen reader labels and error announcements, required field indicators, error message association with fields, color contrast for messages and buttons, reCAPTCHA accessibility if present.

**Output format:** Two sections with headers "Edge Cases" and "Accessibility". Under each, use a table with columns: Check ID, Check Description, How to Verify / Test Approach.
```

**Why this works:**
- Clearly separates edge cases vs accessibility.
- Gives concrete examples (whitespace, 0/1000 chars, keyboard, screen reader) so the AI doesn’t stay generic.
- Asks for a verification column so the output is actionable for test execution.

---

### Q1.4 – Bug report (Write)

**Bug to report:**  
"Submit button stays disabled when all required fields are valid if the user tabs through fields without using the mouse."

**Detailed answer (prompt):**

```
Act as a QA Engineer. I need a concise, professional bug report for the following issue:

**Observed behavior:** On our Contact page, the Submit button remains disabled even when all required fields (Full Name, Email, Subject, Message) are filled with valid data, but only when the user fills the form using keyboard tab navigation—clicking into fields with the mouse works and enables the button.

**Contact page context:** React frontend, fields include Full Name, Email, Subject (dropdown), Message (max 1000 chars), optional Phone; client-side validation; form posts to POST /api/contact.

**Required format:** Produce a bug report with these sections:
1. **Title** – Short, descriptive (e.g., "[Contact] Submit button stays disabled when form is filled via keyboard tab only")
2. **Steps to Reproduce** – Numbered steps
3. **Expected Result** – What should happen when all required fields are valid
4. **Actual Result** – What happens when tabbing through fields
5. **Environment** – Browser(s), OS, device type (if applicable)
6. **Severity** – Critical/High/Medium/Low with one-sentence justification
7. **Additional notes** – Any extra observations (e.g., which field was last focused)
```

**Why this works:**
- Gives full bug context (keyboard vs mouse) and page context so the AI doesn’t invent details.
- Requests a fixed structure (title, steps, expected, actual, environment, severity) so the report is consistent and ready for a tracker.

---

### Q1.5 – Test strategy (Concept + prompt)

**1. Extra context (one sentence):**  
I would give the AI context on project scope (e.g., single contact page vs full site), risk level (e.g., high visibility, customer-facing), timeline, and which testing types we care about (functional, regression, accessibility, cross-browser, performance if relevant) so the strategy is tailored and prioritised.

**2. Detailed prompt:**

```
Act as a Senior QA Engineer. Create a short test strategy for our Contact page.

**Context:**
- Single Contact page on a customer-facing marketing site. High visibility; form submissions go to support.
- Fields: Full Name, Email, Subject (dropdown), Message (max 1000 chars), optional Phone. Client-side validation, optional reCAPTCHA, POST /api/contact.
- We have 1–2 weeks for testing before release. Team uses manual testing and plans to add automation later.

**Deliverables:** Provide a brief test strategy that includes:
1. **Scope** – In scope (e.g., form behavior, validation, API, messages) and out of scope (if any).
2. **Risks** – Top 2–3 risks for this page and how testing will address them.
3. **Testing types** – Which types to apply (e.g., functional, UI/UX, accessibility, cross-browser) and priority.
4. **Approach** – High-level approach (e.g., requirements-based, risk-based) and any test data needs.
5. **Exit criteria** – When we can consider testing complete (e.g., all P1/P2 passed, no critical bugs).

Format as clear sections with bullet points. Keep total length to one page.
```

**Why this works:**
- Extra context (scope, risk, timeline, team) makes the strategy realistic.
- Asks for specific sections (scope, risks, types, approach, exit criteria) so the output is a usable strategy doc, not generic advice.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Generate one end-to-end automated test for our Contact page using the following stack:

**Tech stack:** Python 3.10+, pytest, Playwright (sync API). Use data-testid attributes for selectors where possible (e.g., data-testid="contact-name", "contact-email", "contact-subject", "contact-message", "contact-submit"). If the page doesn’t have data-testid, use id or aria-label; state your assumption.

**Contact page:** Full Name (required), Email (required), Subject (dropdown: General, Support, Sales, Other), Message (required, max 1000 chars), optional Phone. Submit via POST /api/contact; on success show a success message or redirect.

**Test scenario – Happy path:**
1. Navigate to the Contact page (base URL to be configurable, e.g. BASE_URL env or constant).
2. Fill Full Name, Email, Subject (e.g. "Support"), Message with valid data. Leave Phone empty.
3. Click Submit.
4. Assert success: either a visible success message (e.g. text containing "thank you" or "success") or a URL/redirect that indicates success. State which you assumed.

**Deliverables:** One pytest test function, with a clear test name (e.g. test_contact_form_submit_success). Include necessary imports and a short comment at the top describing the test and selector strategy. Use a fixture or config for the base URL so it can be changed for CI.
```

**Why this works:**
- Specifies language, framework, and selector strategy (data-testid preferred).
- Describes the exact flow and success criteria (message or redirect), so the generated test is deterministic and maintainable.

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Create a Page Object class for our Contact page using the following:

**Stack:** Python 3.10+, Selenium WebDriver (latest). Use explicit waits (WebDriverWait) for stability.

**Contact page structure:**
- Full Name: required text input
- Email: required email input
- Subject: dropdown/select (options: General, Support, Sales, Other)
- Message: required textarea, max 1000 chars
- Phone: optional text input
- Submit button

**Requirements:**
1. **Locators:** Define locators for each element. Prefer id, then data-testid, then CSS. Put locators as class attributes or in a small dict at the top of the class.
2. **Methods:**
   - `fill_name(self, value)`
   - `fill_email(self, value)`
   - `select_subject(self, option_text)`  # e.g. "Support"
   - `fill_message(self, value)`
   - `fill_phone(self, value)`  # optional
   - `submit(self)`  # click submit
   - `fill_form(self, name, email, subject, message, phone=None)`  # fill all and optionally submit (you choose: either submit in this method or keep it for fill-only; document your choice)
3. **Initialization:** Constructor accepts a WebDriver instance and optional base URL; provide a method or property to navigate to the contact page (e.g. `open()` or `navigate_to_contact()`).
4. Add a brief docstring for the class and each method. Assume the page is at path /contact relative to base URL.
```

**Why this works:**
- Framework and language are explicit; locator preference reduces flakiness.
- Methods map to user actions and one convenience method; navigation is clear so the generated code fits common automation patterns.

---

### Q2.3 – Prompt improvement (Improve)

**Original prompt:**  
`Write automated tests for the contact form using Selenium.`

**Detailed improved prompt:**

```
Act as an automation engineer. Write automated tests for our Contact page using this stack and structure:

**Tech:** Python 3.x, pytest, Selenium WebDriver. Use a Page Object for the Contact page (locators and methods for filling Full Name, Email, Subject dropdown, Message, optional Phone, and Submit).

**Contact page:** Full Name (required), Email (required), Subject (General/Support/Sales/Other), Message (required, max 1000 chars), Phone (optional). Client-side validation; success/error message after submit.

**Scenarios to automate:**
1. **Happy path:** Fill all required fields with valid data, submit, assert success message or success state.
2. **Validation – missing required:** Leave Full Name empty, fill others validly; submit; assert validation error (e.g. message or disabled submit / inline error).
3. **Validation – invalid email:** Enter invalid email format, valid others; submit; assert email validation error.
4. **Validation – message over limit:** Enter message > 1000 chars (or trigger limit); assert validation/error.

**Structure:** One test file; one Page Object class in the same file or a separate module (your choice). Each scenario = one pytest test function. Use explicit waits for elements. Make base URL configurable (e.g. pytest fixture or env). Include a short README or comment describing how to run the tests and required dependencies.
```

**Why this is better:**
- Adds language, framework, and Page Object.
- Lists concrete scenarios (happy path + three validation cases) and assertion focus.
- Asks for runnable structure (test file, fixtures, base URL) so the output is a small but complete suite.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):**

```
Act as an automation engineer. Generate API tests for our Contact form backend endpoint using Python and the `requests` library.

**Endpoint:** POST /api/contact  
**Base URL:** Assume configurable (e.g. from env or constant).  
**Request body (JSON):** Matches the contact form:
- fullName (string, required)
- email (string, required, valid email)
- subject (string, required, one of: "General", "Support", "Sales", "Other")
- message (string, required, max 1000 chars)
- phone (string, optional)

**Tests to implement:**
1. **Valid submission:** Send all required fields + optional phone. Assert status code 200 (or 201). Assert response body indicates success (e.g. `{"success": true}` or `{"message": "..."}`); describe the expected shape in a comment if our API spec is not final.
2. **Missing required field:** Omit `fullName`. Assert status 400 (or 422). Assert response contains error detail (e.g. field name or error message).
3. **Invalid email:** Send invalid email format (e.g. "notanemail"). Assert status 400/422 and error related to email.
4. **Message over limit:** Send message longer than 1000 characters. Assert status 400/422 and error related to message length.

Use pytest. Structure: one test file, one test function per case. Use a fixture or constant for base URL and a helper to build the valid payload (then modify for negative cases). Include a brief comment at the top listing the endpoint and request/response assumptions.
```

**Why this works:**
- Defines request body and expected status codes so the AI generates accurate tests.
- Includes one positive and three negative cases; asks for a reusable valid payload and clear assertions.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**1. CI consideration (one sentence):**  
I would ask the AI to consider that tests must run in a headless, non-interactive environment (no browser UI), with no hardcoded URLs (use config/env for base URL), and with explicit waits or retries for stability so the suite is reliable in CI.

**2. Detailed prompt:**

```
Act as an automation engineer. Generate a small CI-friendly test suite for our Contact page (happy path + one validation error scenario).

**CI requirements:**
- Tests must run headless (no visible browser). Use Playwright or Selenium in headless mode; specify how to set this (e.g. env var or pytest option).
- No hardcoded URLs: base URL (e.g. app under test) must come from environment variable (e.g. BASE_URL) or pytest config; document the variable name.
- Use explicit waits or built-in retries to avoid flakiness (e.g. Playwright auto-wait or WebDriverWait). Avoid fixed sleep() where possible.
- Output: either console (pytest default) or a simple report path (e.g. pytest --html or JUnit XML) so CI can capture results; add one line in comments or README on how to run for CI.

**Contact page:** Full Name, Email, Subject (dropdown), Message (max 1000 chars), optional Phone; submit to POST /api/contact; success/error message on page.

**Deliverables:** Up to 2 tests: (1) valid form submit and assert success, (2) submit with empty required field and assert validation error. One Page Object or inline locators; Python, pytest, and either Playwright or Selenium. Include a short comment or README section: "Running in CI" with the command and required env vars.
```

**Why this works:**
- Bakes CI constraints (headless, configurable URL, waits) into the prompt so the generated suite is CI-ready and maintainable.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):**

```
Act as a backend developer. Implement the server-side handler for our Contact form submission.

**Tech stack:** Node.js with Express (or Python with Flask/FastAPI—choose one and state it). Use a validation library (e.g. express-validator or Joi for Node; pydantic or similar for Python).

**Endpoint:** POST /api/contact

**Request body (JSON):**
- fullName: string, required, trim, max 200 chars
- email: string, required, valid email format
- subject: string, required, must be one of "General", "Support", "Sales", "Other"
- message: string, required, max 1000 chars, strip whitespace
- phone: string, optional, if present max 50 chars

**Validation rules:** Enforce the above. Return validation errors in a consistent shape (e.g. { "errors": [{ "field": "email", "message": "Invalid email" }] }).

**Responses:**
- 200 (or 201): Success. Body e.g. { "success": true, "message": "Thank you, we have received your message." }. (Do not implement actual email sending; add a TODO or stub so we can plug in the email service later.)
- 400: Validation failed. Body: list or object of field-level errors as above.

**Deliverables:** One route/handler file with: (1) validation logic, (2) success and error response handling, (3) no actual email sending—stub or TODO. Add a short comment describing the contract (request/response) at the top.
```

**Why this works:**
- Tech stack and validation library are specified; request/response contract is explicit so the handler matches the frontend and is testable.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):**

```
Act as a security-conscious developer. For a Contact form (Full Name, Email, Subject, Message, optional Phone) with client-side validation and a REST API POST /api/contact, list validation and security measures we should implement.

**Scope:** Both client (e.g. React) and server (e.g. Node/Express or Python). Include:
- Input validation (required fields, formats, length limits)
- XSS prevention (how we sanitize or escape output)
- CSRF protection (e.g. tokens, same-site cookies)
- Rate limiting (why and how for this endpoint)
- Any other relevant measures (e.g. SQL injection if using raw queries, logging, PII handling)

**Output format:** A markdown table with columns: Category, Location (Client/Server/Both), Measure, Brief Recommendation (1–2 sentences). Group by category. Keep each recommendation actionable (what to do, not just "validate input").
```

**Why this works:**
- Asks for both client and server and for a clear table so the output can be used as a checklist for implementation and review.

---

### Q3.3 – Prompt improvement (Improve)

**Original prompt:**  
`Add validation to the contact form.`

**Detailed improved prompt:**

```
We have a Contact form (React) and a backend POST /api/contact (Node/Express). Add validation in both places:

**Client (React):**
- Required: Full Name, Email, Subject (dropdown), Message. Optional: Phone.
- Email: valid email format (e.g. regex or HTML5 + custom).
- Message: max 1000 characters; show remaining count or error when over.
- Show inline error messages per field on blur or on submit. Disable submit until required fields are valid (or enable and show errors on submit—choose one and state it). No form submit to API until client validation passes.

**Server (Express):**
- Same rules: fullName (required, max 200), email (required, valid format), subject (required, enum: General, Support, Sales, Other), message (required, max 1000), phone (optional, max 50).
- On validation failure return 400 with body e.g. { "errors": [{ "field": "email", "message": "Invalid email format" }] }.
- Sanitize/escape inputs before storing or sending (e.g. email) to prevent injection. Do not trust client-only validation.

**Deliverables:** (1) List the exact validation rules and error messages you will use for each field. (2) For server: show the validation middleware or function and the error response format. (3) For client: describe where validation runs (onChange, onBlur, onSubmit) and how errors are displayed. If you generate code, use TypeScript for types where applicable.
```

**Why this is better:**
- Specifies client vs server, each field’s rules, and response format so the result is implementable without guesswork.

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):**

```
I will paste our current contact form backend handler (POST /api/contact) in the next message. Please refactor it for readability and maintainability with these constraints:

**Preserve:**
- Exact API contract: request body fields (fullName, email, subject, message, phone), validation rules (required, formats, lengths), and response formats (200 success body, 400 validation error body). No change in behavior or status codes.
- Existing dependencies/framework (e.g. Express/Flask) unless you suggest a minimal, justified change.

**Improve:**
- Naming: clear names for variables, functions, and validation rules (e.g. contactSchema, validateContactRequest).
- Structure: separate validation logic from "business" logic (e.g. validate → then send email or queue). One function per concern where possible.
- Readability: short functions, clear flow, comments only where logic is non-obvious. Extract magic numbers (e.g. max message length 1000) into named constants.
- Error handling: consistent validation error shape; avoid deep nesting where possible.

**Do not:** Change the API contract, add new features (e.g. rate limiting), or switch to a different framework without asking. Output the refactored code with a short summary of changes at the top.
```

**Why this works:**
- Makes "preserve" vs "improve" explicit so the refactor doesn’t change behavior or contract.
- Calls out naming, structure, constants, and error shape so the AI produces a cleaner, maintainable version.

---

### Q3.5 – API contract (Concept + prompt)

**1. Why define API contract (one sentence):**  
Defining the request and response shape removes ambiguity so the AI generates code that matches the frontend and other consumers, avoids wrong status codes or field names, and makes the handler easier to test and document.

**2. Detailed prompt:**

```
Act as a backend developer. Implement the POST /api/contact handler with the following exact contract.

**Request (JSON body):**
- fullName (string, required, max 200)
- email (string, required, valid email)
- subject (string, required, enum: "General", "Support", "Sales", "Other")
- message (string, required, max 1000 chars)
- phone (string, optional, max 50)

**Success response:** HTTP 200. Body: `{ "success": true, "message": "Thank you for your message." }`

**Validation error response:** HTTP 400. Body: `{ "success": false, "errors": [ { "field": "<fieldName>", "message": "<human-readable message>" } ] }`  
Example: missing email → `{ "success": false, "errors": [ { "field": "email", "message": "Email is required." } ] }`

**Tech:** [Choose one: Node/Express with express-validator, or Python/Flask with pydantic.] Validate all fields per the contract; return only the above response shapes. Do not implement email sending; add a TODO or stub. Add a 1–2 line comment at the top repeating this contract so future readers see it in code.
```

**Why this works:**
- Full request and response examples (including error format) lock the contract so the generated handler is consistent and integrable.

---

## Summary

| Path        | Question | Focus of detailed answer |
|------------|-----------|----------------------------|
| QA         | Q1.1      | Role, full page context, scenario types, table format |
| QA         | Q1.2      | Fields, validation, behavior, output structure |
| QA         | Q1.3      | Edge cases + accessibility, verification column |
| QA         | Q1.4      | Bug context, fixed report sections |
| QA         | Q1.5      | Scope/risk/timeline context, strategy sections |
| Automation | Q2.1      | Stack, selectors, success assertion, base URL config |
| Automation | Q2.2      | Locators, methods, navigation, docstrings |
| Automation | Q2.3      | Scenarios, Page Object, structure, base URL |
| Automation | Q2.4      | Request shape, positive + negative cases |
| Automation | Q2.5      | Headless, no hardcoded URL, waits, CI run instructions |
| Dev        | Q3.1      | Stack, validation rules, response contract, stub email |
| Dev        | Q3.2      | Client + server, table, actionable recommendations |
| Dev        | Q3.3      | Client vs server, per-field rules, response format |
| Dev        | Q3.4      | Preserve contract, improve structure and naming |
| Dev        | Q3.5      | Contract in prompt, request/response examples |

Use these answers to grade submissions, to compare with your own prompts, or to teach strong prompt patterns (specificity, context, format, and constraints).
