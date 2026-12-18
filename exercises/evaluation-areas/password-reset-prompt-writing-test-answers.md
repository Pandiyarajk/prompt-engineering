# Password Reset — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `password-reset-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Step 1: Forgot password (email input), POST `/api/auth/forgot-password` { email }; generic 200 response. Step 2: Reset password (token, newPassword, confirmPassword), POST `/api/auth/reset-password`; token one-time use, expires (e.g., 1 hour); success or redirect to login.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):** Act as Senior QA Engineer. Generate test cases for two-step password reset. Step 1: Forgot password (email required); assert generic success message. Step 2: Reset (valid token, new password, confirm); assert success/redirect. Include positive (full flow with valid token), negative (invalid/expired token, password mismatch, wrong confirm), boundary (token at expiry, reuse of token after success). Output: markdown table with Test ID, Type, Description, Preconditions, Steps, Expected Result, Priority.

---

### Q1.2 – Prompt improvement (Improve)

**Detailed improved prompt:** Specify both steps (forgot-password page and reset-password page); email in step 1; token and new/confirm password in step 2; token expiry and one-time use; require positive, negative, boundary scenarios; output format: table with Test ID, Summary, Steps, Expected Result, Priority.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):** Two sections. Edge cases: expired token, reused token after successful reset, invalid token format, non-existent email (generic message), password mismatch, weak new password. Accessibility: keyboard navigation, focus order, labels for email and password fields, error message association, link back to login. Output: tables with Check ID, Check Description, How to Verify.

---

### Q1.4 – Bug report (Write)

**Detailed answer (prompt):** Bug: "Using reset link a second time (after already resetting) still allows changing password instead of showing 'Link expired or already used'." Request report: Title, Steps (complete reset once, use same link again, enter new password), Expected (error, link invalid), Actual (password change allowed), Environment, Severity, Additional notes.

---

### Q1.5 – Test strategy (Concept + prompt)

**Extra context:** Token security (generation, storage, expiry, one-time use), no email enumeration in forgot-password. **Prompt:** Test strategy with Scope (forgot + reset steps), Risks (token reuse, expiry not enforced), Testing types (functional, security), Approach (flow-based, token states), Exit criteria. Sections with bullets, one page.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):** Python, pytest, Playwright/Selenium. Test forgot-password: navigate to forgot-password page, enter email (test account or generic), submit, assert generic success message (e.g., "If an account exists..."). For reset step: document that valid token must be obtained (e.g., test API that issues token, or email stub); if token available, navigate to reset URL with token, fill new + confirm password, submit, assert success. State assumption (forgot-only vs full flow with token fixture).

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):** Two Page Object classes (or one with two page URLs). ForgotPasswordPage: locators (email input, submit); methods (fill_email, submit). ResetPasswordPage: locators (new password, confirm password, submit); method to open with token in URL (e.g., open_with_token(token)). Python, Selenium/Playwright; explicit waits; docstrings. Document how token is obtained for reset page (test helper or fixture).

---

### Q2.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Tech (Python, pytest, Selenium/Playwright), Page Object(s) per step. Scenarios: forgot-password submit and assert message; reset with valid token (document token source) and assert success; reset with expired/invalid token assert error; validation (password mismatch) assert error. One test per scenario; base URL configurable; document token handling for CI.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):** Python, requests, pytest. Forgot-password: POST /api/auth/forgot-password with { email }; assert 200 and response message (generic). Reset-password: POST /api/auth/reset-password with { token, newPassword, confirmPassword }. Obtain valid token via test helper (e.g., internal API or fixture that creates token for test user); test success 200. Test invalid token 400/401; test expired token 400/401; test password mismatch 400. Document token fixture/helper in comment.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**CI consideration:** Do not rely on real email; use API or test helper to generate valid reset token for a test user so reset step can be automated without reading email. **Prompt:** CI-friendly tests: forgot-password API test (200); reset-password API test with token from fixture or helper (success and invalid-token cases); document how token is generated (e.g., test endpoint or seeded token). No real email dependency.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):** Implement POST /api/auth/reset-password. Body: token (string), newPassword (string), confirmPassword (string). Validate: token present and valid (not expired, not already used); new password strength; newPassword === confirmPassword. On success: update password, invalidate token, return 200 with message. On invalid/expired token: return 400 (or 401) with message (e.g., "Link expired or invalid"). On validation failure: return 400 with field errors. Stub token lookup and password update; tech and validation library stated; comment with contract.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):** Table: Category, Location, Measure, Recommendation. Include: token (secure random, expiry, one-time use, stored hashed or invalidated after use); rate limiting (forgot and reset); generic message for forgot (no email enumeration); password strength and match; HTTPS. Actionable only.

---

### Q3.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Client: validate new password strength and match; display server errors (invalid/expired token vs validation). Server: validate token (exists, not expired, not used); validate new password and match; return 400 for validation, 400/401 for invalid or expired token with clear message. List rules and response codes.

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):** Preserve API contract and token semantics (one-time, expiry). Improve: separate token validation, password validation, and password update into named functions; constants for expiry; clear naming (e.g., validateToken, validateNewPassword, updatePasswordAndInvalidateToken). Refactored code with summary of changes.

---

### Q3.5 – API contract (Concept + prompt)

**Why define contract:** Ensures consistent request/response and error codes for invalid/expired token so frontend and tests behave correctly. **Prompt:** Implement POST /api/auth/reset-password with exact contract. Request: token, newPassword, confirmPassword. Success 200 { success: true, message: "..." }. Validation error 400 { errors: [...] }. Invalid/expired token 400 { success: false, message: "Link expired or invalid" }. Tech and comment at top.

---

## Summary

| Path       | Focus of detailed answer |
|------------|---------------------------|
| QA         | Two steps, token, expiry, one-time use, table format |
| Automation | Forgot step test; reset step with token fixture; API tests for both |
| Dev        | Token validation, expiry, one-time use, 200/400, security table |

Use these answers to grade submissions or to teach strong prompt patterns for password reset flows.
