# Wenn der Auto Mode geschlossen ausfällt

> Source: https://derob98.github.io/ailmanac/de/docs/claude-code/auto-mode-fails-closed · AILmanac (CC BY 4.0) · last verified 2026-11-12

Claude Code v2.1.319 hat den lokalen Classifier-Fallback entfernt — und den Exit-Code von claude -p umgedreht. Was bricht, und die fünf weiteren Änderungen von Okt–Nov 2026, die das Verhalten still verändern.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Verstehen, warum der Auto Mode nicht mehr auf seinen eingebauten Classifier zurückfällt und wo das wehtut",
  "Die drei Umgebungen erkennen, die es auslösen: Telemetrie aus, Feature-Flags aus und LLM-Gateways",
  "Einen unbeaufsichtigten Lauf reparieren, der plötzlich fehlschlägt — und wissen, welcher Fix der falsche ist",
  "Die fünf weiteren Verhaltensänderungen von Oktober–November 2026 erkennen, die keine Release-Zusammenfassung hervorhebt"
]} />

<VerifyNote lastVerified="2026-11-12" source="https://code.claude.com/docs/en/changelog">
Jede Version, jedes Datum und jeder Einstellungsname auf dieser Seite stammt aus dem offiziellen Claude-Code-Changelog von Anthropic. Claude Code veröffentlicht mehrere Releases pro Woche — prüfe den Changelog auf alles, was neuer ist als v2.1.322 (10. November 2026).
</VerifyNote>

Der [Auto Mode](/docs/claude-code/permissions) ist der Modus, in dem die meisten heute arbeiten: Statt dich bei jeder Aktion zu fragen, prüft ein **Safety-Classifier** jede einzelne. In **v2.1.319** (6. November 2026) hat Anthropic geändert, was passiert, wenn dieser Classifier nicht erreichbar ist — und die Änderung steht auf keiner „Neue Funktionen"-Liste, weil sie keine Funktion ist. Es ist eine Durchsetzungsentscheidung, die eine bisher stille Verschlechterung in einen harten Stopp verwandelt.

Wenn du Claude Code unbeaufsichtigt betreibst — Cron, CI, eine geplante Aufgabe, ein selbst gehosteter Runner —, lies die nächsten zwei Abschnitte vor deinem nächsten Pipeline-Lauf.

## Was sich geändert hat

Die Prüfung des Auto Mode läuft **serverseitig**. Vor v2.1.319 fiel eine Sitzung, die sie nicht erreichte, auf einen **eingebauten lokalen Classifier** zurück und machte weiter. Jetzt nicht mehr: Aufrufe, die der Server nicht prüfen kann, werden **nachgefragt oder abgelehnt**, ohne Fallback.

| | Vor v2.1.319 | Ab v2.1.319 |
|---|---|---|
| Serverprüfung erreichbar | Server-Classifier prüft den Aufruf | Unverändert |
| Serverprüfung nicht erreichbar | Fällt auf den eingebauten lokalen Classifier zurück | **Fragt dich oder lehnt ab** |
| Unbeaufsichtigte Sitzung (`-p`, Cron, CI) | Lief mit dem lokalen Classifier weiter | **Der Zug stoppt** |
| Exit-Code von `claude -p` in diesem Fall | `0` | **`1`** |

Die letzte Zeile ist die, die in die Produktion durchschlägt. Die Exit-Code-Änderung ist als *Fix* verbucht — `claude -p` beendete sich mit `0`, obwohl seine Aktionen abgelehnt worden waren, weil keine Sicherheitsprüfung verfügbar war; Text- und JSON-Ausgabe beenden sich jetzt mit `1`. Es ist ein Fix: Eine Pipeline, die Erfolg meldete und nichts tat, hat dich belogen. Das Symptom, das du siehst, ist aber ein grüner Job, der nach einem Upgrade rot wird, mit der eigentlichen Ursache eine Ebene entfernt von der Fehlermeldung.

:::warning[Drei Umgebungen lösen das aus, und zwei sehen völlig verschieden aus]
- **Telemetrie deaktiviert** — die Serverprüfung nimmt denselben Weg.
- **Feature-Flags nicht abgerufen** — dasselbe.
- **Hinter einem LLM-Gateway** — das Gateway verwirft die Prüfung.

**Bedrock, Vertex und Foundry sind ausdrücklich unverändert.** Eine Organisation auf Bedrock bemerkt also nichts, während das Team nebenan hinter einem Gateway auf derselben Version jeden unbeaufsichtigten Lauf verliert.
:::

Zwei verwandte Reparaturen kamen im selben Release, und beide zeigen, dass sich dieser Fehlermodus verborgen hatte:

- `/status` zeigte früher **„Auto mode server: Enabled"**, obwohl die serverseitige Prüfung die Sitzung gar nicht erreichte — zum Beispiel hinter einem Gateway, das sie verwirft. Die Diagnose, nach der du zuerst greifen würdest, bestätigte also bis v2.1.319 das Gegenteil der Wahrheit.
- Der Auto Mode ließ früher **jeden Zug scheitern**, wenn ein Gateway auf die Sicherheitsprüfung mit `403` oder `422` antwortete. (Ein `403` mit einem `apiKeyHelper` ist unverändert.)

## Einen Lauf reparieren, der gerade zu scheitern begann

<Steps items={[
  {
    title: "Bestätige, dass es das ist und nichts anderes",
    body: "Führe `/status` in einer interaktiven Sitzung auf derselben Maschine und im selben Netzwerk aus. Ab v2.1.319 meldet es die Auto-Mode-Serverprüfung ehrlich. Erreicht dich die Prüfung nicht, hast du es gefunden."
  },
  {
    title: "Entscheide, ob du das alte Verhalten überhaupt willst",
    body: "`CLAUDE_CODE_AUTO_MODE_SERVER=0` stellt die Nutzung des eingebauten lokalen Classifiers wieder her. Das ist der dokumentierte Notausgang — aber du wählst einen schwächeren Filter, also mach daraus eine Entscheidung statt eines Reflexes."
  },
  {
    title: "Hinter einem Gateway: versuche stattdessen, die Serverprüfung EINZUSCHALTEN",
    body: "`CLAUDE_CODE_AUTO_MODE_SERVER=1` aktiviert die serverseitige Prüfung auch dann, wenn `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` gesetzt ist. Setzen deine verwalteten Einstellungen diese Variable, müssen sie auch die `1` setzen — sonst greift die Überschreibung nie."
  },
  {
    title: "Feature-Flags behalten, ohne Telemetrie wieder einzuschalten",
    body: "v2.1.319 hat `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` ergänzt, das den Abruf der Feature-Flags stoppt, *ohne* die Telemetrie abzuschalten (jedes Flag nutzt dann seinen eingebauten Standardwert). Beides war früher aneinandergekoppelt; wenn du die Telemetrie nur deaktiviert hast, um den Flag-Abruf zu stoppen, kannst du die beiden jetzt trennen."
  },
  {
    title: "Bei wirklich unbeaufsichtigten Läufen ablehnen statt hängen",
    body: "Dasselbe Release hat die Einstellung `permissions.denyInsteadOfPrompting` ergänzt: Ein Tool-Aufruf, der auf eine Berechtigungsabfrage warten würde, wird abgelehnt und der Zug läuft weiter — in Terminal-Sitzungen, Subagents und Teammates. Das ist die richtige Form für einen Lauf ohne Aufsicht, bei dem eine Abfrage ein endloses Hängen bedeutet."
  },
  {
    title: "In der Prozessumgebung setzen, nicht in einer Einstellungsdatei",
    body: "Verwandte Falle im selben Release: `CLAUDE_CODE_PROXY_RESOLVES_HOSTS` lässt sich dort, wo der Host das Netzwerk verwaltet, nicht mehr aus Einstellungsdateien setzen. Mehrere dieser Stellschrauben gelten jetzt absichtlich nur noch über die Umgebung."
  }
]} />

<PromptCard title="Haltung für unbeaufsichtigte Läufe (Umgebung)">
{`# Behind an LLM gateway: keep the server-side safety check
export CLAUDE_CODE_AUTO_MODE_SERVER=1

# Stop feature-flag fetching WITHOUT disabling telemetry
export CLAUDE_CODE_DISABLE_FEATURE_FLAGS=1`}
</PromptCard>

<PromptCard title="Nie an einer Abfrage hängen, die niemand beantworten kann (settings.json)">
{`{
  "permissions": {
    "denyInsteadOfPrompting": true
  }
}`}
</PromptCard>

Der falsche Fix ist, zu `bypassPermissions` zu greifen, weil die Pipeline rot wurde. Das tauscht einen gestoppten Zug gegen überhaupt keine Prüfung — siehe [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs), was unbeaufsichtigt wirklich erfordert.

## Fünf weitere Änderungen, die das Verhalten still verändern

Zwischen dem **7. Oktober und dem 10. November 2026** erschienen fünfundzwanzig Releases (v2.1.293 → v2.1.322). Das hier sind die, die verändern, was deine bestehende Einrichtung tut, ohne sich als Breaking Change anzukündigen.

### 1. Opus 4.8 Fast Mode wird am 30. November 2026 entfernt

Veraltet seit dem **30. Oktober 2026** (ausgeliefert in v2.1.316). Nach der Entfernung **liefern** Fast-Mode-Anfragen an Opus 4.8 **einen Fehler und fallen nicht** auf das Standard-Opus-4.8 **zurück**. Die Migration auf Opus 5.5 behält die Beschleunigung. Ein hartes Datum ohne sanfte Degradierung ist die seltenste Art von Änderung in diesem Changelog — siehe [Modelle & Preise](/docs/whats-new/models-and-pricing).

### 2. Das Laden von Skills wurde zweimal eingeschränkt, auf zwei verschiedene Arten

- **v2.1.319:** Bei aktiver Bash-Sandbox werden Skills in `.claude/skills`-Ordnern *unterhalb* deines Startordners nur geladen, wenn du Claude Code dort startest oder per `/cd` dorthin wechselst.
- **v2.1.321** (9. November): `.claude/skills`-Ordner innerhalb von `~/.claude/plugins` werden **nicht mehr geladen**, wenn Claude dort an Dateien arbeitet.

Wenn ein [Skill](/docs/claude-code/skills) still nicht mehr verfügbar war, prüfe zuerst dies — das Symptom ist Abwesenheit, und die erzeugt keinen Fehler.

### 3. MCP-Tool-Aufrufe laufen jetzt selbst im Hintergrund

**v2.1.319** hat Unterstützung für MCP-Tasks im Terminal ergänzt: Führt ein MCP-Server einen Tool-Aufruf als Task aus, verschiebt Claude Code ihn **sofort** in den Hintergrund und teilt Claude das Ergebnis mit, wenn er fertig ist. Setze `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`, damit er stattdessen innerhalb des Tool-Aufrufs wartet.

MCP-Tasks funktionieren außerdem jetzt **ohne Abruf von Feature-Flags** (Bedrock, Vertex, Foundry, LLM-Gateways, `DISABLE_TELEMETRY`); `CLAUDE_CODE_DISABLE_MCP_TASKS=1` schaltet sie ganz ab. Siehe [MCP-Server](/docs/claude-code/mcp) und [Hintergrundaufgaben](/docs/claude-code/background-tasks).

### 4. Das erneute Lesen einer unveränderten Datei liefert wieder ihren Inhalt

**v2.1.317** (3. November) hat den Platzhalter `"file unchanged since your last Read"` des Read-Tools entfernt. Wer dieselbe Datei zweimal liest, bekommt jetzt die Datei, keinen Platzhalter. Besser für die Korrektheit — Claude kann nicht mehr auf einer veralteten Annahme handeln — und eine echte Änderung dafür, wie schnell sich eine lange Sitzung ihr [Kontextbudget](/docs/claude-code/context-budget-audit) füllt.

### 5. `sed -i` ist jetzt ein echter Bash-Befehl

**v2.1.309** (22. Oktober) hat `sed -i` so geändert, dass es die normale Bash-Abfrage erhält und wie geschrieben läuft, statt als simulierte Dateiänderungs-Vorschau. Wie andere Bash-Änderungen wird **es von `/rewind` nicht mehr wiederhergestellt**. Hat sich dein Workflow darauf verlassen, mit `/rewind` direkte Stream-Änderungen rückgängig zu machen, ist dieses Sicherheitsnetz weg — siehe [Checkpoints & Rewind](/docs/claude-code/checkpoints-and-rewind).

Eine sechste, kleinere, die du kennen solltest, wenn du automatisierst: Das selbst getaktete `/loop` **endet** jetzt, wenn ein Zug fertig ist, statt einen Fallback-Weckruf zu planen (v2.1.319). `CLAUDE_CODE_LOOP_KEEPALIVE=1` stellt das alte Verhalten wieder her.

<Quiz questions={[
  {
    q: "Nach dem Upgrade auf v2.1.319 wird dein CI-Job, der `claude -p` hinter einem LLM-Gateway ausführt, rot. Was ist die wahrscheinlichste Ursache?",
    options: [
      "Das Gateway lehnt jetzt deinen API-Schlüssel ab",
      "Der Auto Mode erreicht seine serverseitige Prüfung nicht, also stoppt der Zug — und `-p` beendet sich jetzt mit 1 statt 0",
      "Feature-Flags sind nötig, damit `claude -p` überhaupt läuft",
      "`claude -p` wurde zugunsten von Cloud-Sitzungen entfernt"
    ],
    answer: 1,
    explain: "v2.1.319 hat den lokalen Classifier-Fallback entfernt und `claude -p` so korrigiert, dass es mit 1 endet, wenn Aktionen mangels Sicherheitsprüfung abgelehnt wurden. Der Job tat wahrscheinlich schon vorher nichts — er beendete sich nur mit 0, während er es tat."
  },
  {
    q: "Welche Plattformen waren von der Entfernung des Fallbacks ausdrücklich NICHT betroffen?",
    options: [
      "Alle Plattformen waren gleich betroffen",
      "Nur das Terminal; VS Code war nicht betroffen",
      "Bedrock, Vertex und Foundry",
      "Nur Sitzungen mit Pro- und Max-Tarifen"
    ],
    answer: 2,
    explain: "Der Changelog nennt Bedrock, Vertex und Foundry als unverändert. Diese Asymmetrie ist der Grund, warum zwei Teams auf derselben Version ein völlig unterschiedliches Verhalten sehen können."
  },
  {
    q: "Ein langer unbeaufsichtigter Lauf hängt ständig, weil ein Tool-Aufruf auf eine Berechtigungsabfrage wartet, die niemand beantwortet. Welche Einstellung aus v2.1.319 ist dafür gedacht?",
    options: [
      "`permissions.denyInsteadOfPrompting`",
      "`bypassPermissions`",
      "`CLAUDE_CODE_DISABLE_FEATURE_FLAGS`",
      "`CLAUDE_CODE_LOOP_KEEPALIVE`"
    ],
    answer: 0,
    explain: "`permissions.denyInsteadOfPrompting` lehnt den Aufruf ab und lässt den Zug weiterlaufen. `bypassPermissions` würde das Hängen ebenfalls beenden — indem es die Prüfung ganz entfernt, was für einen unbeaufsichtigten Lauf der falsche Tausch ist."
  },
  {
    q: "Warum war `/status` vor v2.1.319 eine unzuverlässige Diagnose für dieses Problem?",
    options: [
      "`/status` hat den Auto Mode gar nicht gemeldet",
      "Es zeigte „Auto mode server: Enabled“, auch wenn die Prüfung die Sitzung nicht erreichte",
      "Es funktionierte nur in VS Code",
      "Es brauchte aktivierte Telemetrie, um irgendetwas anzuzeigen"
    ],
    answer: 1,
    explain: "Das `/status` vor v2.1.319 meldete die Serverprüfung als aktiviert, wenn ein Gateway sie verwarf — die erste Diagnose, die du versuchen würdest, bestätigte also aktiv den falschen Schluss."
  }
]} />

<Callout type="takeaways" items={[
  "v2.1.319 (6. Nov. 2026) hat den lokalen Classifier-Fallback des Auto Mode entfernt: Eine nicht erreichbare Prüfung heißt jetzt nachfragen oder ablehnen, nie stillschweigend weitermachen",
  "`claude -p` beendet sich mit 1, wo es früher mit 0 endete — eine Pipeline, die still nichts tat, scheitert jetzt laut",
  "Auslöser sind Telemetrie aus, Feature-Flags aus oder ein LLM-Gateway; Bedrock, Vertex und Foundry sind unverändert",
  "`permissions.denyInsteadOfPrompting` ist die Antwort für unbeaufsichtigte Läufe; `bypassPermissions` nicht",
  "Opus 4.8 Fast Mode liefert nach dem 30. November 2026 einen Fehler — ohne Fallback"
]} />

## Weiter

- [Berechtigungen & Allowlists](/docs/claude-code/permissions) — wie der Auto Mode und die sechs Berechtigungsmodi überhaupt funktionieren
- [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs) — was ein unbeaufsichtigter Lauf wirklich erfordert
- [Feature-Flag Gating in Claude Code](/docs/claude-code/feature-flag-gating) — warum zwei Maschinen auf derselben Version sich unterschiedlich verhalten
- [Claude Code Fehlerbehebung](/docs/claude-code/troubleshooting) — der breitere Diagnoseweg
