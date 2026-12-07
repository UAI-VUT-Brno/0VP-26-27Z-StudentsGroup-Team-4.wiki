# Sledování postupu projektu (0VP – Tým 4)

Tento dokument sleduje kompletní průběh prací, termíny a rozdělení rolí napříč všemi fázemi projektu **`UAI.ZeroVP`** (`main` @ `cf39ac7` + finální report `#141`).

Všichni tři členové týmu se aktivně podíleli na vývoji od prvního sprintu až po finální akceptační brány; rozdíly v surovém počtu commitů nebo řádků odrážejí náročnost implementovaných subsystémů a rozdělení rolí (architektura logování/perzistence/MCP/benchmarků vs. hlavní code review & spolehlivost vs. Docker/CI infrastruktura & orchestrace/kontrola AI agentů).

**Legenda rolí:**
- `[AS]` **Assigned** (Přiřazen k úkolu)
- `[A]` **Author** (Autor kódu / PR / commitu)
- `[AI]` **Copilot / Agent Execution** (Vygenerováno agentem `/issue-to-pr` či Copilotem pod dohledem a kontrolou člena týmu)
- `[R]` **Reviewer** (Provedl code review)
- `[M]` **Merger** (Provedl merge do hlavní větve `main`)

---

## Fáze 1 & 2 – Základ API, testy, logování, OpenAPI a CI (22. 9. – 26. 10. 2026)

**Seznam Issues:**
- `0VP-T4-01 (#1)`: Add unit tests for backend (PR `#3`)
- `0VP-T4-02 (#2)`: Add persistent logging of the application activities (PR `#4`)
- `0VP-T4-03 (#5)`: Optimalizace API – Maximální doba odezvy do 500 ms (PR `#8`)
- `0VP-T4-04 (#6)`: Dokumentace API dle standardu OpenAPI (PR `#7`)
- `0VP-T4-05 (#9)`: CI/CD Pipeline Setup with GitHub Actions (.NET / C#) (PR `#11`)
- `0VP-T4-06 (#10)`: Add weekly recurring task creation (PR `#41`, zahrnovalo i `#12-1` / `#18`)

| Člen týmu | `#01 (#1)` | `#02 (#2)` | `#03 (#5)` | `#04 (#6)` | `#05 (#9)` | `#06 (#10)` |
|---|---|---|---|---|---|---|
| Datum zadání | 23. 9. | 23. 9. | 8. 10. | 8. 10. | 19. 10. | 19. 10. |
| Datum splnění (merge) | 6. 10. | 7. 10. | 12. 10. *(commit 9. 10.)* | 11. 10. | 21. 10. *(commit 20. 10.)* | 26. 10. |
| Deadline | — | — | — | — | 20. 10. | 25. 10. |
| **Rostislav Černý (TL)** | `[R]`, `[M]` | `[R]`, `[M]` | `[AS]`, `[A]`, `[M]` | `[R]`, `[M]` | `[AS]`, `[A]`, `[M]` | `[R]`, `[M]` |
| **Vojtěch Felinger** | `[AS]`, `[A]` | — | `[R]` | `[AS]`, `[A]` | `[R]` | — |
| **Alexandr Hemala** | `[R]` | `[AS]`, `[A]` | `[R]` | — | `[R]` | `[AS]`, `[A]` |

---

## Fáze 3 – Funkční sprinty, perzistence, více instancí & Docker (21. 10. – 31. 10. 2026)

**Seznam hlavních Issues:**
- `0VP-T4-07 (#12)`: Add automated security scanning locally and in GitHub Actions CI (PR `#25`)
- `0VP-T4-08 (#13)`: Implement persistent storage to preserve tasks across application runs (PR `#45`)
- `0VP-T4-09 (#14)`: Enable running multiple instances on localhost for API (rozděleno na `#37` / PR `#43` a `#38` / PR `#47`)
- `0VP-T4-10 (#15)`: Add user identification to tasks without authentication (PR `#24`)
- `0VP-T4-11 (#16)`: Implement "My Tasks" user filtering in GET endpoints (PR `#42`)
- `0VP-T4-12 (#17)`: Add unit and integration tests for new functionality (sub-issues `#18`, `#20`–`#23`)
- `0VP-T4-13 (#19)`: Add docker file and docker-compose file for the solution (rozděleno na `#39` / PR `#44` a `#40` / PR `#48`)

| Člen týmu | `#07 (#12)` | `#08 (#13)` | `#09 (#14)` | `#10 (#15)` | `#11 (#16)` | `#13 Docker (#19)` |
|---|---|---|---|---|---|---|
| Datum zadání | 21. 10. | 21. 10. | 21. 10. | 21. 10. | 21. 10. | 21. 10. |
| Datum splnění (merge) | 25. 10. | 30. 10. | 31. 10. *(část 1: 29. 10.)* | 24. 10. | 27. 10. | 31. 10. *(část 1: 29. 10.)* |
| Deadline | 27. 10. | 27. 10. | 27. 10. | 27. 10. | 27. 10. | 27. 10. |
| **Rostislav Černý (TL)** | `[AS]`, `[A]` | `[R]`, `[M]` | `[AS]`, `[A]`, `[M]` | `[R]`, `[M]` | `[R]`, `[M]` | `[AS]`, `[A]`, `[M]` |
| **Vojtěch Felinger** | `[R]`, `[M]` | — | `[R]` | `[AS]`, `[A]` | `[AS]`, `[A]` | `[R]` |
| **Alexandr Hemala** | — | `[AS]`, `[A]` | — | — | — | — |

**Rozdělení rolí – Testy (sub-issues pro `0VP-T4-12 / #17`):**

| Člen týmu | `#12-1 (#18, k 06)` | `#12-2 (#20, k 08)` | `#12-3 (#21, k 09)` | `#12-4 (#22, k 10)` | `#12-5 (#23, k 11)` |
|---|---|---|---|---|---|
| Datum zadání | 21. 10. | 21. 10. | 21. 10. | 21. 10. | 21. 10. |
| Datum splnění (merge) | 26. 10. (`#41`) | 30. 10. (`#45`) | 31. 10. (`#47`) | 24. 10. (`#24`) | 30. 10. (`#46`) |
| **Rostislav Černý (TL)** | `[R]`, `[M]` | `[R]`, `[M]` | `[AS]`, `[A]`, `[M]` | `[R]`, `[M]` | `[M]` |
| **Vojtěch Felinger** | — | — | `[R]` | `[AS]`, `[A]` | `[AS]`, `[A]` |
| **Alexandr Hemala** | `[AS]`, `[A]` | `[AS]`, `[A]` | — | — | `[R]` |

---

## Fáze 4 – Před-agentní kolo oprav & MCP server (25. 10. – 9. 11. 2026)

Před spuštěním prací na agentech proběhla stabilizace správy závislostí (revert předčasně sloučeného Dependabot PR `#26` v PR `#34`, přepnutí Dependabotu do recommend-only režimu v `#35` / PR `#36` a uzavření PR `#27`–`#33`) a implementace read-only MCP serveru (`/mcp`).

| Člen týmu | Revert `#26` (PR `#34`) | Dependabot fix (`#35` / PR `#36`) | `#14 MCP (#49 / PR #50)` |
|---|---|---|---|
| Datum zadání | 25. 10. | 26. 10. | — *(commity 6. 11.)* |
| Datum splnění (merge) | 25. 10. | 26. 10. | 9. 11. |
| **Rostislav Černý (TL)** | `[A]` | `[AS]`, `[A]`, `[M]` | `[R]`, `[M]` |
| **Vojtěch Felinger** | `[R]`, `[M]` | `[R]` | `[R]` |
| **Alexandr Hemala** | — | — | `[A]` |

---

## Fáze 5 – Agentní pipeline (`/issue-to-pr`) & úvodní benchmark (12. 11. – 19. 11. 2026)

**Seznam Issues:**
- `0VP-T4-15 (#51)`: Initialize Agentic Package & Orchestrator Skill (PR `#57`)
- `0VP-T4-16 (#52)`: Implement Issue Ingestion & Git Branching Agent (PR `#58`)
- `0VP-T4-17 (#53)`: Develop .NET 10 C# Implementation Agent & Grounding Rules (PR `#59`)
- `0VP-T4-18 (#54)`: Build QA & Automated Self-Healing Mechanism (PR `#62`)
- `0VP-T4-19 (#55)`: Implement Documentation Sync & PR Release Agent (PR `#63`)
- `0VP-T4-21 (#60)`: Fix `.editorconfig` violations (`dotnet format --verify-no-changes`) (PR `#61`)
- `0VP-T4-20 (#56)`: Execute Benchmark Analysis, Unattended Run Transcript & Technical Report (PR `#64`, `s-copilot` v PR `#66`; zbývající běhy dokončeny pod `#67`)
- `0VP-T4-S1 (#65)`: Add overdue todos query endpoint (syntetický úkol pro `s-copilot`, PR `#66`)

| Člen týmu | `#15 (#51)` | `#16 (#52)` | `#17 (#53)` | `#18 (#54)` | `#19 (#55)` | `#21 (#60)` | `#20 (#56)` | `#S1 (#65)` |
|---|---|---|---|---|---|---|---|---|
| Datum zadání | 12. 11. | 12. 11. | 12. 11. | 12. 11. | 12. 11. | 16. 11. | 12. 11. | 18. 11. |
| Datum splnění (merge) | 13. 11. | 15. 11. | 16. 11. | 17. 11. | 17. 11. | 16. 11. | 18. 11. *(částečně, viz `#67`)* | 19. 11. |
| **Rostislav Černý (TL)** | `[A]` | `[A]` | `[R]`, `[M]` | `[R]`, `[M]` | `[R]`, `[M]` | `[A]` | — | `[R]` |
| **Vojtěch Felinger** | `[R]` | `[R]`, `[M]` | `[A]` | `[A]` | `[A]` | `[R]`, `[M]` | `[R]`, `[M]` (`#64`) | — |
| **Alexandr Hemala** | — | — | — | — | — | — | `[A]` (`#64`) | `[A]`, `[AI]`, `[M]` (`#66`) |

---

## Fáze 6 – Interní QA audit & stabilizace (`0VP-T4-F01` až `0VP-T4-F19`, 20. 11. – 6. 12. 2026)

Na základě interního QA auditu kódu, uzavřených issues, review komentářů a git historie bylo vyřešeno všech 19 nápravných issues (hlavní stabilizační kolo proběhlo 20. 11. – 1. 12. 2026; finální benchmark `#67` byl uzavřen 6. 12. 2026 v PR `#156`).

| Fix ID | Issue | PR | Název | Stav | Autor `[A]` | Reviewer `[R]` | Merger `[M]` | Merge |
|---|---|---|---|---|---|---|---|---|
| `0VP-T4-F01` | `#67` | `#156` | Complete remaining benchmark runs, unattended transcript & technical report | Hotovo | Alexandr Hemala | Rostislav Černý | Rostislav Černý | 6. 12. |
| `0VP-T4-F02` | `#68` | `#99`, `#109` | Finish `.claude/skills` registration, CI sync check & E2E verification | Hotovo | Vojtěch Felinger | Rostislav Černý | Rostislav Černý | 22. / 29. 11. |
| `0VP-T4-F03` | `#69` | `#86` | Enforce strict offset validation on `asOfUtc` & 400 OpenAPI schema | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 22. 11. |
| `0VP-T4-F04` | `#82` | `#89` | Trim `userId` filter, add UserId tests & update HTTP/docs examples | Hotovo | Rostislav Černý | Vojtěch Felinger | Rostislav Černý | 22. 11. |
| `0VP-T4-F05` | `#70` | `#87` | Incorporate missed review doc updates (logging, Docker 502, MCP) | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 22. 11. |
| `0VP-T4-F06` | `#71` | `#93` | Complete CI workflow follow-ups, `ci-pipeline.md` & perf tests | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 22. 11. |
| `0VP-T4-F07` | `#72` | `#94` | Align `csharp-implementer.md` and `architecture.md` after `#60` | Hotovo | Vojtěch Felinger | Rostislav Černý | Rostislav Černý | 22. 11. |
| `0VP-T4-F08` | `#73` | `#102` | Remove brittle testhost detection & rename `SharedJsonFileTodoRepository` | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 27. 11. |
| `0VP-T4-F09` | `#74` | `#91` | Fix `collect-run-metrics.ps1` exit-code handling & renamed files | Hotovo | Alexandr Hemala | Rostislav Černý | Rostislav Černý | 21. 11. |
| `0VP-T4-F10` | `#83` | `#88` | Prevent unauthenticated MCP exposure in `docker-compose.yml` | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 22. 11. |
| `0VP-T4-F11` | `#84` | `#97` | Preserve corrupted `todos.json` backup, guard null items & LoadAsync log | Hotovo | Vojtěch Felinger | Rostislav Černý | Rostislav Černý | 22. 11. |
| `0VP-T4-F12` | `#75` | `#100` | Eliminate sync-over-async deadlock risk & make saves atomic | Hotovo | Vojtěch Felinger | Rostislav Černý | Rostislav Černý | 22. 11. |
| `0VP-T4-F13` | `#76` | `#116` | Close `PUT`/complete race condition with optimistic concurrency | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 1. 12. |
| `0VP-T4-F14` | `#77` | `#95` | Mitigate log injection (CWE-117), silent DropWrite loss & options check | Hotovo | Vojtěch Felinger | Rostislav Černý | Rostislav Černý | 22. 11. |
| `0VP-T4-F15` | `#78` | `#98` | Replace blocking sync I/O & `Thread.Sleep` in `SharedJsonFileTodoRepository` | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 22. 11. |
| `0VP-T4-F16` | `#85` | — | Enforce `main` branch protection, clean branches & align conventions | Hotovo | Rostislav Černý *(repo settings)* | — | — | 20. 11. |
| `0VP-T4-F17` | `#79` | `#117` | Deduplicate repository queries, `userId` filter & test helpers | Hotovo | Vojtěch Felinger | Rostislav Černý | Rostislav Černý | 1. 12. |
| `0VP-T4-F18` | `#80` | `#96` | Isolate/clean temp log directory & dispose `WebApplicationFactory` | Hotovo | Vojtěch Felinger | Rostislav Černý | Rostislav Černý | 22. 11. |
| `0VP-T4-F19` | `#81` | `#118` | Remove obsolete comments, `CS0618` pragmas & mixed-language text | Hotovo | Rostislav Černý | Vojtěch Felinger | Vojtěch Felinger | 1. 12. |

*(Průběžně byly navíc doplněny benchmark záznamy v PR `#104` [23. 11., A: Alexandr Hemala, R/M: Rostislav Černý] a PR `#115` [1. 12., A: Alexandr Hemala, R/M: Rostislav Černý].)*

---

## Fáze 7 – `/review-pr` agent, portování pro VS Code Copilot & vyhodnocení (29. 11. – 3. 12. 2026)

| Úkol / Issue            | PR                                     | Popis                                                                                                                       | Autor `[A]`                                         | Reviewer `[R]`                  | Merger `[M]`     | Datum     |
| ----------------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------- | ---------------- | --------- |
| `0VP-T4-22 (#110)`      | `#111`                                 | Finalize project documentation for public review                                                                            | Vojtěch Felinger                                    | Rostislav Černý                 | Rostislav Černý  | 29. 11.   |
| `0VP-T4-23 (#112)`      | `#119`                                 | Add `SOUL.md` and `/review-pr` C# code reviewer agent                                                                       | Rostislav Černý                                     | `/review-pr` test (`FelingerV`) | Vojtěch Felinger | 2. 12.    |
| `0VP-T4-F02b (#103)`    | `#120`                                 | Enable `/issue-to-pr` subagents in VS Code Copilot                                                                          | Rostislav Černý                                     | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 2. 12.    |
| `0VP-T4-24 (#113)`      | `#125`                                 | Write `/issue-to-pr` evaluation report (`docs/issue-to-pr.md`)                                                              | Rostislav Černý                                     | Vojtěch Felinger                | Vojtěch Felinger | 3. 12.    |
| Benchmark/E2E/Demo běhy | `#107`, `#108`, `#114`, `#123`, `#124` | Záměrně **uzavřené** bez merge jako důkazní záznamy (`s-autonomous`, Claude E2E `#101`, `h-autonomous`, demo `#121`/`#122`) | `[AI]` pod účty A. Hemaly, V. Felingera, R. Černého | R. Černý / `/review-pr`         | *(uzavřeno)*     | 1.–2. 12. |

---

## Fáze 8 – Nápravná vlna po hloubkovém auditu (`0VP-T4-R1a` až `R12`, 4. 12. – 7. 12. 2026)

Závěrečná vlna oprav (`#126`–`#141`) řešila technický dluh odhalený hloubkovým auditem (model binding, `CancellationToken`, asynchronní streamy/logy, `sealed` + rozhraní, `DueAtUtc` v `PUT`, validace options, anglická dokumentace a CI/Docker brány). Implementaci `R1a`–`R8` provedl **autonomní Copilot agent (`/issue-to-pr`)** pod operátorským dohledem a kontrolou **Rostislava Černého**, následovaný ručními follow-upy, peer review a závěrečnou dokumentací.

| Remediace ID | Issue | PR | Popis | Způsob & Autorství | Reviewer `[R]` | Merger `[M]` | Merge |
|---|---|---|---|---|---|---|---|
| `0VP-T4-R10` | `#139` | `#142` | Tighten agent rules, permissions, TRX parsing & UTF-8 | Rostislav Černý `[A]` | Vojtěch Felinger | Rostislav Černý | 4. 12. |
| `0VP-T4-R1a` | `#126` | `#143` | Replace `Request.Query` `asOfUtc` parsing with `IModelBinder` | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R2` | `#128` | `#144` | Fix `CancellationToken` handling in persistence & hosted service | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R3a` | `#129` | `#145` | Async `JsonFileLoggerProvider` + `IAsyncDisposable` + `IApplicationLifecycleLogger` | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R5` | `#134` | `#146` | Fix `InfoController` uptime, `StorageInfoDto` record, `IInstanceIdentity` | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R1b` | `#127` | `#147` | Guard todo inputs & add 404 `ProblemDetails` attributes | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R3b` | `#130` | `#148` | Make `IFileStorage` / `PhysicalFileStorage` fully async & safe | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R7` | `#136` | `#149` | Add DataAnnotations startup validation for options | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R6` | `#135` | `#150` | Add `DueAtUtc` to `PUT /api/todos/{id}` & enforce explicit offsets | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| — | — | `#152` | Allow read-only format verify in `qa-self-healing` | Rostislav Černý `[A]` | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R3c` | `#131` | `#151` | Async streams, `IFileStorage` & `flushToDisk` in shared JSON storage | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| `0VP-T4-R3d` | `#132` | `#153` | Atomic in-memory batch writes & Task semantics | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 5. 12. |
| — | — | `#154` | Follow-ups: shutdown timeout, eager identity & startup tests | Rostislav Černý `[A]` | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 6. 12. |
| `0VP-T4-R4` | `#133` | `#155` | Harden `SharedJsonFileTodoRepository`, backup guard & health check | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger, Alexandr Hemala + `/review-pr` | Rostislav Černý | 6. 12. |
| — | — | `#157` | Follow-ups: persistence, backup & repository review fixes | Rostislav Černý `[A]` | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 6. 12. |
| — | — | `#158` | Follow-ups: API validation, converter & startup test fixes | Rostislav Černý `[A]` | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 6. 12. |
| `0VP-T4-R8` | `#137` | `#159` | Standardize source code, seed data & test comments to English | `[AI]` `/issue-to-pr` (dohled R. Černý) | Vojtěch Felinger + `/review-pr` | Vojtěch Felinger | 6. 12. |
| `0VP-T4-R11` | `#140` | `#160` | Unify English docs & archive remediation transcripts (`issue-126`–`137`) | Rostislav Černý `[A]` | Vojtěch Felinger | Vojtěch Felinger | 6. 12. |
| `0VP-T4-R9` | `#138` | `#161` | Enforce `.editorconfig` in Docker/CI, Compose `chown -R`, text-format check | Vojtěch Felinger `[A]` | Rostislav Černý | Rostislav Černý | 7. 12. |
| `0VP-T4-R12` | `#141` | finální PR | Final Project & Team Contribution Report (`docs/final-project-report.md`) | Rostislav Černý `[A]` | Vojtěch Felinger | — | 7. 12. |
