# Prompt Writing Test: Contact Page

## Overview

This assessment evaluates prompt engineering skills using a **Contact Page** as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a Contact page with:
- **Fields:** Full Name (required), Email (required), Subject (dropdown: General, Support, Sales, Other), Message (required, max 1000 chars), optional Phone
- **Behavior:** Client-side validation, optional reCAPTCHA, success/error messages, email sent to support
- **Tech:** React frontend, REST API POST `/api/contact`, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|------------|---------------------------|----------------|
| QA         | QA path only             | 25–35 min      |
| Automation | Automation path only     | 25–35 min      |
| Dev        | Dev path only            | 25–35 min      |
| Full       | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the contact page.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the contact page.

**Requirements:**
- Include at least positive, negative, and boundary scenarios.
- Specify the output format (e.g., table with steps and expected results).
- Mention the contact page fields and behavior from the scenario.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:**
```
Make test cases for the contact form.
```

**Task:** Rewrite this prompt so it is specific, includes context about the contact page, and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks specifically for the contact page (e.g., validation, keyboard/screen reader, empty/whitespace inputs, long inputs). Specify how you want the answer structured (e.g., two lists or a table).

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: “Submit button stays disabled when all required fields are valid if the user tabs through fields without using the mouse.” Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:**
1. In one sentence, what extra context you would give the AI when asking for a *test strategy* for the contact page (e.g., risk, scope, types of testing)?
2. Write a short prompt that asks for a test strategy for the contact page and includes that context.

**Your answer:**
- Extra context:
- Your prompt:

```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test (e.g., Selenium/Playwright + pytest or your chosen stack) for the contact page. The test should:
- Fill all required fields with valid data.
- Submit the form.
- Assert success (e.g., success message or redirect).

Specify language, framework, and selectors strategy (e.g., id, data-testid) in your prompt.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object class for the contact page. Include:
- The tool/framework (e.g., Selenium, Playwright).
- Language (e.g., Python, JavaScript).
- Locators for the fields and submit button.
- Methods to fill the form and submit.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:**
```
Write automated tests for the contact form using Selenium.
```

**Task:** Improve this prompt by adding: technology/language, which scenarios to automate (e.g., happy path, validation errors), and desired structure (e.g., one test per scenario, use of Page Object). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** The contact form submits via POST `/api/contact`. Write a prompt that asks an AI to generate an API test (e.g., with `requests` or similar) that:
- Sends a valid JSON body (matching the form).
- Asserts status code and response body or message.
- Includes at least one negative case (e.g., missing required field).

Specify language and library in your prompt.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:**
1. In one sentence, what is one thing you would ask the AI to consider when generating automation that will run in CI (e.g., headless, no hardcoded URLs, retries)?
2. Write a short prompt that asks for a CI-friendly contact page test (or a small suite) and includes that consideration.

**Your answer:**
- CI consideration:
- Your prompt:

```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the contact form component (e.g., React) or the server-side handler (e.g., Node/Express or Python) that receives the POST. Include:
- Tech stack and key libraries.
- Validation rules (required fields, email format, message max length).
- Response: success (e.g., 200 + message) and validation error (e.g., 400 + error details).

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the contact form (client and server). Request a structured answer (e.g., bullet list or table) with category (e.g., input validation, XSS, CSRF, rate limiting) and a short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:**
```
Add validation to the contact form.
```

**Task:** Rewrite this so it is clear and actionable: which part (client/server/both), which fields and rules, and desired behavior (e.g., error messages, HTTP status codes). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing contact form handler (or component) for readability and maintainability. Specify what you want preserved (e.g., behavior, API contract) and what you want improved (e.g., naming, separation of validation and sending email). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:**
1. In one sentence, why is it useful to define the API contract (e.g., request/response shape) when prompting for contact-form backend code?
2. Write a short prompt that asks for the backend handler for POST `/api/contact` and explicitly describes the request body and response format (status + body) you want.

**Your answer:**
- Why define API contract:
- Your prompt:

```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

Use this to self-assess or to grade submissions.

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; concrete fields, behavior, or tech mentioned. |
| **Context**          | Contact page (or API) details included; no vague “the form” only. |
| **Output format**    | Requested format stated (table, code, list, structure). |
| **Role/constraints** | Role (e.g., QA, automation, dev) or constraints (e.g., framework, language) when relevant. |
| **Reusability**      | Prompt could be reused with minimal changes for similar pages. |

**Scoring suggestion (per question):**
- **2 – Strong:** Specific, good context, clear format/constraints, directly tied to contact page.
- **1 – Adequate:** Correct idea but missing one of: specificity, context, or format.
- **0 – Weak:** Vague, no contact-page context, or no output format.

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Should include role (e.g., QA), contact page fields, types of scenarios, and table format.
- **Q1.2:** Should add fields (name, email, subject, message), validation rules, and output structure.
- **Q2.1:** Should specify language, framework, and success criterion (message or redirect).
- **Q2.4:** Should specify request body shape and at least one negative case.
- **Q3.1:** Should specify stack and validation/response behavior.
- **Q3.5:** Contract definition reduces ambiguity and ensures consistent request/response handling.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
