# Lernen & Studieren

> Source: https://derob98.github.io/ailmanac/de/docs/playbooks/learning · AILmanac (CC BY 4.0)

Sokratisches Tutoring und Teach-back — mit KI lernen, nicht mit ihr schummeln.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Eine Lernsitzung in fünf Schritten durchführen, nach der Sie die Sache ohne Hilfe erklären können",
  "Die fünf Lehrmodi unterscheiden und wissen, welchen Sie wann wählen",
  "Teach-back nutzen — den einen Schritt, den die meisten überspringen, und den einzigen, der zeigt, was Sie nicht wissen",
  "Die Linie zwischen Anleitung und Lösungsschlüssel erkennen und auf der richtigen Seite bleiben",
  "Verteiltes Üben in den Ablauf einbauen, damit das Verständnis die Woche überdauert",
]} />

KI kann der geduldige, unbegrenzt verfügbare Tutor sein, den die meisten von uns nie hatten — *wenn* Sie sie nutzen, um zu **verstehen**, nicht um das Denken auszulagern. Der Unterschied zwischen Lernen und Schummeln ist der Ablauf.

Hier ist die Falle, und sie ist bequem. Eine Erklärung, die Sie lesen, fühlt sich genauso an wie eine Erklärung, die Sie verstanden haben. Das Gefühl kommt zuerst, die Lücke zeigt sich später, im Prüfungsraum oder im Code-Review. Jeder der folgenden Modi existiert, um diese Lücke ans Licht zu zwingen, **solange Sie noch etwas dagegen tun können**.

## Modi, die wirklich lehren

- **Erklär es mir wie einem Neuling.** „Erkläre [Konzept] einfach, mit einer Analogie und einem Beispiel.“ Dann in Schichten tiefer gehen.
- **Sokratisches Tutoring.** „Gib mir nicht die Antwort — stelle mir Fragen, die mich dorthin führen.“
- **Teach-back.** Erklären Sie es, dann geben *Sie* es mit eigenen Worten wieder; die KI korrigiert Ihre Lücken. Hier bleibt das Gelernte wirklich hängen.
- **Frag mich ab.** „Erzeuge 5 Fragen zu [Thema], bewerte dann meine Antworten und erkläre die Fehler.“
- **Lernplan.** „Ich habe 2 Wochen für [Prüfung]. Erstelle einen Plan und trainiere meine Schwachstellen.“

Die Modi sind keine Alternativen — sie sind eine Abfolge. Die Erklärung bringt die Form der Idee in Ihren Kopf; Teach-back und Abfragen zeigen, ob sie wirklich angekommen ist.

## Eine Sitzung, die lehrt, Schritt für Schritt

<Steps items={[
  {title: "Sagen Sie, was Sie schon wissen — bevor Sie etwas fragen", body: "Beginnen Sie mit Ihrem aktuellen Verständnis, auch wenn es falsch ist: „Ich glaube, ein Datenbankindex ist wie eine sortierte Kopie einer Spalte, aber ich weiß nicht, warum Abfragen dadurch schneller werden.“ Ein Tutor, der Ihren Ausgangspunkt kennt, lehrt von dort aus. Einer, der ihn nicht kennt, wiederholt Ihnen das Lehrbuch, und das Lehrbuch ist genau das, was schon gescheitert ist."},
  {title: "Bitten Sie um eine Schicht, nicht um das ganze Thema", body: "Fordern Sie die einfache Version mit einer Analogie und einem Beispiel an und hören Sie dann auf. Tiefe schlägt Breite, und eine Antwort mit 2.000 Wörtern ist ein Dokument, das Sie überfliegen, keine Lektion, die Sie aufnehmen. Gehen Sie erst tiefer, wenn die aktuelle Schicht sitzt."},
  {title: "Schalten Sie den Tutor für den schwierigen Teil in den sokratischen Modus", body: "Wo Sie Nebel spüren, bitten Sie ihn, das Erklären zu lassen und mit dem Fragen zu beginnen: „Gib mir nicht die Antwort — stelle mir Fragen, die mich dorthin führen.“ Gefragt werden und etwas gesagt bekommen ergibt dieselben Worte und völlig verschiedene Erinnerungen."},
  {title: "Geben Sie es mit eigenen Worten wieder, ohne hinzusehen", body: "Schließen Sie die Erklärung und schreiben Sie Ihre Version aus dem Gedächtnis. Lassen Sie sie dann freundlich und konkret korrigieren. Die Stellen, an denen Sie vage werden, sind keine Schreibprobleme — es sind genau die Stellen, die Sie noch nicht verstehen, und sie bleiben unsichtbar, bis Sie versuchen, sie laut auszusprechen."},
  {title: "Lassen Sie sich abfragen und planen Sie dann die Wiederkehr", body: "Bitten Sie um fünf Fragen, beantworten Sie sie und lassen Sie die Fehler erklären. Legen Sie dann eine Erinnerung für zwei oder drei Tage später in den Kalender, um denselben Stoff kalt erneut abzufragen. Im zweiten Durchgang hört das Verständnis auf, ein Gefühl zu sein, und wird zu etwas, das Ihnen gehört."}
]} />

## Start-Prompts

<PromptCard title="Eine Tutoring-Sitzung eröffnen (sokratischer Modus)">{`Tutor me on {topic}. Start by asking what I already know, then teach one step at
a time and check my understanding before moving on. Don't just give answers.`}</PromptCard>

<PromptCard title="Teach-back — der Schritt, der die Lücken findet">{`I'll explain {concept} back to you. Point out anything wrong or missing, kindly
and specifically. Here's my explanation: {your attempt}`}</PromptCard>

<PromptCard title="Frag mich ab, erkläre dann nur die Fehler">{`Generate 5 questions on {topic}, ranging from recall to application. Ask them one
at a time, wait for my answer, and don't reveal the answer before I reply. At the
end, explain only the ones I got wrong and tell me what to review.`}</PromptCard>

<PromptCard title="Zwei-Wochen-Lernplan mit Training der Schwachstellen">{`I have 2 weeks before an exam on {topic}. I'm currently weak on {weak areas}.
Build a day-by-day plan that spends most of the time on my weak spots, includes
spaced review of anything I've already covered, and ends with a mock test.`}</PromptCard>

## Zum Lernen nutzen, nicht zum Schummeln

:::warning[Bei benoteter Arbeit: Anleitung holen — nicht den Lösungsschlüssel]
Wenn Sie Hausaufgaben einfügen und die Ausgabe abschreiben, haben Sie sie nicht gelernt (und verstoßen womöglich gegen die Regeln Ihrer Schule). Bitten Sie um Hinweise, Kontrollen und Erklärungen, die *Sie* zur Antwort führen. Stehen Sie zum Ergebnis.
:::

- **Fakten prüfen** — Tutoren können selbstsicher falsch liegen; prüfen Sie zentrale Aussagen gegen ([Halluzinationen](/docs/foundations/hallucinations)).
- **Ein Konzept nach dem anderen** — Tiefe schlägt Breite.
- **Verteiltes Üben** — kommen Sie zurück und fragen Sie erneut ab; das macht es dauerhaft.

## Bonus: barrierefreies Lernen

Bei Legasthenie, Sprachenlernen oder Konzentrationsunterschieden kann KI umformulieren, vereinfachen, übersetzen und geduldig das Tempo anpassen — siehe [Barrierefreiheit](/docs/playbooks/accessibility).

<Flashcards cards={[
  {front: "Erklär es mir wie einem Neuling", back: "Bitten Sie um die einfache Version mit einer Analogie und einem Beispiel, dann gehen Sie in Schichten tiefer. Bringt die Form einer Idee in Ihren Kopf — beweist aber für sich genommen nichts darüber, ob Sie sie verstanden haben."},
  {front: "Sokratisches Tutoring", back: "„Gib mir nicht die Antwort — stelle mir Fragen, die mich dorthin führen.“ Am besten für den Teil eines Themas, bei dem Sie Nebel statt Verwirrung spüren, weil Gefragtwerden und Gesagtbekommen sehr unterschiedliche Erinnerungen erzeugen."},
  {front: "Teach-back", back: "Sie geben das Konzept aus dem Gedächtnis wieder, und die KI korrigiert Ihre Lücken. Der Schritt, den die meisten überspringen, und der einzige, der zuverlässig zeigt, was Sie nicht wissen, weil Vagheit in Ihrer eigenen Erklärung direkt auf Löcher in Ihrem Verständnis verweist."},
  {front: "Frag mich ab", back: "„Erzeuge 5 Fragen zum Thema, bewerte dann meine Antworten und erkläre die Fehler.“ Macht aus passivem Wiedererkennen aktives Abrufen — und die Fehler sind die Lernliste, die Sie selbst nie geschrieben hätten."},
  {front: "Verteiltes Üben", back: "Tage später zum selben Stoff zurückkehren und kalt erneut abfragen. Der zweite Durchgang verwandelt ein Gefühl des Verstehens in etwas Dauerhaftes."},
  {front: "Die Flüssigkeitsfalle", back: "Eine klare Erklärung, die Sie lesen, fühlt sich identisch an wie eine, die Sie verstanden haben. Die Lücke zeigt sich erst, wenn Sie die Idee selbst hervorbringen sollen — deshalb endet der Ablauf in Teach-back und Abfragen, nicht im Lesen."}
]} />

<Quiz questions={[
  {
    q: "Sie haben gerade eine prägnante KI-Erklärung eines Konzepts gelesen, und sie ergab völlig Sinn. Was sagt Ihnen das darüber, ob Sie es gelernt haben?",
    options: [
      "Sie haben es gelernt — Klarheit ist der ganze Sinn",
      "Sehr wenig; eine klare Erklärung, die Sie lesen, fühlt sich genauso an wie eine, die Sie verstanden haben",
      "Nichts, bis Sie mindestens zwei verschiedene Erklärungen gelesen haben",
      "Sie haben es gelernt, solange Sie die Analogie wiederholen können"
    ],
    answer: 1,
    explain: "Das ist die Flüssigkeitsfalle. Das Gefühl des Verstehens stellt sich ein, wenn die Erklärung klar ist, nicht wenn das Wissen Ihnen gehört — und die Lücke bleibt verborgen, bis etwas Sie zwingt, die Idee ohne Hilfe hervorzubringen. Deshalb endet die Sitzung in Teach-back und Abfragen statt im Lesen."
  },
  {
    q: "Sie stecken in der nebligen Mitte eines Themas — Sie können jedem Satz folgen, bekommen aber nichts zusammen. Welcher Modus passt am besten?",
    options: [
      "Erklär es mir wie einem Neuling, noch einmal",
      "Sokratisches Tutoring — lassen Sie sich Fragen stellen, statt Erklärungen zu bekommen",
      "Lernplan, damit Sie später darauf zurückkommen können",
      "Frag mich ab, um zu sehen, wie schlimm es ist"
    ],
    answer: 1,
    explain: "Eine Erklärung erneut zu lesen, der Sie schon folgen können, bringt nichts; die Sätze waren nie das Problem. Wenn Sie den Tutor bitten, das Erklären zu lassen und Fragen zu stellen, müssen Sie das Zusammensetzen selbst leisten, und genau das fand nicht statt."
  },
  {
    q: "Heute Abend ist eine benotete Aufgabe fällig, und Ihnen läuft die Zeit davon. Welche Bitte bleibt auf der richtigen Seite der Linie?",
    options: [
      "„Schreibe die Antwort, damit ich die Struktur studieren kann, ich formuliere sie um“",
      "„Stelle mir Fragen zu meinem Entwurf und zeige, wo meine Argumentation bricht“",
      "„Gib mir den Lösungsschlüssel, ich gleiche meine Arbeit damit ab“",
      "„Erledige Frage 3, den Rest mache ich selbst“"
    ],
    answer: 1,
    explain: "Hinweise, Kontrollen und Erklärungen, die Sie zur Antwort führen, sind Anleitung. Eine fertige Antwort, die Sie umformulieren, ist der Lösungsschlüssel mit Extraschritten — Sie haben es nicht gelernt, und es kann gegen die Regeln Ihrer Schule verstoßen. Stehen Sie zum Ergebnis."
  }
]} />

<Callout type="takeaways" items={[
  "Der Ablauf macht den Unterschied zwischen Lernen und Schummeln — nicht das Thema und nicht das Werkzeug",
  "Beginnen Sie damit, was Sie schon wissen; ein Tutor ohne Ihren Ausgangspunkt wiederholt nur das Lehrbuch, das Sie schon im Stich gelassen hat",
  "Eine Schicht nach der anderen, dann aus dem Gedächtnis wiedergeben — die Stellen, an denen Sie vage werden, sind die, die Sie nicht verstehen",
  "Beenden Sie jede Sitzung, indem Sie die kalte Wiederholungsabfrage zwei oder drei Tage später einplanen",
  "Bei benoteter Arbeit bitten Sie um Hinweise und Kontrollen, nie um die fertige Antwort — und prüfen Sie die Fakten, denn ein selbstsicherer Tutor kann trotzdem falsch liegen",
]} />

## Weiter

- [Skill-Paket für Studium & Lernen](/docs/templates/skills)
- [Was ist ein LLM?](/docs/foundations/what-is-an-llm)
- [Barrierefreiheit: Claude als Hilfswerkzeug](/docs/playbooks/accessibility)
