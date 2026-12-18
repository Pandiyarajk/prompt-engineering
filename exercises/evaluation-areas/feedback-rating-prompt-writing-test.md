# Prompt Writing Test: Feedback / Rating

## Overview

This assessment evaluates prompt engineering skills using a **Feedback / Rating** feature as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a Feedback form with:
- **Rating:** Star rating 1–5 (required) or thumbs up/down (state your assumption)
- **Comment:** Optional text (max 500 characters)
- **Behavior:** Client-side validation; on submit show thank-you message; POST `/api/feedback` with body e.g. `{ "rating": 1-5, "comment": "..." }`
- **Tech:** React frontend, REST API POST `/api/feedback`, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the feedback/rating flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the feedback/rating feature (submit with rating only, rating + comment, boundary rating values, comment max length). Include positive, negative, and boundary scenarios. Specify output format and mention rating and comment rules.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:** `Make test cases for the feedback form.`

**Task:** Rewrite so it is specific, includes context (rating 1–5, optional comment max 500), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks for the feedback form (e.g., rating boundaries, comment length, keyboard/screen reader for stars). Specify how you want the answer structured.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "Submitting with only a comment (no star selected) returns 200 and stores feedback with rating null or 0." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:** (1) In one sentence, what extra context you would give the AI when asking for a test strategy for the feedback feature (e.g., rating required, analytics)? (2) Write a short prompt that asks for a test strategy and includes that context.

**Your answer:** Extra context: / Your prompt:
```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test for the feedback form: select a rating (e.g., 4 stars), optionally fill comment, submit, assert thank-you message or success. Specify language, framework, and selectors (e.g., how to select star rating).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object for the feedback form (rating control—stars or thumbs—and comment textarea, submit button). Include tool/framework, language, locators, and methods (e.g., select_rating(n), fill_comment(text), submit()).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:** `Write automated tests for the feedback form using Selenium.`

**Task:** Improve by adding technology/language, which scenarios to automate (rating only, rating + comment, validation—e.g., no rating), and desired structure (e.g., Page Object). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Feedback submits via POST `/api/feedback` (body: rating 1–5, optional comment). Write a prompt that asks an AI to generate an API test that: sends valid payload (rating and optional comment), asserts 200 and success; includes at least one negative case (e.g., rating out of range, missing rating). Specify language and library.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:** (1) In one sentence, what is one thing you would ask the AI to consider when generating feedback automation for CI (e.g., idempotency, no side effects)? (2) Write a short prompt that asks for a CI-friendly feedback test and includes that consideration.

**Your answer:** CI consideration: / Your prompt:
```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the feedback handler for POST `/api/feedback`. Include tech stack, validation (rating required, 1–5 range; comment optional, max 500 chars), and response (200 success, 400 validation). Stub or TODO for storing feedback (e.g., analytics or DB).

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the feedback feature (client and server): rating range, comment length, XSS in comment, rate limiting. Request a structured answer (e.g., table) with category and short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:** `Add validation to the feedback form.`

**Task:** Rewrite so it is clear and actionable: which part (client/server/both), which fields and rules (rating required 1–5, comment max 500), and desired behavior (error messages, HTTP status). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing feedback handler for readability and maintainability. Specify what you want preserved (API contract, validation) and what you want improved (naming, separation of validation and storage). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:** (1) In one sentence, why is it useful to define the API contract for POST `/api/feedback` when prompting for backend code? (2) Write a short prompt that asks for the handler and explicitly describes the request body and response format (success, validation error) you want.

**Your answer:** Why define API contract: / Your prompt:
```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; rating, comment, or API. |
| **Context**          | Feedback/rating flow details included. |
| **Output format**    | Requested format stated. |
| **Role/constraints** | Role or constraints when relevant. |
| **Reusability**      | Prompt reusable for similar feedback forms. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include rating 1–5, optional comment max 500, table format.
- **Q1.2:** Add rating and comment rules, output structure.
- **Q2.1:** How to select rating (stars), success message.
- **Q2.4:** Request body and negative case (missing/invalid rating).
- **Q3.1:** Rating range, comment max, 200/400, stub storage.
- **Q3.5:** Contract for request/response and validation.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
