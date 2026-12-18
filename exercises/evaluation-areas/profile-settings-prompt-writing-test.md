# Prompt Writing Test: Profile / Account Settings

## Overview

This assessment evaluates prompt engineering skills using a **Profile / Account Settings** page as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a Profile (Account Settings) page with:
- **Fields:** Full Name (required), Email (required), Phone (optional); Avatar upload (optional, image only, max 2 MB)
- **Change password section:** Current password (required), New password (required), Confirm new password (required); separate "Save" or "Change password" action
- **Behavior:** Client-side validation; profile saved via PATCH `/api/profile`; avatar via POST `/api/profile/avatar` (multipart); password change via POST `/api/profile/change-password`; success/error messages
- **Tech:** React frontend, REST APIs as above, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the profile and password-change flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the profile/settings page (profile fields, avatar upload, change password). Include positive, negative, and boundary scenarios. Specify output format and mention fields and APIs from the scenario.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:** `Make test cases for the profile page.`

**Task:** Rewrite so it is specific, includes context (profile fields, avatar, change password), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks for the profile page (validation, avatar size/type, password change flow, keyboard/screen reader). Specify how you want the answer structured.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "Changing only the phone number and saving updates the name field to empty." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:** (1) In one sentence, what extra context you would give the AI when asking for a test strategy for the profile page (e.g., partial update, password change, avatar)? (2) Write a short prompt that asks for a test strategy and includes that context.

**Your answer:** Extra context: / Your prompt:
```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test for the profile page: e.g., update Full Name (and optionally Email/Phone), save, and assert success message or updated value. Specify language, framework, and selectors strategy.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object for the profile page (name, email, phone, avatar upload, change-password fields, save/change-password buttons). Include tool/framework, language, locators, and methods (e.g., fill profile, upload avatar, change password).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:** `Write automated tests for the profile form using Selenium.`

**Task:** Improve by adding technology/language, which scenarios to automate (e.g., update profile, change password, avatar upload, validation errors), and desired structure (e.g., Page Object). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Profile update uses PATCH `/api/profile` (JSON body: name, email, phone). Write a prompt that asks an AI to generate an API test that: sends a valid PATCH with partial or full payload, asserts 200 and updated data (or response body); includes at least one negative case (e.g., invalid email, unauthorized). Specify language and library.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:** (1) In one sentence, what is one thing you would ask the AI to consider when generating profile automation for CI (e.g., authenticated session, test user)? (2) Write a short prompt that asks for a CI-friendly profile test and includes that consideration.

**Your answer:** CI consideration: / Your prompt:
```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the profile update handler (PATCH `/api/profile`) or the password-change handler (POST `/api/profile/change-password`). Include tech stack, validation rules (e.g., current password correct, new password strength, match), and response (success 200, validation 400, wrong current password 401). Do not implement actual email or avatar storage; stub where needed.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the profile and password-change flow (client and server): input validation, authentication, password handling, avatar file type/size, partial update. Request a structured answer (e.g., table) with category and short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:** `Add validation to the profile update.`

**Task:** Rewrite so it is clear and actionable: which part (client/server/both), which fields and rules (name, email, phone, avatar, password change), and desired behavior (error messages, HTTP status). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing profile or password-change handler for readability and maintainability. Specify what you want preserved (API contract, partial update behavior) and what you want improved (naming, separation of validation and update). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:** (1) In one sentence, why is it useful to define the API contract for PATCH `/api/profile` (and optionally change-password) when prompting for backend code? (2) Write a short prompt that asks for the handler(s) and explicitly describes the request body and response format you want.

**Your answer:** Why define API contract: / Your prompt:
```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; profile fields, avatar, password change, or APIs. |
| **Context**          | Profile/settings flow details included. |
| **Output format**    | Requested format stated. |
| **Role/constraints** | Role or constraints when relevant. |
| **Reusability**      | Prompt reusable for similar settings pages. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include profile fields, avatar, change password, partial update, table format.
- **Q1.2:** Add fields, avatar rules, password flow, output structure.
- **Q2.1:** Specify success criterion (message or updated value).
- **Q2.4:** PATCH body and at least one negative case (e.g., auth).
- **Q3.1:** Validation for profile and/or password change, 200/400/401.
- **Q3.5:** Contract for partial update and password change.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
