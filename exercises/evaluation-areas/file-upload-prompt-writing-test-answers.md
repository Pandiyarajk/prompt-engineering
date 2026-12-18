# File Upload — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `file-upload-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Single (or multiple) file upload; allowed types: images (JPEG, PNG, GIF), PDF; max 5 MB per file; progress indicator; POST multipart `/api/upload`; success/error messages; React frontend.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):** Act as Senior QA Engineer. Generate test cases for a file upload feature: allowed types images (JPEG, PNG, GIF) and PDF; max 5 MB per file; progress indicator; POST /api/upload. Include positive (valid image, valid PDF within size), negative (wrong type, file > 5 MB, no file), boundary (file exactly 5 MB, 1 byte over). Cover progress, success message, and error messages (type/size). Output: markdown table with Test ID, Type, Description, Preconditions, Steps, Expected Result, Priority.

---

### Q1.2 – Prompt improvement (Improve)

**Detailed improved prompt:** Add allowed types (images, PDF), max size (5 MB), progress indicator, success/error behavior; require positive, negative, boundary scenarios; output format: table with Test ID, Summary, Steps, Expected Result, Priority.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):** Two sections. Edge cases: filename with special characters or path (e.g., ../file.pdf), very long filename, empty file (0 bytes), double extension (e.g., .jpg.exe), MIME vs extension mismatch. Accessibility: keyboard access to file input, focus visibility, label for file input, error message announced, drag-and-drop alternative. Output: tables with Check ID, Check Description, How to Verify.

---

### Q1.4 – Bug report (Write)

**Detailed answer (prompt):** Bug: "Uploading 4 MB PDF shows success message but file does not appear in user's document list and is not stored on server." Request report: Title, Steps to Reproduce, Expected (file stored and listed), Actual (success message only, no storage), Environment, Severity, Additional notes.

---

### Q1.5 – Test strategy (Concept + prompt)

**Extra context:** Security (type/size server-side, filename sanitization, path traversal), storage behavior, and user visibility of uploaded files. **Prompt:** Test strategy with Scope (upload UI, validation, storage, listing), Risks (wrong type accepted, storage failure not reported), Testing types (functional, security), Approach, Exit criteria. Sections with bullets, one page.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):** Python, pytest, Playwright/Selenium. Use a small valid test file (e.g., image or PDF) in a known path (e.g., tests/fixtures/sample.pdf or sample.jpg). Steps: navigate to upload page, locate file input, send keys or set file path (framework-specific), trigger upload (button or auto), wait for progress/success, assert success message or file name displayed. Document fixture path and allowed type; base URL configurable. One pytest function; comment on file path and selector strategy.

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):** Python, Selenium/Playwright. Locators: file input (type=file or drop zone), upload button (if separate), progress element, success/error message area. Methods: select_file(path) or set_file_input(path), upload() or submit(), get_message(), wait_for_upload_complete(). Constructor with driver and base URL; open() for upload page. Docstrings. State single vs multiple file if applicable.

---

### Q2.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Tech (Python, pytest, Selenium/Playwright), Page Object. Scenarios: valid file upload and assert success; invalid type and assert error; file over 5 MB and assert error; optional: assert progress visible. Test file(s) in fixture directory; one test per scenario; base URL configurable. Short comment on fixture location and CI (e.g., fixture committed or generated).

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):** Python, requests (or httpx), pytest. POST /api/upload with multipart/form-data: file field with open(file_path, 'rb'). Valid test: small image or PDF in tests/fixtures; assert 200 and response (e.g., fileId or fileName). Negative: file > 5 MB assert 400 or 413; wrong content-type or extension assert 400. Document fixture path and response shape. Use files= or equivalent for multipart.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**CI consideration:** Test files must be in repo or generated in CI (no manual upload); path relative to project or env; server may stub storage so no real disk dependency. **Prompt:** CI-friendly upload test: test file in tests/fixtures (e.g., sample.jpg under 5 MB); path from project root or env; base URL from env; assert 200 and response structure; document fixture and that storage can be stubbed. One happy path and one negative (size or type).

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):** Implement POST /api/upload (multipart). Tech (Node/Express or Python/Flask) and multipart parser (e.g., multer or multipart). Validate: file present; type whitelist (JPEG, PNG, GIF, PDF) by MIME and/or extension; size <= 5 MB. Sanitize filename (no path traversal, safe chars). On success: stub save (e.g., to temp or mock); return 200 with { fileId or fileName }. On validation: return 400 with message (e.g., "Invalid file type" or "File too large"). Comment with contract.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):** Table: Category, Location, Measure, Recommendation. Include: type validation (whitelist server-side by content/MIME, not only extension); size limit server-side; filename sanitization and path traversal prevention; storage isolation (no execution); optional malware scan mention. Actionable only.

---

### Q3.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Client: validate type (allowed extensions) and size before submit; show error for invalid type or oversize. Server: validate MIME and size again; sanitize filename; return 400 for invalid type or size with clear message. List rules (allowed types, max size) and error response format.

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):** Preserve API contract and validation behavior. Improve: separate validation (type, size, filename) and storage into named functions; constants for allowed types and max size; clear naming (e.g., validateFileType, validateFileSize, sanitizeFilename). Refactored code with summary of changes.

---

### Q3.5 – API contract (Concept + prompt)

**Why define contract:** Ensures multipart handling and response codes (200, 400, 413) are consistent for frontend and tests. **Prompt:** Implement POST /api/upload with exact contract. Request: multipart/form-data with file field. Success 200 { fileName or fileId }. Validation error 400 { message: "Invalid file type" | "File too large" }. Tech and comment at top with contract summary.

---

## Summary

| Path       | Focus of detailed answer |
|------------|---------------------------|
| QA         | Type/size, progress, success/error, table format |
| Automation | Test file fixture, Page Object, multipart API test, CI file path |
| Dev        | Type/size validation, filename safety, stub storage, security table |

Use these answers to grade submissions or to teach strong prompt patterns for file upload features.
