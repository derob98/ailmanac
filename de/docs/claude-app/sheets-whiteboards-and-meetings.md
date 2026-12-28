# Claude Sheets, Whiteboards & Meetings

> Source: https://derob98.github.io/ailmanac/de/docs/claude-app/sheets-whiteboards-and-meetings · AILmanac (CC BY 4.0) · last verified 2026-11-12

Am 10. November 2026 bekam Claude eine Tabellenkalkulation, ein Whiteboard, einen Meeting-Teilnehmer und benannte Dashboards in Claude Data um. Die Presse berichtete, was sie sind; diese Seite behandelt, was sie nicht können — die Obergrenze von 100.000 Zellen, den Satz von 144 Funktionen, die fehlenden Pivot-Tabellen und Suchen-und-Ersetzen, die HIPAA/ZDR-Lücke, die regulierte Teams ausschließt, und das eine Verhalten, durch das Claude deinen Anruf stillschweigend verlässt.

<LevelBadge level="beginner" />

# Claude Sheets, Whiteboards & Meetings

Am **10. November 2026** war Claude nicht mehr nur ein Chatfenster, das Arbeitsdateien *erzeugt*, sondern ein Ort, an dem die Arbeitsdatei lebt. Vier Dinge kamen gleichzeitig:

- **Claude Sheets** — eine echte Tabellenkalkulation in Claude, in der Beta.
- **Claude Whiteboards** — ein gemeinsames visuelles Board, in der Beta.
- **Claude Meetings** — Claude als namentlich genannter Teilnehmer an einem Google-Meet-Anruf.
- **Claude Data** — die Dashboards-Beta, umbenannt und allgemein verfügbar.

Jedes Medium berichtete innerhalb von Stunden, was diese Dinge *sind*. Fast niemand schrieb auf, was sie **nicht** sind — und in dieser Lückenliste stecken alle echten Entscheidungen, denn sie bestimmt, ob du einen Workflow nach Claude verlagern kannst oder in Excel behalten musst.

<Callout type="objectives" items={[
  "Die genauen harten Grenzen von Claude Sheets: 100.000 Zellen, 144 Funktionen und die elf Funktionen, die in der Beta fehlen",
  "Warum Sheets und Claude Data gegensätzliche Datenmodelle haben — und welches du tatsächlich willst",
  "Die Compliance-Lücke, die HIPAA-fähige Organisationen, CMEK-Kunden und Organisationen mit Zero Data Retention ausschließt",
  "Der Enterprise-Standard, der all das für deine Nutzer unsichtbar macht, bis ein Owner einen Schalter umlegt",
  "Was die Wiederherstellung des Versionsverlaufs mit einem geteilten Sheet destruktiv anrichtet",
  "Die Bedingung, unter der Claude dein Meeting mitten im Anruf von selbst verlässt",
  "„Interaktive Connectors“ vs. die Connectors, die du schon hast — ein anderer Mechanismus, keine größere Liste",
]} />

<VerifyNote lastVerified="2026-11-12" source="https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets">
Sheets, Whiteboards und Meetings sind zum Datum dieser Seite alle **in der Beta**, und die Funktionslisten ändern sich wöchentlich — einige der „nicht unterstützten“ Punkte unten sind von der Sorte, die in einem Monat erscheint. Die Zahlen stammen aus den Help-Center-Artikeln von Anthropic zu [Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) und [Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) sowie aus der Launch-Ankündigung, alle gelesen am 12.11.2026. **Ein aktueller Quellenkonflikt:** Anthropics eigener Launch-Artikel führt Claude Meetings als „coming soon“, während der TechCrunch-Beitrag vom selben Tag berichtet, es starte in der Beta für Team und Enterprise. Behandle die Verfügbarkeit von Meetings als ungeklärt und prüfe das Help Center, bevor du darauf planst.
</VerifyNote>

## Die Tarifmatrix

| Oberfläche | Status | Tarife | Enterprise-Standard |
| --- | --- | --- | --- |
| **Claude Sheets** | Beta | Pro, Max, Ultra, Team, Enterprise | **Aus**, bis ein Owner es aktiviert |
| **Claude Whiteboards** | Beta | Pro, Max, Ultra, Team, Enterprise | **Aus**, bis ein Owner es aktiviert |
| **Claude Data** | **GA** (war Dashboards-Beta) | Alle kostenpflichtigen Tarife | Standardmäßig an ab dem **19. November 2026** |
| **Claude Meetings** | Beta / angekündigt — siehe Hinweis oben | Team, Enterprise | Admin-gesteuert |

Zwei Dinge, die Leute überraschen:

**Kostenlose Tarife bekommen nichts davon.** Sheets und Whiteboards beginnen bei Pro. Das ist eine schärfere Linie als die vom 8. Oktober, als Docs, Slides und Design die Beta *verließen* und in jedem Tarif einschließlich Free verfügbar wurden.

**Auf Enterprise sind sie aus, bis jemand sie einschaltet.** Team-Tarife haben Sheets und Whiteboards standardmäßig aktiviert; Enterprise nicht. Wenn du als Enterprise-Nutzer die Launch-Berichte liest und in deinem Artifacts-Tab keine Sheets-Kachel siehst, ist nichts kaputt — ein Owner muss es in den Organisationseinstellungen aktivieren. Whiteboards ist außerdem in Claude for Teachers **gar nicht verfügbar**.

## Claude Sheets: die wahre Form

Was Sheets von „Claude erzeugt dir eine .xlsx“ unterscheidet: **Claude bearbeitet Zellen im selben Sheet, in dem du bist**, und skizziert jede Änderung, während er sie vornimmt; das Sheet ist ein teilbares Artifact, das dein Team öffnen und gemeinsam bearbeiten kann. Es ist eine Live-Oberfläche, kein Download.

Du erreichst es auf zwei Wegen: in einem beliebigen Chat bitten („Baue mir einen Kampagnen-Tracker“) oder den **Artifacts-Tab** öffnen und die Sheets-Kachel wählen — entweder mit Beschreibung dessen, was du willst, oder leer startend.

### Was in der Beta enthalten ist

- **144 Funktionen.** Nicht „Excels Funktionsbibliothek“. Hundertvierundvierzig.
- Selbst geschriebene Formeln und direktes Bearbeiten von Zellen — das ist eine Tabellenkalkulation, kein Prompt-Feld.
- **Bedingte Formatierung**, Dropdowns, Kontrollkästchen.
- Diagramme: Balken, Linien, Kreis und weitere Typen.
- Mehrere Tabs.
- **Zellkommentare** und gleichzeitiges Bearbeiten durch mehrere Nutzer.
- **Import** aus CSV, Google Sheets und Excel. **Export** als .xlsx oder CSV, oder „Senden an“ eine Partner-App.
- Versionsverlauf mit Wiederherstellung.

### Die harte Obergrenze

**Ein Sheet fasst bis zu 100.000 Zellen.**

Diese Zahl verdient einen Moment, denn Tabellenmenschen lesen „100.000“ als „reicht“, und oft tut es das nicht. 100.000 Zellen sind eine **Tabelle mit 20 Spalten und 5.000 Zeilen**. Ein Jahr täglicher Daten über 20 Kennzahlen sind 7.300 Zellen — bequem. Ein Monat pro-Transaktion-Exporte eines mittelgroßen Shops nicht. Und die Grenze gilt für *Zellen*, also zählen auch scheinbar leere Spalten, die du durchgehend formatiert hast.

Bevor du einen Workflow verlagerst, rechne: Spalten × Zeilen, pro Tab, summiert.

### Was nicht unterstützt wird

Diese Liste ist das eigentliche Entscheidungskriterium, deshalb hier vollständig. In der Beta fehlen:

| Kategorie | Nicht verfügbar |
| --- | --- |
| **Datenbearbeitung** | Pivot-Tabellen, **Suchen und Ersetzen**, Sortierung nach mehreren Spalten, Filteransichten, Dropdowns mit Mehrfachauswahl |
| **Governance** | Geschützte Bereiche |
| **Export** | PDF-Export |
| **Excel-Profifunktionen** | Makros, VBA, Power Query, DAX, Drucklayout |
| **Datenaktualität** | **Sheets können keine Live-Daten aus verbundenen Apps ziehen** |
| **Mobil** | Nur einfacher **Nur-Lese**-Zugriff |

Drei davon verdienen besondere Erwähnung.

**Kein Suchen und Ersetzen.** Das ist keine fortgeschrittene Funktion, es ist `Strg+H`. Ihr Fehlen sagt ehrlich, wo die Beta steht: Das ist eine Tabelle, die du mit Claude aufbaust und durchdenkst, keine, in der du massenhaft mechanische Eingriffe vornimmst. Die vorgesehene Antwort lautet, *Claude zu bitten*, die Änderung vorzunehmen — das funktioniert und ist langsamer und weniger deterministisch als der Tastendruck.

**Keine geschützten Bereiche.** Zusammen mit Mehrbenutzer-Bearbeitung und einem Agenten, der Zellen schreibt, hast du ein geteiltes Dokument, in dem nichts sperrbar ist. Für einen Planungs-Tracker ist das in Ordnung. Für ein Sheet, das eine Entscheidung speist, gehe davon aus, dass sich jede Zelle ändern kann.

**Keine Live-Daten aus verbundenen Apps.** Siehe nächster Abschnitt — das ist die wichtigste Architekturtatsache zu Sheets.

<Callout type="warning" items={[
  "Die Wiederherstellung des Versionsverlaufs ist destruktiv. Wer eine frühere Version eines Sheets wiederherstellt, entfernt auch jede Änderung, die danach gemacht wurde — einschließlich der deiner Mitarbeitenden. In einem Sheet, das mehrere Personen live bearbeiten, ist „ich rolle kurz zurück“ eine Gruppenaktion, kein persönliches Rückgängigmachen.",
]} />

## Sheets und Claude Data haben gegensätzliche Datenmodelle

Die beiden erschienen am selben Tag und lassen sich leicht verwechseln. Sie beruhen auf gegensätzlichen Annahmen, und die falsche zu wählen ist der teuerste Fehler, der hier möglich ist.

| | **Claude Sheets** | **Claude Data** |
| --- | --- | --- |
| Wo die Zahlen leben | **Im Sheet.** Getippt, importiert oder von Claude geschrieben | **In deinem Warehouse oder CRM.** Claude fragt sie ab |
| Aktualität | Ein **Schnappschuss**. Kann keine Live-Daten aus verbundenen Apps ziehen | **Live**, mit Caching und konfigurierbarer Aktualisierungsrate |
| Wem man vertrauen kann | Wer im Raum war | Deinem Datenteam, über **zertifizierte Abfragedefinitionen** |
| Bearbeitungsmodell | Jeder bearbeitet jede Zelle | Abfragedefiniert; Betrachter lassen sich auf bestimmte Abfragen beschränken |
| Gut für | Tracker, Budgets, Pläne, einmalige Analysen, Scratch-Modelle | Reporting, Kennzahlen, auf die sich alle einigen müssen, Data Storytelling |

Verräterisch ist die Funktion **zertifizierte Abfragen** in Claude Data: Dein Datenteam kann die Abfragen zertifizieren, die alle verwenden sollen, gerade damit zwei Dashboards nicht bei derselben Zahl voneinander abweichen. Das ist ein Governance-Mechanismus. Sheets hat bewusst kein Gegenstück — es ist ein Dokument, und Dokumente driften.

Also: Muss die Zahl morgen und für alle dieselbe Zahl sein, gehört sie in **Claude Data**. Wenn du etwas herausfindest, gehört es in **Sheets**. Unsere Seite [Claude Dashboards & Claude Motion](/docs/claude-app/dashboards-and-motion) behandelt die Warehouse-Seite ausführlich — beachte, dass der Name „Dashboards“ dort jetzt **Claude Data** lautet und die dort beschriebenen Tarifbeschränkungen der Beta mit GA aufgehoben wurden.

## Die Compliance-Lücke

Für Sheets gibt Anthropic an, dass **HIPAA, CMEK und ZDR noch nicht unterstützt werden** — eine Beta-Einschränkung. Whiteboards hat die entsprechende Beschränkung: nicht verfügbar für HIPAA-fähige Organisationen und nicht von Zero-Data-Retention-Konfigurationen abgedeckt.

Lies das nüchtern. Die Organisationen mit den meisten tabellenförmigen Schmerzen — Krankenhäuser, Praxen, Versicherer, alle unter einem BAA — und die sicherheitsbewussten Unternehmen, die Zero Data Retention ausgehandelt haben, sind genau die, die diese beiden Oberflächen **noch nicht nutzen können**. Ist deine Organisation HIPAA-fähig oder auf ZDR, erscheint die Kachel womöglich nicht, und wenn doch, läge die Nutzung außerhalb der Vereinbarung, unter der du zu arbeiten glaubst. Kläre das mit der Person, die diesen Vertrag verantwortet, bevor du echte Daten einträgst.

## Claude Whiteboards: eine Denkfläche, bewusst abgeschottet

Ein Whiteboard ist ein Artifact, an dem du, deine Teamkollegen und Claude gemeinsam arbeiten. Du **diktierst einen Brain-Dump** ins Mikrofon, tippst oder skizzierst — und Claude gruppiert verwandte Ideen, ordnet die Schritte, verbindet die Abhängigkeiten und zeichnet es als Formen und Pfeile. Diktat unterstützt **25 Sprachen**, darunter Englisch, Französisch, Deutsch, Spanisch, Chinesisch, Japanisch und Koreanisch.

Hat sich die Struktur gesetzt, macht Claude aus dem Board ein Dokument oder ein Deck.

<Steps
  items={[
    {title: "Starten", body: "Bitte in einem beliebigen Chat („starte ein Whiteboard, um unseren Produktlaunch zu planen“) oder öffne den Artifacts-Tab und wähle die Whiteboards-Kachel."},
    {title: "Auskippen, nicht ordnen", body: "Diktiere oder füge alles Unstrukturierte ein. Der Wert liegt darin, dass Claude gruppiert und sequenziert — mit einer ordentlichen Liste anzukommen verschenkt die Funktion."},
    {title: "Live arbeiten", body: "Alle auf einem Board bearbeiten es gleichzeitig und können Vorhandenes umordnen. Du kannst einem Teamkollegen folgen, um zu sehen, was er gerade ansieht."},
    {title: "Teilen", body: "Per E-Mail einladen. Personen außerhalb deiner Organisation einzuladen setzt voraus, dass zuvor eine Organisationseinstellung aktiviert wird (Team/Enterprise)."},
    {title: "Umwandeln", body: "Lass Claude das Board in ein Dokument oder ein Deck umwandeln, an Lucid, Miro oder Zoho Vani senden oder als PNG exportieren."},
  ]}
/>

Die zwei Grenzen, die prägen, wie du es nutzt:

**Du kannst nichts in ein Whiteboard importieren.** Kein vorhandenes Diagramm, keine Datei. Es startet leer und wächst aus dem, was darauf gesagt wird. Export ist PNG oder eine Übergabe an einen Partner; einen Rundlauf gibt es nicht.

**Claude kann deine verbundenen Apps von einem Whiteboard aus nicht sehen.** Es arbeitet nur mit dem eigenen Inhalt des Boards. Das Whiteboard ist also ein geschlossener Raum: kein Warehouse, kein Jira, kein Drive. Das ist eine echte Einschränkung und für eine Brainstorming-Oberfläche wohl die richtige — aber es heißt, „hol die Zahlen des letzten Quartals aufs Board“ erledigst du von Hand.

Whiteboards läuft im **Web, in Claude Desktop und Claude Mobile** und verbraucht deine normalen Tarif-Nutzungslimits wie jede andere Claude-Funktion.

## Claude Meetings: die Auto-Leave-Regel

Claude tritt einem **Google-Meet**-Anruf als sichtbarer Teilnehmer bei — die Unterstützung weiterer Plattformen soll später folgen. Während des Anrufs kann er den besprochenen Plan entwerfen, einen Zeitplan auf einem Whiteboard auslegen, Fragen im Meeting-Chat beantworten und in verbundene Arbeits-Apps greifen, um etwa die Zahlen des Vorjahres zu holen.

Das Designdetail, das du kennen solltest, bevor du es je nutzt:

<Callout type="key" items={[
  "Claude gibt sich als Teilnehmer zu erkennen und postet einen Hinweis im Meeting-Chat — er ist nie ein stiller Zuhörer.",
  "Er tritt Anrufen mit externen Gästen nicht bei, es sei denn, ein Admin hat das autorisiert.",
  "Tritt ein externer Gast einem Anruf bei, in dem Claude schon ist, verlässt Claude ihn automatisch."
]} />

Die dritte Regel ist die, die ein Team in der Praxis überraschen wird. Du bist 25 Minuten in einem internen Planungsanruf, Claude baut live den Plan, ein Kunde oder Auftragnehmer kommt dazu, und **Claude verlässt den Anruf von selbst.** Der Standard schützt die Privatsphäre und ist vertretbar — aber wenn du einen Anruf führst, in den Externe hereinschauen können, mach Claudes Anwesenheit nicht tragend für das Ergebnis. Sichere das Artifact, bevor sich die Zusammensetzung des Raums ändern kann.

## Interaktive Connectors: ein anderer Mechanismus, keine längere Liste

Zusammen mit dem Obigen erschienen und leicht falsch einzusortieren. Die [Connectors](/docs/claude-app/connectors), die du schon hast, basieren auf dem Model Context Protocol: Claude **ruft Kontext ab** aus einer App. **Interaktive Connectors** betten die Partneranwendung **in Claudes Oberfläche** ein, sodass du darin arbeitest, ohne Tabs zu wechseln — und sie bringen eingebaute Skills mit, damit ein Vertriebler sich auf einen Anruf vorbereiten oder eine Buchhalterin Finanzdaten direkt dort durcharbeiten kann.

Zum Launch genannt: **Adobe, Atlassian, NetSuite**, dazu **Salesforce** und **Workday** in der Beta. **Claude Auto-Connect** ist in der Beta für berechtigte Team- und Enterprise-Tarife.

Der Unterschied zählt, wenn du entscheidest, wo ein Workflow lebt: Ein Retrieval-Connector bedeutet, Claude liest deine App; ein interaktiver Connector bedeutet, deine App ist jetzt ein Panel in Claude.

## Die Wahl zwischen den fünf Artifact-Oberflächen

<Steps
  items={[
    {title: "Zahlen, die im ganzen Unternehmen übereinstimmen müssen", body: "Claude Data. Zertifizierte Abfragen, Live-Aktualisierung, eingeschränkte Betrachter. Das ist die einzige der fünf mit einer Governance-Story."},
    {title: "Zahlen, die du gerade erarbeitest", body: "Claude Sheets — wenn das Ergebnis in 100.000 Zellen passt, keine der elf nicht unterstützten Funktionen braucht und deine Organisation nicht HIPAA-fähig oder auf ZDR ist."},
    {title: "Struktur, die du noch nicht hast", body: "Claude Whiteboards. Unstrukturiert rein, gruppiert und sequenziert raus, dann in ein Dokument oder Deck umgewandelt. Nimm in Kauf, dass es deine anderen Systeme nicht sehen kann."},
    {title: "Eine Erzählung für andere Menschen", body: "Claude Docs oder Slides — seit dem 8. Oktober 2026 aus der Beta und in jedem Tarif einschließlich Free. Oft das richtige Ziel für das Ergebnis eines Whiteboards."},
    {title: "Echte Analyse bei echtem Volumen", body: "Weiterhin Excel, Sheets oder ein Notebook. Exportiere .xlsx oder CSV aus Claude Sheets und beende die Arbeit dort, wo es Pivot-Tabellen und Power Query gibt."},
  ]}
/>

<PromptCard title="Ein brauchbares Sheet im ersten statt im dritten Versuch bekommen">
{`Build me a <WHAT IT IS> in a sheet.

Purpose: <THE DECISION THIS SHEET HAS TO SUPPORT>
Tracked per row: <THE UNIT — one campaign, one candidate, one invoice>
Columns I need: <LIST, with the type of each: text / date / currency / dropdown / checkbox / formula>
Dropdowns: <FIELD> should be a single-select from <OPTIONS>
Calculations: <WHAT SHOULD BE A FORMULA RATHER THAN TYPED>
Conditional formatting: flag <CONDITION> so it's visible at a glance
Tabs: <ONE TAB PER…>, plus a summary tab that reads from the others
Size: roughly <N> rows to start

Constraints you must respect:
- Stay under 100,000 cells total across all tabs.
- Use only single-select dropdowns (multi-select isn't supported).
- Don't rely on pivot tables, filter views or multi-column sort — build any summary as
  formulas on a dedicated tab instead.
- Every number I'll type by hand goes in one clearly-labeled input area; everything
  derived is a formula referencing it.

Tell me the cell count when you're done.`}
</PromptCard>

Zwei Gründe, warum der Prompt so geformt ist. Die Entscheidung zu benennen, die das Sheet stützt, macht aus einer generischen Tabelle die richtigen Spalten — Anthropics eigener Rat lautet, zu sagen, wofür das Sheet *da ist* und was du verfolgen willst. Und die Beschränkungen der Beta vorab zu nennen hält Claude davon ab, eine Zusammenfassung in Pivot-Tabellen-Form vorzuschlagen, die du dann wieder rückgängig machen musst.

<Flashcards
  cards={[
    {front: "Zellgrenze von Claude Sheets", back: "100.000 Zellen pro Sheet — etwa eine Tabelle mit 20 Spalten und 5.000 Zeilen. Die Grenze zählt Zellen, nicht Zeilen, und formatierte, aber leere Spalten zählen mit."},
    {front: "Funktionen in der Sheets-Beta", back: "144. Eine bewusste Teilmenge, nicht Excels Bibliothek."},
    {front: "Nicht in der Sheets-Beta", back: "Pivot-Tabellen, Suchen und Ersetzen, Sortierung nach mehreren Spalten, Filteransichten, Dropdowns mit Mehrfachauswahl, geschützte Bereiche, PDF-Export, Makros, VBA, Power Query, DAX, Drucklayout."},
    {front: "Sheets vs. Claude Data", back: "Sheets hält einen Schnappschuss und kann keine Live-Daten aus verbundenen Apps ziehen. Claude Data fragt dein Warehouse oder CRM live ab, mit Caching und zertifizierten Abfragedefinitionen."},
    {front: "Zertifizierte Abfragen", back: "Eine Funktion von Claude Data: Das Datenteam zertifiziert die Abfragen, die alle nutzen sollen, damit zwei Dashboards bei derselben Zahl nicht voneinander abweichen. Sheets hat kein Gegenstück."},
    {front: "Compliance-Lücke (Beta)", back: "HIPAA, CMEK und ZDR werden für Sheets noch nicht unterstützt; Whiteboards ist für HIPAA-fähige Organisationen nicht verfügbar und von Zero-Data-Retention-Konfigurationen nicht abgedeckt."},
    {front: "Enterprise-Standard", back: "Sheets und Whiteboards sind auf Enterprise AUS, bis ein Owner sie in den Organisationseinstellungen aktiviert. In Team-Tarifen sind sie standardmäßig an."},
    {front: "Wiederherstellung des Versionsverlaufs", back: "Wer eine frühere Version eines Sheets wiederherstellt, entfernt auch jede danach gemachte Änderung — einschließlich der Arbeit von Mitarbeitenden."},
    {front: "Whiteboard-Import", back: "Gibt es nicht. Boards starten leer und wachsen aus dem, was darauf gesagt wird; Claude kann von einem Board aus auch keinen Kontext verbundener Apps lesen. Export ist PNG oder Senden an Lucid / Miro / Zoho Vani."},
    {front: "Auto-Leave bei Claude Meetings", back: "Claude tritt Anrufen mit externen Gästen nicht bei, es sei denn, ein Admin autorisiert das, und verlässt einen Anruf, in dem er schon ist, automatisch, wenn ein externer Gast beitritt."},
    {front: "Interaktive Connectors", back: "Partner-Apps, die in Claudes Oberfläche eingebettet sind (Adobe, Atlassian, NetSuite; Salesforce und Workday in der Beta), mit eingebauten Skills — im Gegensatz zu MCP-Connectors, die Kontext aus einer App abrufen."},
    {front: "Claude Data", back: "Der GA-Name für das, was Claude Dashboards war. Umbenannt, weil Unternehmen ihre Daten breiter nutzen als nur in Dashboards. Alle kostenpflichtigen Tarife; Enterprise-Standard ab 19. November 2026."},
  ]}
/>

<Quiz
  questions={[
    {
      q: "Was ist die harte Kapazitätsgrenze eines Claude Sheets?",
      options: ["1 Million Zellen, wie bei Google Sheets", "100.000 Zellen", "10.000 Zeilen", "Es gibt keine dokumentierte Grenze"],
      answer: 1,
      explain: "100.000 Zellen pro Sheet. Das ist etwa eine Tabelle mit 20 Spalten und 5.000 Zeilen — und die Grenze zählt Zellen über alle Tabs, also rechne Spalten × Zeilen, bevor du einen Workflow verlagerst.",
    },
    {
      q: "Dein Team braucht eine Umsatzzahl, auf die sich jedes Dashboard einigt, aus dem Warehouse aktualisiert. Welche Oberfläche?",
      options: [
        "Claude Sheets mit einer importierten CSV",
        "Claude Whiteboards",
        "Claude Data — es fragt das Warehouse live ab und unterstützt zertifizierte Abfragedefinitionen",
        "Claude Slides",
      ],
      answer: 2,
      explain: "Claude Data ist die einzige davon mit einer Governance-Story: Das Datenteam zertifiziert die Abfragen, die alle nutzen sollen, gerade damit zwei Dashboards nicht voneinander abweichen. Sheets hält einen Schnappschuss und kann keine Live-Daten aus verbundenen Apps ziehen.",
    },
    {
      q: "Was davon ist in der Claude-Sheets-Beta NICHT verfügbar?",
      options: ["Bedingte Formatierung", "Dropdowns und Kontrollkästchen", "Suchen und Ersetzen", "Zellkommentare"],
      answer: 2,
      explain: "Suchen und Ersetzen fehlt, ebenso Pivot-Tabellen, Sortierung nach mehreren Spalten, Filteransichten, Mehrfachauswahl-Dropdowns, geschützte Bereiche und PDF-Export. Bedingte Formatierung, Dropdowns, Kontrollkästchen und Kommentare sind dabei.",
    },
    {
      q: "Du bist auf Enterprise und siehst im Artifacts-Tab keine Sheets-Kachel. Was ist der wahrscheinlichste Grund?",
      options: [
        "Sheets ist auf Enterprise nicht verfügbar",
        "Sheets und Whiteboards sind auf Enterprise standardmäßig aus, bis ein Owner sie in den Organisationseinstellungen aktiviert",
        "Du musst auf Ultra upgraden",
        "Die Funktion erfordert die Desktop-App",
      ],
      answer: 1,
      explain: "Enterprise ist bei beiden Betas standardmäßig aus; Team-Tarife standardmäßig an. Claude Data ist die Ausnahme — es ging in GA und ist für Enterprise ab 19. November 2026 standardmäßig an.",
    },
    {
      q: "Claude ist in einem Google-Meet-Anruf und entwirft einen Plan, und ein externer Gast tritt bei. Was passiert?",
      options: [
        "Claude bleibt, hört aber auf zu schreiben",
        "Claude fragt den Host um Erlaubnis, fortzufahren",
        "Claude verlässt den Anruf automatisch",
        "Nichts ändert sich",
      ],
      answer: 2,
      explain: "Claude tritt Anrufen mit externen Gästen nicht bei, es sei denn, ein Admin autorisiert das, und verlässt von selbst einen Anruf, in dem er schon ist, wenn ein Externer beitritt. Sichere das Artifact, bevor sich die Zusammensetzung des Raums ändern kann.",
    },
    {
      q: "Deine Organisation ist HIPAA-fähig. Kannst du Claude Sheets und Whiteboards nutzen?",
      options: [
        "Ja, beide sind wie jede andere Claude-Funktion abgedeckt",
        "Nein — HIPAA, CMEK und ZDR werden für Sheets noch nicht unterstützt, und Whiteboards ist für HIPAA-fähige Organisationen nicht verfügbar",
        "Nur Sheets, nicht Whiteboards",
        "Nur mit einer unterschriebenen Zusatzvereinbarung pro Sheet",
      ],
      answer: 1,
      explain: "Das ist die schärfste Lücke des Launches: Die Organisationen mit den meisten Tabellenschmerzen sind die, die derzeit ausgeschlossen sind. Kläre es mit der Person, die dein BAA oder deine ZDR-Vereinbarung verantwortet, bevor du echte Daten in eine der beiden Oberflächen einträgst.",
    },
  ]}
/>

## Quellen & weiterführende Lektüre

- [Get started with Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) — Anthropic Help Center. Quelle für die 144 Funktionen, die Grenze von 100.000 Zellen, die Liste nicht unterstützter Funktionen, Tarifverfügbarkeit und die Compliance-Hinweise.
- [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) — Anthropic Help Center. Diktatsprachen, Zusammenarbeit und Teilen, Exportziele, die Beschränkungen bei Import und verbundenen Apps.
- [Claude Whiteboards, Claude Sheets, and Claude Data](https://claude.com/resources/articles/sheets-whiteboards-data) — Anthropics Launch-Artikel. Die Umbenennung Dashboards → Claude Data und ihre Begründung, zertifizierte Abfragen, GA-Daten.
- [Working with Claude Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors) — der Mechanismus der interaktiven Connectors und die Liste der Launch-Partner.
- [Anthropic launches Claude Meetings](https://techcrunch.com/2026/11/10/anthropic-launches-claude-meetings-to-turn-workplace-discussions-into-plans-and-tasks/) — TechCrunch, 10. November 2026. Google Meet, das Verhalten bei Selbstidentifikation und Auto-Leave sowie die Behauptung einer Team/Enterprise-Beta, die Anthropics „coming soon“ widerspricht.
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) — das Artifact-Framework, in dem all das steht.

## Weiter

- [Claude Dashboards & Claude Motion](/docs/claude-app/dashboards-and-motion) — die Warehouse-Seite ausführlich, jetzt als **Claude Data** ausgeliefert.
- [Artifacts: Live, ausführbare Ausgaben](/docs/claude-app/artifacts) — das Panel, in dem all das gerendert wird, und der Rest des Vorlagensatzes.
- [Connectors](/docs/claude-app/connectors) — die MCP-basierten Retrieval-Connectors, neben denen interaktive Connectors stehen, ohne sie zu ersetzen.
