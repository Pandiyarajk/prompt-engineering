# Prompt Writing Test: User Registration

## Overview

This assessment evaluates prompt engineering skills using a **User Registration** flow as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a Registration (sign-up) page with:
- **Fields:** Email (required), Password (required), Confirm Password (required), Full Name (required), Phone (optional)
- **Checkbox:** "I agree to the Terms and Conditions" (required)
- **Behavior:** Client-side validation (password strength, match); duplicate email returns clear error; after submit, email verification sent (link or code); POST `/api/register`
- **Tech:** React frontend, REST API POST `/api/register`, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the registration flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the registration page.

**Requirements:**
- Include at least positive, negative, and boundary scenarios (e.g., valid sign-up, duplicate email, password mismatch, terms not checked, verification flow).
- Specify the output format (e.g., table with steps and expected results).
- Mention the registration page fields and behavior from the scenario.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:**
```
Make test cases for the sign-up form.
```

**Task:** Rewrite this prompt so it is specific, includes context about the registration page (fields, password match, terms, verification), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks specifically for the registration page (e.g., password visibility, match validation, terms checkbox, keyboard/screen reader). Specify how you want the answer structured (e.g., two sections or a table).

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "Submitting with an already registered email returns a 500 error and generic 'Something went wrong' instead of a 409 Conflict and message 'Email already registered'." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:**
1. In one sentence, what extra context you would give the AI when asking for a *test strategy* for the registration page (e.g., duplicate email, verification flow, data privacy)?
2. Write a short prompt that asks for a test strategy for the registration page and includes that context.

**Your answer:**
- Extra context:
- Your prompt:

```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test for the registration page. The test should:
- Fill all required fields with valid data (use unique email, e.g., timestamp or random).
- Submit the form.
- Assert success (e.g., verification message or redirect).

Specify language, framework, and selectors strategy in your prompt.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object class for the registration page. Include: tool/framework, language, locators for all fields and submit button, and methods to fill the form and submit.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:**
```
Write automated tests for the registration form using Selenium.
```

**Task:** Improve this prompt by adding: technology/language, which scenarios to automate (e.g., happy path, validation errors, duplicate email), and desired structure (e.g., one test per scenario, Page Object). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Registration submits via POST `/api/register`. Write a prompt that asks an AI to generate an API test that:
- Sends a valid JSON body (email, password, confirmPassword, fullName, terms accepted, optional phone).
- Asserts status code and response (e.g., 201 or 200 with success message).
- Includes at least one negative case (e.g., duplicate email, password mismatch, missing terms).

Specify language and library in your prompt.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:**
1. In one sentence, what is one thing you would ask the AI to consider when generating registration automation for CI (e.g., unique emails per run, cleanup, or test data)?
2. Write a short prompt that asks for a CI-friendly registration test (or small suite) and includes that consideration.

**Your answer:**
- CI consideration:
- Your prompt:

```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the registration form component (React) or the server-side handler for POST `/api/register`. Include: tech stack, validation rules (email, password strength, match, terms), and response (success e.g., 201, validation error 400, duplicate email 409). Do not implement actual email sending; stub or TODO.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the registration flow (client and server). Request a structured answer (e.g., table) with category (e.g., input validation, password hashing, duplicate check, XSS, consent) and a short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:**
```
Add validation to the registration form.
```

**Task:** Rewrite this so it is clear and actionable: which part (client/server/both), which fields and rules (password strength, match, terms), and desired behavior (error messages, HTTP status codes). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing registration handler for readability and maintainability. Specify what you want preserved (API contract, validation rules, duplicate-email handling) and what you want improved (naming, separation of validation and user creation). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:**
1. In one sentence, why is it useful to define the API contract when prompting for registration backend code?
2. Write a short prompt that asks for the backend handler for POST `/api/register` and explicitly describes the request body and response format (success, validation error, duplicate email) you want.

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
| **Specificity**      | Clear task; concrete fields, password/terms/verification behavior. |
| **Context**          | Registration flow details included. |
| **Output format**    | Requested format stated (table, code, list). |
| **Role/constraints** | Role or constraints (framework, language) when relevant. |
| **Reusability**      | Prompt reusable for similar sign-up flows. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include role, registration fields, password match, terms, duplicate email, and table format.
- **Q1.2:** Add fields, validation rules, verification, and output structure.
- **Q2.1:** Specify unique email strategy and success criterion.
- **Q2.4:** Request body shape and negative cases (duplicate, mismatch, terms).
- **Q3.1:** Stack, validation, 201/400/409 and stub for email verification.
- **Q3.5:** Contract ensures consistent request/response and 409 for duplicate.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
