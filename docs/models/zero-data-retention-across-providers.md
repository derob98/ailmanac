# Zero Data Retention Across Providers: What It Actually Covers

> Source: https://derob98.github.io/ailmanac/docs/models/zero-data-retention-across-providers · AILmanac (CC BY 4.0) · last verified 2026-12-23

ZDR is a per-feature, per-organization, per-platform setting, not one switch you flip. What it means on Anthropic, OpenAI, Google Vertex and OpenRouter: ineligible features that still succeed, the web search version that quietly opts out, an OpenRouter default that permits safety retention, and what OpenRouter's new Verified ZDR audit adds.

<LevelBadge level="advanced" />

"We have ZDR" is one of the most common sentences in AI procurement, and one of the least precise.
Every major provider offers some form of **Zero Data Retention**, and each defines it
differently. Each one also applies it **per feature**, **per organization or project**, and
**per platform**. A request can succeed under a ZDR agreement and still leave a copy of your data
somewhere, without returning an error.

On **21 December 2026** OpenRouter launched **Verified ZDR**. It is a tier above its existing ZDR
label: providers must pass a quarterly independent audit of their code and infrastructure, or a
major vendor security assessment. That launch asks the question this page answers: *what stands
behind the ZDR promise you're relying on, and where does it stop?*

<Callout type="objectives" items={[
  "Explain why ZDR is scoped per feature, per org/project and per platform, and why a request that succeeds proves nothing",
  "Spot the Anthropic features that sit outside ZDR, including the web search and web fetch versions that opt out by default and the one-line fix",
  "Know what OpenAI's ZDR forces (store=false) and what it still keeps (stateful endpoints, flagged images, temporary background state)",
  "Know which Google Vertex features store data even when you want zero retention, and why a ZDR approval doesn't carry from a direct API to a cloud",
  "Configure OpenRouter so zdr=true actually means ZDR only, and know what Verified ZDR adds on top",
]} />

<VerifyNote lastVerified="2026-12-23" source="Anthropic 'API and data retention', OpenAI 'Data controls in the OpenAI platform', Google Cloud 'Vertex AI and zero data retention', OpenRouter ZDR docs and the 21 Dec 2026 Verified ZDR announcement" />

## The mental model: ZDR is a matrix, not a switch

Before the provider details, keep three facts in mind. They hold on every provider covered below.

1. **ZDR covers endpoints and features, not your account.** The plain inference call is almost
   always eligible. Stateful features are not: batch jobs, file storage, hosted code containers,
   server-side conversation objects and agent sessions. They exist to keep data, so they keep it.
2. **Ineligible features are usually not blocked.** Anthropic says it outright: under ZDR,
   "don't rely on the API to block the feature." Calling an ineligible feature means the data it
   handles falls under that feature's normal retention policy. Your request still returns
   `200 OK`.
3. **ZDR doesn't travel.** It is enabled for one organization, project or cloud project at a
   time. Anthropic doesn't extend it to new organizations under the same account. Google states
   that a ZDR approval on the direct Anthropic or OpenAI API doesn't apply when you call the same
   models through Vertex.

There is also a fourth fact that every provider writes into its policy: **flagged content is the
exception.** ZDR removes *routine* storage. It doesn't remove abuse-response retention. The
[safety-pipeline view](/docs/security/who-reads-your-ai-chats-safety-review-escalation) covers that
side in depth. This page covers the feature and routing side.

## Anthropic: three arrangements and a feature table

Anthropic now documents **three** data-handling arrangements for the Claude API:

- **Legacy ZDR.** Prompts and responses aren't stored at rest after the response returns, except
  where needed for legal compliance or to combat misuse. You get it through sales or your account
  team, and it is enabled per organization.
- **Enterprise Frontier Safeguards (EFS ZDR).** In beta. Under EFS, "not stored" means not stored
  *by Anthropic*: the safety data is sealed and written to **your own** storage instead. EFS is
  also the route to using some Covered Models without Anthropic retaining data.
- **HIPAA readiness.** A broader set of safeguards for PHI, not immediate deletion. If you handle
  PHI, this is the arrangement Anthropic points you to, and you don't also need ZDR.

### Features outside ZDR

These features all use the API you already call, and the API won't stop you from using them:

| Feature | ZDR eligible? | What is kept |
| --- | --- | --- |
| Messages, token counting, prompt caching, citations, PDFs inline, memory tool (client-side), bash/text-editor/computer-use (client-side) | Yes | Nothing after the response (prompt-cache KV data stays in memory for the cache TTL) |
| Structured outputs / `strict: true` tools | Yes (qualified) | The **JSON schema** is cached for up to 24 hours after last use |
| Cache diagnostics | Yes (qualified) | A short-lived fingerprint of hashes and token-count estimates |
| Batch API | **No** | 29-day retention |
| Files API | **No** | Until you delete the file or it expires |
| Code execution / programmatic tool calling | **No** | Container data up to 30 days |
| MCP connector, Agent Skills | **No** | Standard policy |
| Message threads | **No** | Held encrypted in memory, deleted within 1 hour of last use |
| Managed Agents (Anthropic-hosted) | **No** | Session transcripts persist until you delete them |
| Console / Workbench | **No** | Not covered at all |

The qualified row for structured outputs is easy to miss. Anthropic's HIPAA guidance says
compiled schemas are cached separately from message content and **don't get the same
protections**. Keep sensitive values out of property names, `enum` values, `const` values and
`pattern` regexes, and put them in the message instead.

### The web search gotcha

Anthropic's newer server tools, **`web_search_20260209`** and **`web_fetch_20260209`** and later
versions, are **not ZDR-eligible by default**. The reason is dynamic filtering. You switch it off
per tool with `"allowed_callers": ["direct"]`, which puts the tool back under ZDR. If your
integration upgraded to the new tool version for its better results, it may have stepped out of
ZDR in the same change.

```json
{
  "type": "web_search_20260209",
  "name": "web_search",
  "allowed_callers": ["direct"]
}
```

Two smaller Anthropic details are useful to know:

- **ZDR organizations can't call the API from a browser.** Cross-origin (CORS) requests are
  rejected, so route calls through your own backend.
- **Covered Models need retention.** Fable, Mythos and, since 21 December, **Opus 5.6** require
  30-day retention unless your org qualifies to use them under ZDR. A request from a ZDR org
  without that returns a `400 invalid_request_error` (Mythos returns a `404`). The usual fix is a
  separate workspace with 30-day retention turned on. The model-side details are in the
  [Opus 5.6 field guide](/docs/models/opus-5-6-sonnet-5-6-field-guide).

## OpenAI: ZDR versus Modified Abuse Monitoring

OpenAI's default is that abuse-monitoring logs, which can contain prompts and responses, are kept
for **up to 30 days**. Approved customers choose one of two controls, for the whole organization
or for each project:

- **Modified Abuse Monitoring** keeps your content out of abuse logs on all endpoints. The full
  platform still works.
- **Zero Data Retention** does the same, and also **forces `store` to `false`** on `/v1/responses`
  and `/v1/chat/completions`, even when the request sends `store: true`.

What ZDR doesn't change at OpenAI:

- **Stateful endpoints keep state.** Conversations, ChatKit threads, Assistants/threads, vector
  stores, files, fine-tuning and `/v1/agents` are all marked *not* ZDR-eligible. They keep data
  until it is deleted. Assistants objects are removed **30 days after** you delete them, and kept
  **indefinitely** if you never do.
- **Flagged images and files are kept.** Every image and file input is scanned for CSAM, and a
  positive hit is kept for manual review *even under ZDR*.
- **Some state is temporary.** Prompt caching can keep encrypted KV tensors on GPU-local storage
  for up to 24 hours. Background-mode responses are written to disk for roughly 10 minutes so you
  can retrieve them. Hosted containers (code interpreter, hosted shell, hosted skills) write to
  ephemeral storage while they're alive.
- **Project settings can opt out.** A project can be set to **None**, which disables the
  org-level control for that project. Audit project settings, not just the org.

OpenAI also reserves the right to make specific models ineligible for ZDR for specific customers,
with advance written notice. This is called "Safety Retention" or "Private Retention with Private
Safety Processing", depending on the arrangement. ZDR on one model today doesn't guarantee ZDR on
every model.

## Google Vertex: features that store by default

Google's page on Vertex and ZDR is mostly a list of things you have to turn off or avoid.

- **Grounding with Google Search** stores derived queries and context for up to **3 days**, and
  Google says there is no way to disable that. Its recommended alternative for ZDR is Web
  Grounding for Enterprise.
- **Grounding with Google Maps** stores prompts, context and output for **30 days**, also with no
  opt-out.
- **Implicit caching is on by default and has two tiers.** In-memory caching keeps data for up to
  24 hours. **Durable caching** spills derived KV data to encrypted storage **at rest** when memory
  fills, and is also deleted within 24 hours. If your policy forbids data at rest, turn off durable
  caching per project, or turn off caching entirely.
- **Session resumption** for the Live API keeps session data for up to 24 hours when enabled. It
  is off by default.
- **Request-response logging** to BigQuery is off by default. Turning it on stores data, by design.

Partner models on Vertex follow their own provider's rules, and the rules don't carry over:

- **Claude Opus 5.6, Fable and Mythos models** are designated Advanced AI. Google logs their
  prompts and responses for up to **30 days** by default. Getting ZDR for Fable and Mythos on
  Vertex means enrolling the **Google Cloud project** in Anthropic's EFS. Google tells you to
  contact your account team about Opus 5.6.
- **OpenAI flagship models on Vertex** are also logged for 30 days by default. Google is explicit
  that **setting `store: false` doesn't enable ZDR there**. ZDR has to be approved for each project.

<Callout type="warning" title="Same model, different platform, different retention">
Moving a workload from a provider's direct API to the same model on a cloud marketplace (or the
other way round) is a data-retention change. Re-check retention as part of the migration, not
after it.
</Callout>

## OpenRouter: tiers, defaults and Verified ZDR

A router adds a layer: the routing decision is where ZDR gets enforced. OpenRouter labels every
endpoint with one of these data policies:

| Tier | Meaning |
| --- | --- |
| **Retention and Training** | May be stored and trained on under the provider's policy |
| **Provisional** | New or unverified provider. Not treated as ZDR, and off unless you opt in |
| **Safety Retention** | May keep prompts and responses, *whether flagged or not*, only for abuse prevention. Never trained on |
| **Standard ZDR** | Provider has attested to no retention. OpenRouter tests it continuously with canaries and fingerprinting |
| **Verified ZDR** | Standard ZDR plus a **quarterly independent audit** (or, for large clouds and first-party labs, a passed Stripe vendor security assessment) |

If OpenRouter can't establish a clear policy for an endpoint, it assumes the endpoint **retains
and trains**.

### The default that surprises people

When you enforce ZDR, through privacy settings, a guardrail or `provider.zdr: true` on a request,
you also choose whether **Safety Retention** endpoints count. If you never choose, **self-serve
accounts allow Safety Retention**, and only enterprise accounts default to ZDR only. So on a
self-serve account, `zdr: true` can still route to an endpoint that is allowed to keep your
prompts. This matters most for Google: since **18 October 2026**, Google requires Safety Retention
for its models on Vertex, keeping classifier-flagged prompts for up to 90 days. That means
**ZDR only** makes most Google models unavailable.

<Steps items={[
  {title: "Choose ZDR only, explicitly", body: "In OpenRouter privacy settings, set the Safety Retention choice to ZDR only for both groups (Google and All other models). On guardrails the fields are allow_safety_retention_google and allow_safety_retention_other. A guardrail can only be stricter than the account."},
  {title: "Enforce per model group if you need to", body: "Account and guardrail ZDR can be set per group (Anthropic, OpenAI, Google, SpaceXSI, all other) with the enforce_zdr_* fields. The legacy enforce_zdr field is deprecated."},
  {title: "Use the request flag as a floor", body: "provider.zdr: true is an OR with account and guardrail settings. It can switch ZDR on for one request but can never switch off enforcement set higher up."},
  {title: "Remember that tools are outside routing", body: "ZDR enforcement applies to inference routing only. Plugins and server tools such as web search can run on third-party services with their own retention. With ZDR enforced, the Firecrawl engine is rejected."},
  {title: "Turn on Verified ZDR for regulated data", body: "Verified ZDR restricts routing to endpoints with an audit or vendor-assessment badge (127 models on day one). Expect a smaller model pool."}
]} />

<PromptCard title="Per-request ZDR floor on OpenRouter">{`{
  "model": "<provider>/<model-slug>",
  "messages": [{ "role": "user", "content": "..." }],
  "provider": { "zdr": true }
}`}</PromptCard>

### What the Verified ZDR audit actually checks

The audit design is the part most worth borrowing, even if you never use OpenRouter. It begins
from an uncomfortable observation: a provider can attest to ZDR **in good faith and still retain
data by accident**, through an access log left on, a debug mode, a crash dump, a cache with no
expiry, or traffic mirroring. So the auditor:

- traces each request from the edge through load balancers, gateways and proxies to the inference
  engine, and records where content is visible in plaintext;
- reviews source code for every way content or **derived data** could leave memory, including logs,
  exception trackers, core dumps, metrics labels, queues, and hashes, embeddings or token counts
  that could be linked back to content;
- checks deployed config against the code with read-only cloud access, including log retention,
  storage lifecycle rules, swap and memory snapshots;
- where agreed, sends **canary values** through the system and searches for them afterwards.

Providers pay the auditor directly, so status can't be bought from OpenRouter. Auditors must
disclose any paid relationship with the provider in the previous 24 months, and the full report
goes to OpenRouter at the same time it goes to the provider. **Modal** is the first provider
through the audit path.

Two caveats. First, an audit is a snapshot, which is why it repeats every quarter and is backed by
continuous canary tests. Second, definitions still differ. OpenRouter doesn't count in-memory
prompt caching as retention, while Google's *durable* cache writes derived KV data at rest. Whether
a cached endpoint meets *your* definition is a question to put to that provider, not something to
infer from a badge. (That last point is our inference from comparing the two documents.)

## A five-minute ZDR audit for your own stack

<PromptCard title="Audit prompt: map my real data retention">{`You are auditing the data retention of an AI integration. For each call site in this codebase:
1. Name the provider, the platform (direct API, Bedrock, Vertex, Foundry, OpenRouter) and the endpoint.
2. List every feature used on that call: batch, files, code execution / hosted containers,
   server-side conversation state, MCP connector, web search or fetch (and the tool version),
   structured outputs, background mode, grounding, caching settings.
3. Flag any feature that is NOT eligible for zero data retention on that platform, and any
   sensitive values placed in JSON schemas.
4. Flag places where the same model is reached through two platforms with different retention.
Output a table: call site | platform | feature | ZDR eligible? | what is kept | fix.
Do not assume a 200 OK means the feature is covered.`}</PromptCard>

<Quiz questions={[
  {
    q: "Your Anthropic org has Legacy ZDR. A developer adds the Batch API to cut costs, and every request succeeds. What happened to the data?",
    options: ["The API would have rejected batches under ZDR, so nothing changed", "Batch is outside ZDR: those jobs follow the 29-day batch retention policy", "Batch inherits ZDR because it uses the Messages format", "Only metadata is kept"],
    answer: 1,
    explain: "Anthropic marks the Batch API as not ZDR-eligible (29-day retention) and warns not to rely on the API to block ineligible features. A successful request is not proof of coverage."
  },
  {
    q: "You upgraded to web_search_20260209 on a ZDR organization. What do you need to stay ZDR-eligible?",
    options: ["Nothing, web search is always eligible", "Set \"allowed_callers\": [\"direct\"] on the tool to turn off dynamic filtering", "Switch to the Batch API", "Enable HIPAA readiness"],
    answer: 1,
    explain: "The 20260209 and later web search and web fetch versions aren't ZDR-eligible by default because of dynamic filtering. allowed_callers: [\"direct\"] turns that off."
  },
  {
    q: "On a self-serve OpenRouter account you send provider.zdr: true and never changed the Safety Retention setting. Which endpoints can serve the request?",
    options: ["Verified ZDR endpoints only", "ZDR endpoints only", "ZDR endpoints plus Safety Retention endpoints", "Any endpoint that doesn't train"],
    answer: 2,
    explain: "If you never choose, self-serve accounts allow Safety Retention, and enterprise accounts default to ZDR only. Pick ZDR only explicitly to exclude them."
  },
  {
    q: "You call an OpenAI flagship model through Vertex and set store: false. Is that ZDR?",
    options: ["Yes, store: false is the ZDR switch", "Only if your direct OpenAI org has ZDR", "No: Google says store: false doesn't enable ZDR there, and ZDR must be approved for each Google Cloud project", "Yes, because Google never logs partner models"],
    answer: 2,
    explain: "Advanced AI models on Vertex are logged up to 30 days by default. Direct-API ZDR approvals don't carry over, and store: false doesn't change that."
  },
  {
    q: "Which Vertex feature stores data with no way to turn the storage off?",
    options: ["In-memory implicit caching", "Grounding with Google Search (derived queries for up to 3 days)", "Session resumption", "Request-response logging"],
    answer: 1,
    explain: "Google says Search grounding logs can't be disabled, and points to Web Grounding for Enterprise for ZDR. Caching can be turned off, and session resumption and request-response logging are off by default."
  }
]} />

<Flashcards title="ZDR vocabulary" cards={[
  {front: "Modified Abuse Monitoring (OpenAI)", back: "Keeps your content out of abuse logs on all endpoints while the full platform keeps working. Unlike ZDR, it doesn't force store=false."},
  {front: "Safety Retention (OpenRouter)", back: "Prompts and responses may be kept, flagged or not, only for abuse prevention and never for training. Allowed under zdr=true on self-serve accounts unless you choose ZDR only."},
  {front: "Verified ZDR", back: "OpenRouter tier from 21 Dec 2026: Standard ZDR plus a quarterly independent code and infrastructure audit (or a Stripe vendor assessment for big clouds and labs)."},
  {front: "EFS ZDR (Anthropic)", back: "Enterprise Frontier Safeguards: Anthropic doesn't store the data, and sealed safety data goes to customer-owned storage. Route to some Covered Models without Anthropic retention. Beta."},
  {front: "Covered Models", back: "Anthropic models that need 30-day retention unless the org qualifies for ZDR: Fable and Mythos 5.x and Opus 5.6."},
  {front: "Durable caching (Vertex)", back: "Implicit cache tier that writes derived KV data at rest when memory fills, deleted within 24h. On by default, can be turned off per project."}
]} />

<Callout type="takeaways" items={[
  "ZDR applies per feature, per org or project, and per platform. The basic inference call is covered and stateful features generally aren't, and they don't return an error",
  "On Anthropic, check the tool version: the 20260209 web search and fetch tools need allowed_callers: [\"direct\"] to stay under ZDR. Keep sensitive values out of JSON schemas",
  "On OpenAI, ZDR forces store=false, but stateful endpoints, flagged images and short-lived background or cache state remain",
  "On Vertex, Search and Maps grounding store data with no opt-out, and durable caching writes at rest by default. Direct-API ZDR doesn't carry over",
  "On OpenRouter, choose ZDR only explicitly. Verified ZDR is the first public, repeating audit of whether a ZDR promise matches how the systems behave",
]} />

## Sources & further reading

- [Anthropic — API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention): Legacy ZDR, EFS ZDR, HIPAA readiness, the feature eligibility table, Covered Models and the web search and fetch dynamic-filtering exception
- [Anthropic — Enterprise Frontier Safeguards overview](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview): customer-owned storage of sealed safety data
- [OpenAI — Data controls in the OpenAI platform](https://developers.openai.com/api/docs/guides/your-data): ZDR vs Modified Abuse Monitoring, the per-endpoint retention table, CSAM image exception, background mode and caching state
- [Google Cloud — Vertex AI and zero data retention](https://cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention): grounding storage, implicit and durable caching controls, partner-model ZDR for Claude and OpenAI
- [OpenRouter — Zero Data Retention docs](https://openrouter.ai/docs/guides/features/zdr): data-policy tiers, Safety Retention defaults, per-model-group and per-request enforcement, caching stance, BYOK and private endpoints
- [OpenRouter — Introducing Verified ZDR (21 Dec 2026)](https://openrouter.ai/blog/announcements/verified-zdr/): the audit program, the ZDR definition auditors test against, and the qualification paths

## Next

- [Who reads your AI chats: safety review and escalation](/docs/security/who-reads-your-ai-chats-safety-review-escalation): the other half of ZDR, where flagged content goes and why classification still runs
- [AI gateways: LiteLLM, OpenRouter, Portkey, Vercel](/docs/models/ai-gateways-litellm-openrouter-portkey): where routing-level ZDR enforcement fits in a multi-provider stack
- [Server-side conversation state across providers](/docs/models/server-side-conversation-state): the stateful features that are the most common way out of ZDR
