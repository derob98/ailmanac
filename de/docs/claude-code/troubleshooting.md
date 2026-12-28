# Claude Code: Fehlerbehebung

> Source: https://derob98.github.io/ailmanac/de/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

Vom Symptom zur Lösung: Hänger, hoher Speicherverbrauch, kaputte Suche, Compaction-Thrashing und verzerrte Terminals.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Jedes Claude-Code-Problem anhand einer Symptomtabelle in einem Schritt zur Lösung führen", "Die zwei Diagnosebefehle ausführen, die die meisten Setup-Probleme lösen, bevor du von Hand debuggst", "Eingrenzen, ob ein Plugin, ein MCP-Server oder ein Hook die eigentliche Ursache ist", "Die vier klassischen Laufzeitfehler beheben: hoher Speicherverbrauch, Hänger, Compaction-Thrashing und eine Suche, die nichts findet", "Die richtigen Belege sammeln, bevor du einen Bug meldest"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
Befehle, Flags und Umgebungsvariablen auf dieser Seite sind anhand der offiziellen Claude-Code-Troubleshooting-Dokumentation geprüft. Diagnosefunktionen ändern sich zwischen Releases — prüfe dort nach, bevor du dich auf ein exaktes Flag verlässt.
</VerifyNote>

## Die Grundidee

Fast jedes Claude-Code-Problem gehört zu einer von zwei Arten, und die Lösungen sind völlig verschieden:

- **Dein Setup ist falsch** — ein Plugin, ein MCP-Server, ein Hook, eine Einstellungsdatei, ein fehlendes Binary. Die Lösung ist *Konfiguration*.
- **Die Sitzung steht unter Belastung** — das Kontextfenster ist voll, eine riesige Datei hat den Speicher gesprengt, das Terminal kann nicht rendern. Die Lösung ist *Hygiene*.

Zu raten, welche von beiden du hast, kostet viele Leute einen ganzen Nachmittag. Die Tabelle unten erspart dir das Raten.

:::tip[Eine andere Art von „komisch“?]
Diese Seite behandelt das **Werkzeug**, das sich falsch verhält — es startet nicht, hängt, die Suche findet nichts. Wenn sich das **Modell** falsch verhält — es hat einen Fakt erfunden, eine Anweisung vergessen, etwas Vernünftiges abgelehnt —, ist das eine andere Seite: [Warum hat Claude das getan?](/docs/contribute/troubleshooting)
:::

## Hier anfangen: Symptom → wohin

Such dein Symptom. Lies den Rest der Seite nicht.

| Symptom | Weiter zu |
|---|---|
| `command not found`, Installation schlägt fehl, `EACCES`, PATH- oder TLS-Fehler | [Offiziell: Installation & Login](https://code.claude.com/docs/en/troubleshoot-install) |
| Login-Schleifen, OAuth-Fehler, `403 Forbidden`, „organization disabled“ | [Offiziell: Login & Authentifizierung](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| Einstellungen greifen nicht, Hooks feuern nicht, MCP-Server laden nicht | [Konfiguration eingrenzen](#konfiguration-eingrenzen) unten |
| `API Error: 5xx`, `529 Overloaded`, `429`, Validierungsfehler | [Fehler & Rate Limits](/docs/api/errors-and-rate-limits) |
| `model not found` / „you may not have access to it“ | [Aktuelle Modelle & Preise](/docs/whats-new/models-and-pricing) |
| VS Code oder JetBrains erkennt Claude nicht | [IDE-Integrationen](/docs/claude-code/ide-integrations) |
| Hohe CPU- oder Speicherauslastung | [Speicher und CPU](#speicher-und-cpu) unten |
| Hänger, Freezes, keine Reaktion | [Hänger und Freezes](#hänger-und-freezes) unten |
| `Autocompact is thrashing` | [Compaction-Thrashing](#compaction-thrashing) unten |
| Suche, `@file`, Agenten oder Skills finden keine Dateien | [Die Suche findet nichts](#die-suche-findet-nichts) unten |
| Kästchen, Schlieren oder falsche Glyphen in einem IDE-Terminal | [Verzerrter Terminaltext](#verzerrter-terminaltext) unten |

## Die zwei Befehle für den Anfang

Bevor du von Hand debuggst, führe den eingebauten Check aus. Er diagnostiziert Installation, Einstellungen, Erweiterungen und Kontextnutzung — und schlägt Korrekturen vor, die er nach deiner Bestätigung anwenden kann.

<Steps items={[{title: "Den Check innerhalb einer Sitzung ausführen", body: "/doctor (Alias /checkup) prüft Installation, Einstellungen, Erweiterungen und Kontextnutzung und bietet dann an, die möglichen Korrekturen anzuwenden. Allein das löst die meisten Setup-Beschwerden."}, {title: "Wenn Claude Code gar nicht startet, von der Shell aus ausführen", body: "claude doctor führt denselben Check außerhalb einer Sitzung aus, sodass eine kaputte Konfiguration das Werkzeug, das sie diagnostizieren soll, nicht blockieren kann."}, {title: "Wenn das Problem nach Tool oder Connector riecht, MCP separat prüfen", body: "/mcp zeigt den Live-Status jedes konfigurierten MCP-Servers — der schnellste Weg zu sehen, ob ein Server nicht geladen wurde, statt sich nur falsch zu verhalten."}]} />

<PromptCard title="Ein kaputtes Setup diagnostizieren">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## Konfiguration eingrenzen

Wenn Einstellungen nicht greifen, Hooks nicht feuern oder einfach etwas *nicht stimmt*, lautet die Frage nie „was ist kaputt“, sondern **welche deiner Anpassungen ist kaputt**. Beantworte sie, indem du alle auf einmal entfernst.

`--safe-mode` startet Claude Code mit deaktivierten Anpassungen: keine Plugins, keine MCP-Server, keine Hooks.

<PromptCard title="Mit einer sauberen Konfiguration testen">{`claude --safe-mode`}</PromptCard>

Das liefert ein klares binäres Ergebnis:

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

Sobald klar ist, dass es eine Anpassung ist, halbiere: Aktiviere sie gruppenweise wieder, bis das Problem zurückkehrt. Die Verdächtigen, grob nach Häufigkeit als Ursache, sind [MCP-Server](/docs/claude-code/mcp), [Hooks](/docs/claude-code/hooks), [Plugins](/docs/claude-code/plugins-marketplaces) und [Einstellungen](/docs/claude-code/settings).

<Callout type="tip" items={["--safe-mode ist auch der richtige erste Schritt bei rätselhafter Langsamkeit, nicht nur bei handfesten Ausfällen. Ein gesprächiger MCP-Server ist eine sehr häufige Ursache für beides."]} />

## Speicher und CPU

Claude Code läuft in den meisten Umgebungen, kann bei großen Codebasen aber spürbar Ressourcen verbrauchen. Geh diese Schritte der Reihe nach durch — sie sind nach Kosten sortiert, das Günstigste zuerst.

<Steps items={[{title: "Regelmäßig komprimieren", body: "Führe /compact aus, um den Kontext zu verkleinern. Ein aufgeblähtes Kontextfenster ist die häufigste Ursache für eine schwere Sitzung. Siehe /docs/claude-code/context-management."}, {title: "Zwischen größeren Aufgaben neu starten", body: "Schließe und starte Claude Code neu, wenn du zu einer unzusammenhängenden Arbeit wechselst, statt einen Prozess einen ganzen Nachmittag an Zustand anhäufen zu lassen."}, {title: "Große Build-Verzeichnisse ausblenden", body: "Füge Build-Ausgaben, Caches und mitgelieferte Abhängigkeiten zu .gitignore hinzu, damit sie gar nicht erst in eine Suche oder einen Lesezugriff geraten."}, {title: "Deine Anpassungen ausschließen", body: "Starte mit claude --safe-mode neu. Sinkt der Verbrauch, ist ein Plugin, MCP-Server oder Hook die Quelle — halbiere von dort aus."}, {title: "Wenn der Speicher weiter hoch ist, Belege sichern", body: "Führe /heapdump aus, um einen JavaScript-Heap-Snapshot plus eine Speicheraufschlüsselung nach ~/Desktop zu schreiben (unter Linux ohne Desktop-Ordner in dein Home-Verzeichnis). Der Befehl ist im Befehlsmenü ausgeblendet, tippe also den vollständigen Namen."}]} />

Wenn der Heap einer Sitzung 2,5 GB überschreitet, zeigt Claude Code eine kritische Warnung zur Speichernutzung. Die Lösung ist, neu zu starten und `claude --continue` auszuführen, was die Unterhaltung in einem frischen Prozess fortsetzt; außerhalb des Vollbild-Renderings gibt auch `/compact` Speicher frei. Die Warnung verschwindet, sobald die Nutzung wieder unter 2,5 GB fällt.

Die Aufschlüsselung von `/heapdump` meldet Resident Set Size, JS-Heap, Array-Buffer und nicht zugeordneten nativen Speicher. Diese Aufteilung ist der nützliche Teil: Sie zeigt, ob das Wachstum in JavaScript-Objekten oder weiter unten im nativen Code liegt. Um zu untersuchen, was Speicher am Leben hält, öffne die `.heapsnapshot`-Datei in Chrome DevTools unter **Memory → Load**.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump` schreibt `<session-id>.heapsnapshot` und `<session-id>-diagnostics.json` nach `~/Desktop`, auf Linux-Systemen ohne Desktop-Ordner ersatzweise ins Home-Verzeichnis. Hänge bei einer Speichermeldung **nur** die Datei `-diagnostics.json` an: Der `.heapsnapshot` enthält jeden String des Prozesses, einschließlich deiner kompletten Unterhaltung und Zugangsdaten, und gehört deshalb nie in ein öffentliches Issue.
</VerifyNote>

## Hänger und Freezes

Wenn Claude Code nicht mehr reagiert:

<Steps items={[{title: "Den laufenden Vorgang abbrechen", body: "Drücke Ctrl+C. Das bricht ab, was gerade läuft, ohne die Sitzung zu beenden."}, {title: "Reagiert es weiter nicht, das Terminal beenden", body: "Schließe das Terminal und starte neu. Das fühlt sich zerstörerisch an, ist es aber nicht."}, {title: "Dort weitermachen, wo du aufgehört hast", body: "Führe claude --resume im SELBEN Verzeichnis aus. Ein Neustart verliert deine Unterhaltung nicht — das Transkript überlebt den Prozess."}]} />

<Callout type="tip" items={["Die Angst, eine lange Unterhaltung zu verlieren, ist der Grund, warum Leute einen Hänger aussitzen, statt ihn zu beenden. Tu das nicht — claude --resume im selben Verzeichnis holt die Sitzung zurück."]} />

## Compaction-Thrashing

Dieser Fehler sieht alarmierend aus und ist in Wahrheit ein *Schutz*:

```
Autocompact is thrashing: the context refilled to the limit...
```

Er bedeutet, dass die automatische Kompaktierung **erfolgreich** war — und dann eine Datei oder Tool-Ausgabe sofort das gesamte Kontextfenster wieder gefüllt hat, mehrfach hintereinander. Claude Code hört auf zu wiederholen, statt API-Aufrufe in einer Schleife zu verbrennen, die nicht vorankommt.

Die Ursache ist fast immer eine einzige übergroße Sache, die komplett gelesen wird. Wähle die Lösung, die zu deiner Situation passt:

| Situation | Lösung |
|---|---|
| Eine riesige Datei ist das Problem | Claude bitten, einen Zeilenbereich oder eine einzelne Funktion statt der ganzen Datei zu lesen |
| Der Kontext enthält eine große Ausgabe, die du nicht mehr brauchst | `/compact` mit einem Fokus, der sie verwirft |
| Das große Lesen ist wirklich nötig | In einen [Subagenten](/docs/claude-code/subagents) verlagern, damit es ein separates Kontextfenster verbraucht |
| `/autocompact` zeigt bei einem Modell mit 1M-Kontext `auto (400k tokens)` | `/autocompact 1M` ausführen, um das Auto-Compact-Fenster zu erweitern, dann den Prompt erneut senden |
| Die frühere Unterhaltung spielt keine Rolle mehr | `/clear` |

<PromptCard title="Mit einem Fokus komprimieren, der den Ballast verwirft">{`/compact keep only the plan and the diff`}</PromptCard>

Die Subagenten-Option vergessen die Leute am häufigsten, und sie ist oft die beste: Ein Subagent liest die riesige Datei in *seinem* Kontext und gibt nur die Schlussfolgerung an deinen zurück. Siehe [Kontextverwaltung](/docs/claude-code/context-management) und [Subagenten](/docs/claude-code/subagents).

## Die Suche findet nichts

Wenn das Suchwerkzeug, `@file`-Erwähnungen, eigene Agenten oder eigene Skills Dateien nicht finden, von denen du weißt, dass sie existieren, kann das mitgelieferte `ripgrep`-Binary auf deinem System wahrscheinlich nicht laufen. Die Lösung: das `ripgrep` deiner Plattform installieren und Claude Code anweisen, es zu verwenden.

<Steps items={[{title: "ripgrep für deine Plattform installieren", body: "macOS: brew install ripgrep — Ubuntu/Debian: sudo apt install ripgrep — Alpine: apk add ripgrep — Arch: pacman -S ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC"}, {title: "Claude Code anweisen, das mitgelieferte Binary nicht mehr zu nutzen", body: "Setze USE_BUILTIN_RIPGREP=0 in deiner Umgebung. Ohne diesen Schritt ändert die Installation von ripgrep nichts."}, {title: "Prüfen", body: "Wiederhole die Suche oder @file-Erwähnung, die gescheitert ist. Führe /doctor aus, wenn sie weiter leer bleibt."}]} />

<PromptCard title="Die Suche unter macOS reparieren">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### Die WSL-Ausnahme

Unter WSL sind unvollständige Suchergebnisse meist **kein** kaputtes Binary. Das Lesen über die Grenze zwischen Windows- und Linux-Dateisystem kostet Festplattenleistung, sodass die Suche weniger Treffer liefert als erwartet. Die Suche funktioniert weiterhin — sie liefert nur zu wenig.

<Callout type="warning" items={["Unter WSL meldet claude doctor die Suche als OK, selbst wenn die Ergebnisse unvollständig sind. Ein grüner Check schließt das nicht aus — genau das macht es so schwer zu diagnostizieren."]} />

Drei Auswege, der beste zuerst: das Projekt ins Linux-Dateisystem (`/home/`) statt nach `/mnt/c/` verschieben; Claude Code nativ unter Windows statt über WSL ausführen; oder die Suchen einschränken, damit weniger Dateien durchsucht werden — „Suche die JWT-Validierungslogik im Paket auth-service“ schlägt „finde den Auth-Code“.

## Verzerrter Terminaltext

Zeichen, die im integrierten Terminal von VS Code, Cursor oder Devin Desktop als Kästchen, Schlieren oder falsche Glyphen erscheinen, sind ein **GPU-Renderer**-Problem, kein Schrift- oder Kodierungsproblem.

<PromptCard title="Verzerrte Glyphen in einem IDE-Terminal beheben">{`/terminal-setup`}</PromptCard>

Das setzt `terminal.integrated.gpuAcceleration` auf `"off"`. Du kannst es auch von Hand in den Editor-Einstellungen setzen und das Fenster neu laden — gleiches Ergebnis.

## Große Tabellen werden abgeschnitten

Eine Markdown-Tabelle mit mehr als 200 Zeilen wird mit ihren ersten 200 Zeilen dargestellt, gefolgt von einer Zeile `… N more rows not shown`. Das ist **nur ein Anzeigelimit** — die vollständige Tabelle steckt weiterhin in der Unterhaltung, und `/copy` kopiert jede Zeile. Bei einer Tabelle, die für ein Terminal zu groß zum Lesen ist, bitte Claude, sie in eine Datei zu schreiben.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
Das Anzeigelimit von 200 Zeilen kam mit Claude Code v2.1.208. Davor wurde jede Zeile gerendert, sodass das Fortsetzen einer Sitzung mit einer sehr großen Tabelle beim erneuten Rendern stocken konnte.
</VerifyNote>

## Einen guten Bug-Report schreiben

Wenn hier nichts passt, melde es — aber bring Belege mit. Ein Report, der nur „es ist langsam“ sagt, kommt nirgends hin; einer mit einer `/heapdump`-Aufschlüsselung und einem `--safe-mode`-Ergebnis wird behoben.

<Steps items={[{title: "/doctor und /mcp ausführen", body: "Halte fest, was der Check sagt und welche MCP-Server tatsächlich geladen sind. Die Hälfte der gemeldeten Bugs klärt sich hier."}, {title: "Festhalten, ob --safe-mode etwas ändert", body: "Dieses eine Faktum sagt den Maintainern, ob sie bei Claude Code oder bei deinen Anpassungen suchen sollen. Es ist die wertvollste Zeile deines Reports."}, {title: "Bei Ressourcenproblemen Artefakte anhängen", body: "Hänge bei Speicherproblemen nur die von /heapdump geschriebene Datei -diagnostics.json an. Halte den .heapsnapshot privat: Er enthält deine komplette Unterhaltung und alle Zugangsdaten im Speicher."}, {title: "Absenden", body: "Nutze /feedback in Claude Code, um direkt an Anthropic zu melden, oder sieh zuerst auf github.com/anthropics/claude-code nach einem bekannten Problem."}]} />

<Callout type="takeaways" items={["Führe zuerst /doctor (Alias /checkup) aus — als claude doctor von der Shell, wenn die Sitzung nicht startet. Es diagnostiziert Installation, Einstellungen, Erweiterungen und Kontextnutzung und kann Korrekturen anwenden.", "claude --safe-mode deaktiviert alle Anpassungen auf einmal. Ob das Problem es übersteht, ist das aufschlussreichste Faktum, das du sammeln kannst.", "Hoher Speicher: /compact, zwischen Aufgaben neu starten, Build-Verzeichnisse in .gitignore, dann --safe-mode, dann /heapdump als Beleg.", "Ein Hänger ist keine verlorene Unterhaltung — Ctrl+C, dann das Terminal neu starten, dann claude --resume im selben Verzeichnis.", "Autocompact-Thrashing heißt, dass ein einziges übergroßes Lesen das Fenster wieder füllt. In Teilen lesen, /compact mit Fokus nutzen oder das Lesen an einen Subagenten delegieren.", "Wenn die Suche nichts findet, kann meist das mitgelieferte ripgrep nicht laufen: das ripgrep deiner Plattform installieren UND USE_BUILTIN_RIPGREP=0 setzen. Unter WSL ist es stattdessen eine Strafe an der Dateisystemgrenze — und claude doctor meldet die Suche trotzdem als OK."]} />

<Quiz title="Teste dich selbst" questions={[{q: "Hooks feuern nicht und Einstellungen scheinen ignoriert zu werden. Was ist das aufschlussreichste, was du versuchen kannst?", options: ["Claude Code neu installieren", "claude --safe-mode ausführen und sehen, ob das Problem bleibt", "Deine CLAUDE.md löschen"], answer: 1, explain: "--safe-mode deaktiviert alle Anpassungen auf einmal. Verschwindet das Problem, verursacht eines deiner Plugins, MCP-Server oder Hooks es, und du kannst halbieren. Bleibt es, ist deine Konfiguration nicht die Ursache — was genauso nützlich zu wissen ist."}, {q: "Claude Code hängt mitten in einer Aufgabe und Ctrl+C hilft nicht. Du schließt das Terminal. Was passiert mit deiner Unterhaltung?", options: ["Sie geht verloren — deshalb sollte man Hänger aussitzen", "Sie bleibt erhalten — führe claude --resume im selben Verzeichnis aus", "Sie wird nur gespeichert, wenn du vorher /compact ausgeführt hast"], answer: 1, explain: "Ein Neustart verliert deine Unterhaltung nicht. Führe claude --resume im SELBEN Verzeichnis aus, um die Sitzung wieder aufzunehmen. Die Angst, das Transkript zu verlieren, ist genau der Grund, warum Leute Hänger unnötig aussitzen."}, {q: "Du siehst 'Autocompact is thrashing: the context refilled to the limit...'. Was ist tatsächlich passiert?", options: ["Die Kompaktierung ist fehlgeschlagen und der Kontext ist beschädigt", "Die Kompaktierung war erfolgreich, aber eine Datei oder Tool-Ausgabe hat das Fenster sofort mehrfach hintereinander wieder gefüllt", "Dein Tarif hat keine Tokens mehr"], answer: 1, explain: "Die Kompaktierung war erfolgreich — dann hat etwas Übergroßes den Kontext wiederholt aufgefüllt. Claude Code hört auf zu wiederholen, um keine API-Aufrufe in einer Schleife ohne Fortschritt zu verbrennen. Behebe das übergroße Lesen: in Teilen lesen, /compact mit Fokus nutzen oder in einen Subagenten verlagern."}, {q: "Du hast ripgrep mit brew installiert, weil @file-Erwähnungen nichts fanden, aber die Suche ist weiter kaputt. Was hast du übersehen?", options: ["Du musst deinen Rechner neu starten", "Du musst zusätzlich USE_BUILTIN_RIPGREP=0 setzen, damit Claude Code dein Binary statt des mitgelieferten verwendet", "brew installiert die falsche Version — nimm apt"], answer: 1, explain: "Die Installation von ripgrep allein ändert nichts. Du musst USE_BUILTIN_RIPGREP=0 in deiner Umgebung setzen, damit Claude Code das Binary deiner Plattform statt des mitgelieferten verwendet, das nicht laufen konnte."}, {q: "Unter WSL liefert die Suche weniger Treffer als erwartet, aber claude doctor meldet die Suche als OK. Was ist los?", options: ["doctor lügt — das ripgrep-Binary ist kaputt", "Das Lesen über die Grenze zwischen Windows- und Linux-Dateisystem kostet Festplattenleistung, sodass die Suche zu wenig liefert, obwohl sie funktioniert", "Dein Projekt ist zu groß zum Indizieren"], answer: 1, explain: "Unter WSL führen Lesestrafen über Dateisystemgrenzen dazu, dass die Suche weniger Ergebnisse liefert als auf einem nativen Dateisystem. Sie funktioniert weiterhin, deshalb meldet doctor die Suche als OK — was sie so schwer erkennbar macht. Verschiebe das Projekt nach /home/, führe es nativ unter Windows aus oder formuliere engere Suchen."}]} />

## Weiter

- [Die claude-CLI: Flags, die Ergebnisse verändern](/docs/claude-code/cli-flags) — wie sich `--safe-mode`, `--bare` und `--restricted` unterscheiden und welches was isoliert
- [Warum hat Claude das getan?](/docs/contribute/troubleshooting) — Fehlersuche beim Verhalten des *Modells* statt des Werkzeugs
- [Kontextverwaltung](/docs/claude-code/context-management) — `/compact` gegenüber `/clear` und wie du Sitzungen schlank hältst
- [Fehler & Rate Limits](/docs/api/errors-and-rate-limits) — `429`, `529` und Retry-Strategie bei der API
- [MCP-Token-Kosten](/docs/claude-code/mcp-token-cost) — wenn ein verbundener Server unbemerkt das Problem ist
