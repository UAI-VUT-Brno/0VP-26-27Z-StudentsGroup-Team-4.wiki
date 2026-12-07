<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="Sledování postupu projektu (0VP – Tým 4)">Sledování postupu projektu (0VP – Tým 4)</h1>
<p>Tento dokument sleduje kompletní průběh prací, termíny a rozdělení rolí napříč všemi fázemi projektu <strong><code>UAI.ZeroVP</code></strong> (<code>main</code> @ <code>cf39ac7</code> + finální report <code>#141</code>).</p>
<p>Všichni tři členové týmu se aktivně podíleli na vývoji od prvního sprintu až po finální akceptační brány; rozdíly v surovém počtu commitů nebo řádků odrážejí náročnost implementovaných subsystémů a rozdělení rolí (architektura logování/perzistence/MCP/benchmarků vs. hlavní code review &#x26; spolehlivost vs. Docker/CI infrastruktura &#x26; orchestrace/kontrola AI agentů).</p>
<p><strong>Legenda rolí:</strong></p>
<ul>
<li><code>[AS]</code> <strong>Assigned</strong> (Přiřazen k úkolu)</li>
<li><code>[A]</code> <strong>Author</strong> (Autor kódu / PR / commitu)</li>
<li><code>[AI]</code> <strong>Copilot / Agent Execution</strong> (Vygenerováno agentem <code>/issue-to-pr</code> či Copilotem pod dohledem a kontrolou člena týmu)</li>
<li><code>[R]</code> <strong>Reviewer</strong> (Provedl code review)</li>
<li><code>[M]</code> <strong>Merger</strong> (Provedl merge do hlavní větve <code>main</code>)</li>
</ul>
<hr>
<h2 data-heading="Fáze 1 &#x26; 2 – Základ API, testy, logování, OpenAPI a CI (22. 9. – 26. 10. 2026)">Fáze 1 &#x26; 2 – Základ API, testy, logování, OpenAPI a CI (22. 9. – 26. 10. 2026)</h2>
<p><strong>Seznam Issues:</strong></p>
<ul>
<li><code>0VP-T4-01 (#1)</code>: Add unit tests for backend (PR <code>#3</code>)</li>
<li><code>0VP-T4-02 (#2)</code>: Add persistent logging of the application activities (PR <code>#4</code>)</li>
<li><code>0VP-T4-03 (#5)</code>: Optimalizace API – Maximální doba odezvy do 500 ms (PR <code>#8</code>)</li>
<li><code>0VP-T4-04 (#6)</code>: Dokumentace API dle standardu OpenAPI (PR <code>#7</code>)</li>
<li><code>0VP-T4-05 (#9)</code>: CI/CD Pipeline Setup with GitHub Actions (.NET / C#) (PR <code>#11</code>)</li>
<li><code>0VP-T4-06 (#10)</code>: Add weekly recurring task creation (PR <code>#41</code>, zahrnovalo i <code>#12-1</code> / <code>#18</code>)</li>
</ul>

Člen týmu | #01 (#1) | #02 (#2) | #03 (#5) | #04 (#6) | #05 (#9) | #06 (#10)
-- | -- | -- | -- | -- | -- | --
Datum zadání | 23. 9. | 23. 9. | 8. 10. | 8. 10. | 19. 10. | 19. 10.
Datum splnění (merge) | 6. 10. | 7. 10. | 12. 10. (commit 9. 10.) | 11. 10. | 21. 10. (commit 20. 10.) | 26. 10.
Deadline | — | — | — | — | 20. 10. | 25. 10.
Rostislav Černý (TL) | [R], [M] | [R], [M] | [AS], [A], [M] | [R], [M] | [AS], [A], [M] | [R], [M]
Vojtěch Felinger | [AS], [A] | — | [R] | [AS], [A] | [R] | —
Alexandr Hemala | [R] | [AS], [A] | [R] | — | [R] | [AS], [A]

<!--EndFragment-->
</body>
</html>