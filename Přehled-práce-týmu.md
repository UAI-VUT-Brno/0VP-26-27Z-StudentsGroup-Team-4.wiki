**Legenda rolí:**

- **[AS]** Assigned (Přiřazen k úkolu)
- **[A]** Author (Autor kódu/commitu)
- **[R]** Reviewer (Provedl code review)
- **[M]** Merger (Provedl merge do hlavní větve)

### Fáze 1 & 2 (Zadání do 19. 10.)

**Seznam Issues:**

- **0VP-T4-01:** Add unit tests for backend
- **0VP-T4-02:** Add persistent logging of the application activities
- **0VP-T4-03:** Optimalizace API – Maximální doba odezvy do 500 ms
- **0VP-T4-04:** Dokumentace API dle standardu OpenAPI
- **0VP-T4-05:** CI/CD Pipeline Setup with GitHub Actions (.NET / C#)
- **0VP-T4-06:** Add weekly recurring task creation

| Člen týmu                | Issue #1  | Issue #2  | Issue #3       | Issue #4  | Issue #5       | Issue #6  |
| ------------------------ | --------- | --------- | -------------- | --------- | -------------- | --------- |
| Datum zadání             | 23.9.     | 23.9.     | 8.10.          | 8.10.     | 19.10.         | 19.10.    |
| Datum splnění            | 6.10.     | 7.10      | 9.10.          | 11.10.    | 20.10.         |           |
| Deadline                 | xxx       | xxx       | xxx            | xxx       | 20.10.         | 25.10.    |
| **Rostislav Černý** (TL) | [R], [M]  | [R], [M]  | [AS], [A], [M] | [R], [M]  | [AS], [A], [M] | [M], [R]  |
| **Vojtěch Felinger**     | [AS], [A] |           | [R]            | [AS], [A] | [R]            |           |
| **Alexandr Hemala**      | [R]       | [AS], [A] | [R]            |           | [R]            | [AS], [A] |

---

**Fáze 3 (Zadání z 21. 10. 2026)**

**Seznam nových Issues a Sub-issues:**

- **0VP-T4-07:** Add automated security scanning locally and in GitHub Actions CI
- **0VP-T4-08:** Implement persistent storage to preserve tasks across application runs
- **0VP-T4-09:** Enable running multiple instances on localhost for API
- **0VP-T4-10:** Add user identification to tasks without authentication
- **0VP-T4-11:** Implement "My Tasks" user filtering in GET endpoints
- **0VP-T4-12:** Add unit and integration tests for new functionality *(Rozděleno do sub-issues)*
  * *12-1: Testy pro 0VP-T4-06*
  * *12-2: Testy pro 0VP-T4-08*
  * *12-3: Testy pro 0VP-T4-09*
  * *12-4: Testy pro 0VP-T4-10*
  * *12-5: Testy pro 0VP-T4-11*
- **0VP-T4-13:** Add docker file and docker-compose file for the solution

**Rozdělení rolí - Hlavní Issues (Fáze 3):**

| Člen týmu                | #07       | #08       | #09       | #10       | #11       | #13 (Docker) |
| ------------------------ | --------- | --------- | --------- | --------- | --------- | ------------ |
| Datum zadání             | 21.10.    | 21.10.    | 21.10.    | 21.10.    | 21.10.    | 21.10.       |
| Datum splnění            | 25.10.    |           |           | 24.10.    |           |              |
| Deadline                 | 27.10.    | 27.10.    | 27.10.    | 27.10.    | 27.10.    | 27.10.       |
| **Rostislav Černý** (TL) | [AS], [A] | [R]       | [AS], [A] | [R], [M]  | [R], [M]  | [AS], [A]    |
| **Vojtěch Felinger**     | [R], [M]  |           | [R]       | [AS], [A] | [AS], [A] |              |
| **Alexandr Hemala**      |           | [AS], [A] |           |           |           |              |

**Rozdělení rolí - Testy (Sub-issues pro úkol #12):**

| Člen týmu                | #12-1 (k 06) | #12-2 (k 08) | #12-3 (k 09) | #12-4 (k 10) | #12-5 (k 11) |
| ------------------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| Datum zadání             | 21.10.       | 21.10.       | 21.10.       | 21.10.       | 21.10.       |
| Datum splnění            |              |              |              | 24.10.       |              |
| Deadline                 | 27.10.       | 27.10.       | 27.10.       | 27.10.       | 27.10.       |
| **Rostislav Černý** (TL) | [R], [M]     | [R]          | [AS], [A]    | [R], [M]     |              |
| **Vojtěch Felinger**     |              |              |              | [AS], [A]    | [AS], [A]    |
| **Alexandr Hemala**      | [AS], [A]    | [AS], [A]    |              |              |              |

---

**Fáze 4 (Zadání z 21.–26. 10. 2026)** ⚠️ *doplnit/ověřit – nejde dohledat přes GitHub web (blokováno pro filtrované výpisy)*

**Seznam nových Issues:**

- **0VP-T4-14:** Expose read-only todo queries through MCP server (`/mcp`, nástroje `list_todos`, `get_todo`)
- **—:** Fix Dependabot configuration to recommend-only (bez automatických PR/branchí)

| Člen týmu                | #14 (MCP) |
| ------------------------ | --------- |
| Datum zadání             |           |
| Datum splnění            |           |
| Deadline                 |           |
| **Rostislav Černý** (TL) | ?         |
| **Vojtěch Felinger**     | ?         |
| **Alexandr Hemala**      | ?         |

---

**Fáze 5 – nové issues (založeno 12. 11. 2026)** ⚠️ *otevřené, zatím bez přiřazení*

**Seznam nových Issues:**

- **0VP-T4-16:** Implement Issue Ingestion & Git Branching Agent
- **0VP-T4-17:** Develop .NET 10 C# Implementation Agent & Grounding Rules
- **0VP-T4-18:** Build QA & Automated Self-Healing Mechanism
- **0VP-T4-19:** Implement Documentation Sync & PR Release Agent
- **0VP-T4-20:** Execute Benchmark Analysis, Unattended Run Transcript & Technical Report

| Člen týmu                | #16 | #17 | #18 | #19 | #20 |
| ------------------------ | --- | --- | --- | --- | --- |
| Datum zadání             | 12.11. | 12.11. | 12.11. | 12.11. | 12.11. |
| Datum splnění            |     |     |     |     |     |
| Deadline                 |     |     |     |     |     |
| **Rostislav Černý** (TL) |     |     |     |     |     |
| **Vojtěch Felinger**     |     |     |     |     |     |
| **Alexandr Hemala**      |     |     |     |     |     |