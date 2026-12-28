# Prompting von Bild- und Videomodellen: Worin sich die offiziellen Leitfäden einig sind (und wo sie sich trennen)

> Source: https://derob98.github.io/ailmanac/de/docs/models/prompting-image-and-video-models · AILmanac (CC BY 4.0) · last verified 2026-12-28

Ein anbieterübergreifender Prompting-Leitfaden für Bild- und Videogenerierung auf Basis der Dokumentation von OpenAI, Google und Black Forest Labs: die gemeinsame Anatomie, die Parameter, die Worte nicht ersetzen können, Negativ-Prompts, Text in Bildern, Bearbeitungen, Referenzen und Video-Timing.

<LevelBadge level="intermediate" />

Du weißt, wie man ein Chatmodell promptet. Bild- und Videomodelle lesen Prompts anders: Manche Einstellungen funktionieren nur als API-Parameter, manche Anbieter haben gar kein Negativ-Prompt-Feld, und ein zu beschreibender Bearbeitungs-Prompt ändert Dinge, die du behalten wolltest. Diese Seite stellt die offiziellen Prompting-Leitfäden von OpenAI, Google und Black Forest Labs (FLUX) nebeneinander, behält, worin sie sich einig sind, und markiert, wo sie sich widersprechen.

<Callout type="objectives" items={[
  "Einen Medien-Prompt mit der Anatomie schreiben, die jeder Anbieterleitfaden empfiehlt",
  "Wissen, welche Steuerungen API-Parameter sind und keine Worte (Größe, Dauer, Transparenz, Anzahl)",
  "„Ohne X“ je Anbieter richtig handhaben, denn die Leitfäden sind sich uneins",
  "Lesbaren Text in ein Bild oder Video bekommen",
  "Ohne Kollateralschäden bearbeiten und Referenzbilder nach Nummer und Rolle einsetzen",
  "Video steuern: Einzelshot oder Schnitte, Timing, Audio, Dialog",
]} />

<VerifyNote lastVerified="2026-12-28" source="https://developers.openai.com/api/docs/guides/image-generation">
Erstellt aus den unter „Quellen“ aufgeführten offiziellen Leitfäden, gelesen am 2026-12-28: OpenAIs Leitfaden zur Bildgenerierung und das Prompting-Cookbook zu GPT-Image-2.6, Googles Seite zur Bildgenerierung mit Nano Banana, die Video-Seite zu Gemini Omni Flash und der Imagen-Prompt-Leitfaden (Vertex AI) sowie der Prompting-Leitfaden zu FLUX 3 Image von Black Forest Labs. **Modellnamen und Limits ändern sich in der Medien-KI monatlich.** Zwei Beispiele aus 2026: OpenAI hat die Sora-2-Videos-API am 2026-09-24 ohne Eins-zu-eins-Ersatz abgeschaltet (laut [OpenAIs Deprecations-Seite](https://developers.openai.com/api/docs/deprecations)), und Googles Gemini API hat die Veo 3.1 Preview durch Gemini Omni Flash ersetzt (laut der [Video-Seite der Gemini API](https://aistudio.google.com/docs/video)). Die Techniken unten sind der dauerhafte Teil; aktuelle Modell-IDs und Zahlen findest du auf der Seite des jeweiligen Anbieters. Die Hilfecenter von Midjourney und Runway blockieren automatisiertes Lesen und sind daher hier nicht zitiert.
</VerifyNote>

## Worte, Parameter oder ein Referenzbild?

Die erste Entscheidung bei jeder Steuerung ist, *wohin* sie gehört. Die Leitfäden sind sich darin einig, und ein Fehler ist der häufigste Grund, warum ein „guter“ Prompt scheitert.

```mermaid
flowchart TD
    A[Something you want to control] --> B{Is it a setting?<br/>size, aspect ratio, duration,<br/>transparency, number of outputs}
    B -- yes --> P[Set the API parameter.<br/>Prose alone won't do it]
    B -- no --> C{Can you show it?<br/>a face, a product, a style}
    C -- yes --> R[Attach a reference image<br/>and name its role in the prompt]
    C -- no --> D{Is this an edit<br/>of an existing output?}
    D -- yes --> E[Short prompt: change only X,<br/>keep everything else the same]
    D -- no --> W[Describe it in words:<br/>subject, setting, style, light, camera]
```

Konkrete Fälle aus den Leitfäden:

- **Die Dauer ist ein Parameter.** OpenAIs (inzwischen archivierter) Sora-Leitfaden sagte es klar: „make it longer“ im Prompt bewirkt nichts; die Länge wurde über den Parameter `seconds` gesetzt. Auch Gemini Omni Flash nimmt die Dauer in `response_format` entgegen.
- **Transparenz ist ein Parameter.** OpenAI und Google sagen beide, setze den Parameter `background` auf transparent und beschreibe nur das Motiv. Wer in Worten ein „Schachbrettmuster“ oder einen „transparenten Hintergrund“ verlangt, bekommt ein *gemaltes* Schachbrett, und das ist kein Alphakanal. OpenAI rät außerdem, das dekodierte Alpha vor dem Ausliefern zu prüfen.
- **Das Seitenverhältnis ist ein Parameter, aber der Prompt muss dazu passen.** Der FLUX-Leitfaden zeigt, warum: Ein Ultrabreitformat braucht Inhalt über die ganze Breite („Klippen auf der einen Seite, Meer auf der anderen“). Derselbe Prompt in 9:16 gepresst hat keinen Platz für beide Seiten.
- **Die Anzahl ist ein Parameter.** Googles Einschränkungen halten fest, dass Nano Banana nicht immer die in Prosa verlangte Bildanzahl liefert; nutze die Anzahl-Einstellung der Anfrage, wo es sie gibt (bei OpenAI `n`).

## Die Anatomie, die jeder Leitfaden empfiehlt

Ohne das Anbieter-Branding ist die empfohlene Struktur dieselbe: **was es ist, was drin ist, wie es aussieht und wofür es gedacht ist.**

| Element | Was du schreibst | Warum (aus den Leitfäden) |
| --- | --- | --- |
| Zuerst das Medium | „Schwarzweiß-Filmfotografie“, „flache Vektorillustration“, „3D-Render“ | Die Start-Captions von FLUX stellen Medium und Stil an den Anfang; OpenAI sagt, „photorealistic“ oder „real photograph“ ausdrücklich zu nennen, wenn du das willst |
| Motiv und Platzierung | wer oder was, und *wo* jedes Ding sitzt | FLUX: Nutze Sätze für Beziehungen, etwa wer was hält und was hinter was steht |
| Szenerie | Ort, Tageszeit, Hintergrund | Googles Imagen-Leitfaden: von Motiv, Kontext und Hintergrund, Stil ausgehen |
| Licht | Quelle, Richtung, weich oder hart | Alle drei Leitfäden behandeln Beleuchtung als primäre Steuerung |
| Kamera | Einstellungsart, Winkel, Objektiv | Google und FLUX nutzen beide Einstellungs- und Objektivsprache; OpenAI nennt Kameraangaben Aussehenshinweise, keine exakte Physik |
| Zweck | „ein Logo für eine hochwertige, minimalistische Hautpflegemarke“ | Googles Best Practices zu Nano Banana: Erkläre die Absicht; sie verändert das Ergebnis |

Zwei Regeln, die gegensätzlich klingen, es aber nicht sind:

- **Kurze Prompts funktionieren.** FLUX 3 Image erweitert einen kurzen Prompt selbst zu einer detaillierten Caption; der archivierte Sora-Leitfaden merkte an, dass kurze Prompts dem Modell mehr kreative Freiheit lassen.
- **Detail verschafft Kontrolle.** Googles Best Practices sagen, hyperspezifisch zu sein. Die Auflösung, die FLUX direkt ausspricht: **Schreibe nur mehr zu den Details, die du kontrollieren willst.** Alles, was du weglässt, entscheidet das Modell.

Lass Lobwörter weg. Der FLUX-Leitfaden weist darauf hin, dass seine detaillierten Captions kein „beautiful“, „iconic“ oder „masterpiece“ enthalten: Jede Formulierung benennt etwas, auf das du im Bild zeigen könntest.

<PromptCard title="Ein strukturierter Bild-Prompt (funktioniert bei allen drei Anbietern)">{`Medium: Photorealistic product photograph, studio lighting.
Subject: A matte black ceramic coffee mug on a pale oak table,
handle facing right, steam rising from the coffee.
Setting: Plain warm-gray backdrop in one color, morning window light from the left.
Camera: 45-degree angle, 85mm lens look, shallow depth of field.
Purpose: Hero image for an online shop product page.
Text: The mug's side reads "SLOW MORNING" in small white sans-serif capitals.
No other text anywhere in the image.

API settings (not prose): aspect ratio 4:5, one output per request, PNG.`}</PromptCard>

## Negativ-Prompts: Die Leitfäden sind sich uneins

Hier geht anbieterübergreifender Rat meist schief. Das sagt jede Quelle tatsächlich:

| Quelle | Gibt es ein Negativ-Prompt-Feld? | Was der Leitfaden rät |
| --- | --- | --- |
| FLUX 3 Image | Nein | Ersetze jede Verneinung durch das, was da sein soll: „eine leere Promenade“, nicht „keine Menschenmengen“ |
| Gemini-Bild (Nano Banana) | Kein eigenes Feld | „Semantische Negativ-Prompts“: Beschreibe die Szene positiv, zum Beispiel „eine leere, menschenleere Straße“ |
| Imagen (Vertex-AI-Prompt-Leitfaden) | Ja | Liste im Negativ-Feld die unerwünschten Dinge schlicht auf („wall, frame“), ohne „no“ oder „don't“ |
| Gemini Omni Flash (Video) | Nein; der Parameter wird nicht unterstützt | Kurze Verneinungen *im Prompt* funktionieren: „No dialogue“, „No extra sound effects“ |
| OpenAI GPT Image | Nein | Nutze ausdrückliche Ausschlüsse, wo sie zählen: „no extra text“; bei Bearbeitungen nenne, was nicht erscheinen darf, etwa Logos oder Wasserzeichen |

**Regel, die zu allen fünf passt:** Beschreibe bei *Szeneninhalt*, was du sehen willst, statt was du nicht willst (ein leerer Raum, ein klarer Himmel, offenes Haar). Behalte das ausdrückliche „no X“ für *einzelne Extras*, die das Modell von sich aus hinzufügen könnte: zusätzlicher Text, Dialog, Soundeffekte, Wasserzeichen. Und schicke nie das Wort „no“ in ein eigenes Negativ-Feld.

## Text richtig hinbekommen

Die Textdarstellung hat sich stark verbessert, aber jeder Leitfaden behandelt sie weiterhin als das riskanteste Element.

<Steps items={[
  {title: "Die genauen Worte zitieren", body: "OpenAI und FLUX sagen beide: Setze den zu rendernden Text in Anführungszeichen, damit das Modell die zu druckenden Worte von der umgebenden Beschreibung trennt."},
  {title: "Sagen, wo und wie es aussieht", body: "Position (oben mittig, auf dem Schild, auf der Tasse) plus Typografie (fette Serifenlose, handgeschrieben) und Größe. Der Imagen-Leitfaden ergänzt, dass die Platzierung nicht exakt ist: beschreibe sie, verlass dich nicht darauf."},
  {title: "Extras verbieten", body: "OpenAI empfiehlt, „no extra text“ hinzuzufügen. Bei Video rät Google, festzulegen, was Schilder und Kennzeichen im Hintergrund sagen sollen, sonst erfindet das Modell Text."},
  {title: "Kurz halten, seltene Namen buchstabieren", body: "Der Imagen-Leitfaden empfiehlt höchstens 25 Zeichen und maximal zwei oder drei Phrasen. OpenAI rät, ungewöhnliche Markennamen Buchstabe für Buchstabe zu buchstabieren und für kleinen Text mittlere oder hohe Qualität zu nutzen."},
  {title: "Jedes Zeichen prüfen", body: "OpenAIs Leitfaden sagt, erzeugten Text, Beschriftungen und Zahlen zu prüfen. Google merkt an, dass Gemini am besten arbeitet, wenn du zuerst den Text erzeugst und dann das Bild dazu anforderst."},
]} />

## Bearbeiten ohne Kollateralschäden

Alle drei Anbieter konvergieren auf dieselbe Bearbeitungsdisziplin:

- **Eine Änderung benennen und den Rest schützen.** Googles Nano-Banana-Beispiel: „Update this infographic to be in Spanish. Do not change any other elements of the image.“ OpenAI: „change only X“ schreiben und dann auflisten, was erhalten bleiben soll (Identität, Geometrie, Layout, Licht, Beschriftungen).
- **Bearbeitungs-Prompts kurz halten.** Googles Omni-Flash-Leitfaden warnt, dass zu beschreibende Bearbeitungs-Prompts unbeabsichtigte Änderungen verursachen. Sein Beispiel schreibt eine lange Bitte, ein Telefon zu entfernen, um in „Make the phone invisible. Keep everything else the same.“
- **In Runden iterieren, nicht neu starten.** Google nennt Multi-Turn-Konversation „den empfohlenen Weg zu iterieren“; Google und OpenAI erlauben beide, an die vorherige Ausgabe anzuknüpfen (`previous_interaction_id` bei Googles Interactions API, `previous_response_id` bei OpenAIs Responses API), statt erneut hochzuladen.
- **Pixelgenau identisch heißt Compositing.** OpenAIs Cookbook ist deutlich: Ein Prompt kann nicht garantieren, dass unberührte Bereiche identisch bleiben. Brauchst du das, setze die freigegebene Bearbeitung selbst in das Original zurück.

<PromptCard title="Muster für Bearbeitungs-Prompts">{`Change only: the jacket color, from navy to forest green.
Keep exactly the same: the person's face and pose, the background,
the lighting, the framing, and the text on the sign.`}</PromptCard>

## Referenzbilder: nummerieren und jedem eine Rolle geben

OpenAIs Leitfaden sagt, jeder Referenz eine Nummer und eine Rolle zuzuweisen (Motiv, Stil, Kleidung, Hintergrund). FLUX' Leitfaden sagt, Eingaben nach Position zu benennen, „image 1“, „image 2“. Dieselbe Idee: Das Modell kann nicht raten, welches Bild das Gesicht und welches die Farbpalette ist.

<PromptCard title="Prompt mit mehreren Referenzen">{`Image 1 is the product: keep its shape, label and color exactly.
Image 2 is the style reference: match its soft pastel palette and paper texture.
Image 3 is the background location.
Create a flat-lay of the product from image 1, on a table in the setting
from image 3, rendered in the style of image 2.`}</PromptCard>

Wie viele Referenzen ein Modell akzeptiert, schwankt stark und ändert sich mit jedem Release (Googles neueste Nano-Banana-Modelle nennen bis zu 14; Gemini Omni Flash nennt bis zu 6 für Video). Prüfe die aktuelle Seite, bevor du einen Workflow um eine Zahl herum entwirfst.

## Video: Einstellungen, Timing, Ton

Video bringt Zeit, Kamerabewegung und Audio hinzu. Der aktuelle Google-Leitfaden und OpenAIs archivierter Sora-Leitfaden stimmen im Handwerk überein:

- **Einzelshot oder Schnitte entscheiden.** Gemini Omni Flash liefert standardmäßig einige Einstellungen mit eigener Erzählung. Für eine einzelne Szene musst du es verlangen: „single continuous shot“, „no scene cuts“.
- **Ein Kamera-Setup, eine Handlung, ein Lichtrezept pro Einstellung.** Die Regel des Sora-Leitfadens; Multi-Shot-Prompts sind in Ordnung, wenn jeder Shot-Block klar abgegrenzt bleibt.
- **Die Beats takten.** Omni Flash akzeptiert natürliche Sprache („After 3 seconds, a woman enters“) oder ein Timecode-Skript. Der Sora-Leitfaden taktete Bewegung in Zählzeiten („four steps to the window, pauses“).
- **Das Audio vorgeben, sonst wählt das Modell.** Omni Flash erzeugt standardmäßig einen Soundtrack; beschreibe die gewünschte Musik oder sage „No dialogue“. Der Sora-Leitfaden hielt Dialog kurz in einem beschrifteten Block: Ein 4-Sekunden-Clip fasst ein bis zwei kurze Zeilen.
- **Für wiederkehrende Figuren identische Formulierungen verwenden.** Der Sora-Leitfaden warnte, dass kleine Formulierungsänderungen die Identität zwischen Einstellungen verändern können; ein Referenzbild ist der stärkere Anker, wo unterstützt.
- **Kürzere Clips folgen Anweisungen besser.** Der Sora-Leitfaden deutete an, dass zwei aneinandergefügte kurze Clips einen langen schlagen können.

<PromptCard title="Video-Prompt mit Timecodes (im Stil von Gemini Omni Flash)">{`[0-4s] Continuous handheld shot: a cyclist rides through a rain-wet street
at dusk, neon signs reflecting in puddles.
[4-8s] Same shot, no cut: she brakes at a red light and looks up at the sky.
[8-10s] Camera slowly pushes in on her face as the light turns green.
Sound: rain hiss, distant traffic, a soft synth pad. No dialogue.
Single continuous shot, no scene cuts.`}</PromptCard>

## Claude den Prompt schreiben lassen

Claude erzeugt keine Bilder oder Videos, ist aber ein starker Prompt-Autor für die Modelle, die es tun (siehe [KI-Mediengenerierung](/docs/foundations/ai-media-generation)). Gib ihm das Briefing und die Regeln dieser Seite:

<PromptCard title="In Claude einfügen">{`Write a prompt for [image or video] generation on [tool name].
Brief: [what it's for, audience, the scene].

Rules:
- Start with the medium, then subject and placement, setting, light, camera, purpose.
- Describe only things visible in the frame. No praise words like "stunning".
- Describe absent things positively (empty, clear, plain) instead of "no X",
  except a final line forbidding extra text, dialogue or watermarks.
- Quote any text to render and say where it goes and how it looks.
- For video: say single shot or list cuts with [0-4s] timecodes, and describe the audio.
- After the prompt, list the API settings separately: aspect ratio or size,
  duration, transparency, number of outputs.`}</PromptCard>

## Häufige Fehler

<Callout type="warning" items={[
  "Einstellungen in Prosa: „mach es 20 Sekunden lang“, „transparenter Hintergrund“, „gib mir 4 Versionen“. Nutze die Parameter.",
  "„no cars“ in den Bild-Prompt eines Modells ohne Negativ-Feld schreiben. Beschreibe stattdessen die leere Straße.",
  "Lange, beschreibende Bearbeitungs-Prompts. Sie ändern Dinge, die du behalten wolltest; nenne eine Änderung und schütze den Rest.",
  "Unbeschriftete Referenzbilder. Nummeriere sie und gib jedem eine Rolle.",
  "Gerendertem Text oder Zahlen vertrauen, ohne jedes Zeichen zu prüfen.",
  "Eine Modell-ID aus einem Blogbeitrag kopieren. Allein 2026 wurden sowohl OpenAIs Sora-API als auch Googles Veo 3.1 Preview in der Gemini API abgeschaltet.",
]} />

<Quiz title="Teste dich selbst" questions={[
  {
    q: "Du möchtest einen 16-Sekunden-Clip, und dein Prompt sagt „make the video 16 seconds long“. Was sagt die Anleitung?",
    options: [
      "Das funktioniert bei jedem Videomodell",
      "Die Dauer ist ein API-Parameter; sie in Prosa zu nennen setzt sie nicht",
      "Füge „please“ hinzu, dann gehorcht es",
      "Schreibe die Länge in den Negativ-Prompt"
    ],
    answer: 1,
    explain: "OpenAIs Sora-Leitfaden sagte, „make it longer“ im Prompt bewirke nichts, und Gemini Omni Flash nimmt die Dauer in response_format entgegen. Einstellungen gehören in Parameter."
  },
  {
    q: "Welcher Prompt entfernt bei FLUX 3 Image am besten Menschenmengen aus einer Strandszene?",
    options: [
      "„A seaside promenade, no crowds“",
      "„crowds“ ins Feld negative_prompt schreiben",
      "„An empty seaside promenade at dawn“",
      "„A seaside promenade, don't show people, avoid crowds“"
    ],
    answer: 2,
    explain: "FLUX 3 Image hat kein Negativ-Prompt-Feld, und sein Leitfaden sagt, stattdessen zu beschreiben, was den Raum füllt: eine leere Promenade."
  },
  {
    q: "Du brauchst ein Logo mit transparentem Hintergrund. Was raten OpenAI und Google beide?",
    options: [
      "Im Prompt einen Schachbrett-Hintergrund verlangen",
      "Den Parameter background auf transparent setzen und nur das Motiv beschreiben",
      "Einen weißen Hintergrund verlangen und ihn später entfernen",
      "Einen Negativ-Prompt mit „background“ verwenden"
    ],
    answer: 1,
    explain: "Ein gemaltes Schachbrett ist kein Alphakanal. Beide Anbieter nutzen einen background-Parameter (mit PNG- oder WebP-Ausgabe) und sagen, nur das Motiv zu beschreiben."
  },
]} />

<Flashcards cards={[
  { front: "Wohin gehört das Seitenverhältnis?", back: "In den API-Parameter, und der Prompt sollte dazu passen: Gib einem breiten Format etwas, das seine Breite füllt." },
  { front: "Semantischer Negativ-Prompt", back: "Googles Begriff dafür, die gewünschte Szene positiv zu beschreiben („eine leere, menschenleere Straße“), statt aufzulisten, was auszuschließen ist." },
  { front: "Muster für Bearbeitungs-Prompts", back: "Ändere nur X. Halte alles andere gleich. Kurz schlägt beschreibend: Lange Bearbeitungs-Prompts verursachen unbeabsichtigte Änderungen." },
  { front: "Textdarstellung in einer Zeile", back: "Genaue Worte zitieren, Position und Typografie nennen, zusätzlichen Text verbieten, kurz halten, dann jedes Zeichen prüfen." },
  { front: "Referenzbilder", back: "Jedes nummerieren und ihm eine Rolle geben: Motiv, Stil, Kleidung, Hintergrund." },
  { front: "Einzelshot bei Gemini Omni Flash", back: "Standardmäßig entstehen mehrere Einstellungen. Verlange „single continuous shot, no scene cuts“, wenn du nur eine willst." },
]} />

<Callout type="tip" items={[
  "Einstellungen sind Parameter. Looks, die du zeigen kannst, sind Referenzen. Alles andere sind Worte.",
  "Zuerst das Medium, dann Motiv und Platzierung, Szenerie, Licht, Kamera, Zweck. Detail nur dort, wo du Kontrolle willst.",
  "Abwesendes positiv beschreiben; „no X“ für Extras wie Text, Dialog und Wasserzeichen aufsparen.",
  "Bearbeitungen: eine Änderung, den Rest schützen, in Runden iterieren.",
]} />

## Quellen

- OpenAI — Image generation guide: https://developers.openai.com/api/docs/guides/image-generation
- OpenAI Cookbook — GPT-Image-2.6 prompting guide: https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide
- OpenAI Cookbook — Sora 2 prompting guide (archiviert): https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide
- OpenAI — Deprecations (Abschaltung der Sora-2-Videos-API am 2026-09-24): https://developers.openai.com/api/docs/deprecations
- Google — Nano Banana image generation (Prompting-Leitfaden, Best Practices, Einschränkungen): https://aistudio.google.com/docs/image-generation
- Google — Gemini Omni Flash video generation and prompt guide: https://aistudio.google.com/docs/omni
- Google — Video generation in the Gemini API: https://aistudio.google.com/docs/video
- Google Cloud — Imagen prompt and image attribute guide: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/img-gen-prompt-guide
- Black Forest Labs — FLUX prompting guide: https://docs.bfl.ai/guides/prompting_summary
- Black Forest Labs — FLUX technical parameters (Negativ-Prompts, Seitenverhältnis): https://docs.bfl.ml/guides/prompting_unified_technical

## Weiter

- [Generative Medien: Bild, Audio, Video](/docs/models/generative-media-image-audio-video) — die Landkarte der Tools, offen vs. geschlossen, sowie Rechte und Herkunft
- [Prompts zwischen Modellen übertragen](/docs/models/porting-prompts-across-models) — dieselbe Disziplin für Textmodelle
- [KI-Erklärvideos: die codegesteuerte Pipeline](/docs/models/ai-explainer-videos-code-driven) — wenn generiertes Video das falsche Werkzeug ist und ein Programm die Frames zeichnen sollte
