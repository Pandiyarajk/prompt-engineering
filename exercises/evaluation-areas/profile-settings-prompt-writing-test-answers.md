# Profile / Account Settings — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `profile-settings-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Profile fields (Full Name, Email, Phone optional); Avatar upload (optional, image, max 2 MB); Change password (current, new, confirm new); PATCH `/api/profile`, POST `/api/profile/avatar`, POST `/api/profile/change-password`; React frontend.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):** Act as Senior QA Engineer. Generate test cases for Profile/Settings page: fields (name, email, phone), avatar upload (type/size), change password (current correct/incorrect, new strength, match). Include positive (update profile, change password, upload avatar), negative (invalid email, wrong current password, password mismatch, oversized avatar), boundary (avatar at 2 MB, name max length). Output: markdown table with Test ID, Type, Description, Preconditions, Steps, Expected Result, Priority.

---

### Q1.2 – Prompt improvement (Improve)

**Detailed improved prompt:** Add profile fields (name, email, phone), avatar (image only, max 2 MB), change-password section (current, new, confirm); PATCH and POST endpoints; require positive, negative, boundary scenarios; output format: table with Test ID, Summary, Steps, Expected Result, Priority.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):** Two sections. Edge cases: partial update (only phone) should not clear name; avatar file type (jpg/png) and size (2 MB); wrong current password; new password mismatch; duplicate email (if applicable). Accessibility: keyboard navigation, focus visibility, labels for all inputs and password section, error association, avatar upload label. Output: tables with Check ID, Check Description, How to Verify.

---

### Q1.4 – Bug report (Write)

**Detailed answer (prompt):** Bug: "Changing only phone and saving updates the name field to empty." Request report: Title, Steps to Reproduce (e.g., change only phone, save), Expected (only phone updated), Actual (name cleared), Environment, Severity, Additional notes.

---

### Q1.5 – Test strategy (Concept + prompt)

**Extra context:** Partial update semantics (PATCH), password change as sensitive sub-flow, avatar upload limits. **Prompt:** Test strategy with Scope (profile update, avatar, password change), Risks (partial update overwriting other fields, wrong password accepted), Testing types, Approach (e.g., one section per area), Exit criteria. Sections with bullets, one page.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):** Python, pytest, Playwright/Selenium. Navigate to profile page (authenticated; document login or fixture). Update Full Name (and optionally phone), save (e.g., click Save profile). Assert success message or that updated name appears in form or on page. Use data-testid or id; base URL and auth configurable. One pytest function; comment on auth assumption.

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):** Python, Selenium/Playwright. Locators: name, email, phone, avatar file input, change-password (current, new, confirm), Save profile button, Change password button. Methods: fill_name, fill_email, fill_phone, upload_avatar(path), fill_change_password(current, new, confirm), save_profile(), change_password(). Constructor with driver and base URL; open() or navigate_to_profile(); docstrings. Document auth requirement (e.g., must be logged in).

---

### Q2.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Tech (Python, pytest, Selenium/Playwright), Page Object. Scenarios: update profile and assert success; change password (current + new + confirm) and assert success; avatar upload (valid file) and assert success; validation errors (invalid email, wrong current password, password mismatch). One test per scenario; auth via fixture or helper; base URL configurable.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):** Python, requests, pytest. PATCH /api/profile with JSON body (name, email, phone); auth header or cookie (document how to obtain). Test: valid partial update (e.g., only name); assert 200 and response or subsequent GET reflects update. Negative: invalid email assert 400; missing/invalid auth assert 401. Fixture for auth token; base URL from config.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**CI consideration:** Tests require authenticated session (test user or token from env/fixture); document how auth is obtained and that profile changes do not affect other tests (e.g., restore or use dedicated test user). **Prompt:** CI-friendly profile test: auth from env or fixture, base URL from env, one update-profile test and one validation-failure test; document auth and cleanup if needed.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):** Implement PATCH /api/profile (body: name, email, phone; validate; partial update—only sent fields updated) and/or POST /api/profile/change-password (body: currentPassword, newPassword, confirmPassword; validate current, strength, match; return 200 success, 400 validation, 401 wrong current password). Tech stated; validation library; stub DB/avatar storage; short comment with contract.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):** Table: Category, Location, Measure, Recommendation. Include: input validation (name/email/phone format, avatar type/size); authentication (must be logged in); password handling (hash new password, never return current); partial update (merge with existing, do not clear omitted fields); file upload security (type/size server-side). Actionable only.

---

### Q3.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Client: validate name, email, phone; avatar client-side type/size check; change password: current required, new strength, match; show server errors per field. Server: PATCH validate only present fields; 400 for invalid email; change-password: verify current (401 if wrong), validate new and match, 400 for validation. List rules and error response format.

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):** Preserve API contract and partial-update behavior. Improve: separate validation (profile vs password), update logic, and response building; named constants; clear function names (e.g., validateProfileUpdate, applyProfileUpdate). No behavior change. Refactored code with summary of changes.

---

### Q3.5 – API contract (Concept + prompt)

**Why define contract:** Ensures partial update semantics and password-change response codes are consistent for frontend and tests. **Prompt:** Implement PATCH /api/profile with exact contract: body optional name, email, phone; 200 with updated profile; 400 validation. POST /api/profile/change-password: body currentPassword, newPassword, confirmPassword; 200 success, 400 validation, 401 wrong current password. Tech and comment at top.

---

## Summary

| Path       | Focus of detailed answer |
|------------|---------------------------|
| QA         | Profile fields, avatar, change password, partial update, table format |
| Automation | Auth requirement, Page Object (profile + avatar + password), PATCH test |
| Dev        | Partial update, change-password validation, 200/400/401, file validation |

Use these answers to grade submissions or to teach strong prompt patterns for profile and settings flows.
