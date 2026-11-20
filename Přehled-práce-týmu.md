# Sledování postupu projektu (0VP – Tým 4)

Tento dokument sleduje průběh prací, termíny a rozdělení rolí napříč jednotlivými fázemi projektu `UAI.ZeroVP`.

**Legenda rolí:**
- **[AS]** Assigned (Přiřazen k úkolu)
- **[A]** Author (Autor kódu / PR / commitu)
- **[R]** Reviewer (Provedl code review)
- **[M]** Merger (Provedl merge do hlavní větve `main`)

---

## Fáze 1 & 2 (Zadání do 19. 10. 2026)

**Seznam Issues:**
- **0VP-T4-01 (`#1`):** Add unit tests for backend *(PR #3)*
- **0VP-T4-02 (`#2`):** Add persistent logging of the application activities *(PR #4)*
- **0VP-T4-03 (`#5`):** Optimalizace API – Maximální doba odezvy do 500 ms *(PR #8)*
- **0VP-T4-04 (`#6`):** Dokumentace API dle standardu OpenAPI *(PR #7)*
- **0VP-T4-05 (`#9`):** CI/CD Pipeline Setup with GitHub Actions (.NET / C#) *(PR #11)*
- **0VP-T4-06 (`#10`):** Add weekly recurring task creation *(PR #41, zahrnovalo i `#12-1` / `#18`)*

| Člen týmu | #01 (`#1`) | #02 (`#2`) | #03 (`#5`) | #04 (`#6`) | #05 (`#9`) | #06 (`#10`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Datum zadání** | 23. 9. | 23. 9. | 8. 10. | 8. 10. | 19. 10. | 19. 10. |
| **Datum splnění (merge)** | 6. 10. | 7. 10. | 12. 10. *(commit 9. 10.)* | 11. 10. | 21. 10. *(commit 20. 10.)* | **26. 10.** |
| **Deadline** | — | — | — | — | 20. 10. | 25. 10. |
| **Rostislav Černý (TL)** | [R], [M] | [R], [M] | [AS], [A], [M] | [R], [M] | [AS], [A], [M] | [R], [M] |
| **Vojtěch Felinger** | [AS], [A] | — | [R] | [AS], [A] | [R] | — |
| **Alexandr Hemala** | [R] | [AS], [A] | [R] | — | [R] | [AS], [A] |

---

## Fáze 3 (Zadání z 21. 10. 2026)

**Seznam hlavních Issues:**
- **0VP-T4-07 (`#12`):** Add automated security scanning locally and in GitHub Actions CI *(PR #25)*
- **0VP-T4-08 (`#13`):** Implement persistent storage to preserve tasks across application runs *(PR #45)*
- **0VP-T4-09 (`#14`):** Enable running multiple instances on localhost for API *(rozděleno na `#37` / PR #43 a `#38` / PR #47)*
- **0VP-T4-10 (`#15`):** Add user identification to tasks without authentication *(PR #24)*
- **0VP-T4-11 (`#16`):** Implement "My Tasks" user filtering in GET endpoints *(PR #42)*
- **0VP-T4-12 (`#17`):** Add unit and integration tests for new functionality *(rozděleno do sub-issues `#18`, `#20`–`#23`)*
- **0VP-T4-13 (`#19`):** Add docker file and docker-compose file for the solution *(rozděleno na `#39` / PR #44 a `#40` / PR #48)*

**Rozdělení rolí – Hlavní Issues (Fáze 3):**

| Člen týmu | #07 (`#12`) | #08 (`#13`) | #09 (`#14`) | #10 (`#15`) | #11 (`#16`) | #13 Docker (`#19`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Datum zadání** | 21. 10. | 21. 10. | 21. 10. | 21. 10. | 21. 10. | 21. 10. |
| **Datum splnění (merge)** | 25. 10. | **30. 10.** | **31. 10.** *(část 1: 29. 10.)* | 24. 10. | **27. 10.** | **31. 10.** *(část 1: 29. 10.)* |
| **Deadline** | 27. 10. | 27. 10. | 27. 10. | 27. 10. | 27. 10. | 27. 10. |
| **Rostislav Černý (TL)** | [AS], [A] | [R], **[M]** | [AS], [A], **[M]** | [R], [M] | [R], [M] | [AS], [A], **[M]** |
| **Vojtěch Felinger** | [R], [M] | — | [R] | [AS], [A] | [AS], [A] | **[R]** |
| **Alexandr Hemala** | — | [AS], [A] | — | — | — | — |

**Rozdělení rolí – Testy (Sub-issues pro úkol `0VP-T4-12` / `#17`):**

| Člen týmu | #12-1 (`#18`, k 06) | #12-2 (`#20`, k 08) | #12-3 (`#21`, k 09) | #12-4 (`#22`, k 10) | #12-5 (`#23`, k 11) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Datum zadání** | 21. 10. | 21. 10. | 21. 10. | 21. 10. | 21. 10. |
| **Datum splnění (merge)** | **26. 10.** *(PR #41)* | **30. 10.** *(PR #45)* | **31. 10.** *(PR #47)* | 24. 10. *(PR #24)* | **30. 10.** *(PR #46)* |
| **Deadline** | 27. 10. | 27. 10. | 27. 10. | 27. 10. | 27. 10. |
| **Rostislav Černý (TL)** | [R], [M] | [R], **[M]** | [AS], [A], **[M]** | [R], [M] | **[M]** |
| **Vojtěch Felinger** | — | — | **[R]** | [AS], [A] | [AS], [A] |
| **Alexandr Hemala** | [AS], [A] | [AS], [A] | — | — | **[R]** |

---

## Fáze 4 (Zadání z 21.–26. 10. / začátek listopadu 2026)

**Seznam Issues:**
- **0VP-T4-14 (`#49`):** Expose read-only todo queries through MCP server (`/mcp`, nástroje `list_todos`, `get_todo`) *(PR #50)*
- **Dependabot fix (`#35`):** Fix Dependabot configuration to recommend-only (bez automatických PR/branchí) *(PR #36; související revert PR #34 po merge PR #26)*

| Člen týmu | #14 MCP (`#49`) | Dependabot fix (`#35`) |
| :--- | :---: | :---: |
| **Datum zadání** | — *(commity 6. 11.)* | 26. 10. |
| **Datum splnění (merge)** | **9. 11.** *(PR #50)* | **26. 10.** *(PR #36)* |
| **Deadline** | — | — |
| **Rostislav Černý (TL)** | **[R], [M]** | **[A], [M]** |
| **Vojtěch Felinger** | **[R]** | **[R]** |
| **Alexandr Hemala** | **[A]** | — |

---

## Fáze 5 – Agentní pipeline & benchmark (založeno 12. 11. 2026)

**Seznam Issues:**
- **0VP-T4-15 (`#51`):** Initialize Agentic Package & Orchestrator Skill *(PR #57)*
- **0VP-T4-16 (`#52`):** Implement Issue Ingestion & Git Branching Agent *(PR #58)*
- **0VP-T4-17 (`#53`):** Develop `.NET 10` C# Implementation Agent & Grounding Rules *(PR #59)*
- **0VP-T4-18 (`#54`):** Build QA & Automated Self-Healing Mechanism *(PR #62)*
- **0VP-T4-19 (`#55`):** Implement Documentation Sync & PR Release Agent *(PR #63)*
- **0VP-T4-21 (`#60`):** Fix `.editorconfig` violations so `dotnet format --verify-no-changes` passes *(PR #61)*
- **0VP-T4-20 (`#56`):** Execute Benchmark Analysis, Unattended Run Transcript & Technical Report *(částečně PR #64 + běh `s-copilot` nad `#65` v PR #66; zbývající běhy a report přeneseny do `0VP-T4-F01` / `#67`)*
- **0VP-T4-S1 (`#65`):** Add overdue todos query endpoint *(syntetický benchmark úkol pro `s-copilot`, PR #66)*

| Člen týmu | #15 (`#51`) | #16 (`#52`) | #17 (`#53`) | #18 (`#54`) | #19 (`#55`) | #21 (`#60`) | #20 (`#56`) | #S1 (`#65`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Datum zadání** | 12. 11. | 12. 11. | 12. 11. | 12. 11. | 12. 11. | 16. 11. | 12. 11. | 18. 11. |
| **Datum splnění (merge)** | **12. 11.** | **15. 11.** | **16. 11.** | **17. 11.** | **17. 11.** | **16. 11.** | **18. 11.** *(částečně, viz `#67`)* | **19. 11.** |
| **Deadline** | — | — | — | — | — | — | — | — |
| **Rostislav Černý (TL)** | **[A]** | **[A]** | **[R], [M]** | **[R], [M]** | **[R], [M]** | **[A]** | — | **[R]** |
| **Vojtěch Felinger** | **[R]** | **[R], [M]** | **[A]** | **[A]** | **[A]** | **[R], [M]** | **[R], [M]** *(PR #64)* | — |
| **Alexandr Hemala** | — | — | — | — | — | — | **[A]** *(PR #64, `s-copilot`)* | **[A], [M]** |

---

## Fáze 6 – Výstupní QA audit & stabilizace (`0VP-T4-F01` až `0VP-T4-F19`, založeno 20. 11. 2026)

Na základě výstupního auditu kódu, uzavřených issues, review komentářů a git historie bylo založeno **19 nápravných issues**.

### Plán realizace ve vlnách
1. **Vlna 1 (Paralelně ihned):** `F10` *(Kritická bezpečnost)*, `F03`, `F04`, `F05`, `F07`, `F09`, `F14`, `F16`, `F18`.
2. **Vlna 2 (Paralelně s koordinací):** `F08` *(sloučit před `F13` a `F15` kvůli přejmenování souboru)*, `F02` *(po `F07`, koordinace `ci.yml` s `F06`)*, `F06`, `F11` + `F12` *(koordinace `SaveAsync`)*, `F13`, `F15`.
3. **Vlna 3 (Sekvenční konsolidace):** `F17` *(po změnách repozitářů a kontroleru)*, `F19` *(finální úklid dokumentace a `.editorconfig`)*.
4. **Vlna 4 (Finální brána):** `F01` *(dokončení benchmark běhů a technického reportu po opravě pipeline, metrik a `README.md`)*.

### Tabulka závislostí a stavu

| Fix ID | GH Issue | Název | Typ | Priorita | Režim řešení | Blokováno čím | Blokuje / Poznámka ke koordinaci |
| :--- | :---: | :--- | :---: | :---: | :--- | :--- | :--- |
| **0VP-T4-F01** | `#67` | Complete remaining benchmark runs, unattended transcript, and technical report | `bug` | Vysoká | Sekvenční (Vlna 4) | `F02` (`#68`), `F07` (`#72`), `F09` (`#74`), `F19` (`#81`) | — *(finální akceptační brána)* |
| **0VP-T4-F02** | `#68` | Finish `.claude/skills` registration, subagent wiring, CI sync check, and E2E verification | `tech-debt` | Vysoká | Vlna 2 | Měkce `F07` (`#72`) | `F01` (`#67`); koordinovat `ci.yml` s `F06` (`#71`) |
| **0VP-T4-F03** | `#69` | Enforce strict offset validation on `asOfUtc` and fix 400 OpenAPI schema in `GET /api/todos/overdue` | `bug` | Střední | Paralelně (Vlna 1) | — | `F19` (`#81`); koordinovat `TodosController.cs` s `F04`, `F13` (`#76`) |
| **0VP-T4-F04** | *(doplnit)* | Trim `userId` filter, add missing `UserId` tests, and update HTTP/docs examples | `bug` | Střední | Paralelně (Vlna 1) | — | `F17` (`#79`), `F19` (`#81`); koordinovat `TodosController.cs` s `F03` (`#69`), `F13` (`#76`) |
| **0VP-T4-F05** | `#70` | Incorporate missed review doc updates (logging, Docker 502 behavior, MCP caveats) | `tech-debt` | Nízká | Paralelně (Vlna 1) | — | Koordinovat `docs/mcp.md` s `F10` |
| **0VP-T4-F06** | `#71` | Complete CI workflow follow-ups, `docs/ci-pipeline.md` sync, and `FullApiPerformanceTests` improvements | `tech-debt` | Střední | Paralelně (Vlna 2) | — | `F19` (`#81`); koordinovat `ci.yml` s `F02` (`#68`) |
| **0VP-T4-F07** | `#72` | Align `csharp-implementer.md` and `architecture.md` after baseline fix (`#60`) | `tech-debt` | Střední | Paralelně (Vlna 1) | — | `F02` (`#68`), `F01` (`#67`) |
| **0VP-T4-F08** | `#73` | Remove brittle testhost detection in `Program.cs` and rename `Sharedjsonfiletodorepository.cs` | `tech-debt` | Nízká | Vlna 2 *(sloučit brzy)* | — | `F17` (`#79`); sloučit před `F13` (`#76`) a `F15` (`#78`) |
| **0VP-T4-F09** | `#74` | Fix `collect-run-metrics.ps1` crash on non-zero dotnet format/test exit codes and include renamed files | `bug` | Střední | Paralelně (Vlna 1) | — | `F01` (`#67`) |
| **0VP-T4-F10** | *(doplnit)* | Prevent unauthenticated MCP exposure in `docker-compose.yml` | `security` | **Kritická** | Paralelně (Vlna 1 – ihned) | — | Koordinovat `docs/mcp.md` s `F05` (`#70`) |
| **0VP-T4-F11** | *(doplnit)* | Preserve corrupted `todos.json` backup, guard null items, and fix `LoadAsync` log | `bug` | Vysoká | Paralelně (Vlna 1/2) | — | `F17` (`#79`); koordinovat `SaveAsync` s `F12` (`#75`) |
| **0VP-T4-F12** | `#75` | Eliminate sync-over-async deadlock risk and non-atomic writes in `TodoPersistenceHostedService` | `bug` | Vysoká | Paralelně (Vlna 2) | — | Koordinovat `SaveAsync` / `PhysicalFileStorage` s `F11` |
| **0VP-T4-F13** | `#76` | Fix 'last write wins' race condition on PUT/Complete and allow clearing `UserId` | `bug` | Střední | Vlna 2 | Doporučeno po `F08` (`#73`) | `F17` (`#79`); koordinovat `TodosController.cs` s `F03` (`#69`), `F04` |
| **0VP-T4-F14** | `#77` | Mitigate log injection on `Title`, silent `DropWrite` log loss, and premature `FileLogging:Enabled` check | `security` | Střední | Paralelně (Vlna 1) | — | — |
| **0VP-T4-F15** | `#78` | Replace blocking sync I/O and `Thread.Sleep` inside lock in `SharedJsonFileTodoRepository` | `bug` | Střední | Vlna 2 | Doporučeno po `F08` (`#73`) | `F17` (`#79`) |
| **0VP-T4-F16** | *(doplnit)* | Enforce `main` branch protection, clean orphan branches, and align git/PR conventions | `tech-debt` | Vysoká | Paralelně (Vlna 1) | — | — *(nastavuje pravidla pro další PR)* |
| **0VP-T4-F17** | `#79` | Deduplicate repository query logic, controller `userId` filter, and test helpers | `tech-debt` | Střední | Sekvenční (Vlna 3) | `F04`, `F08` (`#73`), `F11`, `F13` (`#76`), `F15` (`#78`) | — |
| **0VP-T4-F18** | `#80` | Isolate and clean up temp log directory in `LogTestHelpers` and dispose `WebApplicationFactory` in tests | `tech-debt` | Střední | Paralelně (Vlna 1) | — | `F19` (`#81`, `README_TESTS.md`) |
| **0VP-T4-F19** | `#81` | Remove obsolete comments, `#pragma warning disable CS0618`, `README.md` `.editorconfig` violations, and update `README_TESTS.md` | `tech-debt` | Nízká | Sekvenční (Vlna 3) | `F03` (`#69`), `F04`, `F06` (`#71`), `F18` (`#80`) | `F01` (`#67`) |