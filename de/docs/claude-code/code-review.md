# Claude Code Review: PR-Reviews, REVIEW.md und /code-review

> Source: https://derob98.github.io/ailmanac/de/docs/claude-code/code-review · AILmanac (CC BY 4.0) · last verified 2026-12-07

Wie Claude deine Pull Requests prüft: der verwaltete Code-Review-Dienst vs. lokales /code-review vs. Ultrareview, ein REVIEW.md, das Kleinkram reduziert und wirklich befolgt wird, die Kommentarbefehle, Merges aus der CI absichern und die Review-Kosten berechenbar halten.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Den richtigen Weg zu einem Claude-Review wählen: den verwalteten Code-Review-Dienst, lokales /code-review, Ultrareview oder deine eigene CI",
  "Ein REVIEW.md schreiben, das die Schweregrade neu justiert, Kleinkram begrenzt und generierte Dateien überspringt – und wissen, warum es stillschweigend ignoriert werden kann",
  "Reviews aus einem Pull Request mit den Kommentarbefehlen @claude review steuern",
  "Einen Merge anhand von Important-Befunden per Skript absichern, ohne „kein Urteil“ mit „keine Bugs“ zu verwechseln",
  "Vor dem Rollout schätzen und begrenzen, was automatische Reviews kosten"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://code.claude.com/docs/en/code-review">
Die Fakten dieser Seite stammen aus der offiziellen Claude-Code-Doku: [Code Review](https://code.claude.com/docs/en/code-review), [Customize Code Review](https://code.claude.com/docs/en/code-review-customize), [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests), [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs), [Review locally with /code-review](https://code.claude.com/docs/en/code-review-local) und dem [Claude-Code-Changelog](https://code.claude.com/docs/en/changelog) (v2.1.334, 1. Dezember 2026). Tarife, Limits und Flags ändern sich oft – prüfe vor dem Rollout erneut.
</VerifyNote>

Agenten schreiben inzwischen in vielen Repositories einen großen Teil des Codes, und der Engpass hat sich aufs Review verlagert ([warum das zählt](/docs/frontiers/the-verification-bottleneck)). Anthropic liefert **zwei verschiedene Reviewer** unter fast demselben Namen, und sie zu verwechseln ist die häufigste Ursache für „meine Regeln werden ignoriert“:

- **Code Review** (der verwaltete Dienst) – prüft GitHub-Pull-Requests auf Anthropics Infrastruktur und postet Inline-Kommentare. Tarife Team und Enterprise; ein Owner schaltet ihn ein.
- **`/code-review`** (der Slash-Befehl) – prüft deinen Branch in deiner eigenen Claude-Code-Sitzung, in jedem Tarif. `/review` ist ein Alias.

Sie lesen **verschiedene Anweisungsdateien**, werden unterschiedlich abgerechnet und berichten unterschiedlich. Diese Seite stellt beide – plus Ultrareview und deine eigene CI – nebeneinander und vertieft dann den Teil, den Teams falsch machen: `REVIEW.md`.

## Welchen Reviewer solltest du nutzen?

| Option | Startet, wenn | Läuft auf | Wer kann es nutzen | Liest |
|---|---|---|---|---|
| **Code Review** (verwaltet) | PR geöffnet / gepusht (je nach Repo-Einstellung) oder ein Kommentar `@claude review` | Anthropic-Infrastruktur | Team- und Enterprise-Organisationen auf GitHub, sobald ein Owner es aktiviert | `CLAUDE.md` + `REVIEW.md` |
| **`/code-review`** | Du tippst es (oder bittest Claude um ein Review) | Deine Claude-Code-Sitzung | Alle, jeder Tarif | `CLAUDE.md` (siehe den REVIEW.md-Hinweis unten) |
| **Ultrareview** (`/code-review ultra`) | Du startest es aus Claude Code | Eine Cloud-Sandbox | Erfordert eine claude.ai-Anmeldung | Deinen Branch gegenüber dem Default-Branch |
| **Claude in deiner CI** | Ereignisse deiner Pipeline | Deine eigenen Runner | Alle mit API-Schlüssel oder Cloud-Zugangsdaten | Was dein Workflow übergibt |
| **Dein eigener Reviewer** | Du oder Claude ruft einen [Subagenten](/docs/claude-code/subagents) oder [Skill](/docs/claude-code/skills) auf | Wo immer Claude Code läuft | Alle, die einen schreiben | Was du ihm gibst |

Eine Faustregel, die sich aus der Tabelle ergibt: **Nutze `/code-review` vor dem Push und Code Review danach.** Der lokale Befehl findet Bugs, solange sie in deinem eigenen Kontext billig zu beheben sind; der verwaltete Dienst ist das gemeinsame, konsistente Tor, das jeder PR passiert.

:::caution[Nicht überall verfügbar]
Der verwaltete Dienst steht Organisationen mit Zero Data Retention oder HIPAA-Konfiguration nicht zur Verfügung, ist nicht vom BAA von Anthropic abgedeckt und noch nicht mit kundenverwalteten Verschlüsselungsschlüsseln verfügbar. Ultrareview gibt es nicht auf Amazon Bedrock, Google Clouds Agent Platform oder Microsoft Foundry – dort fällt `/code-review ultra` auf ein lokales Review zurück. Prüfe die offiziellen Verfügbarkeitshinweise, bevor du darauf planst.
:::

## Wie ein verwaltetes Review funktioniert

```mermaid
flowchart LR
    PR["Pull request<br/>opened / pushed / @claude review"] --> F["Find<br/>several agents read the diff<br/>+ surrounding code in parallel"]
    F --> V["Verify<br/>candidate findings checked<br/>against the code"]
    V --> R["Rank<br/>deduplicate + sort<br/>by severity"]
    R --> P["Post<br/>inline comments, summary,<br/>'Claude Code Review' check run"]
    RM["REVIEW.md + CLAUDE.md<br/>(from the base/default branch)"] -.-> F
    RM -.-> V
    RM -.-> R
```

Vier Dinge an dieser Pipeline bestimmen, wie du sie nutzen solltest:

- **Es liest, es führt nicht aus.** Ein Review arbeitet mit dem Diff und dem umliegenden Code, ohne etwas zu bauen oder auszuführen. Deine Testsuite beweist weiterhin das Verhalten – siehe [CI für von Agenten geschriebenen Code](/docs/playbooks/ci-for-agent-written-code).
- **Es blockiert nicht von selbst.** Der Check-Run endet neutral (oder übersprungen), was GitHub bei einem Pflicht-Check als bestanden zählt. Sollen Befunde einen Merge sperren, machst du das selbst (siehe [Einen Merge aus der CI absichern](#einen-merge-aus-der-ci-absichern)) oder über eine Claude-Approvals-Richtlinie.
- **Du wählst das Modell nicht.** Code Review wählt die Modelle; du steuerst die Gründlichkeit über die **Review-Stufe** – Quick, Standard (Vorgabe) oder Deep –, gesetzt pro Organisation und pro Repository überschreibbar.
- **Im Review ist der Zugriff nur lesend.** Es pusht keine Commits; am PR postet es Kommentare und den Check-Run und löst seine eigenen früheren Threads auf.

### Die Befunde lesen

| Markierung | Schweregrad | Bedeutung |
|---|---|---|
| 🔴 | Important | Ein Bug, der vor dem Merge behoben werden sollte |
| 🟡 | Nit | Eine Kleinigkeit, die sich zu beheben lohnt |
| 🟣 | Pre-existing | Ein Bug, der schon vor diesem PR in der Codebasis war |

Um einen Befund zu erledigen, löse seinen Thread auf oder pushe einen Fix – das nächste Review löst seinen früheren Thread auf, wenn es das Problem als behoben beurteilt. Bist du anderer Meinung, **antworte** auf den Kommentar: Das nächste Review liest die Antworten zu seinen früheren Befunden. Kommt dieselbe Art falscher Befund immer wieder, ist das das Signal, eine Regel in `REVIEW.md` aufzunehmen, statt in jedem PR zu diskutieren.

## REVIEW.md: steuern, was gemeldet wird

Zwei Dateien lenken den verwalteten Reviewer:

- **`CLAUDE.md`** – deine [Projektanweisungen](/docs/claude-code/claude-md). Ein Review liest die Datei im Root sowie die `CLAUDE.md` in den übergeordneten Verzeichnissen jeder geänderten Datei und kann Änderungen melden, die dagegen verstoßen.
- **`REVIEW.md`** – Anweisungen nur für Reviews: was gemeldet werden soll, mit welchem Schweregrad, was zu überspringen ist. Freies Markdown im Repository-Root. Es ändert, *was* das Review findet und meldet, nicht das Format des Reviews.

Behalte allgemeinen Projektkontext in `CLAUDE.md` (jede Aufgabe liest ihn, auch das lokale `/code-review`) und reine Review-Regeln in `REVIEW.md`.

### Ein Start-REVIEW.md

Jeder Abschnitt unten beantwortet ein Symptom, das die offizielle Doku nennt: Falsches als Important markiert, zu viel Kleinkram, Kommentare zu generiertem Code oder zu dem, was die CI schon prüft, eine Teamregel, die nicht geprüft wird, und Befunde, die sich als falsch herausstellen.

<PromptCard title="REVIEW.md – Startvorlage für Backend-Dienste (Pfade anpassen)">{`# Review instructions

## What Important means here

Important is reserved for findings that would break behavior, leak data,
or block a rollback: incorrect logic, queries not scoped to the caller's
tenant, PII in logs or error messages, migrations that aren't backward
compatible. Style, naming and refactoring suggestions are Nit at most.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors, spelling
- Generated code under \`src/gen/\`, any \`*.lock\` file, vendored code
- In \`scripts/\`, only report if near-certain and severe

## Always check

- Every new API route has an integration test
- Log lines never include email addresses, user IDs or request bodies

## Evidence bar

Behavior claims need a file:line citation in the source,
not an inference from a function's name.`}</PromptCard>

### Warum dein REVIEW.md ignoriert wird

Das ist der Teil, den fast niemand gut dokumentiert, und daher stammen die meisten Berichte „Claude hat meine Regeln ignoriert“.

**1. Es wird vom Basis-Branch gelesen, nie aus dem PR.** Code Review liest `REVIEW.md` vom Basis-Branch des Pull Requests oder vom Default-Branch – nie aus den eigenen Änderungen des Pull Requests. Ein PR, der `REVIEW.md` *hinzufügt*, wird nicht damit geprüft. Merge die Datei zuerst. (Das ist auch eine Sicherheitseigenschaft: Ein PR kann die Regeln, nach denen er beurteilt wird, nicht umschreiben.)

**2. Die abschwächenden Regeln brauchen einen geschützten Branch.** Den Schweregrad eines Befunds zu senken, Pfade oder Problemklassen auszuschließen und Kleinkram zu begrenzen wird nur befolgt, wenn die Root-Datei von einem **geschützten** Default-Branch gelesen wird. Als Schutz zählt: auf dem Default-Branch eine klassische Branch-Protection-Regel oder ein Ruleset; auf jedem anderen Branch nur ein Ruleset. Ein Ruleset zählt, wenn es Aktualisierungen einschränkt oder Pull Requests mit mindestens einer Freigabe verlangt *und* veraltete Freigaben bei einem neuen Push verwirft (oder verlangt, dass die Freigabe nach dem letzten Push kommt).

| Deine Branch-Einrichtung | Gelesene Kopie | Gelesene Dateien |
|---|---|---|
| Default-Branch geschützt; PR zielt darauf (oder auf einen ungeschützten Branch) | Default-Branch | Root-Datei, ihre Includes, die meisten Unterverzeichnis-Dateien |
| PR zielt auf einen anderen, per Ruleset geschützten Branch | Dieser Basis-Branch | Root-Datei, ihre Includes, die meisten Unterverzeichnis-Dateien |
| Default-Branch ungeschützt, Basis-Branch ohne Schutz | Default-Branch | Nur Root-Datei |
| Code Review kann den Schutz nicht bestätigen (z. B. ungeschützter Default + Basis mit nur klassischer Regel) | **Keine** | **Keine** |

Die letzte Zeile ist die Falle: Mit dieser Einrichtung wird überhaupt kein `REVIEW.md` angewendet.

**3. Für Includes gelten strenge Regeln.** Du kannst Regeln auf Dateien aufteilen und sie mit einer Zeile einbinden, die nur `@file.md` enthält:

```markdown
# Review instructions

Report at most five Nits per review.

@review-security.md
@review-api.md
@.claude/skills/api-review/SKILL.md
```

- Eingebundene Dateien müssen **im Repository-Root** neben `REVIEW.md` liegen – `@docs/rules.md` wird nicht eingebunden. Die einzige Ausnahme ist ein Skill, geschrieben als `.claude/skills/<folder>/SKILL.md`.
- Namen müssen exakt übereinstimmen (inklusive Groß-/Kleinschreibung) und dürfen keine Leerzeichen enthalten. Ein nicht passender Name bleibt als reiner Text stehen, und der Check-Run meldet ihn **nicht** als übersprungen.
- Includes sind eine Ebene tief: Eine `@`-Zeile in einer eingebundenen Datei bleibt reiner Text.
- Höchstens **acht** eingebundene Dateien; `REVIEW.md` samt Includes unter **150.000 Byte** (eine Datei, die das Limit überschreiten würde, wird komplett übersprungen); eine Skill-Datei höchstens **30.000 Byte**.
- Mehr als **64** Markdown-Links auf Repository-Dateien in `REVIEW.md` und seinen Includes führen dazu, dass das Review dein **gesamtes** Root-`REVIEW.md` überspringt (http-/https-/mailto- und `#`-Ankerlinks zählen nicht).
- Includes werden nur auf einem geschützten Branch aufgelöst. Auf einem ungeschützten Default-Branch bleibt die `@`-Zeile Text.

**4. Ein eingebundener Skill liefert nur seinen Rumpf.** Code Review liest sein Frontmatter nicht, führt injizierte `!`-Befehle nicht aus, lässt `$ARGUMENTS` wie geschrieben stehen und übernimmt keine Ausschlüsse oder Kleinkram-Limits aus dem Text eines Skills – schreib diese in `REVIEW.md` oder eine Datei daneben.

**5. Manche Unterverzeichnisse werden übersprungen.** Auf einem geschützten Branch kannst du ein `REVIEW.md` in einem Unterverzeichnis hinzufügen (zum Beispiel `services/billing/REVIEW.md`), um Prüfungen für Änderungen darunter zu ergänzen. Aber Dateien in oder unter Verzeichnissen namens tests, fixtures, examples, `generated`, `vendor`, `node_modules` und ähnlichen werden übersprungen – Regeln dafür gehören in die Root-Datei. Halte die Unterverzeichnis-Dateien, die für einen PR gelten, zusammen unter 150.000 Byte.

:::tip[Debugging über den Check-Run]
Wenn etwas aus `REVIEW.md` nicht gegriffen hat, öffne beim PR den Tab **Checks** → **Claude Code Review**. Der Check-Run meldet übersprungene Include-Zeilen und sagt, wenn Anweisungen nicht angewendet wurden – aber wie oben erwähnt taucht nicht jeder stille Fall dort auf.
:::

## Reviews aus dem Pull Request steuern

Poste diese als **neuen Kommentar auf oberster Ebene im PR**, mit dem Befehl allein in der ersten Zeile (weiterer Text darf folgen). Inline-Kommentare am Diff, Review-Texte und bearbeitete Kommentare zählen nicht; du brauchst Schreib-, Maintain- oder Admin-Rechte; Bot-Kommentare werden ignoriert; der PR muss offen sein.

<PromptCard title="Kommentarbefehle">{`@claude review          # one review now
@claude review always   # review now + review every future push on this PR
@claude review stop     # end the push subscription (also: off, pause)`}</PromptCard>

Entwürfe und PRs aus Forks werden von automatischen Reviews übersprungen – fordere sie per Kommentar an. Ein falsch geschriebenes `always` oder `stop` wird als schlichtes `@claude review` gelesen. Und in einem Repository mit **After every push** stoppt `stop` die Push-Reviews nicht; den PR in einen Entwurf umzuwandeln schon.

Nach einem Push, der nicht ändert, welche Zeilen der PR hinzufügt und entfernt (ein leerer Commit, ein sauberer Merge der Basis, ein sauberer Rebase), kann Code Review das frühere Ergebnis behalten, statt neu zu prüfen. Der Check-Run zeigt dann **"Code review skipped — no new changes"** oder **"Code review not repeated — earlier findings still open"**. Kommentiere `@claude review` oder klicke auf **Re-run**, um ein frisches Review zu erzwingen.

## Einen Merge aus der CI absichern

Weil der Check-Run neutral ist, ist es deine Aufgabe, einen Merge bei Important-Befunden zu blockieren. Der Details-Text des Check-Runs endet mit einer maschinenlesbaren Zeile:

```text
<!-- bughunter-severity: {"nit":1,"normal":2,"pre_existing":0} -->
```

`normal` ist die Anzahl der **Important**-Befunde. Ein Gate-Skript in der von der Doku vorgegebenen Reihenfolge:

```bash
# CHECK_RUN_ID = id of the "Claude Code Review" run on the PR head commit:
#   gh api repos/OWNER/REPO/commits/<sha>/check-runs --jq '.check_runs[] | {id, name}'
TITLE=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq .output.title)

case "$TITLE" in
  "Code review not repeated"*) echo "Earlier Important findings still open"; exit 1 ;;
  *"no new changes")           echo "No open Important findings";        exit 0 ;;
esac

IMPORTANT=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq '
  (.output.text | split("\n") | last
    | scan("^<!-- bughunter-severity: (.*) -->$")[0] | fromjson)?
  // error("no severity line") | .normal') || { echo "No verdict"; exit 1; }

[ "$IMPORTANT" -eq 0 ] || { echo "$IMPORTANT Important finding(s)"; exit 1; }
```

Zwei Details entscheiden über Erfolg oder Scheitern:

- **Parse nur die letzte Zeile.** Die Zeilen darüber können Dateinamen aus dem PR enthalten – von Angreifern kontrollierten Text, falls der PR von einem nicht vertrauenswürdigen Beitragenden kommt.
- **Eine fehlende Zeile ist „kein Urteil“, nicht „null Befunde“.** Behandle sie als Fehler (oder manuelle Prüfung), nie als bestanden.

Die Zählwerte umfassen Befunde früherer Reviews, deren Threads noch offen sind; erst das Auflösen oder Beheben gibt das Tor frei.

## Lokales /code-review in 60 Sekunden

<PromptCard title="/code-review – die Befehle, die man kennen sollte">{`/code-review                      # your branch + uncommitted changes
/code-review main...my-feature    # one branch against another
/code-review 1234                 # a pull request by number
/code-review src/auth             # a path
/code-review low                  # fewer, higher-confidence findings
/code-review --fix                # apply findings to the working tree
/code-review --comment 1234       # post findings as inline PR comments
/code-review ultra --fix          # deeper cloud review, then apply fixes`}</PromptCard>

- In einer Terminalsitzung läuft es als **Subagent im Hintergrund** mit eigenem Kontext und füllt so dein Gespräch nicht.
- **Der Aufwand bleibt haften:** Ohne Angabe einer Stufe nutzt es die zuletzt getippte (`low` = weniger, sicherere Befunde; `medium`–`max` erweitern die Abdeckung). `ultra` nutzt und aktualisiert dieses Gedächtnis nicht.
- **`--fix` und Rewind:** Die `--fix`-Änderungen eines Hintergrund-Reviews passieren außerhalb der [Checkpoints](/docs/claude-code/checkpoints-and-rewind) deiner Sitzung, `/rewind` macht sie also nicht rückgängig – nutze git. Committe, bevor du es ausführst.
- **Claude daran hindern, es selbst zu starten**, während du es weiter tippen kannst: Setze `"skillOverrides": { "code-review": "user-invocable-only" }` in einer Einstellungsdatei.

:::note[REVIEW.md und der lokale Befehl – die Quellen widersprechen sich]
Die offizielle [Seite zu `/code-review`](https://code.claude.com/docs/en/code-review-local) sagt, der lokale Befehl folge deinem `CLAUDE.md` und **lese `REVIEW.md` nicht**. Das [Changelog zu v2.1.334](https://code.claude.com/docs/en/changelog) (1. Dezember 2026) sagt, es „added folder-level REVIEW.md support to `/code-review`: local reviews also follow REVIEW.md files in folders above a committed change.“ Bis die Doku nachzieht, lege alles, was **beide** Reviewer anwenden müssen, in `CLAUDE.md` ab und teste das lokale Verhalten mit deiner Version (`claude --version`).
:::

## Die Rechnung berechenbar halten

Der verwaltete Dienst hat **keinen Pauschalpreis pro Review**: Er wird nach Token-Verbrauch über Usage Credits abgerechnet, getrennt vom inbegriffenen Kontingent deines Tarifs, und der Organisation belastet. Die Kosten pro Review steigen mit der Review-Stufe, der Größe der Änderung, der Komplexität des umliegenden Codes und der Zahl der zu verifizierenden Kandidaten. Die Zahl der Reviews bestimmt die Einstellung **Review runs** jedes Repositories – und ein neu hinzugefügtes Repository startet mit **After every push**, der teuersten Option.

<Steps items={[
  {title: "Zuerst ein Ausgabenlimit setzen", body: "Setze unter claude.ai/admin-settings/usage ein monatliches Limit für den Dienst Claude Code Review. Reviews werden (mit einem PR-Kommentar, der die Ursache nennt) übersprungen, wenn dieses Limit, das Organisationslimit oder das Guthaben erschöpft ist – oder wenn der Rest unter den erwarteten Kosten eines Reviews liegt."},
  {title: "Mit wenigen repräsentativen Repos pilotieren", body: "Aktiviere Code Review mit Review runs auf „Once after PR creation“ oder „Manual (@claude review)“ – nicht mit dem Standard After every push."},
  {title: "Den echten Durchschnitt ablesen", body: "Öffne nach einigen Reviews Organization settings → Claude Ship, klicke bei jeder Repository-Zeile auf Edit und lies die durchschnittlichen Kosten pro Review ab."},
  {title: "Nachrechnen", body: "Durchschnittskosten × pro Monat geöffnete PRs. Willst du After every push nutzen, multipliziere zusätzlich mit der typischen Zahl der Pushes pro PR."},
  {title: "Erst justieren, dann skalieren", body: "Nutze Quick für Routine-Repos und Deep nur für kritische; nutze @claude review always, um einzelne riskante PRs in Push-Reviews aufzunehmen, statt eines ganzen Repositorys."}
]} />

Verfolge die Aktivität unter `claude.ai/analytics/code-review`. Die Repository-Kosten dort sind zum Listenpreis geschätzt und erfassen nur veröffentlichte Reviews – maßgeblich ist deine Anthropic-Rechnung.

## Häufige Fehler

- **`REVIEW.md` im selben PR hinzufügen, den es regeln soll.** Es wird vom Basis-Branch gelesen; merge es zuerst.
- **Den Default-Branch ungeschützt lassen** und sich wundern, warum Kleinkram-Limits und Ausschlüsse nicht greifen.
- **`@docs/review-rules.md` in `REVIEW.md` schreiben.** Nur Dateien auf Root-Ebene (und `.claude/skills/<folder>/SKILL.md`) werden eingebunden.
- **Einen grünen Check als „keine Bugs“ werten.** Der Check ist absichtlich neutral; ein Review ohne Befunde heißt nicht, dass der Code korrekt oder sicher ist.
- **Ohne Pilot oder Ausgabenlimit mit After every push ausrollen.**
- **`/code-review --fix` auf uncommitteter Arbeit ausführen** und erwarten, dass `/rewind` es rückgängig macht.

<Quiz questions={[
  {q: "Dein PR fügt ein REVIEW.md hinzu, das Kleinkram auf drei begrenzt. Derselbe PR bekommt 11 Kleinigkeiten. Warum?", options: ["REVIEW.md unterstützt nur Limits ab fünf", "Code Review liest REVIEW.md vom Basis- oder Default-Branch, nie aus den Änderungen des PRs selbst", "Kleinkram-Limits gehören in CLAUDE.md", "Die Review-Stufe war auf Deep gesetzt"], answer: 1, explain: "REVIEW.md wird vom Basis-/Default-Branch gelesen. Merge es zuerst – und schütze diesen Branch, da Kleinkram-Limits nur von einem geschützten Branch befolgt werden."},
  {q: "Dein CI-Gate-Skript findet im Check-Run keine bughunter-severity-Zeile. Was sollte es tun?", options: ["Bestehen – keine Zeile bedeutet null Befunde", "Es als kein Urteil behandeln und fehlschlagen oder eine manuelle Prüfung verlangen", "Den gesamten Details-Text nach dem Wort Important durchsuchen", "Den PR automatisch freigeben"], answer: 1, explain: "Laut Doku ist eine fehlende Zeile kein Urteil statt null Befunde. Und nur die letzte Zeile sollte geparst werden, weil die Zeilen darüber Dateinamen aus dem PR enthalten können."},
  {q: "Du willst jeden PR von Claude prüfen lassen, im Pro-Tarif, ohne Admin-Einrichtung. Welche Option passt?", options: ["Den verwalteten Code-Review-Dienst", "Lokales /code-review, ausgeführt vor dem Push", "Code Review mit Review runs auf Manual", "Für Pro gibt es keine Option"], answer: 1, explain: "Der verwaltete Dienst ist für Team- und Enterprise-Organisationen und braucht einen Owner, der ihn aktiviert. /code-review funktioniert in jedem Tarif in deiner eigenen Claude-Code-Sitzung."}
]} />

<Callout type="takeaways" items={[
  "Zwei Reviewer, zwei Regeldateien: Der verwaltete Dienst liest CLAUDE.md + REVIEW.md; lokales /code-review liest laut Doku CLAUDE.md – gemeinsame Regeln gehören dorthin",
  "REVIEW.md kommt vom Basis-Branch, und seine abschwächenden Regeln brauchen Branch-Schutz – merge es und schütze dann den Branch",
  "Der Check-Run blockiert nie von selbst: Sichere Merges über den „normal“-Wert der letzten Zeile und behandle eine fehlende Zeile als kein Urteil",
  "Pilotiere mit Ausgabenlimit und „Once after PR creation“, bevor du skalierst – neue Repos starten mit After every push"
]} />

## Weiter

- [CI für von Agenten geschriebenen Code](/docs/playbooks/ci-for-agent-written-code) – die Tests und Checks, die ein nur lesender Reviewer nicht ersetzen kann
- [Open Code Review: der hybride KI-Reviewer](/docs/models/open-code-review-hybrid-ai-reviewer) – ein modellübergreifender Reviewer, der den Kontext des Autors nicht teilt
- [CLAUDE.md](/docs/claude-code/claude-md) – schreib die Projektregeln, denen beide Reviewer folgen
