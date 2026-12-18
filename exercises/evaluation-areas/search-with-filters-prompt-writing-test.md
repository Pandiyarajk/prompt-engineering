# Prompt Writing Test: Search (with Filters)

## Overview

This assessment evaluates prompt engineering skills using a **Search with Filters** feature as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a Search feature with:
- **Search box:** Free-text query (required to trigger search; max 200 chars)
- **Filters:** Category (dropdown: All, Electronics, Books, Clothing), Date range (from/to optional), Sort (Relevance, Newest, Price low–high)
- **Behavior:** Results list with pagination (e.g., 10 per page); empty query or no results shows appropriate message; GET `/api/search?q=...&category=...&from=...&to=...&sort=...&page=...`
- **Tech:** React frontend, REST API GET with query params, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the search and filters flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the search feature (query, filters, results, pagination).

**Requirements:** Include at least positive, negative, and boundary scenarios. Specify the output format. Mention search box, filters, and API behavior from the scenario.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:** `Make test cases for the search page.`

**Task:** Rewrite this prompt so it is specific, includes context about the search feature (query, filters, pagination, empty results), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks for the search feature (e.g., empty query, special characters, filter combinations, keyboard/screen reader). Specify how you want the answer structured.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "Changing the Sort dropdown does not refresh the results; user must re-enter the search query to see sorted results." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:** (1) In one sentence, what extra context you would give the AI when asking for a test strategy for the search feature (e.g., performance, filter combinations)? (2) Write a short prompt that asks for a test strategy and includes that context.

**Your answer:** Extra context: / Your prompt:
```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test for the search feature: enter a query, apply a filter (e.g., category), submit/search, and assert that results are displayed (or empty-results message when appropriate). Specify language, framework, and selectors strategy.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object for the search page (search box, category dropdown, date range if applicable, sort dropdown, search button or submit, results list, pagination). Include tool/framework, language, locators, and methods (e.g., enter query, select category, get results count).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:** `Write automated tests for the search using Selenium.`

**Task:** Improve this prompt by adding technology/language, which scenarios to automate (e.g., query only, query + filter, pagination, empty results), and desired structure (e.g., Page Object). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Search uses GET `/api/search` with query params (q, category, from, to, sort, page). Write a prompt that asks an AI to generate an API test that: sends a valid request (e.g., q=test&category=Books&page=1), asserts status and response structure (e.g., results array, total count); includes at least one negative or edge case (e.g., empty q, invalid category). Specify language and library.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:** (1) In one sentence, what is one thing you would ask the AI to consider when generating search automation for CI (e.g., test data, stable results)? (2) Write a short prompt that asks for a CI-friendly search test and includes that consideration.

**Your answer:** CI consideration: / Your prompt:
```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the search UI component (React) or the server-side handler for GET `/api/search`. Include: tech stack, query params (q, category, from, to, sort, page), validation/sanitization, and response (200 with results array and total; empty or invalid params handled). Specify pagination and sort behavior.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the search feature (client and server): input validation, sanitization (e.g., XSS, injection), rate limiting, and safe handling of query params. Request a structured answer (e.g., table) with category and short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:** `Add validation to the search.`

**Task:** Rewrite this so it is clear and actionable: which part (client/server/both), which params and rules (e.g., q max length, allowed categories, date format), and desired behavior (error messages, HTTP status). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing search handler (or component) for readability and maintainability. Specify what you want preserved (API contract, query and filter behavior) and what you want improved (naming, separation of parsing vs query execution). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:** (1) In one sentence, why is it useful to define the API contract for the search endpoint when prompting for backend code? (2) Write a short prompt that asks for the GET `/api/search` handler and explicitly describes the query params and response format (status + body) you want.

**Your answer:** Why define API contract: / Your prompt:
```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; query, filters, pagination, or API mentioned. |
| **Context**          | Search feature details included. |
| **Output format**    | Requested format stated. |
| **Role/constraints**  | Role or constraints when relevant. |
| **Reusability**      | Prompt reusable for similar search UIs. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include role, search box, filters, pagination, empty results, and table format.
- **Q1.2:** Add query, filters, sort, pagination, and output structure.
- **Q2.1:** Specify success criterion (results displayed or empty message).
- **Q2.4:** Query params and at least one negative/edge case.
- **Q3.1:** Params validation, response structure, pagination.
- **Q3.5:** Contract ensures consistent params and response shape.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
