# Evaluation Areas: Prompt Writing Tests

This folder contains **prompt writing tests and detailed answers** for eight feature areas, in addition to the [Contact Page](../contact-page-prompt-writing-test.md) test in the parent `exercises/` folder. Each area has a consistent structure across three paths: **Manual QA**, **Automation Testing**, and **Developers**.

## Purpose

- **Self-evaluation:** Practice writing prompts for realistic scenarios.
- **Course checkpoints:** Assess prompt engineering skills after completing relevant modules.
- **Team assessments:** Use one area per assessment for consistent, comparable results.
- **Instructor use:** Detailed answer files support grading and teaching strong prompt patterns.

## Structure

For each evaluation area there are two files:

| File pattern | Description |
|--------------|-------------|
| `*-prompt-writing-test.md` | Questions for QA (5), Automation (5), and Dev (5) paths; scenario blurb; evaluation guide and hints. |
| `*-prompt-writing-test-answers.md` | Detailed, ready-to-use answers for all 15 questions with "why this works" notes and summary table. |

## Evaluation Areas

| Area | Test file | Answers file | Scenario summary |
|------|-----------|--------------|-------------------|
| **Login / Authentication** | [login-authentication-prompt-writing-test.md](login-authentication-prompt-writing-test.md) | [login-authentication-prompt-writing-test-answers.md](login-authentication-prompt-writing-test-answers.md) | Email, password, remember me, forgot password link; lockout after 5 attempts; JWT/session; POST `/api/auth/login`. |
| **User Registration** | [user-registration-prompt-writing-test.md](user-registration-prompt-writing-test.md) | [user-registration-prompt-writing-test-answers.md](user-registration-prompt-writing-test-answers.md) | Email, password, confirm password, full name, optional phone, terms checkbox; duplicate email handling; email verification; POST `/api/register`. |
| **Search (with filters)** | [search-with-filters-prompt-writing-test.md](search-with-filters-prompt-writing-test.md) | [search-with-filters-prompt-writing-test-answers.md](search-with-filters-prompt-writing-test-answers.md) | Search box, category/date/sort filters; results with pagination; GET `/api/search` with query params. |
| **Profile / Account Settings** | [profile-settings-prompt-writing-test.md](profile-settings-prompt-writing-test.md) | [profile-settings-prompt-writing-test-answers.md](profile-settings-prompt-writing-test-answers.md) | Name, email, phone, avatar upload; change password section; PATCH `/api/profile`, POST for avatar and password change. |
| **Password Reset** | [password-reset-prompt-writing-test.md](password-reset-prompt-writing-test.md) | [password-reset-prompt-writing-test-answers.md](password-reset-prompt-writing-test-answers.md) | Forgot password (email) and reset (token, new password, confirm); one-time token, expiry; POST `/api/auth/forgot-password`, POST `/api/auth/reset-password`. |
| **File Upload** | [file-upload-prompt-writing-test.md](file-upload-prompt-writing-test.md) | [file-upload-prompt-writing-test-answers.md](file-upload-prompt-writing-test-answers.md) | Single/multiple file; images and PDF; max 5 MB; progress; POST multipart `/api/upload`. |
| **Newsletter / Subscription** | [newsletter-subscription-prompt-writing-test.md](newsletter-subscription-prompt-writing-test.md) | [newsletter-subscription-prompt-writing-test-answers.md](newsletter-subscription-prompt-writing-test-answers.md) | Email, consent checkbox; optional frequency; duplicate handling; POST `/api/subscribe`; optional double opt-in. |
| **Feedback / Rating** | [feedback-rating-prompt-writing-test.md](feedback-rating-prompt-writing-test.md) | [feedback-rating-prompt-writing-test-answers.md](feedback-rating-prompt-writing-test-answers.md) | Star rating 1–5 (required), optional comment (max 500); POST `/api/feedback`; thank-you message. |

## How to Use

1. **Choose an area** that matches your role or learning focus (e.g., Login for security-heavy flows, Registration for rich validation, Search for API-heavy scenarios).
2. **Complete one path** (QA, Automation, or Dev) in 25–35 minutes, or **all three paths** in 60–90 minutes.
3. **Self-assess** using the Evaluation Guide in the test file (specificity, context, output format, role/constraints, reusability).
4. **Compare with answers** in the corresponding `-answers.md` file for grading or to study strong prompt patterns.

## Question Types (per path)

- **Write:** Compose a prompt that achieves a specific goal (test cases, automation code, API test, handler, etc.).
- **Improve:** Rewrite a vague prompt to be specific, contextual, and format-defined.
- **Concept + prompt:** Answer a short conceptual question and write a related prompt (e.g., test strategy, CI considerations, API contract).

## Prerequisites

Use these tests after completing:

- **Module 2** (Fundamentals) for all paths.
- **Module 3** (Manual QA) for QA path.
- **Module 4** (Automation Testing) for Automation path.
- **Module 5** (Developers) for Dev path.

## Related

- [Contact Page Prompt Writing Test](../contact-page-prompt-writing-test.md) and [Contact Page Answers](../contact-page-prompt-writing-test-answers.md) in `exercises/`.
- [Practice Prompts](../practice-prompts.md) for module-based exercises.
- Course structure and modules: see [course-structure.md](../../course-structure.md) and [INDEX.md](../../INDEX.md) in the repo root.
