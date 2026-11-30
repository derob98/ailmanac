# Claude auf dem Smartphone

> Source: https://derob98.github.io/ailmanac/de/docs/claude-app/mobile · AILmanac (CC BY 4.0) · last verified 2026-08-02

Die iOS- und Android-Apps als vollwertige Oberfläche.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Pro Aufgabe entscheiden, ob Smartphone oder Desktop die richtige Oberfläche ist",
  "Die Eingaben nutzen, die nur ein Telefon hat: Sprache, Kamera und das Teilen-Menü",
  "Den Ablauf „per Sprache erfassen, am Bildschirm verfeinern\" über beide Geräte hinweg durchführen",
  "Wissen, welche Arbeit man bewusst auf den Desktop verschiebt, statt gegen das Telefon zu kämpfen"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Mobile Funktionen und Plattformverfügbarkeit ändern sich — prüfen Sie die aktuellen Möglichkeiten in den App-Stores bzw. der offiziellen Dokumentation.
</VerifyNote>

Claude ist nicht nur ein Desktop-Tab. Die **iOS- und Android-Apps** bringen es in Ihre Tasche — ideal, um Ideen festzuhalten, schnelle Fragen zu stellen und unterwegs die [Sprache](/docs/claude-app/voice-mode) zu nutzen.

## Wofür das Smartphone glänzt

- **Unterwegs erfassen.** Ein Gedanke im Aufzug, ein Foto von einem Whiteboard, ein schnelles „fass das zusammen" — das Smartphone glänzt bei Eingaben, die Sie sonst verlieren würden.
- **Sprache zuerst.** Sprechen ist auf dem Telefon oft schneller als Tippen — siehe [Sprachmodus](/docs/claude-app/voice-mode).
- **Fotos und Screenshots.** Fotografieren Sie eine Speisekarte, ein Formular, eine Fehlermeldung, ein Schild und fragen Sie dazu (multimodale Eingabe).
- **Kontinuität.** Unterhaltungen und [Projekte](/docs/claude-app/projects) werden synchronisiert, sodass Sie auf dem Smartphone anfangen und am Desktop fertig werden können.

## Was am Desktop besser ist

- **Schreiben und Bearbeiten** langer Texte.
- Arbeit mit **großen Dokumenten** oder vielen Dateien.
- **[Artefakte](/docs/claude-app/artifacts)** und alles, wo Bildschirmfläche hilft.
- **Entwicklungsarbeit** ([Claude Code](/docs/claude-code/what-is-claude-code) läuft auf Desktop/CLI).

## Ein guter mobiler Ablauf

**Per Sprache erfassen → am Bildschirm verfeinern.** Diktieren Sie beim Gehen eine wirre Idee per [Sprache](/docs/claude-app/voice-mode) und bitten Sie Claude später, *„aus diesem Transkript eine saubere Gliederung zu machen."* Das Telefon sammelt das Rohmaterial; den Feinschliff machen Sie überall.

<Steps items={[
  {
    title: "Am Telefon erfassen, ohne zu bearbeiten",
    body: "Nutzen Sie die [Sprache](/docs/claude-app/voice-mode) oder die Kamera, solange der Gedanke frisch ist. Versuchen Sie nicht, es ordentlich zu machen — es geht darum, ihn nicht zu verlieren."
  },
  {
    title: "Sagen, was es ist, damit das Durcheinander erwartet wird",
    body: "Ein Satz wie *„das ist ein roher Sprach-Dump, noch nicht aufräumen\"* hält Claude davon ab, eine halbfertige Idee vorschnell zu glätten."
  },
  {
    title: "Zum Desktop wechseln und es umformen",
    body: "Dieselbe Unterhaltung ist dort. Bitten Sie jetzt um die Gliederung, den Entwurf oder das [Artefakt](/docs/claude-app/artifacts) — an einem Bildschirm, auf dem Sie tatsächlich bearbeiten können."
  },
  {
    title: "Wiederkehrenden Kontext in einem Projekt halten",
    body: "Wenn Sie wiederholt zum selben Thema erfassen, legen Sie es in ein [Projekt](/docs/claude-app/projects), damit jede Erfassung mit dem bereits geladenen Hintergrund ankommt."
  }
]} />

<PromptCard title="Jetzt erfassen, später formen">
{`This is a raw voice dump from a walk — don't polish it yet. Just read it
back to me as a numbered list of the distinct ideas you can find, so I can
see what's actually in there. I'll tell you which ones to develop.`}
</PromptCard>

:::tip[Das Teilen-Menü nutzen]
Auf dem Smartphone können Sie Text, Links und Bilder oft direkt aus anderen Apps an Claude teilen — ein schneller Weg zu „fass das zusammen", ohne Copy-and-paste.
:::

<Quiz questions={[
  {
    q: "Sie müssen einen 4.000 Wörter langen Bericht stark überarbeiten. Welche Oberfläche?",
    options: [
      "Das Smartphone — die Apps synchronisieren, also ist es egal",
      "Der Desktop — langes Bearbeiten und große Dokumente brauchen Bildschirmfläche",
      "Das Smartphone per Sprache, da Sprechen schneller ist als Tippen",
      "Beide; der einzige begrenzende Faktor ist das Modell"
    ],
    answer: 1,
    explain: "Das Smartphone gewinnt beim *Erfassen*; der Desktop gewinnt beim *Bearbeiten*. Das umfangreiche Umschreiben eines langen Dokuments ist genau der Fall für einen großen Bildschirm."
  },
  {
    q: "Was macht das Telefon bei manchen Aufgaben tatsächlich besser als den Desktop?",
    options: [
      "Es hat ein größeres Kontextfenster",
      "Es führt ein schnelleres Modell aus",
      "Es hat Eingaben, die der Desktop nicht hat: Sprache, Kamera und das Teilen-Menü",
      "Projekte gibt es nur mobil"
    ],
    answer: 2,
    explain: "Der Vorteil des Telefons liegt in der Eingabe, nicht in der Intelligenz: eine Kamera für Whiteboards und Fehlermeldungen, Sprache fürs freihändige Erfassen und das Teilen-Menü, um Inhalte aus jeder App hineinzuschieben."
  },
  {
    q: "Warum sagen Sie Claude „das ist ein roher Sprach-Dump, noch nicht aufräumen\"?",
    options: [
      "Es deaktiviert das Transkript",
      "Es schaltet die App in den Sprachmodus",
      "Es hält Claude davon ab, eine halbfertige Idee zu glätten, bevor Sie eine Richtung gewählt haben",
      "Es ist nötig, damit Projekte synchronisieren"
    ],
    answer: 2,
    explain: "Das Material als roh zu benennen hält Claude im Modus „zeig mir, was da ist\", statt sich auf einen Entwurf festzulegen, den Sie vielleicht nicht wollen."
  }
]} />

<Callout type="takeaways" items={[
  "Nach Aufgabe trennen, nicht nach Gewohnheit: das Telefon erfasst, der Desktop bearbeitet",
  "Sprache, Kamera und das Teilen-Menü sind die echten Vorteile des Telefons — nutzen Sie sie",
  "Eine Erfassung als roh kennzeichnen, damit Claude sie ordnet, statt vorschnell zu entwerfen",
  "Unterhaltungen und Projekte synchronisieren, also kostet der Start auf dem Smartphone nichts"
]} />

## Weiter

- [Mit Claude sprechen (Sprachmodus)](/docs/claude-app/voice-mode)
- [Erste Schritte mit Claude.ai](/docs/claude-app/getting-started)
- [Produktivität im Alltag](/docs/playbooks/productivity)
