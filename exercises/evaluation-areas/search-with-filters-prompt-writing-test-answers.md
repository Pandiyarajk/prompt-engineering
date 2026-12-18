# Search (with Filters) — Prompt Writing Test: Detailed Answers

This document provides detailed, ready-to-use answers for every question in `search-with-filters-prompt-writing-test.md`. Use it for self-check, grading, or as a reference for strong prompt patterns.

**Scenario (reminder):** Search box (query, max 200 chars); filters: Category (All, Electronics, Books, Clothing), Date range (from/to), Sort (Relevance, Newest, Price low–high); results list with pagination (e.g., 10 per page); GET `/api/search?q=...&category=...&from=...&to=...&sort=...&page=...`; React frontend.

---

## Path 1: Manual QA — Answers

### Q1.1 – Test case generation (Write)

**Detailed answer (prompt):**

```
Act as a Senior QA Engineer. Generate comprehensive test cases for a web application Search feature with the following specification:

**Feature details:**
- Search box: free-text query (required to trigger search, max 200 chars)
- Filters: Category (dropdown: All, Electronics, Books, Clothing), Date range (from/to optional), Sort (Relevance, Newest, Price low–high)
- Behavior: Results list with pagination (e.g., 10 per page); empty query or no results shows appropriate message; GET /api/search with query params
- Tech: React frontend, responsive design

**Requirements:** Include at least 3 positive cases (valid query, query + category, query + sort + pagination), at least 3 negative cases (empty query, invalid category or date, no results), and at least 2 boundary cases (query at 200 chars, first/last page). Specify output as a markdown table with columns: Test ID, Type, Description, Preconditions, Steps, Expected Result, Priority.
```

**Why this works:** Role, full context (query, filters, pagination), and scenario types with table format yield consistent test cases.

---

### Q1.2 – Prompt improvement (Improve)

**Detailed improved prompt:** Add search box and max length; filters (category, date, sort); pagination; empty results and no-results message; require positive, negative, and boundary scenarios; output format: markdown table with Test ID, Summary, Steps, Expected Result, Priority.

---

### Q1.3 – Edge cases and accessibility (Write)

**Detailed answer (prompt):** Ask for two sections: (1) Edge cases: empty query, special characters in query, SQL-like or script input, filter combinations, pagination beyond last page, sort change without new query if that’s in scope. (2) Accessibility: keyboard (tab, Enter to search), focus visibility, screen reader labels for search and filters, results count and pagination announced. Output: tables with Check ID, Check Description, How to Verify.

---

### Q1.4 – Bug report (Write)

**Detailed answer (prompt):** Provide bug context: "Changing Sort dropdown does not refresh results; user must re-enter query to see sorted results." Request report sections: Title, Steps to Reproduce, Expected Result (results refresh with new sort), Actual Result, Environment, Severity, Additional notes.

---

### Q1.5 – Test strategy (Concept + prompt)

**Extra context:** Scope (search only vs search + result details), performance (response time, large result sets), and filter combination coverage. **Prompt:** Ask for test strategy with Scope, Risks (e.g., wrong sort/filter applied), Testing types (functional, performance if relevant), Approach (e.g., equivalence classes for filters), Exit criteria. Format as sections with bullet points, one page.

---

## Path 2: Automation Testing — Answers

### Q2.1 – Automation code generation (Write)

**Detailed answer (prompt):** Specify Python 3.10+, pytest, Playwright (or Selenium). Steps: navigate to search page, enter query in search box, optionally select category (or sort), trigger search (button or Enter), assert results are displayed (e.g., at least one result card or "No results" message). Use data-testid or id for selectors; base URL configurable. One pytest function; brief comment on selector strategy.

---

### Q2.2 – Page Object (Write)

**Detailed answer (prompt):** Stack: Python, Selenium or Playwright. Locators for search input, category dropdown, date inputs (if applicable), sort dropdown, search button (or form submit), results container, pagination next/prev. Methods: enter_query(value), select_category(value), select_sort(value), search() or submit(), get_results_count(), go_to_page(n). Constructor with driver and base URL; open() to navigate to search page. Docstrings for class and methods.

---

### Q2.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Add tech (Python, pytest, Selenium/Playwright), Page Object. Scenarios: query only and assert results; query + category; pagination (next page); empty query or no results (assert message). One test per scenario; explicit waits; base URL configurable. Short README or comment on how to run.

---

### Q2.4 – API test (Write)

**Detailed answer (prompt):** Python, requests, pytest. GET /api/search with params q, category, from, to, sort, page. Tests: (1) Valid request (e.g., q=test&category=Books&page=1); assert 200, response has results array and total or similar. (2) Empty q or invalid category; assert 400 or 200 with empty results per API design. (3) Pagination (page=2); assert 200 and results. Document base URL and response shape in comment.

---

### Q2.5 – CI and maintenance (Concept + prompt)

**CI consideration:** Stable or seeded test data so search returns predictable results (or assert on structure only, not exact content). **Prompt:** Ask for CI-friendly search test: base URL from env, no hardcoded data dependency (or document test data setup); assert response structure or known test index; headless; explicit waits. One happy path and one edge (e.g., empty query) test.

---

## Path 3: Developers — Answers

### Q3.1 – Component or handler (Write)

**Detailed answer (prompt):** Implement GET /api/search handler (Node/Express or Python/Flask). Query params: q (required for search, max 200), category (optional, enum), from, to (optional, date), sort (optional, enum), page (optional, default 1). Validate and sanitize q; validate category/sort enums and date format. Return 200 with body e.g. { results: [...], total, page }. Handle invalid params with 400 or safe defaults. Stub or simple in-memory search for illustration; document assumptions.

---

### Q3.2 – Validation and security (Write)

**Detailed answer (prompt):** Request table: Category (Client/Server/Both), Measure, Recommendation. Include: input validation (q max length, allowed category/sort values, date format); sanitization (XSS, injection in query); rate limiting for search endpoint; safe parsing of query params. Actionable recommendations only.

---

### Q3.3 – Prompt improvement (Improve)

**Detailed improved prompt:** Client: validate q not empty before submit (or allow and show message); max length 200; filter values from allowed set. Server: validate and sanitize all query params; return 400 for invalid enum or date; never inject raw query into SQL/logs. List rules per param; error response format (e.g., 400 with message or field errors).

---

### Q3.4 – Refactor and readability (Write)

**Detailed answer (prompt):** Preserve: API contract (params and response shape). Improve: separate param parsing, validation, and query execution into named functions; constants for enums and max length; clear naming (e.g., parseSearchParams, validateSearchParams, executeSearch). No change in behavior. Output refactored code with short summary of changes.

---

### Q3.5 – API contract (Concept + prompt)

**Why define contract:** Ensures consistent query params and response shape for frontend and tests; avoids ambiguous or missing fields. **Prompt:** Implement GET /api/search with exact contract: params q, category, from, to, sort, page; success 200 with { results: [], total: number, page: number }; validation error 400 with message. Tech choice stated; comment at top with contract summary.

---

## Summary

| Path       | Focus of detailed answer |
|------------|---------------------------|
| QA         | Query, filters, pagination, empty results, table format |
| Automation | Page Object (search, filters, results, pagination), API params, CI data/stability |
| Dev        | Params validation, response structure, sanitization, rate limiting |

Use these answers to grade submissions or to teach strong prompt patterns for search and filter features.
