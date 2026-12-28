# Inference Hooks : DLP inline pour Claude Enterprise

> Source: https://derob98.github.io/ailmanac/fr/docs/api/inference-hooks · AILmanac (CC BY 4.0) · last verified 2026-11-09

Le guide de l'opérateur pour les Inference Hooks de Claude Enterprise, désormais en disponibilité générale — le webhook HTTPS qui permet à votre serveur DLP d'autoriser ou de refuser chaque prompt ET chaque appel d'outil sur le chat, Claude Code, Cowork, M365 et Chrome, avant que le modèle n'agisse. Spécification complète, schéma des verdicts, signature, playbook de déploiement.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Ce que sont réellement les Inference Hooks — un POST HTTPS d'Anthropic vers un serveur que vous exploitez, ni un WebSocket ni un agent sur l'appareil",
  "Les DEUX événements de hook, maintenant que les hooks sont en disponibilité générale : un hook de prompt avant l'inférence, et un hook pré-appel d'outil avant l'exécution de tout outil d'une réponse",
  "Pourquoi un seul verdict tool_call couvre TOUS les appels d'outils de cette réponse — vous ne pouvez pas en autoriser certains et en refuser d'autres",
  "Le schéma du prompt frame — ce que voit exactement votre serveur de sécurité IA (et ce qu'il ne voit jamais : system prompts, raisonnement caché, octets bruts)",
  "Le JSON du verdict : allow, deny avec deny_reason, et pourquoi il n'existe délibérément pas d'action redact aujourd'hui",
  "Le modèle de signature — HMAC-SHA256 selon Standard Webhooks, les deux bugs de vérification qui piègent chaque première intégration, et le format du secret whsec_",
  "Les trois leviers opérationnels qui décident si les utilisateurs sont bloqués ou si le modèle reçoit du trafic non inspecté : timeout du verdict, gestion des échecs, et disjoncteur",
  "Un playbook de déploiement qui n'explose pas le premier jour — shadow mode → déploiement en pourcentage → exclusions par rôle → enforcement, dans cet ordre",
]} />

<VerifyNote lastVerified="2026-11-09" source="https://platform.claude.com/docs/en/manage-claude/inference-hooks">
**Les Inference Hooks sont désormais en disponibilité générale.** Les notes de version de la plateforme d'Anthropic ont consigné leur sortie de bêta le **20 octobre 2026**, et l'annonce de sécurité de Claude Enterprise du **5 novembre 2026** confirme que *les deux* types de hooks — hooks de prompt et hooks pré-appel d'outil — sont en disponibilité générale. Ils sont disponibles **uniquement pour les organisations Claude Enterprise** ; leur configuration exige la permission `organization:manage`, détenue seulement par Owner et Primary Owner. Restent hors périmètre : les **organisations Claude Platform (API)**, **Amazon Bedrock** et **Google Cloud**. Le mode vocal est désormais couvert *partiellement* — voir la matrice de couverture, et ne traitez pas les hooks comme votre seul contrôle vocal. Spécification canonique : [Inference hooks](https://platform.claude.com/docs/en/manage-claude/inference-hooks) · [Configure](https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration) · [Endpoint reference](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint).
</VerifyNote>

Annoncés en bêta le 5 août 2026 et **en disponibilité générale depuis octobre 2026**, les **Inference Hooks** sont la réponse de première main d'Anthropic à la question que se pose chaque équipe de sécurité après le déploiement d'un siège Claude Enterprise : *comment empêcher qu'un prompt contenant des données réglementées n'atteigne jamais le modèle ?* La réponse, jusqu'ici, était un proxy d'entreprise interceptant le trafic TLS vers `claude.ai` — fragile, incomplet, et aveugle à la CLI Claude Code. Les Inference Hooks déplacent le point d'application à l'intérieur du périmètre d'Anthropic : pour chaque prompt gouverné, Anthropic suspend l'inférence, envoie la transcription par POST à un serveur exploité par votre organisation, et attend un `allow` ou un `deny` avant que le modèle ne voie quoi que ce soit.

La disponibilité générale a apporté le changement le plus important pour le travail agentique : un **second événement de hook** qui se déclenche sur les appels d'outils, *après* que le modèle a décidé d'agir mais *avant* que quoi que ce soit ne s'exécute.

## La version en un paragraphe

Votre organisation met en place un endpoint HTTPS. Anthropic lui envoie chaque prompt gouverné — et, si vous activez **Validate tool calls**, chaque lot d'appels d'outils — sous forme de `POST` signé (Standard Webhooks HMAC-SHA256). Votre serveur renvoie `{"action": "allow"}` et l'inférence se poursuit, ou `{"action": "deny", "deny_reason": "..."}` et l'utilisateur voit la raison sans jamais atteindre le modèle. Une seule configuration couvre tous les produits Claude de l'organisation : chat, Claude Code, Cowork, Claude for Microsoft 365, Claude Tag, Claude in Chrome. Si votre serveur dépasse le délai ou renvoie une 500, votre réglage de **gestion des échecs** décide si la requête est bloquée ou poursuivie sans inspection. Déployez progressivement avec shadow mode + déploiement en pourcentage + exclusions par rôle avant d'activer **Enforce verdicts**.

## Les deux événements de hook

<Steps items={[
  {title: "Hook de prompt — type: « prompt »", body: "Se déclenche une fois pour chaque requête d'inférence gouvernée, avant le début de l'inférence. Le verdict couvre toute la transcription. C'est l'événement qui existait en bêta et celui par lequel commencent la plupart des intégrations."},
  {title: "Hook pré-appel d'outil — type: « tool_call »", body: "Se déclenche quand la réponse de Claude contient des appels d'outils, avant que N'IMPORTE LEQUEL ne s'exécute. Ne se déclenche que dans les organisations dont le réglage Validate tool calls est activé — il n'est pas impliqué par l'activation des hooks."},
  {title: "La contrainte qui façonne vos règles", body: "Un seul verdict tool_call s'applique à TOUS les appels d'outils de cette réponse. Anthropic est explicite : vous ne pouvez pas autoriser certains appels d'outils et en refuser d'autres. Votre règle doit être un jugement sur le lot — si un seul appel est inacceptable, vous refusez toute la réponse."},
  {title: "Les résultats d'outils reviennent par le hook de PROMPT", body: "Il n'y a pas d'événement distinct pour les résultats d'outils. Les résultats arrivent sous forme de blocs tool_result dans le prompt frame suivant : un contenu de forme exfiltration revenant d'un outil est donc détecté au tour suivant, pas à l'appel."}
]} />

Sur un frame `tool_call`, chaque bloc `tool_use` porte aussi un objet `tool_info` dont le type indique l'origine de l'outil : `platform`, `application`, `third_party` ou `client`. C'est le champ sur lequel brancher votre politique — un outil MCP `third_party` et un outil de plateforme de première main méritent un examen très différent. Voir [Empoisonnement d'outils MCP et rug pulls](/docs/security/mcp-tool-poisoning-and-rug-pulls) pour comprendre pourquoi.

Les appels d'outils passant par des skills, des plugins, des outils connectés, des serveurs MCP locaux et le code exécuté dans l'outil d'exécution de code sont tous dans le périmètre.

<Callout type="warning" items={[
  "Une poignée d'appels d'outils internes de claude.ai peuvent être omis des événements tool_call — lister les connecteurs ou skills, une suggestion de recherche web, un changement de modèle, la lecture de l'heure locale, la lecture des conversations et de la mémoire passées. Ils réapparaissent comme blocs tool_use dans le prompt frame SUIVANT, vous les voyez donc quand même ; vous ne pouvez simplement pas les bloquer au moment de l'appel.",
  "Les fonctionnalités gérées par Anthropic qui font leurs propres appels de modèle ne sont pas du tout gouvernées : analyses Claude Security (bêta), Code Review (aperçu de recherche) et smart reports. Ne supposez pas qu'une inspection à l'échelle de l'organisation couvre littéralement chaque inférence de votre tenant."
]} />

## Inference Hooks vs l'API Compliance

Les deux s'adressent au même public — les équipes sécurité, juridique et conformité de Claude Enterprise — mais opèrent aux deux extrémités du cycle de vie de la requête.

|                | Inference Hooks                                             | [API Compliance](https://platform.claude.com/docs/en/manage-claude/compliance-api) |
| -------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Quand**      | Inline, avant l'exécution de l'inférence                    | Après coup                                                                         |
| **Ce que ça fait** | Autorise ou refuse chaque requête gouvernée en temps réel | Récupère activité, conversations, fichiers, projets, utilisateurs pour audit et export |
| **Direction**  | Anthropic → votre serveur                                   | Vous → Anthropic                                                                   |
| **À utiliser pour** | Arrêter une fuite                                      | Prouver ce qui s'est passé                                                         |

La plupart des entreprises utiliseront les deux. Les hooks sont le fil piège ; l'API Compliance est le journal d'audit.

## Comment fonctionne l'aller-retour du verdict

<Steps items={[
  {title: "L'utilisateur envoie un prompt sur une surface gouvernée", body: "Un seul hook gouverne tous les produits Claude de l'organisation — chat claude.ai, Claude Code (web, bureau, CLI), Cowork, Claude for Microsoft 365, Claude Tag, Claude in Chrome — sur le web, le bureau, le mobile, la CLI et Slack. Les requêtes accessoires comme la génération du titre de conversation ne sont PAS envoyées."},
  {title: "Anthropic suspend l'inférence et envoie la transcription par POST à votre endpoint", body: "Un POST HTTPS vers l'URL configurée par votre administrateur. Les en-têtes incluent Content-Type: application/json, User-Agent: anthropic-dlp/1 et les trois en-têtes de signature Standard Webhooks (webhook-id, webhook-timestamp, webhook-signature)."},
  {title: "Votre serveur de sécurité IA vérifie la signature et évalue la transcription", body: "Calculez HMAC-SHA256 sur `{webhook-id}.{webhook-timestamp}.{octets bruts du corps}` avec le secret whsec_ décodé en base64. Rejetez tout ce qui s'écarte de plus de 5 minutes de votre horloge ou dont la signature ne correspond pas."},
  {title: "Votre serveur renvoie un verdict JSON avec HTTP 200", body: "Soit {\"action\": \"allow\"}, soit {\"action\": \"deny\", \"deny_reason\": \"...\"}. Anthropic lit au plus 64 Kio du corps de la réponse et ne suit PAS les redirections."},
  {title: "Anthropic applique le verdict", body: "Sur allow, l'inférence se poursuit normalement. Sur deny, l'utilisateur voit votre deny_reason suivi du message permanent configuré par votre administrateur ; le modèle ne voit jamais le prompt. Chaque refus est enregistré dans l'Activity Feed de l'organisation."},
]} />

Tout l'intérêt d'exécuter le dispositif sur les serveurs d'Anthropic plutôt que sur les appareils des utilisateurs est l'*uniformité* : une configuration, un serveur, et chaque requête gouvernée sur chaque surface est inspectée de la même façon. Il n'y a rien à installer sur les portables des employés et aucune intégration par application à garder synchronisée.

## Le prompt frame

Chaque requête est un corps JSON avec ces champs de premier niveau :

| Champ        | Type          | Description                                                                                                                                                                                                                              |
| ------------ | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`       | string        | `"prompt"` ou `"tool_call"` — voir [les deux événements de hook](#les-deux-événements-de-hook). Reste une énumération ouverte : renvoyez `allow` sur les valeurs inconnues pour ne pas déclencher le disjoncteur.                          |
| `request_id` | string        | Identifiant opaque par appel d'inférence. Égal à l'en-tête `webhook-id` — utilisez-le comme clé d'idempotence.                                                                                                                            |
| `tenant_id`  | string \| null | Identifiant opaque de l'organisation.                                                                                                                                                                                                    |
| `actor`      | object        | Discriminé sur `type` (`"user"` est la seule valeur aujourd'hui). Porte un `id` étiqueté stable entre les requêtes d'un utilisateur et `email_address` quand disponible. Les deux champs peuvent être null.                              |
| `source`     | object        | `{"application": "..."}`. Valeurs connues : `claude-ai`, `claude-code`, `cowork`, `config-test` (utilisé par le bouton « Test connection » de l'admin). Énumération ouverte — de nouvelles valeurs apparaîtront.                         |
| `session_id` | string \| null | Identifiant de conversation opaque. Ne l'analysez pas. Au mieux pour Claude Code.                                                                                                                                                        |
| `model`      | string \| null | Identifiant public du modèle pour cette requête quand disponible.                                                                                                                                                                       |
| `messages`   | array         | La transcription de la conversation jusqu'au point d'inférence — voir [Blocs de contenu](#blocs-de-contenu).                                                                                                                            |
| `metadata`   | object        | Table d'extension réservée. Vide aujourd'hui. Tolérez les clés que vous ne connaissez pas.                                                                                                                                              |

Une requête réelle minimale ressemble à ceci :

```json
{
  "type": "prompt",
  "request_id": "req_abc123",
  "tenant_id": "11111111-1111-1111-1111-111111111111",
  "actor": {
    "type": "user",
    "id": "user_01AbCdEfGhIjKlMnOpQrStUv",
    "email_address": "alice@example.com"
  },
  "source": { "application": "claude-ai" },
  "session_id": "22222222-2222-2222-2222-222222222222",
  "model": "claude-sonnet-5",
  "messages": [
    {
      "role": "user",
      "content": [
        { "type": "text", "text": "Summarize the attached report." },
        {
          "type": "attachment",
          "file_name": "q2-report.pdf",
          "media_type": "application/pdf",
          "size_bytes": 48213,
          "text": "Q2 revenue grew 14% quarter over quarter..."
        }
      ]
    }
  ],
  "metadata": {}
}
```

### Blocs de contenu

Chaque entrée `messages[].content[]` a un `type` et correspond au modèle de contenu de l'API Messages publique. Les résultats d'outils apparaissent sous le rôle `user`.

| `type` du bloc | Champs                                                                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text`        | `text`                                                                                                                                             |
| `tool_use`    | `id`, `tool_name`, `input`                                                                                                                         |
| `tool_result` | `content` (texte, joint par des retours à la ligne ; les parties binaires sont des marqueurs de substitution), `is_error`, `tool_name`, `tool_use_id` |
| `attachment`  | `file_name`, `media_type`, `size_bytes`, `text` (texte extrait, transcription ou métadonnées de lien)                                              |

### Ce que la transcription ne contient jamais

C'est la partie qui fait trébucher les revues de confidentialité.

- **Aucun system prompt.** Ceux d'Anthropic, les vôtres (via projets/skills) ou la constitution du modèle — rien n'est envoyé.
- **Aucun raisonnement caché.** La chaîne d'extended thinking de Claude ne fait pas partie de la transcription que voit votre serveur.
- **Aucune définition d'outil.** Seulement les appels et leurs résultats.
- **Aucun octet brut.** Fichiers et images sont représentés par des métadonnées et du texte extrait. Un contenu uniquement image (une capture d'écran d'un document) ne sera pas inspecté.
- **Aucun contexte interne d'Anthropic** ni frontière de confiance.

La transcription est la conversation *telle que la voit l'utilisateur final*, plus les traces d'outils. Un bloc ou un tour dont tout le contenu est exclu est supprimé entièrement : **ne supposez donc pas une alternance stricte user/assistant** à l'analyse.

### Un piège de taille

Les transcriptions sont envoyées **non tronquées**. Le protocole autorise jusqu'à **64 Mio** ; selon Anthropic, la fenêtre de contexte du modèle maintient en pratique les corps réels **sous environ 10 Mo**. Dimensionnez vos limites sur le chiffre pratique et votre gestion d'erreurs sur celui du protocole.

Les valeurs par défaut courantes sont bien plus petites — `client_max_body_size` de nginx vaut **1 Mo**, `express.json()` d'Express **100 ko**, la plupart des reverse proxies PaaS plafonnent à quelques Mo. Un corps que votre serveur rejette est un échec de webhook, ce qui, avec la gestion des échecs **Allow the request**, signifie que le prompt surdimensionné atteint le modèle **sans inspection**. Relevez vos limites de corps avant d'appliquer.

## Le schéma du verdict

Répondez HTTP 200 dans les deux cas. Le champ `action` discrimine.

Allow :

```json
{ "action": "allow" }
```

Deny :

```json
{
  "action": "deny",
  "deny_reason": "This prompt appears to contain customer payment card data, which your organization's policy does not allow.",
  "reference_id": "scan_01HXPT4R9V"
}
```

| Champ          | Type et limite                                                  | Sémantique                                                                                                                                                                                                                                     |
| -------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `action`       | `"allow"` ou `"deny"` ; obligatoire                              | `allow` laisse l'inférence se poursuivre. `deny` rejette la requête.                                                                                                                                                                          |
| `deny_reason`  | string ou null ; **500 caractères maximum, les valeurs plus longues sont tronquées** | Affiché à l'utilisateur final, ajouté au message permanent configuré par votre administrateur. Rédigez-le pour l'utilisateur — dites-lui quoi changer, pas comment s'appelle la règle de votre scanner.                           |
| `reference_id` | string ou null ; **50 caractères maximum parmi `[A-Za-z0-9._:/-]`** | Votre propre identifiant pour cette évaluation. Enregistré dans l'entrée `inference_hooks_request_denied` de l'Activity Feed du refus, jamais montré à l'utilisateur final. Gardez-le opaque — aucun contenu de requête, aucune donnée personnelle. |

### Pourquoi il n'y a pas d'action redact

Le verdict est délibérément binaire. Anthropic aurait pu ajouter `{"action": "redact", "rewritten_prompt": "..."}` et laisser votre serveur DLP assainir la transcription en vol — mais cela aurait signifié qu'Anthropic transmet au modèle tout ce que renvoie votre boîtier, sur l'autorité de votre organisation. Le design garde cette frontière de confiance nette : votre serveur *évalue* le contenu, il ne le *rédige* pas. Si vous avez besoin de caviardage, faites-le côté client avant que l'utilisateur n'envoie.

### Un deny n'est jamais rejeté pour un problème de format

Un `deny_reason` trop long est tronqué ; un `reference_id` mal formé est silencieusement ignoré ; l'`action` reste respectée. L'inverse n'est pas vrai : tout ce qui n'est pas HTTP 200 avec un verdict analysable est un **échec de webhook**, pas un deny. Si vous signalez les blocages par `HTTP 403`, vos deny deviennent discrètement des allow en fail-open (ou des blocages, selon la gestion des échecs) et chacun compte pour le disjoncteur.

## Le plus petit serveur fonctionnel

<PromptCard title="Serveur de sécurité IA allow-all en 12 lignes de Python">
{`# Run with: python server.py — expose on an https:// URL your admin configures.
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

class VerdictHandler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"  # keep the connection open between verdicts
    def do_POST(self):
        self.rfile.read(int(self.headers.get("Content-Length", 0)))
        verdict = b'{"action": "allow"}'
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(verdict)))
        self.end_headers()
        self.wfile.write(verdict)

ThreadingHTTPServer(("", 8000), VerdictHandler).serve_forever()`}
</PromptCard>

Placez-le derrière un reverse proxy terminant TLS sur le port 443, configurez-le comme endpoint, cliquez sur **Test connection** dans la console d'administration — vous verrez le verdict allow. C'est exactement la forme d'une intégration d'archivage seul : renvoyer `allow` sans condition et persister le frame après avoir répondu, comme alternative push à l'interrogation de l'API Compliance. Ce n'est **pas** une forme avec laquelle appliquer : elle accepte toute requête, y compris non signée. Ajoutez la vérification de signature avant d'activer **Enforce verdicts**.

## Vérification de signature

La signature suit la spécification [Standard Webhooks](https://www.standardwebhooks.com/). Trois en-têtes, en minuscules comme les envoie Anthropic mais insensibles à la casse à la lecture (les proxies changent la casse).

| En-tête             | Contenu                                                                                                                                                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `webhook-id`        | Unique par livraison. Égal au `request_id` du corps. À utiliser comme clé d'idempotence.                                                                                                                                       |
| `webhook-timestamp` | Heure Unix en secondes, sous forme de chaîne décimale. Rejetez si l'écart avec votre horloge dépasse **5 minutes** dans un sens ou l'autre — c'est la fenêtre de rejeu.                                                         |
| `webhook-signature` | Valeurs `v1,<base64>` séparées par des espaces. Chacune est un HMAC-SHA256 sur la chaîne d'octets `{webhook-id}.{webhook-timestamp}.{octets bruts du corps}`. Acceptez la requête si une valeur correspond à la vôtre — avec une comparaison en temps constant. |

### Les deux bugs qui piègent chaque première intégration

<Callout type="warning" items={[
  "Vérifiez les octets bruts, PAS un JSON ré-encodé. Calculez le HMAC sur le corps exactement tel que reçu, avant tout parsing ou resérialisation. Un aller-retour json.loads() → json.dumps() change les espaces et échoue ici.",
  "Décodez le secret avec un décodeur base64 STANDARD, pas URL-safe. Le secret de signature est la valeur après le préfixe whsec_, encodée avec l'alphabet standard (+ et /). Un décodeur URL-safe dérive de mauvais octets de clé dès que le secret contient + ou /, ce qui arrive la plupart du temps — et l'échec est une discordance silencieuse en temps constant."
]} />

Implémentation Python de référence (condensée à partir de la documentation d'Anthropic) :

```python
import base64, hashlib, hmac, time

TOLERANCE_SECONDS = 300

def verify(secret: str, headers: dict[str, str], body: bytes) -> bool:
    h = {k.lower(): v for k, v in headers.items()}
    try:
        msg_id, ts, sigs = h["webhook-id"], h["webhook-timestamp"], h["webhook-signature"]
    except KeyError:
        return False  # unsigned, not from Anthropic
    try:
        signed_at = int(ts)
    except ValueError:
        return False
    if abs(time.time() - signed_at) > TOLERANCE_SECONDS:
        return False  # replayed, or clocks disagree
    try:
        key = base64.b64decode(secret.removeprefix("whsec_"), validate=True)
    except ValueError:
        return False  # misconfigured secret
    payload = f"{msg_id}.{ts}.".encode() + body
    expected = b"v1," + base64.b64encode(hmac.new(key, payload, hashlib.sha256).digest())
    return any(hmac.compare_digest(expected, s.encode()) for s in sigs.split())
```

### Rotation du secret

La rotation est une bascule immédiate côté admin, **mais des requêtes signées avec l'ancien secret peuvent encore arriver pendant environ une minute ensuite**, ainsi que tout ce qui est déjà en vol. Faites accepter par votre serveur les signatures de l'ancien et du nouveau secret pendant la fenêtre de rotation, pour que ces retardataires ne soient pas rejetés comme non signés.

### Exception unique

Un test de connexion envoyé **avant la première sauvegarde de votre organisation** arrive non signé, car le secret de signature n'existe pas encore. Acceptez les requêtes non signées jusqu'à ce que votre admin confirme que le secret existe, puis rejetez-les.

## Sémantique opérationnelle

### Timeout

Votre admin définit un timeout de verdict entre **1 et 10 000 ms**, **5 000 ms** par défaut. Ce budget couvre l'aller-retour complet : connexion, handshake TLS, envoi du corps de la requête, téléchargement du corps de la réponse.

### Retry

Anthropic réessaie **exactement une fois, après 100 ms, et uniquement si la tentative de connexion échoue**. Pas sur les 500. Pas sur les timeouts. Pas sur les erreurs d'analyse. Dès que votre serveur a répondu — quoi que ce soit — l'échange est terminé. Le retry partage le même budget de timeout et porte le même `webhook-id` et la même signature ; vous pouvez donc dédupliquer sans risque sur `webhook-id`.

### Gestion des échecs

Tout le reste qui n'est pas un 200 propre avec verdict est un **échec de webhook** : timeouts, statuts non 200 (redirections comprises), corps de réponse inanalysables ou trop gros, endpoints injoignables. En cas d'échec, le réglage de votre organisation décide :

- **Block the request.** Valeur par défaut sûre pour les environnements très réglementés. Si votre serveur DLP est en panne, les utilisateurs sont bloqués. La disponibilité de Claude devient celle de votre scanner.
- **Allow the request.** Les utilisateurs continuent de travailler pendant que votre serveur se rétablit. Les prompts circulent sans inspection durant la panne — un compromis accepté par beaucoup d'organisations, mais prévoyez comment vous réconcilierez le trou dans votre piste d'audit.

### Disjoncteur

Des échecs de webhook soutenus imputables à votre serveur de sécurité IA **déclenchent un disjoncteur** qui arrête l'application : Anthropic cesse d'appeler votre serveur, et la gestion des échecs s'applique à chaque requête.

**La récupération est automatique.** La documentation actuelle d'Anthropic indique que le disjoncteur **se réarme dès que des verdicts valides reprennent** — vous n'avez plus à basculer **Enforce verdicts** à la main comme en bêta. C'est une vraie amélioration avec une conséquence désagréable : un serveur *par intermittence* défaillant peut entrer et sortir de l'application sans que personne n'ouvre de ticket. Fondez vos alertes sur les déclenchements du disjoncteur enregistrés dans l'Activity Feed, pas sur les plaintes des utilisateurs — le temps qu'un utilisateur s'en aperçoive, le disjoncteur a peut-être déjà été réarmé et effacé le symptôme.

En pratique, le disjoncteur signifie aussi : **un `type` de premier niveau inconnu doit renvoyer `{"action": "allow"}`, pas une HTTP 500** — sinon un futur nouveau type d'événement vous ferait basculer en territoire disjoncteur le jour du déploiement. L'arrivée de l'événement `tool_call` à la disponibilité générale est exactement le scénario pour lequel cette règle a été écrite.

### Latence

Chaque requête gouvernée de votre organisation paie l'aller-retour de votre serveur de sécurité IA en latence ajoutée. Faites un test de charge avant de déployer à une grande organisation ; un scanner de 4 secondes est invisible sur un prompt de chat mais cauchemardesque sur les boucles d'outils de Claude Code qui enchaînent de nombreuses requêtes.

### Allowlist des IP source

Les requêtes proviennent de `160.79.106.0/24`, partie des [plages IP sortantes](https://platform.claude.com/docs/en/api/ip-addresses) publiées d'Anthropic. Autorisez ce bloc, **pas** les plages entrantes de la même page — ce sont des listes différentes. Et l'allowlist ne remplace pas la vérification de signature : ce bloc porte du trafic sortant d'Anthropic au-delà des Inference Hooks.

## Le playbook de déploiement

<Steps items={[
  {title: "Shadow mode — observer les verdicts, ne rien bloquer", body: "La première chose à activer. Votre serveur évalue chaque requête mais aucun deny n'est appliqué. Vous pouvez régler vos règles sur une semaine de trafic réel avant qu'un seul utilisateur soit bloqué."},
  {title: "Déploiement en pourcentage — inspecter une fraction", body: "Quand vous activez l'application, commencez à (disons) 10 % puis montez. Réduit le rayon d'impact si votre scanner a un pic de faux positifs."},
  {title: "Exclusions par rôle — exempter ce qu'il faut", body: "Les rôles dont vous savez qu'ils brasseront des prompts plus vite que votre scanner ne peut suivre (ingénierie senior, SRE d'astreinte) peuvent être exemptés pendant le réglage. Pas pour toujours — mais utile pendant la montée en charge."},
  {title: "Enforce verdicts — refuser pour de bon", body: "Seulement après que les trois étapes précédentes ont tourné proprement pendant une période de stabilisation que vous fixez. C'est là que vos chaînes deny_reason commencent enfin à atteindre les utilisateurs : relisez-les une dernière fois avant d'actionner l'interrupteur."},
]} />

La documentation d'Anthropic le dit sans détour : *bloquer les employés dès le premier jour, c'est ainsi que meurent les programmes DLP.* Le shadow mode existe pour une raison.

## Concevez votre intégration

<Callout type="tip" items={[
  "Dédupliquez sur webhook-id. Il est unique par livraison et correspond au request_id du corps. Un retry après échec de connexion le réutilise : c'est donc une clé d'idempotence propre.",
  "Stockez chaque verdict avec son reference_id. Anthropic enregistre le reference_id dans l'entrée d'Activity Feed de chaque refus, ce qui vous permet de relier les refus à la décision de scan exacte dans votre propre système.",
  "Pour les intégrations d'archivage toujours-allow, RÉPONDEZ d'abord, PERSISTEZ ensuite. Répondre avant l'écriture garde votre aller-retour hors du chemin critique de l'utilisateur — votre système de stockage n'est pas sur le chemin chaud.",
  "Rédigez deny_reason pour la personne, pas pour le SIEM. « Retirez les numéros de carte bancaire de votre prompt et renvoyez-le » vaut mieux que « PCI_REGEX_2A déclenchée, référence 4471 ». Les utilisateurs agiront sur la première."
]} />

## Matrice de couverture

La formulation d'Anthropic est « **y compris, mais sans s'y limiter** » — considérez la liste des oui comme un plancher, pas comme un ensemble fixe.

| Surface / accès                              | Inspecté par les Inference Hooks ?                                |
| -------------------------------------------- | ----------------------------------------------------------------- |
| claude.ai (web, bureau, mobile)              | ✅ Oui                                                             |
| Claude Code (web, bureau, CLI)               | ✅ Oui (`session_id` au mieux, déclaré par le client)              |
| Claude Cowork                                | ✅ Oui                                                             |
| Claude for Microsoft 365                     | ✅ Oui                                                             |
| Claude Tag                                   | ✅ Oui                                                             |
| Claude in Chrome                             | ✅ Oui                                                             |
| Slack                                        | ✅ Oui                                                             |
| Appels d'outils via skills, plugins, connecteurs, MCP local, exécution de code | ✅ Oui, avec **Validate tool calls** activé |
| Mode vocal                                   | ⚠️ **Partiel** — prompts et appels d'outils sont envoyés, mais Anthropic avertit qu'une petite part des appels d'outils ne l'est pas. Contrôle insuffisant à lui seul pour la voix. |
| Certains appels d'outils internes de claude.ai | ⚠️ Omis des événements `tool_call` ; visibles dans le prompt frame suivant |
| Analyses Claude Security, Code Review, smart reports | ❌ Fonctionnalités gérées par Anthropic faisant leurs propres appels de modèle — non gouvernées |
| Génération du titre de conversation, autres accessoires | ❌ Non envoyés                                          |
| System prompts, définitions d'outils         | ❌ Jamais envoyés                                                  |
| Octets bruts de fichiers / images            | ❌ Jamais envoyés (le texte extrait l'est)                         |
| Contenu uniquement image (p. ex. capture d'écran d'un document) | ❌ Non inspecté                                |
| Clés API Claude Platform (accès développeur) | ❌ Hors périmètre des Inference Hooks (organisations Platform, pas Enterprise) |
| Déploiements Amazon Bedrock / Google Cloud   | ❌ Non disponible sur ces plans                                     |

## Le contrôle complémentaire : le security center

Les hooks appliquent. Le **security center** — livré **en bêta** avec l'annonce de disponibilité générale du 5 novembre 2026 — vous dit si le reste de votre configuration est sain. C'est une page des paramètres de l'organisation qui compare vos réglages réels pour le chat, Cowork et Claude Code à la configuration recommandée par Anthropic.

<Steps items={[
  {title: "Il revérifie à chaque chargement de page", body: "Pas une tâche nocturne. Chaque visite évalue la configuration actuelle : il est donc utilisable comme diff avant/après un changement plutôt que comme rapport mensuel."},
  {title: "Par contrôle, il montre trois choses", body: "Votre valeur actuelle, la valeur recommandée par Anthropic quand il y en a une, et un lien direct vers le réglage. Il signale aussi les réglages nouveaux ou récemment modifiés — la partie qui détecte une dérive dont vous n'êtes pas l'auteur."},
  {title: "Les attestations donnent un espace de travail à la revue", body: "Une surface partagée où vos admins consignent l'état des contrôles, acceptent explicitement des risques et signalent des problèmes. C'est ce qui transforme « nous avons regardé » en quelque chose d'auditable."},
  {title: "Le rapport distingue vérifié de déclaré", body: "Le rapport téléchargeable indique quels contrôles ont été vérifiés automatiquement et lesquels un Owner a confirmés à la main. Conservez cette distinction en le remettant à un auditeur."},
  {title: "Lisez-le via l'API Compliance si vous préférez", body: "Les organisations ayant accès à l'API Compliance peuvent récupérer les mêmes résultats par programme au lieu de charger la page."}
]} />

<Callout type="warning" items={[
  "Anthropic précise que le security center est un guide fondé sur ses propres recommandations, PAS une certification. Il n'atteste la conformité à aucun référentiel, et une page propre n'est pas à elle seule une preuve pour un auditeur — ce sont les attestations et le rapport que vous remettez."
]} />

Tout le reste de ce lot du 5 novembre est toujours en **bêta** : gestion centralisée via une console d'organisation parente sur `admin.claude.com`, déconnexion partout des membres via l'Admin API, allowlist d'IP en libre-service, gestion des paramètres de Claude Desktop et capteurs EDR dans Cowork sur macOS et Windows (déployés par MDM, en mode détection). Les Inference Hooks sont le seul élément en disponibilité générale de l'ensemble — planifiez vos contrôles en conséquence.

## Erreurs courantes

<Callout type="warning" items={[
  "Signaler un blocage par HTTP 403. C'est un échec de webhook, pas un deny — votre verdict de politique est jeté et la gestion des échecs prend le relais.",
  "Renvoyer une action autre que « allow » ou « deny ». Même histoire : échec de webhook. Si vous êtes tenté d'ajouter un troisième état, faites-le dans votre propre journal d'audit, pas dans le verdict.",
  "Petites limites de corps par défaut (Express 100 ko, nginx 1 Mo). Une transcription de 3 Mo avec le texte extrait d'un gros PDF donnera un 413 sur votre reverse proxy. Relevez les limites pour couvrir le plafond de 10 Mo.",
  "Décodage base64 URL-safe du secret whsec_. Discordance silencieuse en temps constant sur chaque requête jusqu'à ce que vous remarquiez que toutes vos requêtes sont « non signées ».",
  "Resérialiser le corps avant le HMAC. Vérifiez les octets bruts exactement tels que reçus. json.loads + json.dumps change les espaces et casse la signature.",
  "Rejeter un `type` de premier niveau inconnu avec une 500. Déclenche le disjoncteur le jour où Anthropic livre un nouveau type d'événement. Renvoyez `allow` sur les types inconnus.",
  "Rejeter des valeurs `source.application` que vous ne reconnaissez pas. C'est une énumération ouverte. De nouvelles valeurs apparaîtront et les anciennes intégrations ne doivent pas se briser.",
  "Supposer une alternance user/assistant. Les tours dont tous les blocs sont exclus sont retirés de `messages`. Analysez défensivement."
]} />

## Quand utiliser les Inference Hooks vs un proxy côté client

Certaines organisations exploitent encore des proxies interceptant TLS pour couvrir *tout* ce que font leurs employés en ligne. Les Inference Hooks ne remplacent pas un proxy — c'est un point d'application propre à Claude, situé *à l'intérieur* du périmètre d'Anthropic, qui voit une vue structurée et plus riche de la conversation qu'un proxy ne voyant que des octets chiffrés sur le réseau.

- Utilisez les **Inference Hooks** quand vous voulez un accès structuré à ce que le modèle verra réellement (appels d'outils, pièces jointes, transcription), une couverture uniforme chat + Code + Cowork, et aucune installation par appareil.
- Gardez votre **DLP réseau** pour tout le reste : envois de fichiers vers des services non-Claude, trafic navigateur hors claude.ai, pièces jointes d'e-mails. Les deux ne se recoupent pas.
- Ajoutez l'**[API Compliance](https://platform.claude.com/docs/en/manage-claude/compliance-api)** pour l'audit et l'export après coup.

## Quiz

<Quiz questions={[
  {
    q: "Comment Anthropic contacte-t-il votre serveur de sécurité IA ?",
    options: [
      "Un WebSocket signé, une seule connexion persistante par organisation",
      "Un POST HTTPS par requête gouvernée, signé selon Standard Webhooks",
      "Un flux gRPC avec mTLS",
      "Une boucle d'interrogation — votre serveur tire les verdicts en attente"
    ],
    answer: 1,
    explain: "Un POST HTTPS par requête gouvernée. Signé avec les trois en-têtes Standard Webhooks (webhook-id, webhook-timestamp, webhook-signature) en HMAC-SHA256."
  },
  {
    q: "Votre scanner DLP détecte une violation de politique. Quelle réponse est correcte ?",
    options: [
      "HTTP 403 avec { \"error\": \"blocked\" }",
      "HTTP 200 avec { \"action\": \"deny\", \"deny_reason\": \"...\" }",
      "HTTP 200 avec { \"action\": \"redact\", \"rewritten_prompt\": \"...\" }",
      "HTTP 451 avec la raison dans un en-tête"
    ],
    answer: 1,
    explain: "Un deny est toujours HTTP 200 avec { \"action\": \"deny\", \"deny_reason\": \"...\" }. HTTP 403 est un ÉCHEC de webhook — votre verdict est jeté et la gestion des échecs prend le relais. Il n'y a pas d'action redact aujourd'hui ; le verdict est délibérément binaire."
  },
  {
    q: "Votre serveur de sécurité IA est arrêté pour un déploiement progressif et renvoie des 500 pendant 90 secondes. Qu'arrive-t-il aux prompts des utilisateurs pendant cette fenêtre ?",
    options: [
      "Ils sont mis en file chez Anthropic et traités quand votre serveur se rétablit",
      "Votre réglage de gestion des échecs décide — soit ils sont bloqués, soit ils poursuivent sans inspection",
      "Ils sont toujours bloqués ; l'échec est fail-closed par défaut",
      "Ils poursuivent toujours ; l'échec est fail-open par défaut"
    ],
    answer: 1,
    explain: "Les 500 sont des échecs de webhook. Le réglage de gestion des échecs de votre organisation (Block the request vs Allow the request) choisit de quel côté du compromis vous êtes. Des échecs soutenus déclenchent aussi le disjoncteur, auquel cas la gestion des échecs s'applique à chaque requête — mais le disjoncteur se réarme maintenant automatiquement dès que des verdicts valides reprennent, si bien qu'un serveur par intermittence défaillant peut entrer et sortir silencieusement de l'application."
  },
  {
    q: "Un frame tool_call arrive avec trois appels d'outils : une lecture d'un document interne, une recherche MCP tierce et une écriture dans un système de tickets externe. Votre politique ne s'oppose qu'au troisième. Que pouvez-vous renvoyer ?",
    options: [
      "Un tableau de verdicts par appel autorisant les deux premiers et refusant le troisième",
      "{ \"action\": \"deny\" } — un seul verdict couvre les trois, donc toute la réponse est bloquée",
      "{ \"action\": \"redact\" } avec le troisième appel retiré",
      "HTTP 207 Multi-Status avec des résultats individuels"
    ],
    answer: 1,
    explain: "Un seul verdict tool_call s'applique à chaque appel d'outil de cette réponse — Anthropic dit explicitement qu'on ne peut pas en autoriser certains et en refuser d'autres. Votre règle doit être un jugement sur le lot : un seul appel répréhensible refuse la réponse. Branchez votre politique sur le type tool_info de chaque bloc tool_use (platform / application / third_party / client) pour décider du niveau de rigueur."
  },
  {
    q: "Vous avez activé les Inference Hooks à l'échelle de l'organisation et votre hook de prompt reçoit du trafic, mais vous ne voyez jamais un seul événement tool_call alors que des utilisateurs exécutent Claude Code avec des serveurs MCP. Cause la plus probable ?",
    options: [
      "Les appels d'outils ne se déclenchent que pour les outils third_party",
      "Le réglage d'organisation Validate tool calls est désactivé",
      "Les événements tool_call sont réservés à Claude Platform",
      "Votre timeout de verdict est trop bas, donc les événements d'outils sont perdus"
    ],
    answer: 1,
    explain: "L'événement tool_call ne se déclenche que dans les organisations où Validate tool calls est activé. Activer les hooks ne l'implique pas. Notez aussi que les RÉSULTATS d'outils ne viennent jamais comme événement distinct — ils reviennent sous forme de blocs tool_result dans le prompt frame suivant."
  }
]} />

## Sources

- Anthropic — [Inference hooks](https://platform.claude.com/docs/en/manage-claude/inference-hooks) (vue d'ensemble : les deux événements, surfaces, exclusions, gestion des échecs)
- Anthropic — [Develop an Inference hooks integration](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint) (schémas de frame et de verdict, signature)
- Anthropic — [Configure Inference hooks](https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration)
- Centre d'aide Anthropic — [Inference hooks overview](https://support.claude.com/en/articles/16059458-inference-hooks-overview) (conditions de plan, qui peut gérer)
- Anthropic — [More visibility and control over Claude Enterprise for security teams](https://claude.com/resources/articles/claude-enterprise-security-updates) (5 novembre 2026 : confirmation de la disponibilité générale, security center, attestations, le lot en bêta)
- Centre d'aide Anthropic — [Review your organization's security posture with the security center](https://support.claude.com/en/articles/18246629-review-your-organization-s-security-posture-with-the-security-center)
- Anthropic — [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) (20 octobre 2026 : hooks sortis de bêta)

## Suite

- [L'Admin API : automatisez votre organisation Claude](/docs/api/admin-api) — endpoints de gestion des utilisateurs et de RBAC Enterprise qui se marient naturellement avec les hooks.
- [Empoisonnement d'outils MCP et rug pulls](/docs/security/mcp-tool-poisoning-and-rug-pulls) — la menace que le champ de type `tool_info` aide à trier.
- [MCP 2026-07-28 : la spécification sans état](/docs/api/mcp-2026-07-28-stateless) — le côté appels d'outils de ce que vos hooks verront dans les blocs `tool_use` et `tool_result`.
- [Refus et sécurité](/docs/api/refusals-and-safety) — les signaux de refus propres au modèle Claude, qui se déclenchent *après* que votre hook a laissé passer un prompt.
