# KI-Mediengenerierung (Bilder, Audio, Video)

> Source: https://derob98.github.io/ailmanac/de/docs/foundations/ai-media-generation · AILmanac (CC BY 4.0) · last verified 2026-08-02

Wo Bild-, Audio- und Videogenerierung ins Bild passen — und was Claude kann und was nicht.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Das Verstehen von Medien (Eingabe) vom Erzeugen von Medien (Ausgabe) unterscheiden",
  "Die drei Generierungskategorien kennen: Bild, Audio, Video",
  "Claude als Regisseur einsetzen: Briefings, Prompts, Shotlisten und Kritik",
  "Die Grundlagen des verantwortungsvollen Einsatzes beachten: Rechte, Einwilligung, Kennzeichnung",
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Welche Medien ein bestimmtes Claude-Modell als Eingabe annehmen oder als Ausgabe erzeugen kann, ändert sich mit der Zeit — prüfe die aktuellen multimodalen Fähigkeiten in der offiziellen Dokumentation.
</VerifyNote>

Der Großteil dieser Seite dreht sich um die Arbeit mit **Text** (und das Lesen von Bildern/PDFs). „KI“ bedeutet aber auch, Bilder, Audio und Video zu **erzeugen**. Hier steht, wie das zusammenpasst — und ein ehrlicher Hinweis, wo Claude steht.

## Zwei verschiedene Dinge: Verstehen vs. Erzeugen

- **Medien verstehen (Eingabe).** Claude ist **multimodal**: Es kann Bilder *ansehen* und PDFs lesen, um sie zu analysieren, Inhalte zu extrahieren und zu beschreiben — siehe [Vision, PDF & Dateieingabe](/docs/api/vision-pdf-files).
- **Medien erzeugen (Ausgabe).** *Neue* Bilder, Audio oder Video zu erstellen ist eine **andere Modellklasse** (Diffusions-, Audio- und Videomodelle), oft von anderen Tools oder Anbietern. Behandle „mach mir ein Bild“ als eigene Fähigkeit, getrennt von „analysiere dieses Bild“.

:::note[Wo Claude passt]
Claudes Stärke sind Sprache und Schlussfolgern (und das Verstehen visueller Eingaben). Zum *Erzeugen* von Bildern, Audio oder Video nutzt du in der Regel spezialisierte generative Tools. Claude ist hervorragend als **Regisseur**: Es schreibt die detaillierten Prompts, Briefings, Shotlisten und Skripte, die diese Tools verarbeiten — und kritisiert die Ergebnisse.
:::

## Die Landschaft (Kategorien, keine Empfehlungen)

- **Bildgenerierung** — Text-zu-Bild-Modelle für Kunst, Mockups und Marketing-Visuals.
- **Audio** — Text-to-Speech (Stimmen), Musikgenerierung, Transkription (Speech-to-Text).
- **Video** — Text-zu-Video und Bild-zu-Video, mit rasantem Fortschritt.

Wir ranken hier keine konkreten Produkte (sie ändern sich monatlich); bewerte sie wie jedes Modell — [Ein Modell und einen Anbieter wählen](/docs/foundations/choosing-a-model-provider). Eine anbieterneutrale Übersicht der tatsächlichen Tools findest du unter [Generative Medien: Bild, Audio, Video](/docs/models/generative-media-image-audio-video).

## Mit Claude bessere Medien erhalten

Die Regisseur-Schleife in vier Schritten:

<Steps items={[
  {title: "Briefing", body: "Sag Claude, wofür das Asset gedacht ist, wer es sieht, welches Format es hat (Standbild, Clip, Sprecherstimme) und welche harten Vorgaben gelten, etwa Seitenverhältnis oder Markenfarben."},
  {title: "Prompt-Handwerk", body: "Lass Claude die grobe Idee in einen reichhaltigen, konkreten Generierungs-Prompt verwandeln: Motiv, Stil, Licht, Bildkomposition. Bei Video oder Audio bitte stattdessen um ein Skript, eine Szenenaufteilung oder eine Shotliste."},
  {title: "Anderswo generieren", body: "Füge den Prompt in das passende Bild-, Audio- oder Video-Tool ein und erzeuge einige Varianten."},
  {title: "Kritisieren und iterieren", body: "Beschreibe, was nicht stimmt (oder hänge das Ergebnis an, denn Claude kann Bilder lesen), und lass Claude den Prompt verfeinern — immer nur eine Sache auf einmal ändern."},
]} />

<PromptCard title="Claude als Regisseur (in Claude einfügen, dann die Ausgabe im Bild-Tool nutzen)">{`I need an image for [where it will be used, e.g. a blog header about remote work].
Audience: [who]. Format: [aspect ratio, e.g. 16:9]. Constraints: [brand colors, no text in image, etc.].

Write 3 alternative image-generation prompts. Each one should name:
the subject, the setting, the style or medium (photo, illustration, 3D),
lighting, camera framing, and mood. Keep each under 80 words.
Then tell me which one you'd pick and why.`}</PromptCard>

Du willst Details je Anbieter, wie Bild- und Videomodelle Prompts lesen (und welche Parameter leisten, was Worte nicht können)? Siehe [Prompting von Bild- und Videomodellen](/docs/models/prompting-image-and-video-models).

## Verantwortungsvoller Einsatz

Erzeugte Medien werfen reale Fragen auf: Rechte und Lizenzen an den Ergebnissen, Deepfakes und Einwilligung sowie Kennzeichnung. Setze sie ethisch ein und kennzeichne KI-erzeugte Medien dort, wo es darauf ankommt — siehe [Verantwortungsvoller Einsatz](/docs/security/responsible-use).

<Quiz title="Teste dich selbst" questions={[
  {
    q: "Du möchtest, dass Claude bei einem neuen Marketingbild hilft. Welche Rolle spielt Claude am besten?",
    options: [
      "Es rendert das fertige Bild selbst",
      "Der Regisseur: Es schreibt Prompt, Briefing oder Shotliste und kritisiert die Ergebnisse",
      "Es macht die Prüfung der Lizenzen überflüssig",
      "Keine, weil es überhaupt nicht mit Bildern arbeiten kann"
    ],
    answer: 1,
    explain: "Medien zu erzeugen ist eine andere Modellklasse. Claudes Stärke sind Sprache und Schlussfolgern: Es schreibt die Prompts und Briefings, die diese Tools verarbeiten, und kritisiert, was zurückkommt."
  },
  {
    q: "Claude analysiert einen von dir hochgeladenen Screenshot. Das ist ein Beispiel für ...",
    options: [
      "Medien erzeugen (Ausgabe)",
      "Medien verstehen (Eingabe)",
      "Text-zu-Video",
      "Speech-to-Text"
    ],
    answer: 1,
    explain: "Claude ist auf der Eingabeseite multimodal: Es kann Bilder ansehen und PDFs lesen. Neue Bilder zu erzeugen ist die getrennte Generierungsseite."
  },
  {
    q: "Was gehört zum verantwortungsvollen Umgang mit erzeugten Medien?",
    options: [
      "Anzunehmen, dass jedes Ergebnis kommerziell frei nutzbar ist",
      "Die Stimme einer realen Person ohne Nachfrage zu klonen",
      "Die Rechte am Ergebnis zu prüfen und KI-erzeugte Medien dort zu kennzeichnen, wo es darauf ankommt",
      "Provenienz-Metadaten vor der Veröffentlichung zu entfernen"
    ],
    answer: 2,
    explain: "Rechte und Lizenzen, Einwilligung bei Deepfakes und Kennzeichnung sind die drei Themen, auf die die Seite hinweist."
  },
]} />

<Callout type="tip" items={[
  "Medien verstehen und Medien erzeugen sind verschiedene Fähigkeiten, meist von verschiedenen Modellen.",
  "Lass Claude Regie führen: Briefing, Prompt, Kritik — dann iteriere, immer nur eine Änderung auf einmal.",
  "Prüfe Rechte, hole Einwilligungen für reale Gesichter oder Stimmen ein und kennzeichne KI-erzeugte Medien.",
]} />

## Weiter

- [Prompting von Bild- und Videomodellen](/docs/models/prompting-image-and-video-models)
- [Vision, PDF & Dateieingabe](/docs/api/vision-pdf-files)
- [Verantwortungsvoller Einsatz, Ethik & Verifikation](/docs/security/responsible-use)
