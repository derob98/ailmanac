# Ihren ersten MCP-Server bauen und anbinden

> Source: https://derob98.github.io/ailmanac/de/docs/walkthroughs/first-mcp-server · AILmanac (CC BY 4.0) · last verified 2026-12-07

Verbinden Sie Claude mit Ihren Daten über einen geführten MCP-Aufbau.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Einen funktionierenden MCP-Server mit einem Tool in etwa zehn Zeilen Python schreiben",
  "Ihn Claude Code mit einer projektbezogenen .mcp.json bekannt machen",
  "Prüfen, dass das Tool tatsächlich aufgerufen wird — und es debuggen, wenn nicht",
  "Das Spielzeug-Tool durch eine echte Fähigkeit ersetzen, ohne die Angriffsfläche zu vergrößern"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver">
MCP-SDK-APIs und Konfiguration entwickeln sich weiter — gleichen Sie mit der offiziellen MCP-Dokumentation und der MCP-Dokumentation von Claude Code ab.
</VerifyNote>

Wir stellen Claude ein eigenes Tool bereit, indem wir einen winzigen [MCP](/docs/claude-code/mcp)-Server bauen und anbinden. Wir halten es minimal, damit die *Verdrahtung* klar wird — danach tauschen Sie Ihre echte Logik ein.

## Was wir bauen

Ein stdio-Server mit einem Tool, `word_count`, das Claude aufrufen kann. Dasselbe Muster skaliert zu „frage meine DB ab“, „öffne ein Ticket“ usw.

```mermaid
flowchart LR
  CC[Claude Code] -- call word_count --> S[Your MCP server]
  S -- result --> CC
```

## Schritt 1 — Der Server

`server.py` (Python; eine TypeScript-Version finden Sie in den [MCP-Vorlagen](/docs/templates/mcp-config)):

```python
from mcp.server import MCPServer

mcp = MCPServer("text-tools")

@mcp.tool()
def word_count(text: str) -> int:
    """Count the words in a piece of text."""
    return len(text.split())

if __name__ == "__main__":
    mcp.run()  # stdio transport
```

Das ist das aktuelle Python-SDK (2.x), in dem die High-Level-Serverklasse `MCPServer` heißt. Ältere Tutorials importieren `FastMCP` aus `mcp.server.fastmcp`: Diese Klasse wurde in SDK 2.0 umbenannt, und nach einem frischen `pip install mcp` scheitert der alte Import mit `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`. Stelle entweder den Import wie oben um oder fixiere `mcp<2`, um v1-Code weiter auszuführen ([Migrationsleitfaden](https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver)).

Der Docstring ist keine Dekoration — er ist die Tool-Beschreibung, die das Modell liest, um zu entscheiden, ob es das Tool aufruft. Vager Docstring, ungenutztes Tool.

## Schritt 2 — Bekannt machen

Fügen Sie in der `.mcp.json` im Wurzelverzeichnis Ihres Repos hinzu:

```json
{ "mcpServers": {
  "text-tools": { "command": "python", "args": ["server.py"] }
} }
```

## Schritt 3 — Verbinden & testen

<Steps items={[
  {
    title: "Claude Code im Repo starten",
    body: "Der Server ist im Projektstamm deklariert, daher kommt es auf das Arbeitsverzeichnis an — starten Sie vom selben Ort, an dem die .mcp.json liegt."
  },
  {
    title: "Das Tool beim Namen anfordern",
    body: "Wenn Sie den Server in Ihrer ersten Anfrage nennen, entfällt jede Unklarheit, ob das Modell sich *entschieden* hat, es nicht aufzurufen, oder es *nicht sehen konnte*."
  },
  {
    title: "Bestätigen, dass der Aufruf wirklich stattfand",
    body: "Sie wollen den Tool-Aufruf sehen, nicht nur eine plausible Antwort. Ein Modell kann vier Wörter selbst zählen — das beweist nichts über Ihre Verdrahtung."
  },
  {
    title: "Ist das Tool nicht sichtbar, das Problem eingrenzen",
    body: "Starten Sie zuerst den Server für sich: Er sollte sauber starten und laufen bleiben. Klappt das, liegt der Fehler in der .mcp.json — meist ein falscher relativer Pfad oder der falsche Interpreter im PATH."
  }
]} />

<PromptCard title="Verifizierungs-Prompt">
{`Use the text-tools server to count the words in: "the quick brown fox".`}
</PromptCard>

Claude sollte `word_count` aufrufen und `4` melden.

## Schritt 4 — Echt machen

Ersetzen Sie `word_count` durch Ihre tatsächliche Fähigkeit — eine DB-Abfrage, einen Aufruf einer internen API, eine Dateioperation. Fügen Sie Eingabevalidierung hinzu und geben Sie Fehler als Ergebnisse zurück.

Fehler *als Ergebnisse* zurückzugeben statt sie auszulösen, ermöglicht dem Modell die Erholung: Eine Meldung wie `"no such project: foo"` führt zu einem erneuten Versuch mit korrigiertem Argument, während ein abgestürzter Server einfach aus der Sitzung verschwindet.

## Sicherheits-Checkliste

:::warning[Ein Server ist Code + Zugriff]
- **Least Privilege** — nur die Daten/Aktionen, die er braucht ([Securing Agents](/docs/security/securing-agents)).
- **Eingaben validieren**, die das Modell sendet.
- Nicht vertrauenswürdige Daten, die er zurückgibt, können [Prompt Injection](/docs/security/prompt-injection) enthalten.
- **Prüfen** Sie jeden Server eines Drittanbieters, bevor Sie ihn anbinden.
:::

<Quiz questions={[
  {
    q: "Claude antwortet „4“, aber Sie sehen nie einen Tool-Aufruf. Was haben Sie damit bewiesen?",
    options: [
      "Der Server funktioniert — die Antwort ist richtig",
      "Nichts über die Verdrahtung; das Modell kann vier Wörter ohne Hilfe zählen",
      "Dass der stdio-Transport falsch konfiguriert ist",
      "Dass der Docstring zu lang ist"
    ],
    answer: 1,
    explain: "Eine richtige Antwort ist kein Beleg für einen Tool-Aufruf. Prüfen Sie immer den Aufruf selbst — deshalb sollte das Spielzeug-Tool etwas sein, dessen Ablauf Sie sehen können, und nichts, was das Modell raten könnte."
  },
  {
    q: "Ihr Tool ist deklariert, aber Claude kann es nicht sehen. Was prüfen Sie zuerst?",
    options: [
      "Den Docstring des Tools umschreiben",
      "Den Transport von stdio auf HTTP umstellen",
      "Den Server eigenständig starten — er sollte sauber starten und laufen bleiben",
      "Die .mcp.json in Ihr Home-Verzeichnis verschieben"
    ],
    answer: 2,
    explain: "Eingrenzen: Läuft der Server für sich einwandfrei, liegt der Fehler in der .mcp.json (häufig ein relativer Pfad oder der falsche Interpreter). Wenn nicht, haben Sie einen Server-Bug, keinen Verdrahtungsfehler."
  },
  {
    q: "Warum Fehler als Tool-Ergebnisse zurückgeben, statt eine Ausnahme auszulösen?",
    options: [
      "Ausnahmen sind laut MCP-Spezifikation nicht erlaubt",
      "Ein zurückgegebener Fehler kann vom Modell gelesen werden, das es dann mit korrigierten Argumenten erneut versucht",
      "Es macht den Server schneller",
      "Es erspart die Eingabevalidierung"
    ],
    answer: 1,
    explain: "Ein Ergebnis, das das Modell lesen kann, wird zu einem behebbaren Schritt. Ein Absturz entfernt den Server aus der Sitzung, sodass das Modell die Fähigkeit ganz verliert — und meist nicht sagen kann, warum."
  }
]} />

<Callout type="takeaways" items={[
  "Ein Tool, stdio-Transport, projektbezogene .mcp.json — das ist der gesamte minimal funktionsfähige Server",
  "Der Docstring ist das einzige Signal des Modells, wann es Ihr Tool aufrufen soll; schreiben Sie ihn wie einen API-Vertrag",
  "Prüfen Sie den Aufruf, nicht die Antwort, sonst liefern Sie eine Verdrahtung aus, die nie wirklich lief",
  "Als Ergebnisse zurückgegebene Fehler sind behebbar; Ausnahmen entfernen die Fähigkeit still"
]} />

## Weiter

- [MCP-Server in Claude Code](/docs/claude-code/mcp)
- [MCP-Konfiguration & Server-Vorlagen](/docs/templates/mcp-config)
- [Tool Use / Function Calling](/docs/api/tool-use)
