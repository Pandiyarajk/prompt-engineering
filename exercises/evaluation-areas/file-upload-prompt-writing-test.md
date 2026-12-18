# Prompt Writing Test: File Upload

## Overview

This assessment evaluates prompt engineering skills using a **File Upload** feature as the common scenario across all paths. Use it for self-evaluation, course checkpoints, or team assessments.

**Scenario:** A web application has a File Upload feature with:
- **Input:** Single file upload (or multiple, state your assumption); type whitelist: images (JPEG, PNG, GIF) and PDF; max size 5 MB per file
- **Behavior:** Progress indicator during upload; on success show file name and success message; on error show clear message (e.g., file too large, invalid type); POST multipart to `/api/upload`
- **Tech:** React frontend, REST API POST multipart/form-data, responsive design

---

## How to Use This Test

| Path        | Sections to complete     | Suggested time |
|-------------|---------------------------|----------------|
| QA          | QA path only             | 25–35 min      |
| Automation  | Automation path only     | 25–35 min      |
| Dev         | Dev path only            | 25–35 min      |
| Full        | All three paths          | 60–90 min      |

**Evaluation:** For each question, consider: specificity, context, output format, role/constraints, and applicability to the file upload flow.

---

## Path 1: Manual QA

### Q1.1 – Test case generation (Write)

**Task:** Write a single prompt that asks an AI to generate test cases for the file upload feature (valid type/size, invalid type, oversize, progress, success/error messages). Include positive, negative, and boundary scenarios. Specify output format and mention allowed types and size limit.

**Space for your prompt:**
```
[Your prompt here]
```

---

### Q1.2 – Prompt improvement (Improve)

**Given prompt:** `Make test cases for the file upload.`

**Task:** Rewrite so it is specific, includes context (allowed types, max size, progress, API), and defines the desired output format. Write your improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q1.3 – Edge cases and accessibility (Write)

**Task:** Write a prompt that asks an AI to list edge cases and accessibility checks for the file upload (e.g., filename with special characters, path traversal, keyboard/screen reader, drag-and-drop). Specify how you want the answer structured.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.4 – Bug report (Write)

**Task:** Assume a bug: "Uploading a 4 MB PDF shows a success message but the file does not appear in the user's document list and is not stored on the server." Write a prompt that asks an AI to produce a concise bug report (title, steps, expected vs actual, environment, severity). State the format you want.

**Your prompt:**
```
[Your prompt here]
```

---

### Q1.5 – Test strategy (Concept + prompt)

**Task:** (1) In one sentence, what extra context you would give the AI when asking for a test strategy for the file upload feature (e.g., security, storage, type/size)? (2) Write a short prompt that asks for a test strategy and includes that context.

**Your answer:** Extra context: / Your prompt:
```
[Your prompt here]
```

---

## Path 2: Automation Testing

### Q2.1 – Automation code generation (Write)

**Task:** Write a prompt that asks an AI to generate a single automated test for the file upload: select or provide a valid test file (e.g., small image or PDF), trigger upload, assert success message or file name displayed. Specify language, framework, and how to handle file path (e.g., fixture path). Mention allowed types and size.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.2 – Page Object (Write)

**Task:** Write a prompt that asks an AI to create a Page Object for the upload page (file input or drop zone, upload button, progress indicator, success/error message area). Include tool/framework, language, locators, and methods (e.g., select_file(path), upload(), get_message()). Document single vs multiple file if relevant.

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.3 – Prompt improvement (Improve)

**Given prompt:** `Write automated tests for the file upload using Selenium.`

**Task:** Improve by adding technology/language, which scenarios to automate (valid file, invalid type, oversize, optional progress), and desired structure (e.g., Page Object, test file location). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q2.4 – API test (Write)

**Task:** Upload uses POST `/api/upload` (multipart/form-data). Write a prompt that asks an AI to generate an API test that: sends a valid file (e.g., small image or PDF), asserts 200 and response (e.g., file ID or name); includes at least one negative case (e.g., file too large, wrong content type). Specify language and library (e.g., requests with file upload).

**Your prompt:**
```
[Your prompt here]
```

---

### Q2.5 – CI and maintenance (Concept + prompt)

**Task:** (1) In one sentence, what is one thing you would ask the AI to consider when generating file-upload automation for CI (e.g., test file location, no real storage)? (2) Write a short prompt that asks for a CI-friendly upload test and includes that consideration.

**Your answer:** CI consideration: / Your prompt:
```
[Your prompt here]
```

---

## Path 3: Developers

### Q3.1 – Component or handler (Write)

**Task:** Write a prompt that asks an AI to generate the upload handler for POST `/api/upload` (multipart). Include tech stack, validation (file present, type whitelist, size limit), and response (200 with file info, 400 for validation error). Do not implement real storage; stub save and return success. Mention security (e.g., sanitize filename, no path traversal).

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.2 – Validation and security (Write)

**Task:** Write a prompt that asks an AI to list validation and security measures for the file upload (client and server): type and size validation, filename handling, path traversal, malware considerations, storage isolation. Request a structured answer (e.g., table) with category and short recommendation.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.3 – Prompt improvement (Improve)

**Given prompt:** `Add validation to the file upload.`

**Task:** Rewrite so it is clear and actionable: which part (client/server/both), which rules (type whitelist, size, filename), and desired behavior (error messages, HTTP status). Write the improved prompt below.

**Your improved prompt:**
```
[Your improved prompt here]
```

---

### Q3.4 – Refactor and readability (Write)

**Task:** Write a prompt that asks an AI to refactor an existing upload handler for readability and maintainability. Specify what you want preserved (API contract, type/size validation) and what you want improved (naming, separation of validation and storage). Assume you will paste the current code in a follow-up message.

**Your prompt:**
```
[Your prompt here]
```

---

### Q3.5 – API contract (Concept + prompt)

**Task:** (1) In one sentence, why is it useful to define the API contract for the upload endpoint when prompting for backend code? (2) Write a short prompt that asks for the POST `/api/upload` handler and explicitly describes the expected request (multipart) and response format (success, error) you want.

**Your answer:** Why define API contract: / Your prompt:
```
[Your prompt here]
```

---

## Evaluation Guide (Optional)

| Criterion            | What to look for |
|----------------------|------------------|
| **Specificity**      | Clear task; file types, size, progress, or API. |
| **Context**          | Upload feature details included. |
| **Output format**    | Requested format stated. |
| **Role/constraints** | Role or constraints when relevant. |
| **Reusability**      | Prompt reusable for similar upload features. |

**Scoring suggestion (per question):** 2 – Strong | 1 – Adequate | 0 – Weak

---

## Answer Key / Hints (Instructor use)

- **Q1.1:** Include allowed types (images, PDF), max size (5 MB), progress, table format.
- **Q1.2:** Add type/size, progress, success/error, output structure.
- **Q2.1:** Specify test file location and success criterion.
- **Q2.4:** Multipart request and negative cases (size, type).
- **Q3.1:** Type/size validation, filename safety, stub storage.
- **Q3.5:** Contract for multipart and response codes.

---

*Use this test after completing the relevant modules (e.g., Module 2 for fundamentals, Modules 3–5 for path-specific content).*
