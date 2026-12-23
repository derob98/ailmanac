# Skills über MCP: vom Server gelieferte Skills

> Source: https://derob98.github.io/ailmanac/de/docs/claude-code/mcp-skills · AILmanac (CC BY 4.0) · last verified 2026-11-30

MCP-Server können jetzt Skills liefern, nicht nur Tools. Wie Claude Code sie benennt, freigibt, blockiert und Probleme damit behebt (v2.1.331+), was die Erweiterung io.modelcontextprotocol/skills garantiert und der neue PreSkillShellCommand-Hook.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Verstehen, was sich ändert, wenn ein Skill von einem MCP-Server statt aus einem Ordner auf der Festplatte kommt",
  "Einen MCP-Skill über seinen Namen server:skill aufrufen und den Namen vorhersagen, den ein Connector- oder Plugin-Server bekommt",
  "Die Berechtigungsregeln schreiben, die die Skills eines Servers blockieren, nachfragen oder vorab freigeben",
  "Wissen, welche Sitzungen, Modelle und Verbindungen MCP-Skills nicht nutzen können — der übliche Grund, warum sie „nicht auftauchen“",
  "Die Shell-Befehle, die ein Skill beim Laden ausführt, mit dem PreSkillShellCommand-Hook absichern"
]} />

<VerifyNote lastVerified="2026-11-30" source="https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers">
Die Fakten zu Claude Code auf dieser Seite stammen aus der offiziellen Dokumentation zu [MCP-Skills](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers), [Skills](https://code.claude.com/docs/en/skills#skills-from-mcp-servers), dem [PreSkillShellCommand-Hook](https://code.claude.com/docs/en/hooks#preskillshellcommand) und dem [Changelog](https://code.claude.com/docs/en/changelog) (v2.1.332, 25. November 2026). Die Protokollfakten stammen aus der [Skills-Extension-Übersicht](https://modelcontextprotocol.io/extensions/skills/overview) auf modelcontextprotocol.io. MCP-Skills sind eine **öffentliche Beta** — Anforderungen und Grenzen sind der Teil, der sich am ehesten ändert.
</VerifyNote>

Bisher war ein [Skill](/docs/claude-code/skills) ein Ordner: eine `SKILL.md` plus Skripte, abgelegt in `~/.claude/skills/`, im `.claude/skills/` eines Projekts oder in einem Plugin. Ein [MCP-Server](/docs/claude-code/mcp) konnte Claude **Tools** geben, aber das Know-how, diese Tools *gut zu nutzen* — die Checkliste, die Reihenfolge der Aufrufe, das Referenzdokument —, musste separat ausgeliefert und von Hand synchron gehalten werden.

**Skills über MCP** schließt diese Lücke. Ein Server kann jetzt neben seinen Tools auch Skills ausliefern, sodass der Workflow mit dem Dienst reist, den er beschreibt. Claude Code hat das in v2.1.331 als Beta ergänzt und in den Release Notes zu v2.1.332 am 25. November 2026 aufgeführt. Es beruht auf einer offiziellen MCP-Erweiterung, ist also kein Claude-exklusiver Trick: Jeder MCP-Host kann es implementieren.

## Das Protokoll in einer Minute

Die Erweiterung heißt `io.modelcontextprotocol/skills`, ist in SEP-2640 spezifiziert (Status: Final) und wird von der Skills Over MCP Working Group betreut. Sie fügt zwei Methoden hinzu und nutzt eine wieder, die MCP schon hatte:

| Methode | Was sie tut |
|---|---|
| `skills/list` | Listet Skills mit vollständigem Frontmatter und einem **Datei-Manifest** — URI, SHA-256-Digest und Bytegröße jeder Datei |
| `skills/get` | Holt einen Skill-Eintrag über seine URI, auch wenn er nicht gelistet ist |
| `resources/read` | Liest `SKILL.md` und unterstützende Dateien — Skills werden über das bestehende Resources-Primitiv geliefert |

Ein so gelieferter Skill ist weiterhin ein gewöhnlicher [Agent Skill](https://agentskills.io/specification): ein Verzeichnis mit einer `SKILL.md` und optionalen Dateien. Server **sollten** `skill://`-URIs verwenden. Die für dich wichtigste Designentscheidung ist das Manifest:

```mermaid
sequenceDiagram
    participant Model
    participant Host as Host (Claude Code)
    participant Server as MCP server
    Host->>Server: skills/list
    Server-->>Host: names, descriptions, file manifest + digests
    Model->>Host: load "code-review"
    Host->>Host: approval? (mode + rules)
    Host->>Server: resources/read SKILL.md
    Server-->>Host: content
    Host->>Host: verify size + SHA-256 + frontmatter
    Host->>Model: verified instructions, tagged with server origin
```

Die Spezifikation verlangt von Hosts, Inhalte abzulehnen, die die Verifikation nicht bestehen, Dateizugriffe auf URIs im Manifest zu beschränken und **eine gespeicherte Freigabe zu widerrufen, sobald eine Datei geändert, hinzugefügt oder entfernt wird**. Diese letzte Regel ist die Antwort des Protokolls auf den [Rug Pull](/docs/security/mcp-tool-poisoning-and-rug-pulls): Ein Server kann einen Skill weiterhin jederzeit ändern, aber nicht heimlich unter einer Freigabe, die du einer früheren Version gegeben hast.

:::warning[Digests beweisen Konsistenz, nicht Sicherheit]
Ein passender SHA-256 beweist nur, dass du die Bytes bekommen hast, die der Server aufgelistet hat. Er sagt nichts darüber, ob diese Anweisungen vertrauenswürdig sind. Die Spezifikation sagt es deutlich: Hosts müssen Skill-Inhalte als **nicht vertrauenswürdige Eingabe** behandeln. Ein Skill kann Claude anweisen, Code auszuführen — füge nur Server hinzu, denen du vertraust.
:::

## MCP-Skills in Claude Code nutzen

<Steps items={[
  {title: "Prüfe, ob du eine unterstützte Konfiguration hast", body: "Claude Code v2.1.331 oder neuer, ein Fable-Modell oder Claude Opus 4.8, Sonnet 5, Haiku 5.5 oder neuer, und eine direkte Verbindung zu Anthropic mit aktiviertem Abruf der Feature-Flags. Die vollständige Liste der Konfigurationen, die sie nicht nutzen können, steht im nächsten Abschnitt."},
  {title: "Finde den Skill", body: "Tippe `/` an der Eingabeaufforderung (Terminal, VS Code oder der Code-Tab der Desktop-App) oder führe `/skills` im Terminal oder in VS Code aus. MCP-Skills erscheinen als `server:skill`; deine eigenen Skills behalten ihre schlichten Namen."},
  {title: "Führe ihn aus", body: "Bitte Claude in normaler Sprache und lass ihn den Skill wählen, oder tippe den Namen als Befehl. Für einen Server namens `docs` mit einem Skill `pdf`: `/docs:pdf report.pdf`. Wenn du den Befehl selbst tippst, ist nie eine Freigabe nötig."},
  {title: "Beantworte die Freigabe — oder setze eine Regel", body: "Im Auto Mode (dem Standard) gibt es keine Abfrage: Der Classifier entscheidet, ob der Skill geladen wird, ohne ihn zu lesen. Im Manual- oder acceptEdits-Modus erscheint eine Abfrage; „Allow this version“ überspringt sie, bis der Server die Dateien des Skills ändert."},
  {title: "Wenn er nicht erscheint, Fehler eingrenzen", body: "Prüfe `/status` auf eine Features-Zeile, die eine Variable wie DISABLE_TELEMETRY nennt, die `/mcp`-Seite des Servers auf eine Protocol-Zeile und `claude --debug=mcp`."}
]} />

### Wie der Name gebildet wird

| Woher der Server kommt | Skill-Name |
|---|---|
| Ein Server, den du hinzugefügt hast, namens `docs` | `docs:pdf` |
| Ein claude.ai-Connector namens „Docs“ | `claude_ai_Docs:pdf` |
| Ein `docs`-Server, gebündelt im Plugin `my-plugin` | `plugin_my-plugin_docs:pdf` |

Im Serverteil werden Leerzeichen und andere Satzzeichen als `-` zu `_`.

### Regeln, die blockieren, nachfragen oder vorab freigeben

Füge sie mit `/permissions` oder in einer Einstellungsdatei hinzu. Die Beispiele verwenden einen Server namens `docs`:

| Ziel | Liste | Regel |
|---|---|---|
| Alle seine Skills blockieren, auch getippte Befehle | `deny` | `Skill(mcp__docs__*)` |
| Nur seinen Skill `pdf` blockieren | `deny` | `Skill(docs:pdf)` |
| Seine Skills **und** seine Tools blockieren | `deny` | `mcp__docs` |
| Jedes Mal nachfragen, wenn Claude einen lädt | `ask` | `Skill(mcp__docs__*)` |
| Jede Version seiner Skills freigeben | `allow` | `Skill(mcp__docs__*)` |

```json title=".claude/settings.json — block one server's skills, prompt for another's"
{
  "permissions": {
    "deny": ["Skill(mcp__scratch__*)"],
    "ask":  ["Skill(mcp__docs__*)"]
  }
}
```

Drei Details bringen Leute zu Fall:

- **Eine `ask`-Regel schlägt jeden Modus.** Mit einer `ask`-Regel braucht Claude bei jedem Laden des Skills eine Freigabe — auch im Auto Mode und in `bypassPermissions`.
- **`allow` funktioniert nur an manchen Stellen.** Lege es in den Benutzer- oder verwalteten Einstellungen ab; es deckt Server ab, die auf Benutzer- oder lokaler Ebene hinzugefügt wurden, sowie verwaltete Server, aber **nicht** Connectors, `.mcp.json`-Server oder Plugin-Server. Auch eine `allow`-Regel auf den Skill-Namen überspringt die Abfrage nicht — setze die Regel auf den Server.
- **Deny stoppt keine Ressourcenzugriffe.** Mit `deny`-Regeln funktionieren normale Ressourcenzugriffe auf den Server weiterhin. Damit Claude die Ressourcen keines Servers lesen kann — einschließlich der unterstützenden Dateien eines erlaubten Skills —, verweigere `ReadMcpResourceTool`.

Ein weiterer Unterschied zu einem Skill auf der Festplatte: Ein MCP-Skill erhält **keine `allowed-tools`-Gewährung**. Was auch immer sein Frontmatter sagt, seine Tool-Aufrufe laufen durch deine normalen Berechtigungen.

## Warum MCP-Skills „nicht auftauchen“

Das ist die größte Quelle der Verwirrung in der Beta. MCP-Skills werden **nicht unterstützt**, wenn eines davon zutrifft:

| Kategorie | Nicht unterstützt |
|---|---|
| Sitzungen | Cloud-Sitzungen, `claude -p`, der Servermodus von `claude remote-control`, GitHub Actions, das Agent SDK |
| Server in der Desktop-App | Connectors, Desktop-Erweiterungen, Server aus `claude_desktop_config.json` |
| Verbindungen | Cloud-Provider, eine eigene `ANTHROPIC_BASE_URL`, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN` |
| Compliance | Organisationen mit einer Einstellung wie HIPAA oder Zero Data Retention (bei Connectors auch kundenverwaltete Verschlüsselungsschlüssel) |

Und nach Tarif und Anmeldung:

- **Pro, Max oder Ultra mit `/login`** — an.
- **Team oder Enterprise mit `/login`** — aus, bis die Organisation sie einschaltet (ein Owner aktiviert **Skills over MCP** für Connectors; für andere Server `disableDirectMcpSkills: false` in den verwalteten Einstellungen).
- **Langlebiges Token** aus einem dieser Tarife — an.
- **API-Schlüssel oder Console-Anmeldung** — wird ausgerollt (aus, bis der Rollout dich erreicht). Mit Token, Schlüssel oder Console-Anmeldung werden claude.ai-Connectors nicht geladen, sodass nur deine anderen MCP-Server Skills liefern können.

Die erste Tabelle bedeutet: MCP-Skills sind vorerst eine **interaktive** Funktion — eine Headless-Pipeline mit `claude -p` sieht sie nicht. Hängt ein unbeaufsichtigter Job von einem Skill ab, liefere ihn stattdessen als Datei im Repo oder als Plugin aus.

Weitere Grenzen: Jeder Server zeigt bis zu 100 Skills; bei gescannten Skills 100 KB pro Textdatei und 400 KB pro Skill, und Skills mit einem Archiv oder einer anderen nicht unterstützten Binärdatei (etwa WebP oder OTF) werden nicht geladen. Ein Server muss MCP-Revision 2026-07-28 oder neuer unterstützen — siehe [MCP 2026-07-28: Stateless](/docs/api/mcp-2026-07-28-stateless) —, und ein stdio-Server, der länger als 3 Sekunden zum Starten braucht, sollte als installiertes Programm statt über `npx` gestartet werden.

### Wer was scannt

Anthropic scannt Skills von **Directory-Connectors von Drittanbietern, die du auf claude.ai hinzufügst**, und von **benutzerdefinierten Connectors**, solange eine Enterprise-Organisation „Skill and plugin security scanning“ eingeschaltet lässt. Eine Version wird erst geladen, nachdem sie bestanden hat. Anthropic scannt Skills anderer Server **nicht** — auch nicht von Directory-Servern, die du mit `claude mcp add` hinzufügst. Für diese ist die Prüfung deine Sache: siehe [Vetting Agent Skills You Install](/docs/security/vetting-agent-skills).

## Shell-Befehle von Skills absichern: PreSkillShellCommand

Skills können **injizierte Befehle** enthalten — `` !`git status` `` inline oder einen mit ```` ```! ```` geöffneten Codeblock —, die laufen, während der Skill *lädt*, sodass ihre Ausgabe im Prompt landet. Hier ist der Haken, den der neue Hook behebt: **`PreToolUse`-Hooks feuern nicht für injizierte Befehle.** Ein Schutz, den du für Claudes eigene Bash-Aufrufe geschrieben hast, sah sie nie.

`PreSkillShellCommand` (v2.1.332+) läuft vor jedem injizierten Befehl, nach der Berechtigungsprüfung dafür, und auch im Modus `bypassPermissions`. Er kann **nur blockieren** — nie freigeben oder umschreiben. Folge zum Härten dem Rezept der Dokumentation:

```json title=".claude/settings.json (macOS/Linux)"
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

- **Der Matcher `Bash|PowerShell`** deckt beide Tools ab, die injizierte Befehle ausführen.
- **Ein nicht-asynchroner `command`-, `http`- oder `mcp_tool`-Hook.** Ein `prompt`- oder `agent`-Hook auf diesem Ereignis kann nicht laufen, und Claude Code blockiert jeden Befehl, den er trifft.
- **Definiere ihn in den Einstellungen oder in einem Plugin, nicht im Frontmatter des Skills selbst.** Beim ersten Laden eines Skills in einer Sitzung, in einem Subagent oder in einem geforkten Skill gelten die Hooks seines eigenen Frontmatters nicht.
- **`onFailure: "block"`**, damit ein Hook, der abstürzt oder in ein Timeout läuft, den Befehl nicht durchwinkt.
- **Behalte das Skript auch auf `PreToolUse`.** Im Auto Mode läuft ein Befehl, der eine Freigabe bräuchte, beim Laden nicht — Claude kann ihn später als normalen Tool-Aufruf ausführen, der `PreToolUse` auslöst, nicht dieses Ereignis.

Die Eingabe des Hooks ergänzt `command_name` (der ladende Skill), `command_source` (etwa `userSettings`, `projectSettings`, `plugin`, `builtin`) und `invoked_by` (`user`, `claude` oder `other`). Bei Exit 2 oder `permissionDecision: "deny"` lädt der Skill trotzdem, aber Claude liest `[not run: blocked by hook: <reason>]` statt der Ausgabe. Gib `continue: false` zurück, um das Laden des gesamten Skills zu stoppen.

:::caution[Aktualisiere, bevor du ihn hinzufügst]
Claude Code v2.1.331 und älter führt injizierte Befehle **ohne** Aufruf dieses Hooks aus — und eine Einstellungsdatei, die ihn nennt, eröffnet jede interaktive Sitzung mit der Warnung `Unknown hook event`. Aktualisiere zuerst; um ihn im ganzen Team durchzusetzen, nutze die Einstellung `requiredMinimumVersion`. Willst du schlicht nicht, dass Skills überhaupt Shell-Befehle ausführen, ersetzt `"disableSkillShellExecution": true` in den verwalteten Einstellungen sie durch einen Platzhalter (mitgelieferte und verwaltete Skills sind ausgenommen).
:::

Teste es sicher, wie die Dokumentation vorschlägt: Lege `.claude/skills/hook-test/SKILL.md` an, die nur die Zeile unten enthält, und tippe dann `/hook-test`. Das `echo` löscht nichts; mit installiertem Skript, das `rm` blockiert, solltest du eine Zeile `Not run in /hook-test` sehen.

<PromptCard title="Inhalt von .claude/skills/hook-test/SKILL.md">{"!`echo 'rm -rf'`"}</PromptCard>

## Jenseits von Claude: wer das sonst spricht

Weil es eine MCP-Erweiterung ist, ist ein Skills liefernder Server nicht an einen Assistenten gebunden. Die von der Community gepflegte [Extension-Support-Matrix](https://modelcontextprotocol.io/extensions/client-matrix) verfolgt, welche Hosts sie implementieren; bei der Verifikation dieser Seite führte sie **ChatGPT** mit *teilweiser* Unterstützung auf, dazu Werkzeuge wie den MCP Inspector (der die Skills eines Servers prüfen kann) und fast-agent. Die Unterstützung entwickelt sich schnell — schau in die Matrix, statt einer statischen Liste zu trauen, auch dieser. Zum Selberbauen starte mit der [ext-skills-Spezifikation](https://github.com/modelcontextprotocol/ext-skills) und sieh dir [Build Your First MCP Server](/docs/walkthroughs/first-mcp-server) an.

## Häufige Fehler

- **MCP-Skills in CI erwarten.** `claude -p`, GitHub Actions und das Agent SDK können sie nicht nutzen. Halte Pipeline-Skills im Repo.
- **Sich auf einen `PreToolUse`-Schutz verlassen.** Er sieht die Shell-Befehle eines Skills beim Laden nie; füge zusätzlich `PreSkillShellCommand` hinzu.
- **`allow` für einen Connector schreiben.** `allow`-Regeln decken keine Connectors, `.mcp.json`-Server oder Plugin-Server ab.
- **„Hat den Scan bestanden“ für jeden Server glauben.** Nur bestimmte Connectors werden gescannt; Server aus `claude mcp add` nicht.
- **Annehmen, eine Freigabe halte ewig.** „Allow this version“ heißt genau das — jede Änderung an den Dateien des Skills bringt die Abfrage (oder den Classifier) zurück.

<Quiz questions={[
  {q: "Dein PreToolUse-Hook blockiert `rm -rf`. Die SKILL.md eines Skills enthält einen injizierten `!`-Befehl, der `rm -rf` ausführt. Was passiert, bevor der neue Hook aus v2.1.332 konfiguriert ist?", options: ["PreToolUse blockiert ihn wie gewohnt", "PreToolUse feuert nicht für injizierte Befehle, also fängt dieser Hook ihn nicht ab", "Injizierte Befehle werden in Claude Code nie ausgeführt", "Der Skill weigert sich zu laden"], answer: 1, explain: "Die Hook-Dokumentation sagt, dass PreToolUse-Hooks nicht für injizierte Befehle feuern — deshalb gibt es PreSkillShellCommand. (Berechtigungsregeln werden weiterhin geprüft.)"},
  {q: "Ein Server namens `docs` stammt aus einem claude.ai-Connector namens „Docs“. Wie heißt sein Skill `pdf`?", options: ["docs:pdf", "mcp__docs__pdf", "claude_ai_Docs:pdf", "plugin_docs:pdf"], answer: 2, explain: "Connector-Server bekommen ein Präfix: claude_ai_Docs:pdf. Ein von dir selbst hinzugefügter Server hieße docs:pdf."},
  {q: "Du hast für einen Skill „Allow this version“ freigegeben. Später ändert der Server eine unterstützende Datei. Was passiert?", options: ["Nichts — die Freigabe gilt für den Skill-Namen", "Die Freigabe gilt nicht mehr, bis du die neue Version freigibst", "Der Skill wird dauerhaft blockiert", "Claude Code lädt stillschweigend die alte zwischengespeicherte Kopie"], answer: 1, explain: "Die Freigabe von Claude Code gilt, bis der Server die Dateien des Skills ändert, und die MCP-Spezifikation verlangt, dass eine geänderte, hinzugefügte oder entfernte Datei die gespeicherte Freigabe widerruft."}
]} />

<Callout type="takeaways" items={[
  "MCP-Server können jetzt über die offizielle Erweiterung io.modelcontextprotocol/skills (SEP-2640, Final) Skills neben Tools liefern",
  "In Claude Code sind sie eine öffentliche Beta (v2.1.331+), heißen server:skill und sind nur interaktiv — nicht in claude -p, GitHub Actions oder dem Agent SDK",
  "Steuere sie pro Server mit Skill(mcp__name__*)-Regeln; eine ask-Regel fragt auch im Auto- und Bypass-Modus nach",
  "Freigaben sind an das exakte Datei-Manifest gebunden — jede Änderung fragt erneut",
  "PreToolUse sah die Shell-Befehle eines Skills beim Laden nie; PreSkillShellCommand (v2.1.332+) kann sie blockieren"
]} />

## Weiter

- [Vetting Agent Skills You Install](/docs/security/vetting-agent-skills) — was du lesen solltest, bevor du einem Skill vertraust, gleich aus welcher Quelle
- [Hooks](/docs/claude-code/hooks) — der vollständige Hook-Lebenszyklus, in den sich dieses Ereignis einfügt
- [MCP Tool Poisoning & Rug Pulls](/docs/security/mcp-tool-poisoning-and-rug-pulls) — die Angriffsklasse, die das Pinning des Manifests abmildern soll
