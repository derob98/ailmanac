# Die Halbwertszeit der Aktualität

> Source: https://derob98.github.io/ailmanac/de/docs/frontiers/freshness-half-life · AILmanac (CC BY 4.0) · last verified 2026-08-21

Jede KI-Tatsache veraltet unterschiedlich schnell. Eine Linse, um zu entscheiden, was du dir merkst, was du nachprüfst und wobei du dich nie auf dein Gedächtnis verlässt.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Erklären, warum KI-Fakten unterschiedlich schnell veralten und was eine „Halbwertszeit der Aktualität“ ist",
  "Für jede Tatsache den richtigen Schritt wählen: merken, nachprüfen oder verlinken statt auswendig lernen",
  "Fakten in die vier Stufen einordnen (flüchtig, schnell, langsam, dauerhaft) und die „Stufenverwechslung“ erkennen",
  "Das System, mit dem AILmanac arbeitet, für deine eigenen Notizen und Dokumente übernehmen"
]} />

# Die Halbwertszeit der Aktualität

Das ist eine Linse, um die herum AILmanac gebaut ist, und die nützlichste einzelne Idee, die wir dir zur Arbeit mit KI mitgeben können:

> **Nicht alle Fakten über KI veralten gleich schnell. Also solltest du sie nicht gleich behandeln.**

Der Preis eines Modells, der Name des „besten“ Modells, die Funktionsweise von Transformern – alles „Fakten“, aber einer ändert sich wöchentlich, einer monatlich und einer seit Jahren kaum. Wenn du alle drei mit gleicher Gewissheit im Kopf speicherst, liegst du innerhalb eines Monats bei zweien selbstbewusst falsch.

Ein Modell, das wir nützlich finden: Gib jeder Tatsache eine **Halbwertszeit der Aktualität** – ein grobes Gefühl dafür, wie lange es dauert, bis sie mit 50 % Wahrscheinlichkeit veraltet ist – und entscheide dann *anhand dieser Halbwertszeit*, wie du mit ihr umgehst, nicht danach, wie wichtig sie sich anfühlt.

## Der Kerngedanke: den Umgang an die Halbwertszeit anpassen

Mit jeder Tatsache kannst du nur drei Dinge tun:

- **Merken (cachen)** – behalte sie im Kopf und handle danach, ohne nachzuprüfen.
- **Nachprüfen** – geh davon aus, dass sie sich verschoben haben könnte; prüfe sie an einer Quelle, bevor du dich darauf verlässt.
- **Verlinken statt auswendig lernen** – speichere den Wert gar nicht; speichere einen Verweis darauf, wo der aktuelle Wert steht.

Der Fehler, den fast alle machen: Sie merken sich Dinge, die verlinkt gehören. Sie lernen einen Preis auswendig, wiederholen ihn sechs Monate später in einem Meeting und liegen falsch. Die Halbwertszeit sagt dir, welcher Schritt der richtige ist.

## Die Stufen

Ein nützliches Modell ordnet KI-Fakten in vier Verfallsstufen ein. Die Grenzen sind absichtlich unscharf – es geht um den *Verlauf*, nicht um exakte Schwellen.

| Stufe | Halbwertszeit | Beispiele | Was tun |
| --- | --- | --- | --- |
| **Flüchtig** | Stunden–Tage | Exakte Preise, Ratenlimits, Warteschlangen-/Kapazitätsstatus, aktuelle UI-Beschriftungen und Button-Namen, „ist die API gerade erreichbar“ | **Verlinken statt merken.** Nie aus dem Gedächtnis zitieren. Den aktuellen Wert immer in dem Moment, in dem du ihn brauchst, aus der offiziellen Quelle holen. |
| **Schnell** | Wochen | Welches Modell für eine Aufgabe das „beste“ oder der „Standard“ ist, empfohlene Einstellungen, welche Funktionen in der Vorschau sind | **Vor dem Verlassen nachprüfen.** Eine Arbeitsannahme ist in Ordnung; prüfe sie, bevor du etwas darauf setzt. |
| **Langsam** | Monate | Welche Funktionen es überhaupt gibt, Tool- und Produktnamen, grobe Fähigkeitsstufen („kann es Bilder sehen?“) | **Merken, aber mit Datum.** Behalte es im Kopf, versieh es gedanklich mit „Stand ungefähr wann“ und prüfe nach, wenn viel auf dem Spiel steht. |
| **Dauerhaft** | Jahre | Wie Transformer Tokens vorhersagen, warum Kontextfenster zählen, Prompting-Prinzipien, die [Vertrauensleiter](/docs/frontiers/the-trust-ladder), dieses Framework selbst | **Bedenkenlos merken.** Das sind die Grundlagen, die zu lernen sich wirklich lohnt. Investitionen hier zahlen sich mit Zinseszins aus. |

<Flashcards cards={[
  {front: "Flüchtig (Stunden bis Tage)", back: "Exakte Preise, Ratenlimits, Kapazitätsstatus, aktuelle UI-Beschriftungen. Verlinken statt merken: Hol den aktuellen Wert bei Bedarf aus der offiziellen Quelle."},
  {front: "Schnell (Wochen)", back: "Welches Modell das beste oder der Standard für eine Aufgabe ist, empfohlene Einstellungen, welche Funktionen in der Vorschau sind. Vor dem Verlassen nachprüfen."},
  {front: "Langsam (Monate)", back: "Welche Funktionen es gibt, Tool- und Produktnamen, grobe Fähigkeitsstufen. Merken, aber mit ungefährem Stand-Datum."},
  {front: "Dauerhaft (Jahre)", back: "Wie Transformer Tokens vorhersagen, warum Kontextfenster zählen, Prompting-Prinzipien. Bedenkenlos merken: Lernen zahlt sich hier mit Zinseszins aus."},
  {front: "Stufenverwechslung", back: "Eine flüchtige Tatsache behandeln, als wäre sie dauerhaft, etwa einen Token-Preis aus dem Gedächtnis zitieren. Abhilfe: eine Stufe tiefer behandeln und die Quelle verlinken."}
]} />

### Wie man die Stufen liest

Die Falle ist die **Stufenverwechslung** – eine flüchtige Tatsache zu behandeln, als wäre sie dauerhaft. „Claude kostet X $ pro Million Tokens“ *fühlt sich* wie eine solide Tatsache an, also merken Leute sie sich. Doch ihre Halbwertszeit sind Tage, nicht Jahre. Die Lösung ist nicht, fester auswendig zu lernen, sondern sie im Umgang **eine Stufe nach unten zu verschieben**: auf die Quelle verlinken, statt eine Zahl zu zitieren.

Der umgekehrte Fehler ist seltener, aber real: Dauerhaftes („wie funktioniert ein LLM?“) jedes Mal neu zu googeln, statt es einmal zu lernen. Wenn sich die Halbwertszeit einer Tatsache in Jahren misst, hör auf nachzuprüfen und verinnerliche sie.

Ein schneller Test, wenn du dich beim Aussprechen einer KI-Tatsache ertappst: **„Welche Halbwertszeit hat das, was ich gerade gesagt habe?“** Ist die ehrliche Antwort „Tage“, solltest du auf eine Quelle zeigen, nicht auf dein Gedächtnis.

## Warum das bei KI mehr zählt als fast überall

In den meisten Fachgebieten mischen sich dauerhafte und flüchtige Fakten in angenehmem Verhältnis. KI ist ungewöhnlich: Ein großer Teil der „Fakten“, die Leute wiederholen, liegt in den Stufen **Flüchtig** und **Schnell** – Modellnamen, Preise, Limits, was diese Woche das Beste ist. Das Verhältnis von flüchtig zu dauerhaft ist hoch. Genau deshalb altern so viele KI-Ratschläge schlecht, und genau deshalb zahlt sich eine Gewohnheit, Aktualität zuerst zu prüfen, hier mehr aus als in langsameren Gebieten.

Das erklärt auch eine überraschende Regel: **Je selbstsicherer ein Tipp bei einer konkreten Zahl klingt, desto misstrauischer solltest du sein.** Genauigkeit und Aktualität stehen oft in Spannung. „Nutze das günstigste fähige Modell“ ist ein dauerhafter Rat. „Nutze Modell X für Y $“ ist eine Momentaufnahme.

## Wie AILmanac selbst nach dieser Idee läuft

Das ist nicht nur Theorie – es ist das Betriebssystem der ganzen Website.

- **Flüchtige Fakten werden nie fest in den Fließtext geschrieben.** Preise, Limits und aktuelle Modellnamen stehen an einem Ort – `data/models.json`, unserer einzigen Quelle der Wahrheit – und auf der Seite [Modelle & Preise](/docs/whats-new/models-and-pricing), die wir geprüft halten. Überall sonst verlinken wir dorthin, statt eine Zahl zu wiederholen, die verrotten würde.
- **Jede flüchtige Seite trägt einen `<VerifyNote>`-Stempel**, der festhält, wann ein Mensch sie zuletzt mit der offiziellen Quelle abgeglichen hat, etwa so:

<VerifyNote lastVerified="2026-08-21" source="https://platform.claude.com/docs" />

- **Das [Freshness-Dashboard](/docs/whats-new/freshness) bewertet jede Seite** anhand ihres letzten Prüfdatums und deiner aktuellen Uhr, sodass die Website nicht still veralten kann, ohne es zu zeigen. Dieses Dashboard ist die Halbwertszeit der Aktualität, wörtlich genommen: Es zeigt, welche Seiten wahrscheinlich über ihre Halbwertszeit hinaus verfallen sind und von einem Menschen neu geprüft werden müssen.
- **Im Zweifel verweisen wir auf [die offizielle Dokumentation](https://platform.claude.com/docs)**, statt einen Wert zu kopieren. Ein Link auf eine gepflegte Quelle hat eine viel längere Halbwertszeit als eine Zahl in einem Absatz.

Wenn du eigene Notizen, Prompts oder interne Dokumente auf Claude aufbaust, übernimm das direkt: Bewahre flüchtige Fakten an einem gestempelten, verlinkbaren Ort auf und schreibe alles andere so, dass es sie überdauert.

<Quiz title="Teste dich" questions={[
  {q: "Ein Kollege zitiert in einem Meeting einen Token-Preis von Claude aus dem Gedächtnis. Welcher Fehler ist das?", options: ["Eine dauerhafte Tatsache zu oft nachprüfen", "Stufenverwechslung: eine flüchtige Tatsache merken, die auf ihre aktuelle Quelle verlinkt gehört", "Keiner: Preise sind Fakten der langsamen Stufe"], answer: 1, explain: "Exakte Preise gehören zur flüchtigen Stufe (Stunden bis Tage). Die Lösung: die offizielle Quelle verlinken, statt eine Zahl zu zitieren."},
  {q: "Zu welcher Stufe gehört „warum Kontextfenster zählen“, und was solltest du damit tun?", options: ["Flüchtig: niemals merken", "Schnell: wöchentlich nachprüfen", "Dauerhaft: bedenkenlos merken, es lohnt sich wirklich zu lernen"], answer: 2, explain: "Grundlegende Ideen wie die Token-Vorhersage von Transformern oder die Bedeutung von Kontextfenstern haben eine Halbwertszeit von Jahren."},
  {q: "Wie solltest du laut dieser Seite einen Tipp lesen, der bei einer konkreten Zahl sehr selbstsicher ist?", options: ["Als vertrauenswürdiger, weil er präzise ist", "Mit mehr Misstrauen: Genauigkeit und Aktualität stehen oft in Spannung", "Als dauerhaften Rat"], answer: 1, explain: "„Nutze das günstigste fähige Modell“ ist dauerhaft. „Nutze Modell X für Y $“ ist eine Momentaufnahme."}
]} />

<Callout type="takeaways" items={[
  "Gib jeder KI-Tatsache eine Halbwertszeit der Aktualität und behandle sie danach, nicht nach gefühlter Wichtigkeit.",
  "Drei Schritte: Dauerhaftes merken, Schnelles nachprüfen, Flüchtiges verlinken (nie auswendig lernen).",
  "Frag dich: „Welche Halbwertszeit hat das, was ich gerade gesagt habe?“ Sind es Tage, zeig auf eine Quelle.",
  "Bewahre flüchtige Fakten an einem gestempelten, verlinkbaren Ort auf und schreibe alles andere so, dass es sie überdauert."
]} />

## Verwandtes

- [Freshness-Dashboard](/docs/whats-new/freshness)
- [Modelle & Preise](/docs/whats-new/models-and-pricing)
- [Die Vertrauensleiter](/docs/frontiers/the-trust-ladder)


## Weiter

- [Die Vertrauensleiter](/docs/frontiers/the-trust-ladder)
