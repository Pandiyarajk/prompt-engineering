# Newsletter / Subscription — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `newsletter-subscription-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Email (required), Consent checkbox (required); optional frequency; POST `/api/subscribe`; duplicate email friendly message; double opt-in optional; React frontend.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):** Act as Senior QA Engineer. Generate test cases for newsletter subscription: email (required), consent (required), optional frequency; POST /api/subscribe; duplicate email returns friendly message; success confirmation. Include positive (valid sign-up with consent), negative (invalid email, consent unchecked, duplicate email), boundary (email format edge). Output: markdown table with Test ID, Type, Description, Preconditions, Steps, Expected Result, Priority.

---

### Q1.2 – Prompt improvement (Improve)

**Detailed improved prompt:** Add email (required, format), consent (required), optional frequency; duplicate handling; require positive, negative, boundary scenarios; output format: table with Test ID, Summary, Steps, Expected Result, Priority.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):** Two sections. Edge cases: duplicate email (already subscribed), consent unchecked at submit, invalid email format, optional frequency selection. Accessibility: keyboard (tab, Enter), labels for email and consent, error message association, required indicator. Output: tables with Check ID, Check Description, How to Verify.

---

### Q1.4 – Bug report (Write)

**Detailed answer (prompt):** Bug: "Submitting without consent checkbox still returns 200 and adds email to list." Request report: Title, Steps (submit without checking consent), Expected (400 or validation error, email not added), Actual (200, email added), Environment, Severity, Additional notes.

---

### Q1.5 – Test strategy (Concept + prompt)

**Extra context:** Consent and compliance (must not subscribe without consent), duplicate handling, optional double opt-in. **Prompt:** Test strategy with Scope (subscription, consent, duplicate), Risks (consent not enforced, duplicate not handled), Testing types, Approach, Exit criteria. Sections with bullets, one page.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):** Python, pytest, Playwright/Selenium. Generate unique email per run (e.g., timestamp + @test.com). Steps: navigate to subscription form, fill email, check consent, optionally select frequency, submit; assert success or confirmation message. Use data-testid or id; base URL configurable. One pytest function; comment on unique email for repeatability.

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):** Python, Selenium/Playwright. Locators: email input, consent checkbox, frequency dropdown (if present), submit button. Methods: fill_email(value), check_consent(), select_frequency(value), submit(). Constructor with driver and base URL; open() for subscription page. Docstrings.

---

### Q2.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Tech (Python, pytest, Selenium/Playwright), Page Object. Scenarios: happy path (email + consent, assert success); consent unchecked (assert validation error); invalid email (assert error); duplicate email if feasible (assert friendly message). Unique email for happy path; base URL configurable.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):** Python, requests, pytest. POST /api/subscribe body: email, consentAccepted (boolean), optional frequency. Valid: unique email, consentAccepted true; assert 200 and success message. Negative: consentAccepted false assert 400; duplicate email assert 409 or 200 with "Already subscribed" message (per API design). Document response shape in comment.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**CI consideration:** Unique email per run so duplicate-email test does not fail across runs; document strategy (e.g., timestamp in email). **Prompt:** CI-friendly subscription test: unique email per run, base URL from env; one success test and one validation test (e.g., consent false); document unique-email strategy.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):** Implement POST /api/subscribe. Body: email (required, format), consentAccepted (required, must be true), optional frequency. Validate; if consent not true return 400. Check duplicate email; return 409 or 200 with "Already subscribed" per design. On success store (stub) and optionally send confirmation (stub/TODO). Return 200 { success: true, message: "..." }. Tech and validation library; comment with contract.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):** Table: Category, Location, Measure, Recommendation. Include: input validation (email, consent required); consent storage for audit; duplicate check and idempotency; rate limiting; no subscription without consent. Actionable only.

---

### Q3.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Client: validate email and consent checked before submit; show server errors. Server: validate email and consentAccepted === true; return 400 for validation; 409 or friendly 200 for duplicate. List rules and response codes.

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):** Preserve API contract and consent/duplicate handling. Improve: separate validation, duplicate check, and storage into named functions; clear naming; constants. Refactored code with summary of changes.

---

### Q3.5 – API contract (Concept + prompt)

**Why define contract:** Ensures consent and duplicate response are consistent for frontend and compliance. **Prompt:** Implement POST /api/subscribe with exact contract. Request: email, consentAccepted (boolean), optional frequency. Success 200 { success: true }. Validation 400 { errors: [...] }. Duplicate 409 or 200 { message: "Already subscribed" }. Tech and comment at top.

---

## Summary

| Path       | Focus of detailed answer |
|------------|---------------------------|
| QA         | Email, consent, duplicate, table format |
| Automation | Unique email, Page Object, API consent/duplicate cases |
| Dev        | Consent required, 200/400/409, stub storage, compliance |

Use these answers to grade submissions or to teach strong prompt patterns for newsletter subscription flows.
