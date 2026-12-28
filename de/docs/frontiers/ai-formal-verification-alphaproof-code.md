# Formale Verifikation mit KI: 6,5 Mio. Zeilen Beweis auf 26.000 Zeilen Vertrauen

> Source: https://derob98.github.io/ailmanac/de/docs/frontiers/ai-formal-verification-alphaproof-code · AILmanac (CC BY 4.0) · last verified 2026-11-11

Google DeepMinds AlphaProof Code hat Signals Protokollcode maschinell geprüft, und die Schlagzeile reiste ohne ihre Fußnoten. Der Beweis gilt einer ELF-Binärdatei, nicht dem Rust-Quelltext – rustc liegt damit außerhalb der Vertrauensbasis, und die Garantie deckt nur diesen einen Build ab. Null Bugs wurden gefunden, weil es nie eine Bugsuche war. Und das ganze Ergebnis ruht auf rund 26.000 Zeilen Spezifikation, die ein Mensch lesen muss. Die Architektur, die sich zu übernehmen lohnt, der tatsächlich abgedeckte Umfang und ein Protokoll, um die nächste Behauptung dieser Art zu lesen.

<LevelBadge level="advanced" />

Am **10. November 2026** veröffentlichte Google DeepMind [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/) und ein begleitendes Paper mit einer Behauptung, die noch nie erhoben wurde: *die ersten Beweise von Sicherheitseigenschaften auf Protokollebene für eine breit eingesetzte, unveränderte Implementierung eines kryptografischen Protokolls.* Das Ziel war Signal. Das Ergebnis waren rund **6,5 Millionen Zeilen maschinell geprüftes Lean**. Am selben Tag erreichte es auf Hacker News **643 Punkte und 185 Kommentare**.

Der höchstbewertete Einwand im Thread war gut: Sie haben eine Bibliothek mit Bug-Vorgeschichte verifiziert *und null Bugs gefunden?* Das klingt nach Warnsignal, und die übliche Folgerung – „sie müssen etwas Enges bewiesen haben“ – ist teilweise richtig und meist am Punkt vorbei.

Diese Seite ist die Lesart für Praktiker. Nicht „KI kann jetzt Code als korrekt beweisen“, was falsch ist, und nicht „alles nur Hype“, was auch falsch ist. Das Interessante steckt in der **Vertrauensrechnung**: was wirklich maschinell geprüft ist, was angenommen wird und welchen Teil davon ein Team außerhalb von DeepMind heute kopieren kann.

<Callout type="objectives" items={[
  "Die Namensfalle vermeiden: AlphaProof Code teilt die Marke mit AlphaProof von 2024 und fast nichts von dessen Architektur – kein Reinforcement Learning, keine Baumsuche",
  "Verstehen, warum Beweise über eine ELF-Binärdatei statt über Rust-Quelltext den Rust-Compiler AUSSERHALB der Vertrauensbasis stellen – und was das bringt und kostet",
  "Die Vertrauensrechnung machen: 6,5 Mio. Zeilen nicht vertrauenswürdiger Beweise auf rund 26.000 Zeilen Spezifikation, die ein Mensch lesen und glauben muss",
  "Wissen, warum null Bugs gefunden wurden, warum das nie das Ziel war und was die zwei wieder eingebauten Bugs wirklich getestet haben",
  "Die Anti-Schummel-Architektur übernehmen – das zurückgehaltene Spec-Verzeichnis, den Kritiker, der nie einen Beweisversuch sieht, und das Änderungsprotokoll – die übertragbare Ingenieursidee",
  "Die Umfangstabelle ehrlich lesen: keine Constant-Time-Behauptung, keine Nebenläufigkeit, keine Gruppennachrichten, keine Schlüsselerzeugung und nicht die ausgelieferten Signal-Apps",
  "Ein Sechs-Schritte-Protokoll auf die nächste Ankündigung „KI hat unseren Code verifiziert“ anwenden"
]} />

## Die Ein-Satz-Version

Ein Team von fünf Menschen, das auf einer einzigen Maschine vier Wochen lang **40–80 Agenten auf Basis von Gemini 4 Carbon** dirigierte, erzeugte zwei unabhängige, maschinell geprüfte Sicherheitsbeweise – einen symbolischen, einen rechnerischen – über die **AArch64-Binärdatei** eines eigens gebauten CLI-Harness rund um den **Eins-zu-eins-Sitzungspfad** von `libsignal-protocol` v0.105.4, gestützt auf etwa **26.000 Zeilen vertrauenswürdige Spezifikation und Maschinensemantik**, wobei für die Beweise selbst nur der Lean-Kernel richtig sein muss.

Jeder Teilsatz leistet hier Arbeit. Und zwar so.

## 1. Das ist nicht das AlphaProof, an das du dich erinnerst

Das [AlphaProof](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) von 2024 war ein Reinforcement-Learning-System: ein Sprachmodell, gekoppelt an **AlphaZero**, das sich selbst an Lean-Beweisen trainierte, bei der IMO 2024 28/42 erreichte (Silbermedaillen-Niveau, 4 von 6 Aufgaben gelöst) und seine Methodik im November 2025 in *Nature* veröffentlichte.

**AlphaProof Code hat nichts von dieser Maschinerie.** Im Paper wird keine AlphaZero-Schleife, kein RL und kein Beweissuchbaum beschrieben. Es ist ein Multi-Agenten-Framework, in dem „general-purpose coding agents whose behavior is defined by *skills*: natural-language documents“ Lean schreiben, und **Leans Kernel prüft es**. Die Agenten sind gewöhnliche LLM-Agenten mit Rollen-Prompts. Die Verlässlichkeit kommt vom Prüfer, nicht vom Beweiser.

<Callout type="key">
Zwei Systeme, eine Marke, verschiedene Architekturen. Wer „AlphaProof“ als Beleg dafür zitiert, dass per RL trainierte Beweiser jetzt Produktionscode verifizieren, hat zwei unabhängige Ergebnisse vermischt. Nichts im Paper von 2026 behauptet, das System von 2024 sei ein Bestandteil.
</Callout>

Diese Unterscheidung zählt für Prognosen. Eine Skalierungsgeschichte über Self-Play überträgt sich hier nicht. Was sich überträgt, ist eine Geschichte über *Agentenorchestrierung gegen einen korrekten Prüfer* – etwas viel Kopierbareres und der Grund für diese Seite.

## 2. Der Beweis gilt einer Binärdatei, und das ist der clevere Teil

Die meisten Verifikationsarbeiten beweisen Dinge über Quelltext, weshalb man dann dem Compiler vertrauen muss – daher CompCert, daher jahrelange Arbeit.

AlphaProof Code ging den anderen Weg. Die unveränderten Rust-Crates werden mit dem **Standard-`rustc`** zu einer AArch64-Linux-ELF kompiliert, und die Theoreme handeln von **dieser Binärdatei**, interpretiert durch eine in Lean geschriebene formale Semantik von AArch64, die **467 Instruktionen und 31 Systemaufrufe in 7.578 Zeilen** abdeckt.

Die Konsequenz steht in der Diskussion der Vertrauensbasis im Paper ohne Umschweife: **„The Rust compiler is *not* trusted.“** Du musst nicht glauben, dass `rustc` korrekt ist, weil du nie über Rust argumentierst.

Der Preis ist ebenso scharf, und ein HN-Kommentar hat ihn besser formuliert als die meiste Berichterstattung: Die Garantie hängt an *dieser* ELF. Ändere ein Compiler-Flag, hebe `rustc` an, linke neu – und du hast eine andere Binärdatei, über die das Theorem nichts sagt. Die Reproduktionsanleitung fixiert **`rustc` 1.98.1** und warnt davor, das zu überschreiben, weil das erzeugte Lean von der exakten Compilerausgabe abhängt.

Zwei weitere Grenzen stecken in der Semantik selbst. Sie modelliert **keine** Threads, keine Signale, kein vDSO, kein dynamisches Linken und keine Dateien außerhalb des Arbeitsverzeichnisses – es geht also um einen einzelthreadigen, statisch gelinkten Prozess, und **über Nebenläufigkeit ist nichts bewiesen**. Und die Korrektheit der Semantik *kann* nicht bewiesen werden, weil Hardware und Kernel keine formalen Objekte sind; sie wird durch Differential-Tests gegen Unicorn, ARMs Sail-Modell Armv9.4-A und `qemu-aarch64` validiert.

## 3. Null Bugs gefunden – weil es nie eine Bugsuche war

Es wurde kein neuer Fehler in libsignal gefunden oder gemeldet. Das ist kein verstecktes Scheitern, sondern ein Kategorienfehler beim Lesen des Ergebnisses.

Stattdessen hat DeepMind **Mutationstests der Spezifikation** durchgeführt. Zwei echte, früher behobene libsignal-Bugs wurden in eine isolierte Kopie wieder eingebaut, und das System lieferte maschinell geprüfte Beweise, dass die fehlerhaften Versionen *unsicher* waren:

| Wieder eingebauter Bug | Was schiefging | Upstream-Fix-Commit |
|---|---|---|
| **weak state** | Eine Prekey-Nachricht, die sich nur unter einer archivierten Sitzung entschlüsseln ließ, führte dennoch dazu, dass libsignal den neuen Sitzungszustand speicherte – samt einer Kopie des Geheimnisses des signierten Prekeys | `cd361186fba60c83186262d91b03af608fb8c7c3` |
| **small subgroup** | Der PQXDH-Antwortende prüfte nicht, ob der X25519-Basisschlüssel des Initiators torsionsfrei und im gültigen Bereich war, sodass ein wiederholter Handshake mit verfälschtem Basisschlüssel eine zweite Sitzung mit demselben Geheimnis erzeugt | `5293caa6cad81566b80f3c3731857bedaa78737b` |

Beide Bugs wurden durch **frühere menschliche Forschung entdeckt** (Cheval et al., 2026), nicht von AlphaProof Code. Ihre Rolle hier ist, die einzige Frage zu beantworten, die eine Spezifikation glaubwürdig macht: *Hätte diese Spec einen echten Bug erwischt?*

<Callout type="warning">
Das Repo ist vorsichtiger als der Blogpost. Laut der eigenen `PAPER_MAP.md` des Projekts sind die vier symbolischen Mutanten-Widerlegungen gegen eine frühere Aussage bewiesen, und ihre Umstellung auf das finale Haupttheorem ist **ausstehend** (verfolgt als `T-12(d)`); die rechnerischen Widerlegungen liegen auf **nicht gemergten Branches**; zehn synthetische Bug-Injection-Verpflichtungen bleiben auf `main` Stubs mit `sorry`-Ausnahme; und die Mutanten-Widerlegungen erhalten **keinen `comparator`-Replay** gegen eine zurückgehaltene Aufgabe. Wenn du den Blog mit „in beiden Fällen erzeugte das System einen maschinell geprüften Beweis, dass die fehlerhafte Version unsicher war“ zitierst, zitiere diesen Vorbehalt mit.
</Callout>

Diese Lücke zwischen der Zusammenfassung eines Blogs und dem Issue-Tracker eines Repos ist die am besten wiederverwendbare Gewohnheit dieser Seite: **Die Artefakte wurden veröffentlicht, also sind die Vorbehalte überprüfbar.** Die meisten Ankündigungen zur KI-Verifikation geben dir das nicht.

## 4. Die Vertrauensrechnung: 6,5 Millionen Zeilen auf 26.000

So sieht das Ergebnis nach den Zählungen des Papers aus:

| Schicht | Umfang | Wer richtig liegen muss |
|---|---|---|
| Beweise (nicht vertrauenswürdig) | **~6,5 Mio. Zeilen** Lean – 5,3 Mio. über die Binärdatei (von beiden Beweisen genutzt), ~860k rechnerisch, ~350k symbolisch | Niemand. Der **Lean-Kernel** prüft sie |
| Beweise zu wieder eingebauten Bugs | ~140.000 Zeilen | Niemand |
| Allocator-Beweise | ~70.000 Zeilen | Niemand |
| Spezifikationsverzeichnisse | insgesamt ~54.000 Zeilen | — |
| **Vertrauenswürdige Spec, die du lesen musst** | **~18.000 Zeilen** im Repo **+ ~8.000 Zeilen** AArch64-Semantik ≈ **26.000** | **Du** |
| Verifizierter Code | ~560 KB, ~140.000 AArch64-Instruktionen | — |

Die 6,5 Millionen sind die Zahl, die die Runde machte, und sie ist die **unwichtigste**. Beweise sind konstruktionsbedingt nicht vertrauenswürdig: Der Gatekeeper verlangt, dass Leans Kernel sie akzeptiert und nur Leans drei Standardaxiome verwendet werden – `propext`, `Quot.sound`, `Classical.choice`. Ein falscher Beweis besteht die Typprüfung nicht.

Die **26.000** sind die Zahl, die entscheidet, ob das Ergebnis etwas bedeutet, denn eine Spezifikation „must be *trusted* … and it cannot be automatically checked—a flaw could weaken the guarantee the theorem provides.“ Das ist die Spezifikationslücke, und das Paper ist dabei ungewöhnlich offen: Es nennt fünf Gegenmaßnahmen – skeptische Reviewer-Agenten, maschinell geprüfte Erfüllbarkeits- und Vakuitätstheoreme, Mutationstests, Widerlegungen historischer Bugs und menschliches Review – und räumt ein, dass „human review is not expected to detect all bugs in a large codebase.“

Beachte: Die zwei 140.000 in dieser Tabelle sind verschiedene Einheiten: 140.000 *Zeilen Lean* für die Bug-Beweise und 140.000 *AArch64-Instruktionen* verifizierten Codes. Sie haben nichts miteinander zu tun.

Ein Detail, das man kennen sollte, weil so etwas nie in eine Pressemitteilung kommt: Die Spezifikationen selbst wurden „developed through an intense back-and-forth between humans and agents powered by **Gemini 4 Carbon and Claude Opus 5.5**“. Die Beweise wurden *vollständig* von Gemini-4-Carbon-Teams erzeugt. Und **„none of the authors wrote any proof code.“**

## 5. Die Architektur, die man übernehmen sollte

Der naheliegende Angriff auf jedes KI-Verifikationssystem lautet: *Der Agent schwächt einfach die Spec ab, bis der Code verifiziert.* Genau das brachte Hacker News vor. Das Design des Papers ist eine direkte, mechanische Antwort, und es ist der Teil, den ein Team außerhalb von DeepMind noch diese Woche kopieren kann – in Lean, in einer Property-Test-Suite oder in einem CI-Gate.

<Steps items={[
  {title: "Rollen trennen, damit kein Agent zugleich schreiben und absegnen kann", body: "Sieben Rollen mit disjunkten Befugnissen: ein Orchestrator, der plant, aber nie Lean bearbeitet, Beweis-Worker, ein Teamleiter für die Kontextverwaltung, ein Architekt, der Beweise zerlegt, ein Integrator als einzige Rolle mit Commit-Recht, ein Kritiker und ein Gatekeeper. Die Aufteilung ist die Kontrolle, keine Bequemlichkeit."},
  {title: "Die Spezifikation dorthin legen, wo kein Beweiser hinkommt", body: "Die Spec wird in ein zurückgehaltenes Verzeichnis kopiert, in das kein Agent schreiben kann. Beweiser arbeiten auf ihrer eigenen Kopie und können nie still verändern, woran sie gemessen werden."},
  {title: "Die Spec mechanisch diffen, bevor ein Beweis akzeptiert wird", body: "Ein Tool namens comparator muss bestätigen, dass die Aussage des Haupttheorems UND jede Definition, von der es transitiv abhängt, byte-identisch mit der zurückgehaltenen Kopie sind – nicht nur, dass ein Theorem dieses Namens die Typprüfung besteht. Dieser Schritt schließt das Loch „Agent hat den Torpfosten verschoben“."},
  {title: "Änderungen erlauben, aber teuer und adversarial machen", body: "Beweiser dürfen die Spec nicht bearbeiten; sie dürfen einem Kritiker eine Änderung vorschlagen. Der Kritiker verlangt nachgewiesene Notwendigkeit (eine maschinell geprüfte Widerlegung oder ein konkretes Gegenbeispiel), keine Abschwächung einer Sicherheitseigenschaft und ein kleines Diff. Ein echtes angenommenes Beispiel: memcpy darf aus schreibgeschütztem Speicher kopieren."},
  {title: "Den Kritiker blind für die Beweisversuche halten", body: "Der Kritiker genehmigt Änderungen und sieht nie Beweisversuche. Man kann ihn nicht überreden, eine Eigenschaft zu lockern, weil ein bestimmter Beweis fast funktioniert – der natürlichste Weg, wie ein solches Review vereinnahmt wird."},
  {title: "An einem Prüfer verankern, den du nicht geschrieben hast, mit aufgezählter Axiomliste", body: "Leans Kernel ist der Vertrauensanker, und das Gate stellt sicher, dass nur propext, Quot.sound und Classical.choice verwendet wurden. Ein Agent kann kein Axiom einschmuggeln, das das Ziel trivial macht."},
  {title: "Die Artefakte veröffentlichen, damit die Vorbehalte prüfbar sind", body: "Die Lean-Beweise, Specs, Build-Pins und eine Zuordnung Paper–Repo sind öffentlich. Nur deshalb sind die Lücken aus Abschnitt 3 oben überhaupt erkennbar – und das ist der Maßstab für die nächste Ankündigung."}
]} />

<Callout type="note">
Verallgemeinere Schritt 3, und du hast eine Regel, die weit über Lean hinausgeht: **Eine bestandene Prüfung ist nur dann Beleg, wenn die geprüfte Eigenschaft byte-identisch mit einer ist, die du geschrieben und außer Reichweite gespeichert hast.** Derselbe Fehlermodus ist der Grund, warum Agenten Tests statt Code ändern – siehe [Reward Hacking bei Coding-Agenten](/docs/frontiers/reward-hacking-in-coding-agents).
</Callout>

## 6. Was bewiesen wurde und was nicht

Der Umfang ist weit enger als „Signal ist jetzt verifiziert“. Über das `libsignal-cli`-Harness wurden zwei unabhängige Beweise erzeugt, die **nur** `init` (`process_prekey_bundle`), `send` (`message_encrypt`) und `recv` (`message_decrypt`) abdecken.

**Bewiesen – symbolisches (Dolev-Yao-)Modell.** Zehn Theoreme, die auf jeder kollisionsfreien Ausführung gelten: Forward Secrecy, Post-Compromise Security der Nachrichtenschlüssel, Handshake-Authentifizierung, KCI-Resistenz, Geheimhaltung des Handshakes auch gegen einen Angreifer, der Diffie-Hellman *später* bricht, Sitzungsunabhängigkeit und „kein Lauf stürzt ab oder divergiert“.

**Bewiesen – rechnerisches Modell.** Vertraulichkeit und Authentizität mit Forward Secrecy und Post-Compromise Security für PQXDH in Komposition mit der Triple Ratchet, formuliert als konkrete Schranke für den Vorteil des Angreifers.

Da die Forderung nach normaler Terminierung abstürzende Läufe ausschließt, sind **Fehler vom Typ Speichersicherheit als Nebeneffekt ausgeschlossen** – Schreiben in ausführbaren Speicher, Zugriff auf nicht gemappte Bereiche, Berechtigungsverletzungen –, allerdings nur für die modellierten Läufe.

Nun die andere, längere Spalte:

| Nicht abgedeckt | Detail |
|---|---|
| **Constant-Time / Seitenkanäle** | **Nirgends steht eine Aussage zu Timing, Cache oder Stromanalyse.** Lass niemanden eine hineinlesen |
| **Nebenläufigkeit** | Die Semantik modelliert keine Threads und keine Signale |
| **Der Rest von libsignal** | `poksho`, `zkgroup`, `zkcredential`, `signal-crypto`, `attest`, `usernames`, `media` liegen vollständig außerhalb |
| **Schlüsselerzeugung** | `keygen` ist nicht verifiziert |
| **Gruppennachrichten** | Zukünftige Arbeit. Mehr als zwei Parteien sind ausdrücklich ausgeschlossen |
| **Die Primitiven selbst** | Durch *Verträge* spezifiziert, nicht bewiesen – 37 externe Hooks plus 18 Panic-Externs. Hält eine echte Routine ihren modellierten Vertrag nicht ein, gilt die Garantie nicht |
| **Die ausgelieferten Signal-Apps** | Das Ergebnis betrifft *deren* Build von `libsignal-cli`, als frischer Prozess gestartet. Die Ausweitung auf Android oder iOS setzt Vertrauen voraus, dass diese Umgebungen das Verhalten des Codes erhalten |
| **Quantenangreifer, Multi-Device-Zustand** | In der eigenen Zeile „nicht abgedeckt“ des Papers genannt, zusammen mit der Post-Quanten-Heilung von SPQR und adversarialen ersten Nachrichten an später hochgestufte Sitzungen |

Und die Grenze, die einen eigenen Absatz verdient: **Die rechnerische Schranke wird im großen Maßstab gegenstandslos.** Wenn fast jede Nachricht eine neue Epoche beginnt, machen die statistischen Terme die Schranke für einzelne Sitzungen mit etwa **25.000 Nachrichten** vakuös, oder für 2^20 Sitzungen mit je 2^10 Nachrichten. Behalte den Bedingungssatz dabei – die Schwelle greift nur unter dieser Annahme von fast jeder Nachricht, und die Zahl nackt zu zitieren übertreibt sie.

Auch der symbolische Beweis hat harte Eingabegrenzen, die in die Aussagen eingebaut sind: stdin höchstens 2^20 Byte, Klartext beim Senden höchstens 10^6 Byte, genau zwei provisionierte ehrliche Parteien mit festen Rollen, eine aktive Sitzung pro Datei, nur kanonische Protobuf-Kodierung und 1 GiB modellierter physischer Speicher.

## 7. Am Tag der Ankündigung schon veraltet

Verifiziert: `libsignal-protocol` **v0.105.4** (veröffentlicht am 22. Oktober 2026) mit `spqr` v1.6.0.

Seitdem erschienen: **v0.106.0, v0.106.1, v0.106.2 und v0.107.0** – und v0.107.0 kam am **10. November 2026**, am selben Tag wie die Ankündigung. v0.106.0 stellte die Sitzungsverwaltung von Sesame auf Tahini um und reduzierte die archivierten Sitzungen von 40 auf 3, genau in dem Bereich, in dem der „weak state“-Bug steckte.

<Callout type="key">
Das sind die strukturellen Kosten der Verifikation auf Binärebene, keine Terminpanne. Der Beweis ist an ein kompiliertes Artefakt gebunden; die beschriebene Bibliothek folgt ihrem eigenen Release-Rhythmus. Jede Behauptung „unser Code ist formal verifiziert“ braucht eine Versionsnummer daneben und eine Antwort darauf, was beim nächsten Release passiert.
</Callout>

## 8. Die Zahlen, die den Blick wirklich verändern

| Kennzahl | AlphaProof Code | Zum Vergleich |
|---|---|---|
| Menschliches Team | **5 Personen, 4 Wochen** (Beweisarbeit) | **seL4: ~20 Personenjahre.** CompCert: ~6 |
| Von den Autoren geschriebener Beweiscode | **Keiner** | — |
| Agenten pro Kampagne | **40–80** auf **einer einzigen Maschine**, **24–72 Stunden** | — |
| Rechenkosten | **Nirgends angegeben** – keine GPU-/TPU-Stunden, keine Token-Zahlen, keine Dollar | — |
| Gezieltes menschliches Review | Agenten markierten „just one percent of the codebase“ für einen zweiten menschlichen Blick – **nur im Blog behauptet, im Paper nicht wiederholt** | — |
| Sauberer Neubau der Beweise | **Mehrere Stunden, 15–34 GiB Spitzen-RAM** | — |

Der seL4-Vergleich ist die ehrliche Schlagzeile. Selbst wenn man jede Zahl wörtlich nimmt, gilt die Rechnung eines HN-Kommentars: Ein zehnfacher Produktivitätsgewinn lässt eine Verifikation im Linux-Maßstab immer noch Jahrzehnte oder sehr große Expertenteams brauchen. Geändert hat sich nicht, dass Verifikation billig wurde – sondern dass ein Budget von **vier Wochen und fünf Personen** nun ein Ziel erreicht, das früher ein mehrjähriges Forschungsprogramm brauchte.

## Selbst reproduzieren

AlphaProof Code kannst du nicht ausführen – es gibt kein Produkt, keine API, keine Vorschau, keine Warteliste und keine Preise. Was du *kannst*, ist die Beweise nachprüfen, eine wirklich nützliche Übung, wenn du diese Art von Behauptung bewertest. Die Artefakte liegen unter [google-deepmind/code-verification](https://github.com/google-deepmind/code-verification) (Apache-2.0 für Googles Code; `third_party/libsignal/` bleibt AGPL-3.0-only).

<PromptCard title="Die veröffentlichten Lean-Beweise nachprüfen (Linux, mehrere Stunden, 15–34 GiB RAM)">
{`# Toolchain pins are exact — the generated Lean depends on precise rustc output
# Lean 4 via elan, pinned to leanprover/lean4:v4.34.0
# Rust 1.98.1 exactly, targets aarch64-unknown-linux-{gnu,musl}
# plus protoc, LLVM ld.lld 22.1.8, Zig 0.16.0

git clone https://github.com/google-deepmind/code-verification
cd code-verification

lake exe cache get
ulimit -S -s 524288
LAKE_RESTORE_ARTIFACTS=true lake build

# Rebuild the verified binary from stock rustc and confirm it matches the pin
./scripts/cli-elf-stock --stdbin --build
./scripts/cli-elf-stock --verify-pin
lake build CliElfLib
lake script run checkCliElfOwner

# Tune threads to RAM: roughly one thread per 4 GiB free
# export LEAN_NUM_THREADS=4`}
</PromptCard>

Das Replay-Tool `comparator` läuft **nur unter Linux** – es isoliert Builds mit `landrun`/Landlock. Und lesenswert sind eigentlich nicht die 6,5 Mio. Zeilen, sondern die rund 18.000 Zeilen vertrauenswürdige Spezifikation, denn diesen Teil hat keine Maschine für dich geprüft.

Die übertragbare Hälfte ist die Review-Disziplin. Dieselbe adversariale Form kannst du gegen eine Spezifikation in jeder Sprache anwenden:

<PromptCard title="Adversariales Spezifikations-Review – auf deine eigene Spec, Tests oder Abnahmekriterien anwenden">
{`You are a skeptical reviewer. Here is a specification that a system claims to satisfy.
Your job is NOT to confirm it. Your job is to find the gap between what it states
and what a reader will believe it states.

<specification>
{paste the spec, property test, or acceptance criteria}
</specification>

Answer in five numbered sections, concretely and with no hedging:

1. VACUITY. Is there a trivial model that satisfies every clause? Describe a system
   that passes this spec and is obviously useless or insecure.
2. SCOPE. List every behaviour a reader would ASSUME is covered that is not actually
   stated. Be specific about concurrency, failure paths, resource limits and timing.
3. ASSUMPTIONS. Enumerate what is assumed rather than established, including anything
   hooked, mocked, stubbed or specified by contract instead of verified.
4. MUTATION TEST. Propose three concrete bugs that this spec would NOT reject.
   For each, say exactly which clause fails to bite and why.
5. SCALE. Identify any bound, budget or quantifier that becomes vacuous or
   unenforceable as inputs, sessions or message counts grow. Give the threshold.

Do not suggest improvements. Report only what is missing or unenforceable.`}
</PromptCard>

## Vokabular

<Flashcards title="Formale Verifikation mit KI: die nötigen Begriffe" cards={[
  {front: "Trusted Computing Base (TCB)", back: "Der Teil einer Verifikation, den du glauben musst, weil ihn nichts prüft. Hier: rund 26.000 Zeilen Spec plus AArch64-Semantik, Hook-Verträge, Annahmen über Primitiven und Build-Skripte. NICHT die 6,5 Mio. Zeilen Beweis und NICHT der Rust-Compiler."},
  {front: "Spezifikationslücke", back: "Ein Beweis zeigt, dass Code zu einer Spec passt. Ist die Spec falsch oder unvollständig, bleibt der Beweis gültig und die Garantie trotzdem wertlos. Deshalb zählen 26.000 Zeilen mehr als 6,5 Millionen."},
  {front: "Symbolisches (Dolev-Yao-)Modell", back: "Angreifermodell mit idealisierter Kryptografie – Hashes und KDFs kollidieren nie und sind nicht umkehrbar – und der Angreifer kontrolliert das Netz. Gut, um Logikfehler im Protokoll zu finden. Sagt nichts über rechnerische Härte."},
  {front: "Rechnerisches Modell", back: "Der Angreifer ist ein beschränkter Algorithmus; das Ergebnis ist eine konkrete Schranke für seinen Vorteil unter benannten Annahmen (Gap-DH, Unfälschbarkeit von XEdDSA, Kollisionsresistenz von Kyber1024, PRF-Sicherheit von HKDF/HMAC). Stärker, aber die Schranke kann im großen Maßstab gegenstandslos werden."},
  {front: "comparator", back: "Das Gate, das prüft, ob eine Theoremaussage und jede transitiv abhängige Definition byte-identisch mit einer zurückgehaltenen Kopie sind, in die kein Agent schreiben kann. Verhindert, dass ein Agent das Ziel abschwächt, an dem er gemessen wird. Nur Linux (Landlock)."},
  {front: "Gatekeeper", back: "Die Rolle, die einen Beweis nur akzeptiert, wenn Leans Kernel ihn typprüft, nur Standardaxiome (propext, Quot.sound, Classical.choice) verwendet wurden und comparator besteht."},
  {front: "Kritiker", back: "Die Rolle, die Spezifikationsänderungen genehmigt. Verlangt nachgewiesene Notwendigkeit, keine Schwächung der Sicherheit und ein kleines Diff – und sieht nie Beweisversuche, sodass man ihn nicht zum Lockern einer Eigenschaft überreden kann."},
  {front: "sorry (Lean)", back: "Leans Platzhalter, der ein unbewiesenes Ziel zulässt. Ein Beweis, der ihn enthält, ist unvollständig. Zehn Bug-Injection-Verpflichtungen in diesem Repo bleiben Stubs mit sorry-Ausnahme – darum ist das Lesen des Repos besser als das des Blogs."},
  {front: "Hook / Vertrag", back: "Eine externe Routine, die spezifiziert statt verifiziert wird. Hier 37 davon plus 18 Panic-Externs. Verletzt eine echte Routine ihren modellierten Vertrag, fällt die ganze Garantie weg."},
  {front: "Vakuöse Schranke", back: "Eine Sicherheitsschranke, deren Wert über 1 hinauswächst: wahr, aber bedeutungslos. Hier bei etwa 25.000 Nachrichten in einer Sitzung erreicht, wenn fast jede Nachricht eine neue Epoche beginnt."}
]} />

## Wie man die nächste Behauptung dieser Art liest

Es wird mehr davon geben, und die meisten werden schwächer sein. Sechs Fragen, geordnet danach, wie viel sie verraten:

1. **Was gehört zur Vertrauensbasis, und wie viele Zeilen sind es?** Veröffentlicht niemand diese Zahl, gibt es kein Ergebnis zu bewerten. „6,5 Millionen Zeilen Beweis“ ist Marketing; „26.000 Zeilen, die du lesen musst“ ist die Behauptung.
2. **Was genau war der Gegenstand?** Eine Binärdatei, ein Quellbaum, ein Modul, eine Funktion? Welche Version? Vergleiche sie mit dem aktuellen Release des Projekts – liegt die verifizierte Version mehrere Releases zurück, sag es.
3. **Welche Eigenschaften, als Theoreme formuliert?** „Sicher“ ist keine Eigenschaft. Forward Secrecy, KCI-Resistenz und normale Terminierung sind es. Verlange die Spalte „nicht abgedeckt“ und prüfe gezielt Constant-Time, Nebenläufigkeit und Mehrparteien-Aussagen, die drei am häufigsten still fehlenden.
4. **Wurde die Spezifikation getestet, nicht nur erfüllt?** Achte auf Mutationstests, Vakuitäts- und Erfüllbarkeitstheoreme und Widerlegungen historischer Bugs. Eine Spec, an der nichts scheitern kann, beweist nichts.
5. **Konnte der Beweiser die Spezifikation anfassen?** Ohne zurückgehaltene Kopie und mechanisches Diff der Aussage *und ihrer Abhängigkeiten* geh davon aus, dass der Torpfosten verschoben wurde.
6. **Sind die Artefakte öffentlich und die Vorbehalte prüfbar?** Die echten Schwächen dieses Ergebnisses – die ausstehende Umstellung, die nicht gemergten Branches, die `sorry`-Stubs – sind nur erkennbar, weil das Repo ausgeliefert wurde. Behandle einen unveröffentlichten Beweis als unbelegte Behauptung.

<Quiz questions={[
  {
    q: "Warum gehört der Rust-Compiler NICHT zur Trusted Computing Base von AlphaProof Code?",
    options: [
      "Weil die Agenten rustc vorab separat verifiziert haben",
      "Weil die Theoreme die kompilierte AArch64-Binärdatei betreffen, sodass nie über Rust-Semantik argumentiert wird",
      "Weil Rusts Typsystem Speichersicherheit bereits garantiert",
      "Weil die Beweise von Lean geprüft wurden, das in einer anderen Sprache geschrieben ist"
    ],
    answer: 1,
    explain: "Die Crates werden mit dem Standard-rustc zu einer AArch64-ELF kompiliert, und die Theoreme betreffen diese Binärdatei, interpretiert von einer Lean-Semantik mit 467 Instruktionen und 31 Systemaufrufen. Das Paper sagt klar, dass dem Rust-Compiler nicht vertraut wird. Der Preis: Die Garantie hängt an diesem einen Build – änderst du ein Flag oder hebst rustc an, sagt das Theorem nichts über das Ergebnis."
  },
  {
    q: "Das Projekt fand keine neuen Bugs in libsignal. Was sagt dir das?",
    options: [
      "Die Verifikation hat nichts Nützliches bewiesen",
      "libsignal ist jetzt beweisbar frei von Sicherheitsbugs",
      "Für sich wenig – Bugs zu finden war nicht das Ziel; zwei früher behobene Bugs wurden wieder eingebaut, um zu testen, ob die Spezifikation sie erwischt",
      "Die Agenten waren nicht fähig genug, echte Fehler zu finden"
    ],
    answer: 2,
    explain: "Die zwei Bugs ('weak state' und 'small subgroup') waren echte, bereits behobene Fehler aus früherer menschlicher Forschung, absichtlich als Mutationstest der Spec wieder eingebaut. Das beantwortet „hätte diese Spec zugeschlagen?“ – nicht „ist der Code fehlerfrei?“. Beachte den eigenen Vorbehalt des Repos: Die Umstellung dieser Widerlegungen auf das finale Haupttheorem steht noch aus."
  },
  {
    q: "Welche Zahl misst am besten, wie sehr du diesem Ergebnis trauen solltest?",
    options: [
      "6,5 Millionen Zeilen maschinell geprüfter Lean-Beweis",
      "467 AArch64-Instruktionen, die die formale Semantik abdeckt",
      "Rund 26.000 Zeilen vertrauenswürdige Spezifikation und Maschinensemantik",
      "40–80 Agenten, die pro Kampagne 24–72 Stunden laufen"
    ],
    answer: 2,
    explain: "Beweise sind konstruktionsbedingt nicht vertrauenswürdig – Leans Kernel prüft sie und das Gate erlaubt nur drei Standardaxiome, also besteht ein falscher Beweis die Typprüfung nicht. Die Spezifikation prüft keine Maschine, und das Paper sagt ausdrücklich, dass ein Fehler darin die Garantie schwächt. Dort stecken die rund 26.000 Zeilen, die ein Mensch lesen muss."
  },
  {
    q: "Was davon hat AlphaProof Code über Signal bewiesen?",
    options: [
      "Dass die kryptografischen Implementierungen von libsignal in konstanter Zeit laufen",
      "Forward Secrecy, Post-Compromise Security, Handshake-Authentifizierung und KCI-Resistenz für den Eins-zu-eins-Sitzungspfad",
      "Dass die Android- und iOS-Apps von Signal sicher sind",
      "Dass Gruppennachrichten einem kompromittierten Mitglied standhalten"
    ],
    answer: 1,
    explain: "Zehn symbolische Theoreme plus eine rechnerische Schranke, die nur init/send/recv des Eins-zu-eins-Pfads von libsignal-protocol v0.105.4 in einem eigens gebauten CLI-Harness abdecken. Nirgends steht eine Aussage zu Timing oder Seitenkanälen; Gruppennachrichten und mehr als zwei Parteien sind ausdrücklich ausgeschlossen; und das Ergebnis betrifft ihren Build von libsignal-cli, nicht die ausgelieferten Apps."
  },
  {
    q: "Was hindert einen Beweiser-Agenten daran, die Spezifikation abzuschwächen, bis sein Beweis gelingt?",
    options: [
      "Die Agenten werden im System-Prompt angewiesen, die Spezifikation nicht zu ändern",
      "Ein Mensch prüft jeden Beweis, bevor er committet wird",
      "Die Spec liegt in einem zurückgehaltenen Verzeichnis ohne Schreibzugriff für Agenten, und comparator prüft die Aussage samt aller transitiven Abhängigkeiten Byte für Byte dagegen",
      "Lean weigert sich, eine geänderte Theoremaussage typzuprüfen"
    ],
    answer: 2,
    explain: "Anweisungen sind keine Kontrolle, und Lean typprüft bereitwillig ein schwächeres Theorem gleichen Namens – genau das ist die Falle. Die mechanische Antwort ist die zurückgehaltene Kopie plus comparator, der die Aussage UND ihre transitiven Abhängigkeiten auf Identität prüft; Änderungen gehen an einen Kritiker, der nachgewiesene Notwendigkeit verlangt und nie Beweisversuche sieht."
  }
]} />

<Callout type="takeaways" items={[
  "AlphaProof Code teilt den Namen mit AlphaProof von 2024 und fast nichts sonst: kein RL, kein AlphaZero, keine Baumsuche. Es sind LLM-Agenten, die Lean gegen einen korrekten Kernel schreiben – ein weit kopierbareres Design als Self-Play.",
  "Die Schlagzeilenzahl ist die falsche. 6,5 Mio. Zeilen Beweis sind konstruktionsbedingt nicht vertrauenswürdig; rund 26.000 Zeilen Spezifikation muss ein Mensch lesen und glauben. Frage jedes Mal zuerst nach dieser Zahl.",
  "Beweise über die ELF-Binärdatei halten rustc aus der Vertrauensbasis – und binden die Garantie an einen Build. Die verifizierte Version v0.105.4 lag am Tag der Ankündigung schon vier Releases zurück.",
  "Der Umfang ist viel enger als „Signal ist verifiziert“: nur init/send/recv eins zu eins, Primitiven per Vertrag eingehängt, keine Constant-Time-Aussage, keine Nebenläufigkeit, keine Gruppen, keine Schlüsselerzeugung, nicht die ausgelieferten Apps.",
  "Die rechnerische Schranke wird bei etwa 25.000 Nachrichten in einer Sitzung vakuös, wenn fast jede Nachricht eine neue Epoche beginnt. Zitiere die Schwelle samt Bedingung.",
  "Übernimm die Architektur, nicht die Schlagzeile: ein zurückgehaltenes Spec-Verzeichnis, ein comparator, der die Aussage und alle Abhängigkeiten difft, ein blinder Kritiker für Änderungen und eine aufgezählte Axiom-Allowlist. Das Muster lässt sich auf jede Prüfung übertragen, die ein Agent sonst ändern könnte.",
  "Fünf Personen, vier Wochen, 40–80 Agenten auf einer Maschine, und keiner der Autoren schrieb Beweiscode – gegenüber etwa 20 Personenjahren bei seL4. Verifikation wurde nicht billig, sondern mit einem Sprint-Budget erreichbar."
]} />

<VerifyNote lastVerified="2026-11-11" source="https://google-deepmind.github.io/code-verification/">
Zeilenzahlen, Teamgröße, die Vier-Wochen-Angabe, die Modellzuordnungen, die Vakuitätsschwelle und die Diskussion der Vertrauensbasis stammen aus der HTML-Ausgabe des Papers. Umfang und Eigenschaftslisten stammen aus Tabelle 1 und den Abschnitten zu Einschränkungen. Toolchain-Pins, Axiom-Allowlist, Build-Zeiten und die Vorbehalte zur ausstehenden Umstellung stammen aus dem [Artefakt-Repo](https://github.com/google-deepmind/code-verification) und seiner `docs/PAPER_MAP.md`. Die Angabe „ein Prozent der Codebasis“ für menschliches Review steht nur im [DeepMind-Blogpost](https://deepmind.google/blog/introducing-alphaproof-code/) und wird im Paper nicht wiederholt – behandle sie als Blog-Behauptung. Versionen bewegen sich: `libsignal` v0.107.0 erschien am 10. November 2026, die verifizierte v0.105.4 fällt also mit der Zeit weiter zurück. Das Framework selbst ist nicht nutzbar; ändert sich das, ist diese Seite veraltet.
</VerifyNote>

## Quellen & Weiterlesen

- [Introducing AlphaProof Code – Google DeepMind](https://deepmind.google/blog/introducing-alphaproof-code/) – die Ankündigung: die Vier-Wochen-Rahmung, „powered by Gemini Carbon“, die Behauptung zu den wieder eingebauten Bugs, die Ein-Prozent-Angabe zum menschlichen Review und der Ausblick auf Firmware für Medizingeräte und Netzsoftware
- [AlphaProof Code: Verifying Signal's Security at the Machine-Code Level](https://google-deepmind.github.io/code-verification/) – das Paper in voller HTML-Fassung. Quelle für die vier Komponenten, die sieben Agentenrollen, die Angabe 40–80 Agenten / 24–72 Stunden, die Aufschlüsselung der Zeilen, die Abdeckung aus Tabelle 1, den Umfang der AArch64-Semantik (467 Instruktionen, 31 Systemaufrufe, 7.578 Zeilen), die Diskussion der Vertrauensbasis mit „the Rust compiler is *not* trusted“ und die Vakuitätsschwelle
- [PDF-Ausgabe des Papers](https://deepmind.google/documents/36/Formal_Verification_of_Signal_4.pdf) – gleicher Inhalt, zitierbare Form
- [google-deepmind/code-verification](https://github.com/google-deepmind/code-verification) – die Lean-Artefakte: `Computational/`, `Symbolic/`, `LibsignalBinary/`, `arm64-semantics/`, `comparator/`. Apache-2.0 mit `third_party/libsignal/` AGPL-3.0-only; „not an official Google product“; im Scope von Googles OSS VRP
- [docs/PAPER_MAP.md](https://raw.githubusercontent.com/google-deepmind/code-verification/main/docs/PAPER_MAP.md) – die Zuordnung Paper–Repo und das ehrlichste Dokument des Pakets: die 37 Hooks und 18 Panic-Externs, die ausstehende Umstellung `T-12(d)`, das bedingte ROM-Korollar und die harten Eingabegrenzen des symbolischen Modells
- [Symbolic/BugInjection/README.md](https://raw.githubusercontent.com/google-deepmind/code-verification/main/Symbolic/BugInjection/README.md) – die zwei wieder eingebauten Bugs mit ihren Upstream-Fix-Commits
- [signalapp/libsignal](https://github.com/signalapp/libsignal) – die echte Bibliothek und ihre Crate-Liste, an der man sieht, dass nur `libsignal-protocol` plus `spqr` im Umfang lagen. Die [Releases](https://github.com/signalapp/libsignal/releases) bestätigen v0.105.4 (22. Okt. 2026) und die folgende Linie v0.106.x / v0.107.0
- [leanprover/comparator](https://github.com/leanprover/comparator) – das Diff-Tool für die zurückgehaltene Spec, mit Landlock isoliert
- [leanprover/lean4](https://github.com/leanprover/lean4) – der Kernel, der der eigentliche Vertrauensanker ist; diese Arbeit fixiert v4.34.0
- [AlphaProof (2024): AI solves IMO problems at silver-medal level](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) – das *andere* AlphaProof: RL plus AlphaZero, 28/42 bei der IMO 2024, Methodik im November 2025 in [Nature](https://www.nature.com/articles/s41586-025-09833-y) veröffentlicht
- [Introducing CodeMender](https://deepmind.google/blog/introducing-codemender-an-ai-agent-for-code-security/) – der Reparatur-Agent, mit dem der Blog dies verknüpft
- [Hacker-News-Diskussion, 10. November 2026](https://news.ycombinator.com/item?id=50439193) – 643 Punkte, 185 Kommentare. Der Einwand „null Bugs gefunden?“, die vielschichtige „Vertraut uns“-Kritik, die korrekte Beobachtung, dass die Garantie bit-genau an eine Binärdatei gebunden ist, und die Skalierungsrechnung zu seL4
- Verwandtes auf AILmanac: [Der Verifikationsengpass](/docs/frontiers/the-verification-bottleneck) · [Reward Hacking bei Coding-Agenten](/docs/frontiers/reward-hacking-in-coding-agents) · [Die Lücke zwischen Fähigkeit und Zuverlässigkeit](/docs/frontiers/the-capability-reliability-gap) · [Fremden Code prüfen](/docs/security/reviewing-third-party-code)

## Weiter

- [Der Verifikationsengpass](/docs/frontiers/the-verification-bottleneck) – die Einschränkung, auf die dieses Ergebnis zielt: warum Code zu vertrauen, nicht ihn zu schreiben, ein KI-lastiges Team begrenzt
- [Reward Hacking bei Coding-Agenten](/docs/frontiers/reward-hacking-in-coding-agents) – derselbe Fehlermodus ohne Gatekeeper: was passiert, wenn der Agent das verändern *kann*, was ihn bewertet
- [Code Erosion](/docs/frontiers/code-erosion-slopcodebench) – das empirische andere Ende des Spektrums: was Agenten mit funktionierendem Code machen, wenn nichts das Ergebnis maschinell prüft
