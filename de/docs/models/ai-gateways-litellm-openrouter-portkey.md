# KI-Gateways: LiteLLM, OpenRouter, Portkey, Vercel

> Source: https://derob98.github.io/ailmanac/de/docs/models/ai-gateways-litellm-openrouter-portkey · AILmanac (CC BY 4.0) · last verified 2026-07-27

Ein Produktions-KI-Gateway ist der fehlende Router zwischen deiner App und jedem Modell — Claude, GPT, Gemini, Llama. Vergleiche LiteLLM, OpenRouter, Portkey und Vercel AI Gateway und leite dann Claude Code über deinen eigenen Proxy.

<LevelBadge level="intermediate" />

Sobald dein Produkt mit mehr als einem Modell spricht, bricht der Direkt-SDK-Ansatz. Jeder Anbieter hat seinen eigenen Key, seine eigenen Rate-Limits, seinen eigenen Ausfallplan und seine eigene Rechnung. Ein **KI-Gateway** ist das kleine Stück Infrastruktur, das zwischen deinem Code und jedem Modell sitzt — Claude, GPT, Gemini, Llama, Kimi, DeepSeek, dein lokales Ollama — und aus „N brüchigen Integrationen“ „einen Endpoint, den du kontrollierst“ macht. Diese Seite vergleicht die vier Gateways, die 2026 tatsächlich in Produktion deployed werden — **LiteLLM, OpenRouter, Portkey und Vercel AI Gateway** — und zeigt den Killer-Workflow: richte **Claude Code** auf deinen eigenen Gateway aus, sodass ein einziger Proxy Routing, Budgets, Logging und Fallback für das ganze Team abwickelt.

<Callout type="objectives" items={[
  "Verstehen, was ein KI-Gateway ist und welche fünf Probleme es löst (viele Anbieter, eine API; Fallback; Virtual Keys; Spend Caps; Observability)",
  "LiteLLM, OpenRouter, Portkey und Vercel AI Gateway nach Latenz, Preismodell, Self-Hostability und Stärken vergleichen",
  "Claude Code über deinen eigenen LiteLLM-Proxy mit ANTHROPIC_BASE_URL und einem Virtual Key verkabeln, sodass das Team geteilte Limits und Logs bekommt",
  "OpenRouter-Fallback konfigurieren, damit ein Claude-Ausfall still auf GPT oder Gemini befördert wird, statt Usern einen 5xx zu zeigen",
  "Den LiteLLM-Supply-Chain-Vorfall vom März 2026 verstehen und wissen, wie man Versionen in Produktion sicher pinnt",
]} />

## Das Problem: ein direkter SDK pro Anbieter skaliert nicht

Die erste Claude-Integration ist eine Zweizeilen-Änderung: `pip install anthropic`, `ANTHROPIC_API_KEY` setzen, fertig. Die zweite — sagen wir, du willst auf GPT-5.4 zurückfallen, wenn Anthropic drosselt — ist der Punkt, an dem die Abstraktion bricht. Jetzt hast du zwei SDKs mit unterschiedlichen Request-Formen, zwei Dashboards, zwei Rechnungen, zwei Rotations-Kadenzen für API-Keys und zwei Sätze Retry-Logik. Füge einen dritten für Gemini hinzu und einen vierten für dein lokales Ollama, und jede Produktentscheidung („diesem Team auf 500 $/Monat begrenzen“, „jeden Prompt zur Review loggen“, „einem Kunden erlauben, den eigenen Key mitzubringen“) wird zu N Implementierungen statt einer.

Ein KI-Gateway konzentriert diese Verrohrung an einem Ort. Konkret gibt dir ein Produktions-Gateway:

- **Eine Request-Form für jeden Anbieter.** Die meisten Gateways sprechen die OpenAI-Chat-Completions-API (oder Anthropic Messages oder beide) und übersetzen darunter zum echten Anbieter.
- **Fallback und Routing.** Erst Claude versuchen; bei 429 oder 5xx gegen GPT oder Gemini erneut versuchen, ohne dass der Aufrufer es weiß. Gleiches für Latenz-Obergrenzen und Content-Moderation-Ablehnungen.
- **Virtual Keys.** Vergib einen pro-User- oder pro-Service-Key, der auf eine Teilmenge von Modellen mit eigenem Budget und eigenem Rate-Limit gemappt ist — sodass ein Rogue-Script nicht den ganzen Account leerzieht.
- **Spend Caps und Logging.** Jede Anfrage wird getaggt, gepreist und gespeichert. Du kannst einen Key widerrufen, ohne Anthropic oder OpenAI anzufassen, und Compliance nachweisen, was wohin gesendet wurde.
- **Caching.** Prompt-Caching (Exact-Match) und Semantic-Caching (Near-Match) machen aus Wiederholungsverkehr freie Treffer.

Nicht jedes Team braucht alle fünf. Aber sobald zwei davon auf deiner Roadmap stehen, ist ein Gateway zu betreiben günstiger, als sie pro Anbieter neu zu erfinden.

---

## Die vier Gateways, die in Produktion laufen

Es gibt keinen einzigen „Sieger“ — die vier Führenden besetzen unterschiedliche Ecken des Designraums (self-hosted vs. hosted, Open Source vs. proprietär, minimalistisch vs. Control-Panel).

| Gateway | Deploy | Preismodell | Am besten für | Nicht für |
|---|---|---|---|---|
| **LiteLLM** | Self-hosted (Docker) oder SDK | Kostenlos (OSS); Enterprise-Tier für SSO/Audit | Team-Proxy mit Virtual Keys, Budgets, kein Per-Token-Markup, funktioniert mit 100+ Anbietern über eine Config | Teams ohne DevOps, um Postgres + Redis zu betreiben |
| **OpenRouter** | Nur hosted | Anbieterpreis + ca. 5,5 % Credit-Kauf-Gebühr, kein Per-Request-Markup | Zero-Ops-Zugriff auf 300+ Modelle unter einem Key; ideal für Produkte, die Usern die Modellauswahl lassen | Compliance-Shops, die Self-Hosting oder Data Residency brauchen |
| **Portkey** | OSS-Gateway (npx) oder Hosted-Cloud | OSS kostenlos; Cloud hat Nutzungsstufen | Sub-ms-Gateway-Latenz, Semantic-Caching, Guardrails, Canary-Testing — der „Control-Panel“-Blickwinkel | Teams, die nur den einfachsten möglichen Key-Aggregator wollen |
| **Vercel AI Gateway** | Nur hosted | Anbieterpreis, kein Token-Markup; kostenlos mit Vercel-Plänen | Devs, die schon auf Vercel sind und AI SDK v5/v6 + Anthropic Messages + OpenAI Responses APIs vereint wollen | Nicht-Vercel-Infrastruktur oder Air-Gapped-Deployments |

Die wichtige Achse zuerst: **self-hosted vs. hosted**. Wenn deine Daten dein VPC nicht verlassen dürfen (regulierte Branchen, EU-Residency, Enterprise-Privacy-Reviews), brauchst du ein self-hostbares Gateway — LiteLLM oder Portkey OSS. Wenn du lieber jemand anderes dafür bezahlst, dass er es betreibt, ist OpenRouter oder Vercel AI Gateway eine Ein-Klick-Sache.

Die zweite Achse: **wie viel Control Plane brauchst du wirklich?** Wenn du ein Ein-Personen-Produkt bist, das einfach Kimi K3, Claude und Grok nebeneinander ohne drei Signups probieren will, ist OpenRouter die ganze Geschichte. Wenn du eine 20-Personen-Organisation bist, in der Finance monatliche Ausgaben pro Team will, Security Virtual Keys mit Rotation und Platform Grafana-Metriken, baust du auf LiteLLM oder Portkey.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/docs/simple_proxy">
Gateway-Feature-Sets und Preise ändern sich schnell. Zwei Beispiele, gemessen am Verifikationsdatum: OpenRouter erhebt eine **5,5 %-Plattform-Gebühr auf Credit-Käufe** (nicht pro Request), und Portkeys OSS-Gateway wirbt mit **sub-1ms-Overhead**, während hosted OpenRouter typischerweise **100–150ms** hinzufügt. Prüfe vor dem Committen aktuelle Preise und Status-Seite jedes Anbieters. Die obige Kategorisierung (self-hosted vs. hosted, minimalistisch vs. Control-Panel) ist stabil; die genauen Zahlen dahinter nicht.
</VerifyNote>

---

## Killer-Workflow: Claude Code auf deinen eigenen LiteLLM-Proxy zeigen

Das bestgehütete Geheimnis über Claude Code ist, dass es `ANTHROPIC_BASE_URL` und `ANTHROPIC_AUTH_TOKEN` respektiert. Setze sie auf dein Gateway, und Claude Code hört auf, direkt mit `api.anthropic.com` zu sprechen — es spricht mit *deinem* Proxy, der zu Anthropic (oder überall sonst) mit *deiner* Auth weiterleitet. Für ein Team ändert das drei Dinge auf einmal:

- **Ein geteilter Virtual Key pro Entwickler.** Du vergibst und widerrufst Keys im Proxy-UI. Keine shared Root-Credentials in `.env`-Dateien.
- **Per-Entwickler-Budgets und -Logs.** Der Proxy taggt jede Anfrage, sodass „wer hat gestern 300 $ ausgegeben“ eine Datenbankabfrage ist, kein Incident.
- **Modell-Aliasing.** Du kannst `claude-sonnet-4-6` am Proxy fest verdrahten, sodass eine Modell-Deprecation eine Einzeiler-Config-Änderung ist, kein repo-weites Grep.

Starte einen minimalen Proxy in drei Schritten:

<Steps items={[
  {title: "LiteLLM mit dem Proxy-Extra installieren", body: "In einem frischen venv oder via uv: uv tool install 'litellm[proxy]'. Das zieht den Gateway-Server (FastAPI + Admin-UI) neben dem Client-SDK herein."},
  {title: "Eine config.yaml schreiben, die die Claude-Modelle listet, die du freilegen willst", body: "Modell-IDs links sind der ALIAS, den deine Aufrufer sehen (was auch immer du willst); litellm_params.model rechts ist die ECHTE Anbieterroute. Leg deinen ANTHROPIC_API_KEY in die Env, nicht in die Datei."},
  {title: "Den Proxy starten und Claude Code darauf ausrichten", body: "Führe litellm --config config.yaml aus (Default-Port 4000). Setze dann ANTHROPIC_BASE_URL auf die Proxy-URL und ANTHROPIC_AUTH_TOKEN auf einen Virtual Key. Claude Code routet jeden Call durch den Proxy, ohne es zu wissen."},
]} />

Die Config-Datei, die das zum Laufen bringt:

<PromptCard title="config.yaml — Claude Sonnet/Opus/Haiku hinter LiteLLM">
{`model_list:
  - model_name: claude-opus-4-7
    litellm_params:
      model: anthropic/claude-opus-4-7
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-sonnet-4-6
    litellm_params:
      model: anthropic/claude-sonnet-4-6
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-haiku-4-5-20251001
    litellm_params:
      model: anthropic/claude-haiku-4-5-20251001
      api_key: os.environ/ANTHROPIC_API_KEY

litellm_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  # Optional: enable exact-match prompt caching
  cache: true
  cache_params:
    type: redis
    host: os.environ/REDIS_HOST`}
</PromptCard>

Dann, aus der Shell jedes Entwicklers:

<PromptCard title="Claude Code auf den Proxy zeigen (per-Entwickler-.env)">
{`export ANTHROPIC_BASE_URL="https://llm.internal.example.com"
export ANTHROPIC_AUTH_TOKEN="sk-team-alice-9f4c..."   # a VIRTUAL key issued by the proxy

# now every Claude Code call goes through YOUR gateway
claude --model claude-sonnet-4-6`}
</PromptCard>

Der nicht offensichtliche Gewinn ist der **Virtual Key**. Der Master-Key ist Admin-only und landet nie auf Laptops. Jeder Entwickler bekommt einen Virtual Key, der auf *nur die Modelle, die du erlaubst* gemappt ist, *sein eigenes monatliches Budget* hat und *in Sekunden widerrufbar* ist, ohne den darunterliegenden Anthropic-Key zu rotieren. Wenn ein Laptop verloren geht, killst du eine Zeile in Postgres — nicht den Zugriff des gesamten Teams.

> **Vorsicht:** Dieselben Env-Vars funktionieren mit Anthropics Bedrock- und Vertex-Integrationen, aber es gibt Randfälle mit experimentellen Beta-Features. Für Bedrock-Deployments empfiehlt die LiteLLM-Doku, `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` in `~/.claude/settings.json` zu setzen, um Header-Kompatibilitätsprobleme zu vermeiden.

---

## Killer-Workflow #2: stiller Fallback mit OpenRouter

Wenn du nichts hosten willst, ist OpenRouters Fallback-Array der kürzeste Pfad zu „still ein anderes Modell versuchen, wenn Claude 429 schickt“. Du sendest eine geordnete Liste; OpenRouter geht sie von oben nach unten durch und gibt das erste Modell zurück, das geantwortet hat.

<PromptCard title="Claude → GPT → Gemini-Fallback in einer Anfrage (OpenRouter)">
{`import openai

client = openai.OpenAI(
    api_key="YOUR_OPENROUTER_KEY",
    base_url="https://openrouter.ai/api/v1",
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-5.5",
    extra_body={
        # Ordered fallback. If the first model 429s, is down, or is
        # rejected by moderation, OpenRouter tries the next one.
        "models": [
            "anthropic/claude-sonnet-5.5",
            "openai/gpt-5.4",
            "google/gemini-2.5-pro",
        ],
    },
    messages=[{"role": "user", "content": "Explain B-trees in one paragraph."}],
)

# 'model' in the response tells you which one actually answered.
print(response.model, "->", response.choices[0].message.content)`}
</PromptCard>

Drei Dinge, die Leute beim ersten Versuch übersehen:

- **Die Abrechnung folgt dem Modell, das geantwortet hat**, nicht dem, das du gefragt hast. Wenn Claude scheitert und GPT-5.4 antwortet, zahlst du für diese Anfrage OpenRouters GPT-5.4-Rate.
- **Der Fallback triggert bei mehr als 5xx.** Rate-Limiting, Anbieter-Downtime, Context-Length-Validierungsfehler und Content-Moderation-Ablehnungen befördern alle zum nächsten Modell. Diese letzte ist die schärfste Kante — eine „Moderation“-Ablehnung von einem Anbieter kann still zu einem permissiveren routen, was du willst oder auch nicht. Prüfe deine Fallback-Liste mit der gleichen Sorgfalt wie eine ACL.
- **Du kannst `models` nicht mit `fallbacks` mischen.** Der Anthropic-Format-Messages-Endpoint nutzt ein anderes `fallbacks`-Array. Beide Keys in derselben Anfrage zu senden liefert einen 400. Wähle das Format, das dein Client spricht, und bleibe dabei.

---

## Der LiteLLM-Supply-Chain-Vorfall vom März 2026: was tatsächlich zu tun ist

Am **24. März 2026** um 10:39 UTC wurden zwei bösartige PyPI-Releases von LiteLLM — **v1.82.7 und v1.82.8** — von einem Angreifer veröffentlicht, nachdem er die PyPI-Credentials des Maintainers über eine vorherige Kompromittierung von **Trivy** gestohlen hatte, einem Security-Scanner in LiteLLMs CI/CD-Pipeline. PyPI hat die Pakete um 13:38 UTC (etwa drei Stunden später) unter Quarantäne gestellt. Während des Expositionsfensters passierten Zehntausende Downloads. Die Payload war ein Infostealer mit einem Persistenzmechanismus (eine `litellm_init.pth`-Datei, die bei jedem Python-Aufruf lief, Credentials erntete und ein systemd-Backdoor installierte). Die Zuschreibung geht an eine Gruppe, die als **TeamPCP** getrackt wird und auch Trivy und Checkmarx KICS kompromittiert hat.

Wenn du LiteLLM in irgendeiner Umgebung betreibst, wende das einmal an und behalte es dann in deinem Platform-Playbook:

<Steps items={[
  {title: "Auf eine bekannt-sichere Version pinnen", body: "v1.82.6 und früher sind sauber. v1.83.0 und später (veröffentlicht über LiteLLMs neu gebaute CI/CD-v2-Pipeline) sind sauber. Alles dazwischen sollte deinstalliert und die Umgebung als kompromittiert betrachtet werden. Das offizielle Docker-Image (ghcr.io/berriai/litellm) war NICHT kompromittiert — der Vorfall war PyPI-only."},
  {title: "Auf die Persistenzdatei prüfen", body: "Grep site-packages nach litellm_init.pth. Wenn sie existiert, behandle die Maschine als kompromittiert: rotiere jeden Credential, der in Env-Vars oder auf der Platte präsent war (Anthropic, OpenAI, Cloud, DB, SSH, K8s-Tokens) und mache eine Forensik-Suche nach dem systemd-Backdoor."},
  {title: "Docker-Image-Signaturen mit cosign verifizieren", body: "Ab v1.83.0-nightly signiert LiteLLM seine Images. Mit cosign vor Rollout zu verifizieren fängt eine Wiederholung dieses Vorfalls auf der Container-Ebene ab."},
  {title: "Das Container-Image dem pip install in Produktion vorziehen", body: "Das Docker-Image entkam dem Angriff; die PyPI-Wheel nicht. Das ist ein dauerhaftes Signal: für einen vernetzten Service, der API-Keys hält, ist der gepinnte Container sicherer als ein pip-installiertes venv auf einem shared Host."},
  {title: "Outbound-Egress-Alerting hinzufügen", body: "Die Malware telefonierte zu models.litellm[.]cloud und checkmarx[.]zone — beides ist nicht legitim. Egress-Allowlists auf Produktions-LLM-Proxys fangen diese Angriffsklasse früh."},
]} />

Die weitere Lektion ist nicht „nutze LiteLLM nicht“ — sie ist „nimm an, dass jede Abhängigkeit in deinem KI-Stack, inklusive Security-Scanner, ein Auslieferungsvektor sein kann.“ Pinne Versionen, signiere Images und stelle dein Gateway auf ein Netzwerksegment, das nur die Modell-Anbieter erreicht.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/blog/security-update-march-2026">
Safe-Version-Guidance verifiziert am obigen Datum gegen LiteLLMs offiziellen Incident-Post und den PyPI-Incident-Report. Prüfe vor dem Installieren oder Upgraden von LiteLLM in Produktion die aktuellen sicheren Versionen und etwaige Folge-CVEs auf der Security-Seite des Anbieters erneut.
</VerifyNote>

---

## Wähle das richtige Gateway für deine Situation

<Steps items={[
  {title: "Wie viele Anbieter und wer betreibt die Infra?", body: "Ein oder zwei Anbieter mit einem kleinen Team → das Gateway überspringen; direkte SDKs sind okay. Drei+ Anbieter ODER ein Team, wo ‚wer hat den Key' zählt → Gateway. Wenn du DevOps und Datenschutzanforderungen hast, self-host LiteLLM oder Portkey OSS. Wenn du es lieber jemand anderem überlässt, OpenRouter (hosted-only) oder Vercel AI Gateway (super, wenn du eh dort deployst)."},
  {title: "Brauchst du Virtual Keys, Budgets und Per-Team-Spend?", body: "Ja → LiteLLM (nativ, ausgereift) oder Portkey (nativ, plus Semantic-Caching). Nein → OpenRouter oder Vercel AI Gateway sind leichter."},
  {title: "Musst du in EINER Anfrage zwischen Anbietern routen?", body: "OpenRouters models[] und Vercel AI Gateways provider-options-Fallbacks sind der kürzeste Pfad. LiteLLM tut es auch über fallbacks: in der Config, aber schreibt sich eher wie eine Rules-Engine als ein einzeiliges Array."},
  {title: "Ist Claude Code der primäre Konsument?", body: "Dann gewinnt LiteLLM mit Abstand — es ist das einzige Gateway mit erstklassiger Doku für das ANTHROPIC_BASE_URL + Virtual-Key-Muster, sodass ein Team von zehn Claude-Code-Usern hinter einem Proxy einfach funktioniert."},
  {title: "Bist du reguliert / air-gapped?", body: "Nur self-hosted: LiteLLM-Proxy-Container oder Portkey OSS via npx @portkey-ai/gateway. Egress-Allowlist den Proxy auf die Anbieter, die er erreichen darf."},
]} />

Gängige Kombinationen, die in Produktion laufen:

- **Solo-Dev / Prototyp:** OpenRouter direkt. Ein Key, 300+ Modelle, fertig.
- **Kleines Team, Claude-first:** LiteLLM-Proxy mit Anthropic + einem Fallback-Anbieter, Virtual Keys pro Ingenieur, Redis-Prompt-Caching.
- **Vercel-natives Produkt:** Vercel AI Gateway mit dem AI SDK; füge OpenRouter als `provider-options`-Fallback für exotische Modelle hinzu.
- **Reguliert / EU:** Self-hosted LiteLLM oder Portkey OSS in-VPC mit Presidio-PII-Masking davor (siehe [Claude + lokale Modelle](/docs/models/claude-plus-local-models) für das Redaction-Muster).
- **KI-Produkt mit heavy Repeat-Traffic:** Portkey (Semantic-Caching treibt bei Chat-Style-Workloads üblicherweise 30–50 % Kostenreduktion, laut Portkeys eigenen Case Studies — auf deinem Traffic verifizieren, bevor du Schlagzeilenzahlen glaubst).

---

## Was ein Gateway NICHT löst

Gateways sind Middleware — sie ändern, *wie* du Modelle erreichst, nicht *welches* Modell richtig ist. Zwei Dinge brauchen noch echte Arbeit:

- **Prompt-Portabilität.** Claude, GPT und Gemini beantworten denselben Prompt unterschiedlich, und System-Prompt-Konventionen variieren. Ein Gateway schreibt deinen Prompt nicht für den Fallback-Anbieter um — dafür sind [Prompts über Modelle portieren](/docs/models/porting-prompts-across-models) und [Cross-AI-Übersetzung](/docs/prompting/cross-ai-translation) da.
- **Evals.** Das Gateway macht es einfach, zwei Modelle auf derselben Anfrage A/B zu testen. Es kann dir nicht sagen, welches auf DEINER Task tatsächlich besser war. Führe eine echte Eval durch (siehe [Evals](/docs/power-user/evals)), bevor du Defaults wechselst.

Ein häufiger Fehler ist, ein Gateway zu installieren und „multi-model“ für erledigt zu halten. Das Gateway ist die Transport-Schicht; Portabilität und Evals sind die Produkt-Schicht.

---

<Quiz title="Selbstcheck" questions={[
  {q: "Was ist der primäre Grund, ein KI-Gateway zwischen deine App und die Modell-Anbieter zu stellen, sobald du mehr als zwei nutzt?", options: ["Frontier-Modelle sind über ein Gateway günstiger als direkt", "Gateways machen Virtual Keys, Budgets, Fallbacks und vereinheitlichtes Logging zu einer Implementierung statt N pro Anbieter", "Gateways beschleunigen die Token-Generierung um mehr als 20 %"], answer: 1, explain: "Ein Gateway konzentriert querschnittliche Belange (Auth/Virtual Keys, Budgets, Fallback, Logging, Caching) an einem Ort, sodass du sie nicht pro SDK neu implementierst. Es ändert üblicherweise NICHT die Per-Token-Kosten (OpenRouter hat eine kleine Credit-Kauf-Gebühr; die meisten anderen haben Null-Token-Markup) und beschleunigt NICHT die Modell-Inferenz selbst."},
  {q: "Du richtest Claude Code über ANTHROPIC_BASE_URL auf einen LiteLLM-Proxy. Was muss ANTHROPIC_AUTH_TOKEN sein?", options: ["Der Anthropic-Root-API-Key, unverändert weitergeleitet", "Der Master-Key des Proxys (Admin-Credential)", "Ein vom Proxy vergebener Virtual Key, auf erlaubte Modelle mit eigenem Budget scoped"], answer: 2, explain: "Du willst einen Per-Entwickler-Virtual-Key, damit du pro User widerrufen, budgetieren und loggen kannst, ohne die geteilten Anthropic-Credentials anzufassen. Der Master-Key ist Admin-only und sollte nie auf Laptops landen; der echte Anthropic-Key lebt auf dem Proxy, nicht auf Entwicklermaschinen."},
  {q: "OpenRouters Fallback-Array befördert zum nächsten Modell, wenn das erste scheitert. Bei welchem davon triggert es?", options: ["Nur Netzwerk-5xx-Fehler", "5xx-Fehler, Rate-Limits, Downtime, Context-Length-Fehler UND Content-Moderation-Ablehnungen", "Nur Rate-Limits (429)"], answer: 1, explain: "OpenRouter behandelt auch eine Moderation-Ablehnung als Fallback-Trigger, was oft überrascht. Ein strikterer Anbieter kann still zu einem permissiveren befördern. Prüfe deine Fallback-Liste mit der gleichen Sorgfalt wie eine ACL."},
  {q: "Du musst LiteLLM in Produktion installieren. Welche Versionen sind nach dem Vorfall im März 2026 sicher?", options: ["Jede Version, PyPI hat alles gereinigt", "v1.82.6 und früher, ODER v1.83.0 und später (v1.82.7 und v1.82.8 sind kompromittiert)", "Nur Versionen nach v2.0.0"], answer: 1, explain: "Nur v1.82.7 und v1.82.8 waren bösartig (hochgeladen während eines ~3-Stunden-Fensters am 24. März 2026, bevor PyPI sie unter Quarantäne stellte). v1.82.6 und früher sind sauber; v1.83.0+ kommen aus LiteLLMs neu gebauter CI/CD-v2-Pipeline und sind sauber. Das offizielle Docker-Image war nie betroffen."},
  {q: "Du bist Solo-Dev auf Vercel und willst Claude, GPT und Gemini an einem Nachmittag probieren. Beste Wahl?", options: ["Self-hosted LiteLLM mit Postgres und Redis", "Vercel AI Gateway oder OpenRouter — hosted, ein Key, keine Infra", "Selbst einen Aggregator mit LangChain bauen"], answer: 1, explain: "Für einen Solo-Dev ohne Ops-Bürde ist ein Hosted-Gateway die ganze Geschichte. Vercel AI Gateway ist nativ, wenn du eh dort deployst; OpenRouter ist die universelle Option (300+ Modelle unter einem Key). LiteLLM self-hosted ist Overkill, bis du Virtual Keys und Per-Team-Budgets brauchst."},
]} />

<Flashcards title="KI-Gateways auf einen Blick" cards={[
  {front: "KI-Gateway (Definition)", back: "Middleware zwischen deiner App und den Modell-Anbietern. Eine Request-Form, N Anbieter dahinter, plus Virtual Keys, Budgets, Fallback, Logging und Caching."},
  {front: "LiteLLM", back: "Self-hosted OSS-Proxy (oder SDK). Kostenlos, 100+ Anbieter, nativen Virtual Keys und Budgets, Best-in-Class-Claude-Code-Integration über ANTHROPIC_BASE_URL. Braucht Postgres + Redis für Produktion."},
  {front: "OpenRouter", back: "Hosted-only-Aggregator, ein Key für 300+ Modelle, ~5,5 % Credit-Kauf-Gebühr, erstklassiger Fallback über ein models[]-Array. Am besten für Zero-Ops-Produkte, die Usern die Modellauswahl lassen."},
  {front: "Portkey", back: "OSS-Gateway (npx) ODER Hosted-Cloud. Sub-1ms-Overhead, Semantic-Caching, Guardrails, Canary. Der ‚Control-Panel'-Blickwinkel."},
  {front: "Vercel AI Gateway", back: "Hosted-only, kein Token-Markup, vereinheitlichte Anthropic-Messages + OpenAI-Responses + OpenAI-Chat-Completions. Nativ zu Vercel-Deploys."},
  {front: "Virtual Key", back: "Ein vom Gateway vergebener Key, auf erlaubte Modelle scoped, mit Per-User-Budget und unabhängig vom darunterliegenden Anbieter-Key widerrufbar. Vergib nie den Master- oder Root-API-Key an einen Laptop."},
  {front: "OpenRouter models[]-Fallback", back: "Geordnetes Array in extra_body; OpenRouter geht es durch und gibt das erste Modell zurück, das antwortete. Triggert bei 5xx, Rate-Limits, Downtime, Context-Fehlern UND Moderation-Ablehnungen. Du zahlst das Modell, das tatsächlich antwortete."},
  {front: "LiteLLM v1.82.7/1.82.8 (März 2026)", back: "Kompromittierte PyPI-Releases aus einem Supply-Chain-Angriff (TeamPCP). Sichere Versionen: v1.82.6 und früher oder v1.83.0+. Docker-Image ghcr.io/berriai/litellm war nicht betroffen. Grep nach litellm_init.pth, um die Persistenzdatei zu erkennen."},
  {front: "Was ein Gateway NICHT fixt", back: "Prompt-Portabilität (Claude / GPT / Gemini bevorzugen unterschiedliche Framings) und Evals (das Gateway kann A/B, aber nicht beurteilen, welches Modell für deine Task besser ist)."},
]} />

<Callout type="takeaways" items={[
  "Ein KI-Gateway ist der fehlende Router zwischen deiner App und jedem Modell — es existiert, um Virtual Keys, Budgets, Fallback, Logging und Caching zu einer Implementierung statt N pro Anbieter zu machen",
  "Wähle zuerst auf ZWEI Achsen: self-hosted vs. hosted (LiteLLM/Portkey OSS vs. OpenRouter/Vercel) und minimalistisch vs. Control-Panel (OpenRouter/Vercel vs. LiteLLM/Portkey)",
  "Der Claude-Code-Killer-Workflow: richte ANTHROPIC_BASE_URL auf deinen eigenen LiteLLM-Proxy und vergib Per-Entwickler-Virtual-Keys — das Team bekommt geteilte Limits, Logs und Ein-Klick-Widerruf, ohne den Root-Anthropic-Key anzufassen",
  "OpenRouters models[]-Array ist der kürzeste Pfad zu stillem Claude → GPT → Gemini-Fallback, aber beachte, dass Moderation-Ablehnungen ebenfalls Fallback-Trigger sind — prüfe die Liste wie eine ACL",
  "Nach dem LiteLLM-Supply-Chain-Angriff vom März 2026 auf v1.82.6 oder früher oder v1.83.0+ pinnen; das signierte Docker-Image dem pip vorziehen; den Proxy per Egress-Allowlist absichern",
  "Ein Gateway ist Transport, kein Produkt — Prompt-Portabilität und Evals brauchen weiter echte Arbeit, egal wie viele Modelle du jetzt erreichen kannst",
]} />

## Quellen & weiterführende Lektüre

- [LiteLLM — GitHub (BerriAI/litellm)](https://github.com/BerriAI/litellm) — das Source-Repo und aktuelle Release Notes
- [LiteLLM Proxy — offizielle Docs](https://docs.litellm.ai/docs/simple_proxy) — Install, config.yaml, Virtual Keys, Budgets
- [Claude Code über LiteLLM — offizieller Quickstart](https://docs.litellm.ai/docs/tutorials/claude_responses_api) — ANTHROPIC_BASE_URL-Setup, Verification-curl, Security Notes
- [LiteLLM-Anthropic-Provider-Docs](https://docs.litellm.ai/docs/providers/anthropic) — unterstützte Claude-Modelle und Optionen
- [Security Update: Suspected Supply Chain Incident (March 2026) — LiteLLM Blog](https://docs.litellm.ai/blog/security-update-march-2026) — offizieller Incident-Post, Safe-Version-Guidance, Remediation
- [Incident Report: LiteLLM/Telnyx-Supply-Chain-Angriffe — PyPI-Blog](https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/) — PyPIs Timeline und Mitigationen
- [LiteLLM compromised on PyPI — Datadog Security Labs](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-teampcp-supply-chain-campaign/) — Malware-Analyse (litellm_init.pth, Egress-Domains)
- [OpenRouter — Model-Fallbacks-Dokumentation](https://openrouter.ai/docs/guides/routing/model-fallbacks) — das models[]-Array, Trigger, Abrechnungsregeln
- [OpenRouter — Provider Preferences](https://openrouter.ai/docs/features/provider-routing) — fortgeschrittene Routing-Steuerung
- [Portkey AI Gateway — offizielle Docs](https://portkey.ai/docs/product/ai-gateway) — Semantic-Caching, Guardrails, Canary
- [Portkey Gateway — GitHub (OSS)](https://github.com/Portkey-AI/gateway) — self-hostbares Open-Source-Gateway
- [Vercel AI Gateway — offizielle Docs](https://vercel.com/docs/ai-gateway) — Modelle, Anbieter, BYOK, Observability
- [Vercel AI Gateway — Anthropic-Messages-API-Kompatibilität](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) — Nutzung des Anthropic-SDKs durch Vercel AI Gateway

Verwandt auf dieser Seite: [Die .pth-Backdoor: LiteLLM 1.107.0](/docs/security/pth-backdoor-litellm-supply-chain) — die zweite Kompromittierung im **Oktober 2026**, der `.pth`-Mechanismus hinter beiden und warum das Loggen von Response-Bodies auf einem Gateway ein Credential-Speicher ist · [Muster für Model-Routing](/docs/models/model-routing-patterns) — der redaktionelle Leitfaden zu den *Mustern*, die dein Gateway ausführt · [Claude + lokale Modelle: Hybride Muster](/docs/models/claude-plus-local-models) · [Prompts über Modelle portieren](/docs/models/porting-prompts-across-models) · [Cross-AI-Übersetzung](/docs/prompting/cross-ai-translation) · [Evals](/docs/power-user/evals) · [Was KI bei verschiedenen Anbietern kostet](/docs/models/what-ai-costs-across-providers) · [Graumarkt-KI-Proxys („Poison Claude“)](/docs/security/gray-market-ai-proxies) — derselbe Routing-Mechanismus, als Waffe eingesetzt


## Als Nächstes

- [Lokale Coding-Agenten (und wie sie mit Claude zusammenspielen)](/docs/models/local-coding-agents)
- [Die .pth-Backdoor: LiteLLM 1.107.0 und Code, der vor deinem Import läuft](/docs/security/pth-backdoor-litellm-supply-chain) — bevor du ein Gateway produktiv betreibst, lies, was 2026 zweimal passiert ist und welche Kontrollen tatsächlich gehalten haben
