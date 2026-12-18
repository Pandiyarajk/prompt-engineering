# Prompt Writing Test: Login / Authentication

## Overview

This assessment evaluates prompt engineering skills using a **Login / Authentication** flow as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a Login page with:
- **Fields:** Email (required), Password (required), "Remember me" checkbox (optional)
- **Links:** "Forgot password" link to password-reset flow
- **Behavior:** Client-side validation; account lockout after 5 failed attempts (e.g., 15-minute lockout); on success, JWT or session cookie issued and user redirected to dashboard
- **Tech:** React frontend, REST API POST `/api/auth/login`, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the login flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the login page.

**Requirements:**
- Include at least positive, negative, and boundary scenarios (e.g., valid login, invalid credentials, lockout, remember me).
- Specify the output format (e.g., table with steps and expected results).
- Mention the login page fields and behavior from the scenario.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:**
```
Make test cases for the login form.
```

**Task:** Rewrite this prompt so it is specific, includes context about the login page (email, password, remember me, lockout), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks specifically for the login page (e.g., validation, keyboard navigation, password visibility toggle, screen reader labels, lockout messaging). Specify how you want the answer structured (e.g., two sections or a table).

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "After 5 failed login attempts the user is locked out but the error message still says 'Invalid email or password' instead of 'Account temporarily locked'." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:**
1. In one sentence, what extra context you would give the AI when asking for a *test strategy* for the login page (e.g., security focus, lockout, session handling)?
2. Write a short prompt that asks for a test strategy for the login page and includes that context.

**Your answer:**
- Extra context:
- Your prompt:

```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test (e.g., Selenium/Playwright + pytest) for the login page. The test should:
- Enter valid email and password.
- Submit the form.
- Assert success (e.g., redirect to dashboard or presence of user menu).

Specify language, framework, and selectors strategy (e.g., id, data-testid) in your prompt.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object class for the login page. Include:
- The tool/framework (e.g., Selenium, Playwright).
- Language (e.g., Python, JavaScript).
- Locators for email, password, remember me, submit button, and forgot password link.
- Methods to fill credentials and submit.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:**
```
Write automated tests for the login form using Selenium.
```

**Task:** Improve this prompt by adding: technology/language, which scenarios to automate (e.g., happy path, invalid credentials, lockout), and desired structure (e.g., one test per scenario, use of Page Object). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Login submits via POST `/api/auth/login`. Write a prompt that asks an AI to generate an API test (e.g., with `requests` or similar) that:
- Sends a valid JSON body (email, password, optionally rememberMe).
- Asserts status code and response (e.g., 200 with token or session indicator).
- Includes at least one negative case (e.g., wrong password, missing field).

Specify language and library in your prompt.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:**
1. In one sentence, what is one thing you would ask the AI to consider when generating login automation that will run in CI (e.g., test credentials, headless, no real user accounts)?
2. Write a short prompt that asks for a CI-friendly login test (or small suite) and includes that consideration.

**Your answer:**
- CI consideration:
- Your prompt:

```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the login form component (e.g., React) or the server-side handler (e.g., Node/Express or Python) for POST `/api/auth/login`. Include:
- Tech stack and key libraries.
- Validation rules (required email and password, email format).
- Response: success (e.g., 200 + JWT or session) and error (e.g., 401 for invalid credentials, 429 for lockout).

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the login flow (client and server). Request a structured answer (e.g., table) with category (e.g., input validation, rate limiting, lockout, password hashing, session/JWT) and a short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:**
```
Add validation to the login form.
```

**Task:** Rewrite this so it is clear and actionable: which part (client/server/both), which fields and rules, and desired behavior (e.g., error messages, HTTP status codes for invalid vs lockout). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing login handler (or component) for readability and maintainability. Specify what you want preserved (e.g., behavior, API contract, lockout logic) and what you want improved (e.g., naming, separation of validation and token issuance). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:**
1. In one sentence, why is it useful to define the API contract (request/response shape) when prompting for login backend code?
2. Write a short prompt that asks for the backend handler for POST `/api/auth/login` and explicitly describes the request body and response format (success and error) you want.

**Your answer:**
- Why define API contract:
- Your prompt:

```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; concrete fields, behavior (e.g., lockout), or tech mentioned. |
| **Context**          | Login flow details included; no vague "the form" only. |
| **Output format**    | Requested format stated (table, code, list, structure). |
| **Role/constraints** | Role (e.g., QA, automation, dev) or constraints (e.g., framework, language) when relevant. |
| **Reusability**      | Prompt could be reused with minimal changes for similar auth flows. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include role, login fields (email, password, remember me), lockout, and table format.
- **Q1.2:** Add fields, lockout behavior, and output structure.
- **Q2.1:** Specify language, framework, and success criterion (redirect or token).
- **Q2.4:** Specify request body shape and at least one negative case (invalid credentials or lockout).
- **Q3.1:** Specify stack and validation/response behavior (401, 429).
- **Q3.5:** Contract definition ensures consistent request/response and error handling.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
