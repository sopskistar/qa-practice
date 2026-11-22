# qa-practice
QA engineering practice portfolio covering bug reporting, test cases, API testing, and automation.

---

## Cloud Engineering & DevOps

*Evidence-based project scope. This section is deliberately explicit when an app is a scaffold, learning lab or local QA project.*

### Cloud platforms
- Independent API and software QA exercises, not a deployed application or cloud hosting project.

### DevOps & CI/CD
- Postman collection and written API/bug test cases evidence manual/test design practice; no production build pipeline is claimed.

### Networking & API engineering
- HTTP request/response testing through Postman and QA scenarios supports API troubleshooting foundations.

### Monitoring & reliability
- Bug reporting, reproduction steps and test case documentation support quality assurance; no production monitoring or disaster recovery experience claimed.

### Architecture & infrastructure diagram

```mermaid
flowchart LR
  T[QA test cases] --> P[Postman collection]
  P --> A[HTTP API under test]
  T --> B[Bug reports and repro notes]
```

**Deployment:** Practice repository — no deployment applicable

**Technical documentation:** [Postman collection](POSTMAN.json) · [API cases](api-test-cases/) · [Bug reports](jira-bug-reports/).

**Limitations:** Keep this under QA/testing evidence, not professional cloud operations.
