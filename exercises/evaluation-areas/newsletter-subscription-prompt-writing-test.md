# Prompt Writing Test: Newsletter / Subscription

## Overview

This assessment evaluates prompt engineering skills using a **Newsletter / Subscription** feature as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a Newsletter sign-up with:
- **Fields:** Email (required), Consent checkbox (e.g., "I agree to receive marketing emails") (required)
- **Optional:** Frequency dropdown (Daily digest, Weekly, Monthly) or similar
- **Behavior:** Client-side validation; duplicate email may return friendly message (e.g., "Already subscribed"); on success show confirmation; POST `/api/subscribe`; double opt-in (optional: confirmation email with link to confirm)
- **Tech:** React frontend, REST API POST `/api/subscribe`, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the subscription flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the newsletter subscription (valid sign-up, duplicate email, consent unchecked, invalid email). Include positive, negative, and boundary scenarios. Specify output format and mention fields and API.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:** `Make test cases for the newsletter form.`

**Task:** Rewrite so it is specific, includes context (email, consent, optional frequency, duplicate handling), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks for the newsletter sign-up (e.g., duplicate email, consent required, keyboard/screen reader). Specify how you want the answer structured.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "Submitting without checking the consent checkbox still returns 200 and adds the email to the list." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:** (1) In one sentence, what extra context you would give the AI when asking for a test strategy for the newsletter subscription (e.g., consent, duplicate, double opt-in)? (2) Write a short prompt that asks for a test strategy and includes that context.

**Your answer:** Extra context: / Your prompt:
```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test for the newsletter sign-up: enter email (e.g., unique per run), check consent, submit, assert success or confirmation message. Specify language, framework, and selectors strategy.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object for the newsletter form (email input, consent checkbox, optional frequency dropdown, submit button). Include tool/framework, language, locators, and methods (e.g., fill_email, check_consent, submit).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:** `Write automated tests for the newsletter form using Selenium.`

**Task:** Improve by adding technology/language, which scenarios to automate (happy path, validation errors, duplicate email), and desired structure (e.g., Page Object). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Subscription submits via POST `/api/subscribe` (body: email, consentAccepted, optional frequency). Write a prompt that asks an AI to generate an API test that: sends valid payload, asserts 200 and success message; includes at least one negative case (e.g., consent false, duplicate email). Specify language and library.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:** (1) In one sentence, what is one thing you would ask the AI to consider when generating newsletter subscription automation for CI (e.g., unique email per run)? (2) Write a short prompt that asks for a CI-friendly subscription test and includes that consideration.

**Your answer:** CI consideration: / Your prompt:
```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the subscription handler for POST `/api/subscribe`. Include tech stack, validation (email required and format, consent required and true), and response (200 success, 400 validation, optional 409 or 200 with message for duplicate). Stub or TODO for storing subscription and sending confirmation email.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the newsletter subscription (client and server): input validation, consent storage, duplicate handling, rate limiting, idempotency. Request a structured answer (e.g., table) with category and short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:** `Add validation to the newsletter form.`

**Task:** Rewrite so it is clear and actionable: which part (client/server/both), which fields and rules (email, consent required), and desired behavior (error messages, HTTP status). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing subscription handler for readability and maintainability. Specify what you want preserved (API contract, consent and duplicate handling) and what you want improved (naming, separation of validation and storage). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:** (1) In one sentence, why is it useful to define the API contract for POST `/api/subscribe` when prompting for backend code? (2) Write a short prompt that asks for the handler and explicitly describes the request body and response format (success, validation error, duplicate) you want.

**Your answer:** Why define API contract: / Your prompt:
```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; email, consent, duplicate, or API. |
| **Context**          | Subscription flow details included. |
| **Output format**    | Requested format stated. |
| **Role/constraints** | Role or constraints when relevant. |
| **Reusability**      | Prompt reusable for similar sign-up flows. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include email, consent, optional frequency, duplicate, table format.
- **Q1.2:** Add fields, consent required, output structure.
- **Q2.1:** Unique email strategy and success message.
- **Q2.4:** Request body and negative cases (consent, duplicate).
- **Q3.1:** Validation (consent true), 200/400, duplicate handling, stub storage.
- **Q3.5:** Contract for success, validation, and duplicate response.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
