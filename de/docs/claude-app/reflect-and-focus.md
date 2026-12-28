# Reflect & Focus

> Source: https://derob98.github.io/ailmanac/de/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

Claudes Monatsrückblick, Pausenerinnerungen und Ruhezeiten — was sie anzeigen, wie sie vom Gedächtnis abhängen und welchen Datenschutz-Kompromiss man kennen sollte.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
Der Monatsrückblick ist allgemein verfügbar, Pausenerinnerungen und Ruhezeiten sind jedoch noch in der Beta, und das Layout der Einstellungen ändert sich. Genaue Pfade, Plan-Verfügbarkeit und die Inhalte des Rückblicks können sich ändern — prüfe die Einstellungen und das Hilfecenter auf das aktuelle Verhalten.
</VerifyNote>

<Callout type="objectives" items={["Verstehen, was Claude Reflect im Monatsrückblick zeigt — und was nicht", "Sehen, warum es von eingeschaltetem Gedächtnis abhängt", "Pausenerinnerungen und Ruhezeiten unter Settings → Wellbeing einrichten", "Den echten Datenschutz-Kompromiss abwägen, bevor du es einschaltest", "Wissen, wie man Nutzungseinblicke liest, ohne sich davon antreiben zu lassen"]} />

Am **9. Juli 2026** hat Claude zwei unauffällig persönliche Funktionen in der Beta ergänzt: **Reflect** (ein Monatsrückblick darauf, wie du Claude nutzt) sowie **Pausenerinnerungen und Ruhezeiten**. Der Rückblick wurde am **24. November 2026** allgemein verfügbar und kam zugleich in die iPhone- und Android-Apps. Sie sind klein, aber es lohnt sich, sie zu verstehen, denn sie setzen auf deinem **Gedächtnis** auf und bestimmen mit, wie viel deiner Nutzung Claude analysiert.

## Was Reflect dir zeigt

Reflect findest du unter **Settings → Wellbeing → Reflect** (wähle „View“); im älteren Einstellungs-Layout heißt es **Settings → Reflect**. Einmal im Monat zeigt es:

- die **Themen, mit denen du Zeit verbracht hast**,
- deinen **aktivsten Tag und deine Spitzenstunde** und
- **Beobachtungen dazu, wie du** mit Claude **arbeitest**.

Es ist in den Plänen **Free, Pro, Max und Ultra** verfügbar — nicht Team oder Enterprise — im **Web, in Claude Desktop und in den iOS- und Android-Apps**. Es wird schrittweise ausgerollt, daher sehen es noch nicht alle Konten.

Nicht alles zählt: Arbeit, die nur auf deinem eigenen Computer läuft, etwa lokale Claude-Code-Sitzungen, ist nicht enthalten — ebenso wenig Inkognito-Chats oder Unterhaltungen, die eine Gesundheitsintegration genutzt haben.

<Callout type="warning">
Reflect **setzt voraus, dass das [Gedächtnis](/docs/claude-app/memory) aktiviert ist.** Das ist die entscheidende Abhängigkeit: Der Rückblick wird aus dem erzeugt, was Claude über deine Unterhaltungen behält. Kein Gedächtnis, kein Rückblick — und wer das Gedächtnis dafür einschaltet, sorgt dafür, dass Claude auch Fakten über dich von Chat zu Chat mitnimmt. Entscheide zuerst über den Gedächtnis-Kompromiss; der Rückblick folgt daraus.
</Callout>

## Pausenerinnerungen und Ruhezeiten

Unabhängig davon kannst du unter **Settings → Wellbeing** (im älteren Layout **Settings → Time and focus**) **optionale Pausenerinnerungen** und **Ruhezeiten** einrichten, um deine eigenen Arbeitsmuster zu steuern. Sie sind **in der Beta bei Free, Pro, Max und Ultra**. Du stellst sie im Web oder in Claude Desktop ein, sie gelten für Web, Desktop und Mobilgeräte.

- Eine **Pausenerinnerung** meldet sich, sobald du die von dir gewählte tägliche Zeit erreicht hast; du kannst sie stoppen, zurückstellen oder schließen.
- **Ruhezeiten** umfassen die Tage und Start-/Endzeiten, die du wählst. Öffnest du Claude in diesem Zeitfenster, erscheint eine Erinnerung, dass du diese Zeit freigehalten hast, und du kannst „Continue“ wählen.

Beides ist keine harte Sperre und unabhängig von den Nutzungslimits deines Plans. Den Rückblick auszuschalten löscht sie nicht.

<Steps items={[{title: "Gedächtnis einschalten (wenn du Reflect willst)", body: "Reflect wird aus dem Gedächtnis erzeugt, schalte es also zuerst ein — oder verzichte ganz auf Reflect und nutze nur Pausenerinnerungen und Ruhezeiten."}, {title: "Settings → Wellbeing → Reflect öffnen", body: "Öffne im Web, in Claude Desktop oder in den Mobil-Apps deinen Monatsrückblick (im älteren Layout Settings → Reflect)."}, {title: "Den ersten Rückblick kritisch lesen", body: "Behandle Themen, Spitzenstunde und „Beobachtungen“ als Spiegel, nicht als Punktetafel."}, {title: "Pausenerinnerungen und Ruhezeiten festlegen", body: "Lege unter Settings → Wellbeing Pausenerinnerungen und Ruhezeiten fest, die dazu passen, wie du wirklich arbeiten willst."}]} />

## Der Kompromiss, den man beim Namen nennen sollte

Funktionen für Nutzungseinblicke sind nützlich und zugleich von Design her **auf Engagement ausgerichtet**: Ein Rückblick, der deinen „aktivsten Tag“ feiert, ist ein Spiegel, kann aber auch ein Anstoß sein, wiederzukommen. Die Berichterstattung zum Start von Reflect beschrieb es als *unauffälliges* Ermuntern zu mehr KI-Nutzung. Das ist kein Grund, es zu meiden — es ist ein Grund, es bewusst zu lesen.

<Callout type="tip">
Ein gesunder Umgang mit Reflect: die *Themen* überfliegen, um zu merken, wohin deine Aufmerksamkeit tatsächlich ging, die Serien-und-Spitzen-Darstellung ignorieren und die Ruhezeiten — nicht einen Rückblick — entscheiden lassen, wann du aufhörst. Der Wert liegt im Einblick; die Gamification ist optional.
</Callout>

## Wie das mit anderen Gedächtnisfunktionen zusammenhängt

Verwechsle nicht die verschiedenen Dinge, die Claude als „gedächtnisnah“ bezeichnet:

| Funktion | Was sie tut | Gedächtnis nötig? |
|---|---|---|
| [Gedächtnis](/docs/claude-app/memory) | Trägt Fakten über dich von Chat zu Chat | — (es *ist* das Gedächtnis) |
| **Reflect** | Monatsrückblick zu Themen, Spitzenzeit und Arbeitsbeobachtungen | **Ja** |
| **Pausenerinnerungen & Ruhezeiten** | Optionale Hinweise, eingestellt unter Settings → Wellbeing | Nein |
| [Projekte](/docs/claude-app/projects) | Abgegrenzter Kontext für ein Arbeitsvorhaben | Nein |

<Quiz title="Teste dich selbst" questions={[{q: "Warum setzt Claude Reflect ein aktiviertes Gedächtnis voraus?", options: ["Das Gedächtnis macht die App schneller", "Der Rückblick wird aus dem erzeugt, was Claude über deine Unterhaltungen behält", "Es ist eine willkürliche Einschränkung"], answer: 1, explain: "Reflect fasst Themen, Spitzenzeiten und Arbeitsmuster zusammen — alles aus dem Gedächtnis gewonnen. Bei ausgeschaltetem Gedächtnis gibt es nichts zu analysieren."}, {q: "Welche Funktion hängt NICHT davon ab, dass das Gedächtnis eingeschaltet ist?", options: ["Der Monatsrückblick von Reflect", "Pausenerinnerungen und Ruhezeiten", "Beide hängen vom Gedächtnis ab"], answer: 1, explain: "Pausenerinnerungen und Ruhezeiten sind einfache Opt-in-Hinweise; nur der Rückblick von Reflect wird aus dem Gedächtnis erzeugt."}, {q: "Wie liest man einen Reflect-Rückblick besonnen?", options: ["Den „aktivsten Tag“ als Ziel behandeln, das es zu übertreffen gilt", "Die Themen als Spiegel der eigenen Aufmerksamkeit nutzen und die Serien-Darstellung ignorieren", "Alle Einblicke ausschalten"], answer: 1, explain: "Die Themenaufschlüsselung ist wirklich aufschlussreich; die Darstellung mit Spitzen und Serien ist auf Engagement ausgerichtet. Nimm den Einblick mit, lass die Gamification weg."}]} />

<Callout type="takeaways" items={["Reflect (Settings → Wellbeing → Reflect) liefert einen Monatsrückblick zu Themen, aktivstem Tag, Spitzenstunde und Arbeitsbeobachtungen — allgemein verfügbar bei Free, Pro, Max und Ultra im Web, in Desktop und mobil.", "Es setzt aktiviertes Gedächtnis voraus, weil der Rückblick aus dem gebaut wird, was Claude über dich behält.", "Pausenerinnerungen und Ruhezeiten (noch Beta) sind davon getrennt und brauchen kein Gedächtnis.", "Nutzungsrückblicke sind vom Design her auf Engagement ausgerichtet — lies die Themen als Spiegel und lass Ruhezeiten, nicht Serien, deine Pausen bestimmen."]} />

## Quellen & weiterführende Links

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — wo der Rückblick liegt, Plan-Verfügbarkeit und was er zeigt.
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — die Wellbeing-Einstellungen Schritt für Schritt.
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — der Eintrag zur allgemeinen Verfügbarkeit vom 24. November 2026.
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — der Beta-Start am 9. Juli 2026.
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — die Berichterstattung, die Reflects Engagement-Aspekt eingeordnet hat.
- Verwandt auf AILmanac: [Memory Across Chats](/docs/claude-app/memory), [Projects](/docs/claude-app/projects) und [Privacy](/docs/foundations/privacy).


## Weiter

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)
