# Einstellungen und Migrationen im Blick

> Source: https://derob98.github.io/ailmanac/de/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

Eingestellte Modelle, umbenannte Flags und Breaking Changes mit Migrationshinweisen.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
Zeitpläne für Deprecations und Migrationsdetails stammen von Anthropic und ändern sich. Prüfe Daten und Nachfolger daher immer in der offiziellen Dokumentation, bevor du migrierst.
</VerifyNote>

Modelle werden eingestellt, Parameter umbenannt, Verhalten ändert sich. Diese Seite verfolgt **Breaking Changes**, damit dich Upgrades nicht überraschen. Wenn du auf der API aufbaust, wirf hin und wieder einen Blick darauf.

## Warum das wichtig ist

Eine fest eingetragene Modell-ID wird irgendwann **deprecated** und dann **entfernt**. Code, der sie hartkodiert, bricht. Ein wenig Hygiene erspart dir Überraschungen um 2 Uhr nachts.

## Überlebensregeln

- **Lies Modell-IDs aus der Konfiguration**, streue nie Literale im Code — dann ist eine Migration eine Ein-Zeilen-Änderung.
- **Beobachte Ankündigungen** für Deprecation-Termine und empfohlene Nachfolger.
- **Führe deine [Evals](/docs/foundations/evals) erneut aus**, wenn du das Modell wechselst — das Verhalten kann sich auch bei einem „neueren, besseren" Modell verschieben.
- **Teste vor der Frist**, nicht nach der Entfernung.

## Typische Arten von Änderungen

| Änderung | Beispiel | Was zu tun ist |
|---|---|---|
| Modell eingestellt | Eine ältere Modell-ID funktioniert nicht mehr | Auf den empfohlenen Nachfolger wechseln; Evals wiederholen |
| Parameter abgelöst | Ein Reasoning-/Budget-Regler wird durch `effort` ersetzt | Aufrufe anpassen; siehe [Thinking & Effort](/docs/api/thinking-and-effort) |
| Standardwechsel | Ein neues Standardmodell bzw. -verhalten | Bewusst festlegen; prüfen, ob die Prompts noch funktionieren |
| Endpoint-/SDK-Update | Neue SDK-Hauptversion | Migrationsleitfaden lesen; gezielt aktualisieren |

## Aktuell im Blick

Der maßgebliche Zeitplan steht auf der [offiziellen Seite zu Modell-Deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) — bestätige dort die Daten, bevor du migrierst. Anthropic kündigt die Einstellung eines öffentlich veröffentlichten Modells mindestens 60 Tage im Voraus an.

### Deprecated-Modelle

Für zwei öffentlich veröffentlichte Claude-Modelle stehen Einstellungstermine fest (geprüft am 30. November 2026):

| Modell-ID | Deprecated | Eingestellt | Von Anthropic empfohlener Nachfolger |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 30. September 2026 | **30. November 2026** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 23. November 2026 | **22. Januar 2027** | `claude-opus-5-5` |

Zwei leicht zu übersehende Details:

- **Auch die Kurznamen verschwinden.** Laut Anthropics Mitteilungen schließt jede Einstellung die datumslose ID desselben Modells ein; `claude-sonnet-4-5` und `claude-opus-4-5` sind also kein Ausweg.
- **Das Datum von Sonnet 4.5 ist der 30. November 2026 selbst.** Als diese Seite an jenem Tag geprüft wurde, stand in der Statustabelle noch *Deprecated*. Behandle jeden verbliebenen Pin als kaputt, statt auf die Änderung des Labels zu warten. Diese Daten gelten für die von Anthropic betriebenen Plattformen; [von Partnern betriebene Plattformen legen eigene fest](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview).

Keiner der beiden Wechsel ist ein reiner ID-Austausch: Die Nachfolger lehnen mehrere Dinge ab, die die 4.5-Modelle akzeptierten. Folge den offiziellen Leitfäden für [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) und [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45).

Ebenfalls deprecated: das nur auf Einladung verfügbare `claude-mythos-preview` (deprecated am 9. Juni 2026, Einstellungstermin noch nicht angekündigt) — wechsle zum aktuellen verifizierungspflichtigen Modell, das seit dem 9. November 2026 `claude-mythos-5-2` ist. (`claude-mythos-5` und `claude-mythos-5-1` sind beide noch Active, haben aber jeweils einen eigenen Migrationsleitfaden, der weiter die Kette hinaufzeigt; doppelt zu migrieren wäre also vergebliche Arbeit.)

### Neu abgelöst: Fable 5.1 und Mythos 5.1

**Am 9. November 2026 erschienen `claude-fable-5-2` und `claude-mythos-5-2`**, und die beiden offiziellen Seiten beschreiben ihre Vorgänger nun unterschiedlich. Die [Modellübersicht](https://platform.claude.com/docs/en/models/overview) führt `claude-fable-5-1` unter **„Legacy models (still available)"**; die [Statustabelle](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) führt es weiter als **Active**, ohne angekündigte Deprecation und mit einer Einstellungsuntergrenze von frühestens 1. September 2027. Beide Lesarten passen zu Anthropics eigenem Vokabular — *Legacy* heißt „erhält keine Updates mehr und könnte künftig deprecated werden", eine Stufe vor *Deprecated* —, aber die Seiten sagen nicht dasselbe. Zitiere also die Statustabelle, wenn ein Datum zählt.

Ungewöhnlicherweise spricht auch kein Kostenargument fürs Abwarten: **Fable 5.2 ist günstiger als Fable 5.1** (8 $/40 $ gegenüber 10 $/50 $) — das erste Mal bei einem Claude-Flaggschiff-Zwischenrelease. Es ist auch kein reiner ID-Austausch: Die Prüfung des Thinking-Block-Präfixes, die unter Fable 5.1 nur bei ab dem 31. August 2026 angelegten Konten einen Fehler auslöste, gibt jetzt auf **jedem Konto ein 400** zurück. Ein Harness, das den Gesprächsverlauf bearbeitet, kann heute sauber laufen und unmittelbar nach dem Wechsel scheitern. Alle vier Breaking Changes und die Migrationsreihenfolge findest du in [Claude Fable 5.2: Der Migrations-Leitfaden](/docs/models/fable-5-2-field-guide).

`claude-haiku-4-5-20251001` ist die nächste ID, die du beobachten solltest, und das einzige Modell, das noch **Active** ist, obwohl sein frühestmöglicher Einstellungstermin **verstrichen** ist: Diese Untergrenze war der **15. Oktober 2026**. Haiku 4.5 steht in der Modellübersicht außerdem unter den **Legacy-Modellen**, mit direktem Nachfolger `claude-haiku-5-5` (veröffentlicht am 7. Oktober 2026). Am 30. November 2026 führt die offizielle Statustabelle es weiterhin als **Active** ohne angekündigte Deprecation; die beiden Lesarten widersprechen sich also nicht: „Legacy" bedeutet in Anthropics Lebenszyklus-Vokabular *erhält keine Updates mehr und kann künftig deprecated werden*, eine Stufe vor „deprecated". Wenn ein „nicht früher als"-Datum erreicht ist, ist das ein Signal zum Planen, kein Ausfall — Anthropic sagt mindestens 60 Tage Vorlauf zu, und diese Frist beginnt mit der Ankündigung, nicht mit dem Verstreichen der Untergrenze. Die beiden 4.5-Modelle sind die Praxisbeispiele: Die Untergrenze von Sonnet 4.5 war der 29. September 2026, die Ankündigung kam am 30. September, die Einstellung folgte zwei Monate später; bei Opus 4.5 kam die Ankündigung am 23. November, einen Tag *vor* der Untergrenze vom 24. November, und die Einstellung 60 Tage nach der Ankündigung. Wenn du diese ID festgelegt hast, lohnt es sich jetzt, die Migration einzuplanen statt nur zu beobachten — und es ist kein reiner ID-Austausch: Siehe [Claude Haiku 5.5: Die 100K-Preisklippe](/docs/models/haiku-5-5-the-100k-price-cliff) für die fünf Änderungen, die 400 zurückgeben, und die sechs, die 200 zurückgeben. Bestätige alles anhand der [offiziellen Modell-Statustabelle](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status), bevor du migrierst.

### Kürzlich eingestellt

- `claude-opus-4-1-20250805` (Opus 4.1) wurde am **5. August 2026 eingestellt** — wechsle zu `claude-opus-4-8` (oder direkt zu `claude-opus-5`).
- `claude-opus-4-20250514` (Opus 4) und `claude-sonnet-4-20250514` (Sonnet 4) wurden am **15. Juni 2026 eingestellt** — Anthropics genannte Nachfolger sind jetzt `claude-opus-4-8` bzw. `claude-sonnet-5-5`. Die Nachfolger-Spalte auf der offiziellen Seite wird mit jedem neuen Modell aktualisiert; lies sie also neu, statt dich auf einen vor Monaten notierten Nachfolger zu verlassen.

Aufrufe mit einer eingestellten ID liefern jetzt einen API-Fehler. Wenn dein Code noch eine davon festlegt, ist das das Erste, was du beheben solltest.

### Parameter-Deprecations

Die Sampling-Parameter `temperature`, `top_p` und `top_k` laufen aus, und **es gelten jetzt zwei verschiedene Regeln, je nachdem, welche API-Version du sendest.**

- **Unter `anthropic-version: 2023-06-01`** (was jedes SDK-Major vor dem 21. Oktober 2026 sendet): Bei **Modellen der Generation Claude 4.7 und später** — Opus 4.7, Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, Sonnet 5.5, Haiku 5.5, Fable 5, Fable 5.1, Fable 5.2, Mythos 5, Mythos 5.1, Mythos 5.2 — **und bei Claude Mythos Preview** liefert das Setzen eines dieser Parameter auf einen **Nicht-Standardwert** einen **400-Fehler**. Standardwerte werden akzeptiert, und ältere Modelle akzeptieren weiterhin Nicht-Standardwerte. Achte auf die Versionsnummern statt auf die Namen: **Haiku 5.5 lehnt** Nicht-Standard-Sampling-Werte **ab**, das ältere **Haiku 4.5 akzeptiert sie noch**, ebenso Opus 4.6 und Sonnet 4.6.
- **Unter `anthropic-version: 2026-10-21`**: Die drei Parameter sind **entfernt**. Sie zu senden liefert **bei jedem Modell ein 400, selbst beim Standardwert des Parameters**. Die neuesten SDK-Majors und die `ant`-CLI haben sie aus ihren Request-Typen und Flags entfernt.

In beiden Fällen ist die Lösung dieselbe: Lass alle drei weg und steuere das Verhalten stattdessen über [Prompting](/docs/prompting/prompting-claude) und [Thinking & Effort](/docs/api/thinking-and-effort). Der einzige Fall ohne Ersatz ist eine *bewusst gesenkte* Temperature bei einem älteren Modell, das sie noch berücksichtigt — Anthropics dokumentierte Optionen sind dort, den Parameter nicht mehr zu senden oder diese Anfrage auf `2023-06-01` zu belassen. Die vollständige Aufschlüsselung, welche Version du nutzt und was sich sonst noch ändert: [API-Version 2026-10-21](/docs/api/api-version-2026-10-21).

Gleiche deine Modell-IDs immer mit der Tabelle [Aktuelle Modelle & Preise](/docs/whats-new/models-and-pricing) ab; wenn du eine ältere ID nutzt, plane eine Migration.

## Weiter

- [Fehler, Rate Limits & Zuverlässigkeit](/docs/api/errors-and-rate-limits)
- [Aktuelle Modelle & Preise](/docs/whats-new/models-and-pricing)
- [KI-Qualität bewerten (Evals)](/docs/foundations/evals)
