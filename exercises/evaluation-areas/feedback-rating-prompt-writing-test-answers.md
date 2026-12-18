# Feedback / Rating — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `feedback-rating-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Star rating 1–5 (required) or thumbs; optional comment (max 500 chars); POST `/api/feedback` { rating, comment }; thank-you message; React frontend.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):** Act as Senior QA Engineer. Generate test cases for feedback/rating feature: star rating 1–5 (required), optional comment (max 500 chars); POST /api/feedback; thank-you on success. Include positive (rating only; rating + comment), negative (submit without rating, comment over 500 chars), boundary (rating 1 and 5, comment exactly 500). Output: markdown table with Test ID, Type, Description, Preconditions, Steps, Expected Result, Priority.

---

### Q1.2 – Prompt improvement (Improve)

**Detailed improved prompt:** Add rating 1–5 required, optional comment max 500; require positive, negative, boundary scenarios; output format: table with Test ID, Summary, Steps, Expected Result, Priority.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):** Two sections. Edge cases: no star selected (required), rating 1 and 5, comment 0 and 500 chars, special characters in comment. Accessibility: keyboard selection of stars (arrow keys or tab to each star), labels and current rating announced, comment label, error association, thank-you message announced. Output: tables with Check ID, Check Description, How to Verify.

---

### Q1.4 – Bug report (Write)

**Detailed answer (prompt):** Bug: "Submitting with only comment (no star selected) returns 200 and stores feedback with rating null or 0." Request report: Title, Steps (fill comment only, submit), Expected (validation error, rating required), Actual (200, stored with null/0 rating), Environment, Severity, Additional notes.

---

### Q1.5 – Test strategy (Concept + prompt)

**Extra context:** Rating required for analytics; optional comment for qualitative data; low risk but must validate required rating. **Prompt:** Test strategy with Scope (feedback form, rating, comment), Risks (rating not required accepted), Testing types, Approach, Exit criteria. Sections with bullets, one page.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):** Python, pytest, Playwright/Selenium. Steps: navigate to feedback form, select rating (e.g., click 4th star or use aria/role; document selector strategy), optionally fill comment, submit; assert thank-you message or success. Use data-testid or aria-label for stars; base URL configurable. One pytest function; comment on how star selection is implemented (click by index or attribute).

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):** Python, Selenium/Playwright. Locators: rating control (e.g., list of star elements or single widget), comment textarea, submit button. Methods: select_rating(n) where n 1–5, fill_comment(text), submit(). Constructor with driver and base URL; open() for feedback page. Docstrings. State how stars are located (e.g., by index or data-value).

---

### Q2.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Tech (Python, pytest, Selenium/Playwright), Page Object. Scenarios: rating only (e.g., 4 stars), submit, assert thank-you; rating + comment, assert thank-you; no rating (submit without selecting), assert validation error. One test per scenario; base URL configurable.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):** Python, requests, pytest. POST /api/feedback body: rating (1–5), comment (optional string). Valid: rating 3, no comment; assert 200 and success. Valid: rating 5, comment "Great"; assert 200. Negative: rating 0 or 6 assert 400; missing rating assert 400; comment > 500 chars assert 400. Document response shape in comment.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**CI consideration:** Feedback submission can be idempotent or allow multiple submissions; no shared state so tests do not affect each other; optional cleanup if feedback is stored. **Prompt:** CI-friendly feedback test: base URL from env; one success test (rating + optional comment) and one validation test (no rating); document that multiple submissions are acceptable if applicable.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):** Implement POST /api/feedback. Body: rating (required, integer 1–5), comment (optional, string max 500). Validate; return 400 for missing rating or out-of-range or comment over 500. On success stub store (e.g., analytics or DB); return 200 { success: true, message: "Thank you" }. Tech and validation library; comment with contract.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):** Table: Category, Location, Measure, Recommendation. Include: rating range 1–5 required; comment max 500; XSS in comment (escape/sanitize); rate limiting to prevent abuse. Actionable only.

---

### Q3.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Client: require rating selection before submit; validate comment length; show server errors. Server: validate rating 1–5 required, comment max 500; return 400 for validation errors. List rules and error response format.

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):** Preserve API contract and validation. Improve: separate validation (rating, comment) and storage into named functions; constants for max comment length and rating range; clear naming. Refactored code with summary of changes.

---

### Q3.5 – API contract (Concept + prompt)

**Why define contract:** Ensures rating required and response format are consistent for frontend and analytics. **Prompt:** Implement POST /api/feedback with exact contract. Request: rating (1–5, required), comment (optional, max 500). Success 200 { success: true, message: "Thank you" }. Validation 400 { errors: [...] }. Tech and comment at top.

---

## Summary

| Path       | Focus of detailed answer |
|------------|---------------------------|
| QA         | Rating 1–5, optional comment, table format |
| Automation | Star selection strategy, Page Object, API rating/comment cases |
| Dev        | Rating range, comment max 500, 200/400, stub storage |

Use these answers to grade submissions or to teach strong prompt patterns for feedback/rating features.
