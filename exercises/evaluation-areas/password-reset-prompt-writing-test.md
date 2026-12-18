# Prompt Writing Test: Password Reset

## Overview

This assessment evaluates prompt engineering skills using a **Password Reset** flow (forgot password + reset) as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a two-step password reset flow:
- **Step 1 – Forgot password:** Email input (required), Submit; system sends email with reset link (or code); POST `/api/auth/forgot-password` with body `{ "email": "..." }`; response 200 with generic message (e.g., "If an account exists, we've sent a link").
- **Step 2 – Reset password:** User opens link (token in URL or body); form: New password (required), Confirm new password (required); Submit; POST `/api/auth/reset-password` with body `{ "token": "...", "newPassword": "...", "confirmPassword": "..." }`; success message or redirect to login; token is one-time use and expires (e.g., 1 hour).
- **Tech:** React frontend, REST APIs as above, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the password reset flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the password reset flow (forgot-password step and reset-password step). Include positive, negative, and boundary scenarios (e.g., valid flow, invalid/expired token, password mismatch). Specify output format and mention both steps and APIs.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:** `Make test cases for the forgot password flow.`

**Task:** Rewrite so it is specific, includes context (two steps, token, expiry, password match), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks for the password reset flow (e.g., expired token, reused token, invalid email, keyboard/screen reader). Specify how you want the answer structured.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "Using the reset link a second time (after already resetting password) still allows changing the password instead of showing 'Link expired or already used'." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:** (1) In one sentence, what extra context you would give the AI when asking for a test strategy for the password reset flow (e.g., token security, expiry)? (2) Write a short prompt that asks for a test strategy and includes that context.

**Your answer:** Extra context: / Your prompt:
```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test for the forgot-password step: enter email, submit, assert success message (generic). Specify language, framework, and selectors. Optionally extend to reset step if token can be obtained (e.g., from test email or API); document assumption.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create Page Object(s) for (1) Forgot password page (email input, submit) and (2) Reset password page (new password, confirm password, submit). Include tool/framework, language, locators, and methods. Document how token is obtained for reset page if needed (e.g., URL with token).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:** `Write automated tests for the password reset using Selenium.`

**Task:** Improve by adding technology/language, which scenarios to automate (forgot step, reset step with valid/expired token, validation errors), and desired structure (e.g., Page Objects per step). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Write a prompt that asks an AI to generate API tests for POST `/api/auth/forgot-password` (email in body; assert 200 and message) and POST `/api/auth/reset-password` (token, newPassword, confirmPassword; assert 200 on success, 400 for validation, 400/401 for invalid or expired token). Specify language and library. Document how to obtain a valid token for the reset test (e.g., test helper or fixture).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:** (1) In one sentence, what is one thing you would ask the AI to consider when generating password-reset automation for CI (e.g., token generation, no real email)? (2) Write a short prompt that asks for a CI-friendly test (e.g., API-only for both steps if token can be generated) and includes that consideration.

**Your answer:** CI consideration: / Your prompt:
```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the server-side handler for POST `/api/auth/reset-password` (token, newPassword, confirmPassword). Include tech stack, validation (token valid and not expired, password strength, match), and response (200 success, 400 validation or invalid/expired token). Stub token verification and password update; assume token is passed in body or URL. Do not implement email sending for forgot-password; stub or TODO.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the password reset flow (forgot and reset steps): token generation/validation, expiry, one-time use, rate limiting, generic messages (no email enumeration), password handling. Request a structured answer (e.g., table) with category and short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:** `Add validation to the reset password form.`

**Task:** Rewrite so it is clear and actionable: which part (client/server/both), which fields and rules (token, new password strength, match), and desired behavior (error messages, HTTP status for invalid/expired token). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing reset-password handler for readability and maintainability. Specify what you want preserved (API contract, token validation, one-time use) and what you want improved (naming, separation of token check vs password update). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:** (1) In one sentence, why is it useful to define the API contract for forgot-password and reset-password when prompting for backend code? (2) Write a short prompt that asks for the reset-password handler and explicitly describes the request body and response format (success, invalid/expired token) you want.

**Your answer:** Why define API contract: / Your prompt:
```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; two steps, token, expiry, or APIs. |
| **Context**          | Password reset flow details included. |
| **Output format**    | Requested format stated. |
| **Role/constraints** | Role or constraints when relevant. |
| **Reusability**      | Prompt reusable for similar reset flows. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include both steps, token, expiry, password match, table format.
- **Q1.2:** Add two steps, token behavior, output structure.
- **Q2.1:** Specify success message; document token assumption for reset step.
- **Q2.4:** Request bodies and invalid/expired token cases; token fixture.
- **Q3.1:** Token validation, expiry, one-time use, 200/400.
- **Q3.5:** Contract for reset-password request/response and error cases.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
