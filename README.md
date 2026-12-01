# QA Practice Portfolio

Hands-on QA portfolio: API test design and automation, bug reporting, and cloud fundamentals. Each section explains what it demonstrates—and what it does not.

## API testing and automation — JSONPlaceholder

**What it demonstrates:** Test design with scripted Postman JavaScript assertions, plus practice executing requests through the Postman Collection Runner.

- **Nine documented API test cases** cover positive and negative GET requests, boundary checks at the edge of the user dataset, response fields and types, a response-time threshold of **under 1000 ms** (approximately **19 ms observed**), Content-Type, and POST response validation.
- Tests use Postman JavaScript assertions to check HTTP status codes, response fields, data types, response time, Content-Type, and POST response values.
- Collection variables (`baseUrl` and `userId`) are referenced in some requests to support reuse rather than hardcoding every URL.
- **Latest documented Collection Runner result:** 13 tests passed, 0 failed, 0 skipped, 0 errors. This is a reported practice-run result, **not** a new run performed on this commit. The test-case notes clarify that one request had no assertions; the Runner's test count should not be interpreted as 13 distinct assertions.
- **Two contract observations, not confirmed defects:** a POST with missing fields returned `201`, and a string `userId` was accepted. JSONPlaceholder does not specify a strict field-validation contract for these cases.

**Reproduction note:** The checked-in `POSTMAN.json` export currently has **empty values** for `baseUrl` and `userId`; set these to `https://jsonplaceholder.typicode.com` and `1` in Postman before running requests that reference them. Some other requests use absolute URLs. The exported collection also contains an assertion expecting an invalid `userId` to be rejected; the documented observation says the API instead accepted it. That mismatch is retained as learning evidence, not described as a passing check.

**What it does not demonstrate:** A code-based API automation framework, production API ownership, authenticated API testing, or a CI/CD pipeline.

**Files and evidence:**
- [API test cases](api-test-cases/)
- [Postman collection](POSTMAN.json)
- [Postman demo recording 1](postman.mp4) · [Postman demo recording 2](postman2.mp4)

## Bug reporting — Jira

**What it demonstrates:** Three issues identified during hands-on **manual interface testing** of ActionModel, documented with reproduction steps, expected versus actual results, severity and priority, environment details, and screenshot or screen-recording evidence.

| Issue | Observed behavior | Severity |
| --- | --- | --- |
| SCRUM-5 | X account connection task reported as failed | Medium |
| SCRUM-7 | Selected tag not displayed after selection | Low |
| SCRUM-8 | Save as draft reports missing domain | Medium |

**Skills:** Bug reporting, reproduction steps, severity and priority classification, evidence collection, and Jira issue tracking.

**What it does not demonstrate:** Automated UI regression coverage or production defect ownership.

**Files:** [Jira bug reports](jira-bug-reports/)

## Cloud fundamentals

**What it demonstrates:** AWS Cloud Quest labs and architecture exercises in [AWS-hands-on-projects](https://github.com/sopskistar/AWS-hands-on-projects). AWS Certified Cloud Practitioner (**August 2023**, as reported by the portfolio owner).

**What it does not demonstrate:** Deployment or operation of a production cloud application, production monitoring, disaster recovery, or independently verified cloud infrastructure ownership.

## Scope and limits

This is a **practice-work portfolio**. Professional QA background is freelance **manual testing at Test IO, 2020–2021** (owner-reported, not independently verified by these files).

- API automation here means **scripted Postman assertions and Collection Runner execution**—not Playwright, Cypress, or Selenium automation in *this repository*.
- **No CI/CD pipeline is claimed for this repository.**
- Jira interface testing was **manual**.
- No production monitoring or disaster recovery experience is claimed.

A separate project, [playwright-qa](https://github.com/sopskistar/playwright-qa), contains Playwright/TypeScript browser automation and a GitHub Actions workflow. Its scope and evidence are documented in its own README.

## Authentication and credentials

**JSONPlaceholder API exercises:** The checked-in Postman collection sends requests to public JSONPlaceholder endpoints. No OAuth flow, API key, bearer token, login endpoint, token refresh, or token persistence is implemented in the collection. `baseUrl` and `userId` are request configuration variables, **not secrets or access tokens**.

**ActionModel/Jira:** This repository contains summarized bug reports, not the ActionModel application source code or Jira authentication configuration. Their sign-in, session, and credential-handling mechanisms cannot be determined from these files. No secrets should be committed to this practice repository.
