# Passerelles IA : LiteLLM, OpenRouter, Portkey, Vercel

> Source: https://derob98.github.io/ailmanac/fr/docs/models/ai-gateways-litellm-openrouter-portkey · AILmanac (CC BY 4.0) · last verified 2026-07-27

Une passerelle IA de production est le routeur manquant entre votre application et chaque modèle — Claude, GPT, Gemini, Llama. Comparez LiteLLM, OpenRouter, Portkey et Vercel AI Gateway, puis connectez Claude Code via votre propre proxy.

<LevelBadge level="intermediate" />

Dès que votre produit dialogue avec plus d'un modèle, l'approche SDK direct se fissure. Chaque fournisseur a sa propre clé, ses propres limites de débit, son propre calendrier de pannes et sa propre facture. Une **passerelle IA** est ce petit morceau d'infrastructure qui se place entre votre code et chaque modèle — Claude, GPT, Gemini, Llama, Kimi, DeepSeek, votre Ollama local — et qui transforme « N intégrations fragiles » en « un seul endpoint que vous contrôlez ». Cette page compare les quatre passerelles réellement déployées en production en 2026 — **LiteLLM, OpenRouter, Portkey et Vercel AI Gateway** — et montre le workflow qui tue : pointer **Claude Code** vers votre propre passerelle pour qu'un seul proxy gère le routage, les budgets, la journalisation et le basculement pour toute l'équipe.

<Callout type="objectives" items={[
  "Comprendre ce qu'est une passerelle IA et les cinq problèmes qu'elle résout (plusieurs fournisseurs, une API ; basculement ; clés virtuelles ; plafonds de dépenses ; observabilité)",
  "Comparer LiteLLM, OpenRouter, Portkey et Vercel AI Gateway sur la latence, le prix, la capacité d'auto-hébergement et les points forts de chacun",
  "Connecter Claude Code via votre propre proxy LiteLLM avec ANTHROPIC_BASE_URL et une clé virtuelle pour que l'équipe partage limites et journaux",
  "Configurer le basculement OpenRouter afin qu'une panne Claude promeuve silencieusement GPT ou Gemini au lieu d'afficher une 5xx aux utilisateurs",
  "Comprendre l'incident de chaîne d'approvisionnement LiteLLM de mars 2026 et comment épingler les versions en toute sécurité en production",
]} />

## Le problème : un SDK direct par fournisseur ne passe pas à l'échelle

La première intégration Claude est un changement de deux lignes : `pip install anthropic`, définir `ANTHROPIC_API_KEY`, fini. La seconde — disons que vous voulez basculer vers GPT-5.4 quand Anthropic vous limite — est le point où l'abstraction casse. Vous avez maintenant deux SDK avec des formes de requête différentes, deux tableaux de bord, deux factures, deux cadences de rotation pour les clés API, et deux ensembles de logique de retry. Ajoutez un troisième pour Gemini et un quatrième pour votre Ollama local, et chaque décision produit (« plafonner cette équipe à 500 $/mois », « journaliser chaque prompt pour revue », « laisser un client apporter sa propre clé ») devient N implémentations au lieu d'une.

Une passerelle IA concentre toute cette plomberie en un seul endroit. Concrètement, une passerelle de production vous offre :

- **Une seule forme de requête pour tous les fournisseurs.** La plupart des passerelles parlent l'API OpenAI Chat Completions (ou Anthropic Messages, ou les deux) et traduisent vers le fournisseur réel en coulisses.
- **Basculement et routage.** Essayer Claude d'abord ; en cas de 429 ou 5xx, réessayer avec GPT ou Gemini sans que l'appelant le sache. Idem pour les plafonds de latence et les refus de modération de contenu.
- **Clés virtuelles.** Émettre une clé par utilisateur ou par service qui mappe vers un sous-ensemble de modèles, son propre budget et sa propre limite de débit — de sorte qu'un script malveillant ne puisse pas vider tout le compte.
- **Plafonds de dépenses et journalisation.** Chaque requête est marquée, tarifée et stockée. Vous pouvez révoquer une clé sans toucher à Anthropic ou OpenAI, et vous pouvez prouver à la conformité ce qui a été envoyé et où.
- **Mise en cache.** La mise en cache des prompts (correspondance exacte) et la mise en cache sémantique (correspondance approximative) transforment le trafic répété en hits gratuits.

Toutes les équipes n'ont pas besoin des cinq. Mais dès que deux d'entre elles sont sur votre feuille de route, exploiter une passerelle coûte moins cher que de les réinventer par fournisseur.

---

## Les quatre passerelles qui tournent en production

Il n'y a pas de « vainqueur » unique — les quatre leaders occupent différents coins de l'espace de conception (auto-hébergé vs. hébergé, open source vs. propriétaire, minimaliste vs. panneau de contrôle).

| Passerelle | Déploiement | Modèle tarifaire | Meilleur pour | Pas pour |
|---|---|---|---|---|
| **LiteLLM** | Auto-hébergé (Docker) ou SDK | Gratuit (OSS) ; palier Entreprise pour SSO/audit | Proxy d'équipe avec clés virtuelles, budgets, sans majoration par token, fonctionne avec plus de 100 fournisseurs via une seule config | Équipes sans DevOps pour exploiter Postgres + Redis |
| **OpenRouter** | Hébergé uniquement | Prix fournisseur + ~5,5 % de frais d'achat de crédits, sans majoration par requête | Accès zéro-ops à plus de 300 modèles sous une seule clé ; idéal pour les produits qui laissent les utilisateurs choisir un modèle | Boutiques de conformité qui ont besoin d'auto-hébergement ou de résidence des données |
| **Portkey** | Passerelle OSS (npx) ou cloud hébergé | OSS gratuit ; le cloud a des paliers d'usage | Latence de passerelle sub-ms, mise en cache sémantique, garde-fous, tests canari — l'angle « panneau de contrôle » | Équipes qui veulent juste l'agrégateur de clés le plus simple possible |
| **Vercel AI Gateway** | Hébergé uniquement | Prix fournisseur, sans majoration de token ; gratuit avec les plans Vercel | Développeurs déjà sur Vercel qui veulent AI SDK v5/v6 + Anthropic Messages + APIs OpenAI Responses unifiés | Infrastructure non-Vercel ou déploiements air-gap |

Le premier axe important pour choisir : **auto-hébergé vs. hébergé**. Si vos données ne peuvent pas quitter votre VPC (industries régulées, résidence UE, revues de confidentialité entreprise), il vous faut une passerelle auto-hébergeable — LiteLLM ou Portkey OSS. Si vous préférez payer quelqu'un pour l'exploiter, OpenRouter ou Vercel AI Gateway est une affaire en un clic.

Le second axe : **combien de plan de contrôle il vous faut réellement**. Si vous êtes un produit solo qui veut juste essayer Kimi K3, Claude et Grok côte à côte sans trois inscriptions, OpenRouter est toute l'histoire. Si vous êtes une organisation de 20 personnes où la finance veut les dépenses mensuelles par équipe, la sécurité veut des clés virtuelles avec rotation et la plateforme veut des métriques Grafana, vous construisez sur LiteLLM ou Portkey.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/docs/simple_proxy">
Les ensembles de fonctionnalités et la tarification des passerelles changent rapidement. Deux exemples mesurés à la date de vérification : OpenRouter facture **5,5 % de frais de plateforme sur les achats de crédits** (pas par requête), et la passerelle OSS Portkey annonce un **overhead inférieur à 1 ms** tandis qu'OpenRouter hébergé ajoute typiquement **100 à 150 ms**. Vérifiez auprès de la tarification et de la page de statut actuelles de chaque fournisseur avant de vous engager. La catégorisation ci-dessus (auto-hébergé vs. hébergé, minimaliste vs. panneau de contrôle) est stable ; les chiffres exacts derrière ne le sont pas.
</VerifyNote>

---

## Workflow qui tue : pointer Claude Code vers votre propre proxy LiteLLM

Le secret le mieux gardé de Claude Code est qu'il respecte `ANTHROPIC_BASE_URL` et `ANTHROPIC_AUTH_TOKEN`. Définissez-les vers votre passerelle et Claude Code cesse de parler directement à `api.anthropic.com` — il parle à *votre* proxy, qui transmet à Anthropic (ou n'importe où ailleurs) avec l'auth que *vous* contrôlez. Pour une équipe, cela change trois choses à la fois :

- **Une clé virtuelle partagée par développeur.** Vous émettez et révoquez les clés dans l'UI du proxy. Pas d'identifiants racine partagés dans les fichiers `.env`.
- **Budgets et journaux par développeur.** Le proxy marque chaque requête, donc « qui a dépensé les 300 $ hier » est une requête base de données, pas un incident.
- **Aliasing de modèles.** Vous pouvez épingler `claude-sonnet-4-6` au niveau du proxy pour qu'une dépréciation de modèle devienne un changement de config d'une ligne, pas un grep sur tout le repo.

Démarrez un proxy minimal en trois étapes :

<Steps items={[
  {title: "Installer LiteLLM avec l'extra proxy", body: "Dans un venv frais ou via uv : uv tool install 'litellm[proxy]'. Cela installe le serveur de passerelle (FastAPI + UI admin) aux côtés du SDK client."},
  {title: "Rédiger un config.yaml qui liste les modèles Claude que vous voulez exposer", body: "Les IDs de modèle à gauche sont l'ALIAS que vos appelants voient (ce que vous voulez) ; le litellm_params.model à droite est la VRAIE route fournisseur. Mettez votre ANTHROPIC_API_KEY dans l'environnement, pas dans le fichier."},
  {title: "Démarrer le proxy et y pointer Claude Code", body: "Exécutez litellm --config config.yaml (port par défaut 4000). Puis définissez ANTHROPIC_BASE_URL vers l'URL du proxy et ANTHROPIC_AUTH_TOKEN vers une clé virtuelle. Claude Code routera chaque appel via le proxy sans le savoir."},
]} />

Le fichier de config qui fait fonctionner tout ça :

<PromptCard title="config.yaml — Claude Sonnet/Opus/Haiku derrière LiteLLM">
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

Ensuite, depuis le shell de n'importe quel développeur :

<PromptCard title="Pointer Claude Code vers le proxy (.env par développeur)">
{`export ANTHROPIC_BASE_URL="https://llm.internal.example.com"
export ANTHROPIC_AUTH_TOKEN="sk-team-alice-9f4c..."   # a VIRTUAL key issued by the proxy

# now every Claude Code call goes through YOUR gateway
claude --model claude-sonnet-4-6`}
</PromptCard>

Le gain non évident est la **clé virtuelle**. La clé maître est réservée aux admins et n'atterrit jamais sur les laptops. Chaque développeur reçoit une clé virtuelle qui mappe vers *seulement les modèles que vous autorisez*, a *son propre budget mensuel* et peut être *révoquée en secondes* sans rotation de la clé Anthropic sous-jacente. Si un laptop est perdu, vous tuez une ligne dans Postgres — pas l'accès de toute l'équipe.

> **Attention :** les mêmes variables d'environnement fonctionnent avec les intégrations Bedrock et Vertex d'Anthropic, mais il y a des cas limites avec les fonctionnalités bêta expérimentales. Pour les déploiements Bedrock, la doc LiteLLM recommande de définir `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` dans `~/.claude/settings.json` pour éviter les problèmes de compatibilité d'en-têtes.

---

## Workflow qui tue #2 : basculement silencieux avec OpenRouter

Si vous ne voulez rien héberger, le tableau de basculement d'OpenRouter est le chemin le plus court vers « réessayer silencieusement un autre modèle quand Claude renvoie du 429 ». Vous envoyez une liste ordonnée ; OpenRouter la parcourt du haut vers le bas et renvoie le premier modèle qui a répondu.

<PromptCard title="Basculement Claude → GPT → Gemini en une seule requête (OpenRouter)">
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

Trois choses que les gens ratent lors du premier essai :

- **La facturation suit le modèle qui a répondu**, pas celui que vous avez demandé. Si Claude échoue et que GPT-5.4 répond, vous payez le tarif GPT-5.4 d'OpenRouter pour cette requête.
- **Le basculement se déclenche sur plus que du 5xx.** La limitation de débit, l'indisponibilité du fournisseur, les erreurs de validation de longueur de contexte et les refus de modération de contenu promeuvent tous au modèle suivant. Ce dernier est le bord le plus tranchant — un refus de « modération » d'un fournisseur peut router silencieusement vers un plus permissif, ce qui peut ou non être ce que vous voulez. Revoyez votre liste de basculement avec le même soin qu'une ACL.
- **Vous ne pouvez pas mélanger `models` avec `fallbacks`.** L'endpoint Messages au format Anthropic utilise un tableau `fallbacks` différent. Envoyer les deux clés dans la même requête renvoie une 400. Choisissez le format que parle votre client et tenez-vous-y.

---

## L'incident de chaîne d'approvisionnement LiteLLM de mars 2026 : que faire concrètement

Le **24 mars 2026** à 10:39 UTC, deux versions PyPI malveillantes de LiteLLM — **v1.82.7 et v1.82.8** — ont été publiées par un attaquant après qu'il a volé les identifiants PyPI du mainteneur via une compromission préalable de **Trivy**, un scanner de sécurité tournant dans le pipeline CI/CD de LiteLLM. PyPI a mis les paquets en quarantaine à 13:38 UTC (environ trois heures plus tard). Pendant la fenêtre d'exposition, des dizaines de milliers de téléchargements ont eu lieu. La charge utile était un infostealer avec un mécanisme de persistance (un fichier `litellm_init.pth` qui s'exécutait à chaque invocation Python, moissonnait les identifiants et installait une backdoor systemd). L'attribution va à un groupe suivi sous le nom de **TeamPCP**, qui a également compromis Trivy et Checkmarx KICS.

Si vous exploitez LiteLLM dans n'importe quel environnement, appliquez ceci une fois et gardez-le dans votre playbook de plateforme :

<Steps items={[
  {title: "Épingler à une version connue comme saine", body: "v1.82.6 et antérieures sont saines. v1.83.0 et ultérieures (publiées via le pipeline CI/CD v2 reconstruit de LiteLLM) sont saines. Tout ce qui est entre les deux doit être désinstallé et l'environnement considéré comme contaminé. L'image Docker officielle (ghcr.io/berriai/litellm) n'a PAS été compromise — l'incident était PyPI uniquement."},
  {title: "Vérifier le fichier de persistance", body: "Grep site-packages pour litellm_init.pth. S'il existe, traitez la machine comme compromise : faites la rotation de chaque identifiant présent dans les variables d'environnement ou sur disque (Anthropic, OpenAI, cloud, DB, SSH, tokens K8s) et faites un scan forensique pour la backdoor systemd."},
  {title: "Vérifier les signatures d'image Docker avec cosign", body: "À partir de v1.83.0-nightly, LiteLLM signe ses images. Vérifier avec cosign avant déploiement attrape une répétition de cet incident au niveau conteneur."},
  {title: "Préférer l'image conteneur à pip install en production", body: "L'image Docker a échappé à l'attaque ; le wheel PyPI non. C'est un signal durable : pour un service en réseau qui détient des clés API, exécuter le conteneur épinglé est plus sûr qu'un venv installé par pip sur un hôte partagé."},
  {title: "Ajouter des alertes sur le trafic sortant", body: "Le malware appelait models.litellm[.]cloud et checkmarx[.]zone — aucun n'est légitime. Les listes blanches de sortie sur les proxys LLM de production attrapent cette classe d'attaque tôt."},
]} />

La leçon plus large n'est pas « n'utilisez pas LiteLLM » — c'est « supposez que chaque dépendance de votre stack IA, y compris les scanners de sécurité, peut être un vecteur de livraison ». Épinglez les versions, signez les images et mettez votre passerelle sur un segment réseau qui n'atteint que les fournisseurs de modèles.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/blog/security-update-march-2026">
Les conseils de version sûre ont été vérifiés à la date ci-dessus par rapport au post officiel d'incident de LiteLLM et au rapport d'incident PyPI. Avant d'installer ou de mettre à jour LiteLLM en production, revérifiez les versions sûres actuelles et tout CVE de suivi depuis la page de sécurité du fournisseur.
</VerifyNote>

---

## Choisir la bonne passerelle pour votre situation

<Steps items={[
  {title: "Combien de fournisseurs, et qui exploite l'infra ?", body: "Un ou deux fournisseurs avec une petite équipe → sautez la passerelle ; les SDK directs suffisent. Trois fournisseurs ou plus OU une équipe où « qui a la clé » compte → passerelle. Si vous avez du DevOps et des exigences de confidentialité, auto-hébergez LiteLLM ou Portkey OSS. Si vous préférez payer quelqu'un d'autre pour l'exploiter, OpenRouter (hébergé uniquement) ou Vercel AI Gateway (excellent si vous y déployez déjà)."},
  {title: "Avez-vous besoin de clés virtuelles, de budgets et de dépenses par équipe ?", body: "Oui → LiteLLM (natif, mature) ou Portkey (natif, plus mise en cache sémantique). Non → OpenRouter ou Vercel AI Gateway sont plus légers."},
  {title: "Avez-vous besoin de router entre fournisseurs dans UNE seule requête ?", body: "Le models[] d'OpenRouter et les fallbacks provider-options de Vercel AI Gateway sont le chemin le plus court. LiteLLM le fait aussi via fallbacks: dans la config, mais s'écrit plus comme un moteur de règles qu'un tableau d'une ligne."},
  {title: "Claude Code est-il le consommateur principal ?", body: "Alors LiteLLM gagne haut la main — c'est la seule passerelle avec de la doc de première classe pour le pattern ANTHROPIC_BASE_URL + clé virtuelle, donc une équipe de dix utilisateurs Claude Code derrière un seul proxy fonctionne juste."},
  {title: "Êtes-vous régulé / air-gap ?", body: "Auto-hébergé uniquement : conteneur proxy LiteLLM ou Portkey OSS via npx @portkey-ai/gateway. Liste blanche de sortie du proxy vers les fournisseurs qu'il est autorisé à atteindre."},
]} />

Combinaisons courantes qui tournent en production :

- **Développeur solo / prototype :** OpenRouter direct. Une clé, plus de 300 modèles, fini.
- **Petite équipe, Claude-first :** proxy LiteLLM avec Anthropic + un fournisseur de basculement, clés virtuelles par ingénieur, mise en cache Redis des prompts.
- **Produit natif Vercel :** Vercel AI Gateway avec le AI SDK ; ajoutez OpenRouter comme basculement `provider-options` pour les modèles exotiques.
- **Régulé / UE :** LiteLLM ou Portkey OSS auto-hébergé dans le VPC avec masquage PII Presidio en amont (voir [Claude + Modèles Locaux](/docs/models/claude-plus-local-models) pour le pattern de rédaction).
- **Produit IA avec trafic répété important :** Portkey (la mise en cache sémantique génère communément 30 à 50 % de réduction de coût sur les charges de travail de type chat, selon les propres études de cas de Portkey — vérifiez sur votre trafic avant de croire aux chiffres d'affichage).

---

## Ce qu'une passerelle ne résout PAS

Les passerelles sont du middleware — elles changent *comment* vous atteignez les modèles, pas *quel* modèle est le bon. Deux choses nécessitent toujours du vrai travail :

- **Portabilité des prompts.** Claude, GPT et Gemini répondent différemment au même prompt, et les conventions de system prompt varient. Une passerelle ne réécrit pas votre prompt pour le fournisseur de basculement — c'est à ça que servent [Porter des prompts entre modèles](/docs/models/porting-prompts-across-models) et [Traduction cross-IA](/docs/prompting/cross-ai-translation).
- **Évaluations.** La passerelle rend facile l'A/B de deux modèles sur la même requête. Elle ne peut pas vous dire lequel était réellement meilleur sur VOTRE tâche. Faites une vraie évaluation (voir [Évaluations](/docs/power-user/evals)) avant de changer les valeurs par défaut.

Une erreur courante est d'installer une passerelle et de considérer le « multi-modèle » comme fait. La passerelle est la couche de transport ; portabilité et évaluations sont la couche produit.

---

<Quiz title="Testez-vous" questions={[
  {q: "Quelle est la raison principale de placer une passerelle IA entre votre application et les fournisseurs de modèles, dès que vous en utilisez plus de deux ?", options: ["Les modèles frontières sont moins chers via une passerelle qu'en direct", "Les passerelles font des clés virtuelles, budgets, basculements et journalisation unifiée une implémentation unique au lieu de N par fournisseur", "Les passerelles accélèrent la génération de tokens de plus de 20 %"], answer: 1, explain: "Une passerelle concentre les préoccupations transversales (auth/clés virtuelles, budgets, basculement, journalisation, mise en cache) en un seul endroit pour que vous ne les réimplémentiez pas par SDK. Elle ne change généralement PAS le coût par token (OpenRouter a une petite commission d'achat de crédits ; la plupart des autres ont zéro majoration de token) et elle n'accélère PAS l'inférence du modèle en elle-même."},
  {q: "Vous pointez Claude Code vers un proxy LiteLLM avec ANTHROPIC_BASE_URL. Que doit être ANTHROPIC_AUTH_TOKEN ?", options: ["La clé API racine d'Anthropic, transmise telle quelle", "La clé maître du proxy (identifiant admin)", "Une clé virtuelle émise par le proxy, portée sur les modèles autorisés avec son propre budget"], answer: 2, explain: "Vous voulez une clé virtuelle par développeur pour pouvoir révoquer, budgéter et journaliser par utilisateur sans toucher aux identifiants Anthropic partagés. La clé maître est réservée aux admins et ne devrait jamais atterrir sur les laptops ; la vraie clé Anthropic vit sur le proxy, pas sur les machines des développeurs."},
  {q: "Le tableau de basculement d'OpenRouter promeut au modèle suivant quand le premier échoue. Sur laquelle de ces situations se déclenche-t-il ?", options: ["Uniquement les erreurs réseau 5xx", "Erreurs 5xx, limites de débit, indisponibilité, erreurs de longueur de contexte, ET refus de modération de contenu", "Uniquement les limites de débit (429)"], answer: 1, explain: "OpenRouter traite aussi un refus de modération comme déclencheur de basculement, ce qui est souvent surprenant. Un fournisseur plus strict peut promouvoir silencieusement vers un plus permissif. Revoyez votre liste de basculement avec le même soin qu'une ACL."},
  {q: "Vous devez installer LiteLLM en production. Quelles versions sont sûres après l'incident de mars 2026 ?", options: ["N'importe quelle version, PyPI a tout nettoyé", "v1.82.6 et antérieures, OU v1.83.0 et ultérieures (v1.82.7 et v1.82.8 sont compromises)", "Uniquement les versions après v2.0.0"], answer: 1, explain: "Seules v1.82.7 et v1.82.8 étaient malveillantes (téléversées pendant une fenêtre d'environ 3 heures le 24 mars 2026 avant que PyPI ne les mette en quarantaine). v1.82.6 et antérieures sont saines ; v1.83.0+ sont livrées depuis le pipeline CI/CD v2 reconstruit de LiteLLM et sont saines. L'image Docker officielle n'a jamais été affectée."},
  {q: "Vous êtes développeur solo sur Vercel qui veut essayer Claude, GPT et Gemini en une après-midi. Meilleur choix ?", options: ["LiteLLM auto-hébergé avec Postgres et Redis", "Vercel AI Gateway ou OpenRouter — hébergé, une clé, zéro infra", "Rouler votre propre agrégateur avec LangChain"], answer: 1, explain: "Pour un dev solo sans charge d'ops, une passerelle hébergée est toute l'histoire. Vercel AI Gateway est natif si vous y déployez déjà ; OpenRouter est l'option universelle (plus de 300 modèles sous une seule clé). LiteLLM auto-hébergé est overkill jusqu'à ce que vous ayez besoin de clés virtuelles et de budgets par équipe."},
]} />

<Flashcards title="Passerelles IA en un coup d'œil" cards={[
  {front: "Passerelle IA (définition)", back: "Middleware entre votre app et les fournisseurs de modèles. Une forme de requête, N fournisseurs derrière, plus clés virtuelles, budgets, basculement, journalisation et mise en cache."},
  {front: "LiteLLM", back: "Proxy OSS auto-hébergé (ou SDK). Gratuit, plus de 100 fournisseurs, clés virtuelles et budgets natifs, intégration Claude Code de premier plan via ANTHROPIC_BASE_URL. Nécessite Postgres + Redis en production."},
  {front: "OpenRouter", back: "Agrégateur hébergé uniquement, une clé pour plus de 300 modèles, ~5,5 % de frais d'achat de crédits, basculement de première classe via un tableau models[]. Meilleur pour les produits zéro-ops qui laissent les utilisateurs choisir un modèle."},
  {front: "Portkey", back: "Passerelle OSS (npx) OU cloud hébergé. Overhead inférieur à 1 ms, mise en cache sémantique, garde-fous, canari. L'angle « panneau de contrôle »."},
  {front: "Vercel AI Gateway", back: "Hébergé uniquement, sans majoration de token, unifie Anthropic Messages + OpenAI Responses + OpenAI Chat Completions. Natif aux déploiements Vercel."},
  {front: "Clé virtuelle", back: "Une clé émise par la passerelle, portée sur les modèles autorisés, budget par utilisateur, et révocable indépendamment de la clé du fournisseur sous-jacent. N'émettez jamais la clé maître ou racine à un laptop."},
  {front: "Basculement OpenRouter models[]", back: "Tableau ordonné dans extra_body ; OpenRouter le parcourt et renvoie le premier modèle qui a répondu. Se déclenche sur 5xx, limites de débit, indisponibilité, erreurs de contexte, ET refus de modération. Vous payez le modèle qui a réellement répondu."},
  {front: "LiteLLM v1.82.7/1.82.8 (mars 2026)", back: "Versions PyPI compromises par une attaque de chaîne d'approvisionnement (TeamPCP). Versions sûres : v1.82.6 et antérieures, ou v1.83.0+. L'image Docker ghcr.io/berriai/litellm n'a pas été affectée. Grep pour litellm_init.pth pour détecter le fichier de persistance."},
  {front: "Ce qu'une passerelle ne corrige PAS", back: "La portabilité des prompts (Claude / GPT / Gemini préfèrent des formulations différentes) et les évaluations (la passerelle peut faire de l'A/B mais ne peut pas juger quel modèle est meilleur pour votre tâche)."},
]} />

<Callout type="takeaways" items={[
  "Une passerelle IA est le routeur manquant entre votre app et chaque modèle — elle existe pour faire des clés virtuelles, budgets, basculement, journalisation et mise en cache une implémentation unique au lieu de N par fournisseur",
  "Choisissez d'abord sur DEUX axes : auto-hébergé vs. hébergé (LiteLLM/Portkey OSS vs. OpenRouter/Vercel), et minimaliste vs. panneau de contrôle (OpenRouter/Vercel vs. LiteLLM/Portkey)",
  "Le workflow tueur Claude Code : pointer ANTHROPIC_BASE_URL vers votre propre proxy LiteLLM et émettre des clés virtuelles par développeur — l'équipe obtient limites partagées, journaux et révocation en un clic sans toucher à la clé racine Anthropic",
  "Le tableau models[] d'OpenRouter est le chemin le plus court vers un basculement silencieux Claude → GPT → Gemini, mais notez que les refus de modération sont aussi un déclencheur de basculement — revoyez la liste comme une ACL",
  "Après l'attaque de chaîne d'approvisionnement LiteLLM de mars 2026, épinglez à v1.82.6 ou antérieure, ou v1.83.0+ ; préférez l'image Docker signée à pip ; liste blanche de sortie sur le proxy",
  "Une passerelle est du transport, pas du produit — la portabilité des prompts et les évaluations nécessitent toujours du vrai travail, peu importe combien de modèles vous pouvez désormais atteindre",
]} />

## Sources et lectures complémentaires

- [LiteLLM — GitHub (BerriAI/litellm)](https://github.com/BerriAI/litellm) — le repo source et les notes de version actuelles
- [LiteLLM Proxy — doc officielle](https://docs.litellm.ai/docs/simple_proxy) — installation, config.yaml, clés virtuelles, budgets
- [Claude Code via LiteLLM — démarrage rapide officiel](https://docs.litellm.ai/docs/tutorials/claude_responses_api) — configuration ANTHROPIC_BASE_URL, curl de vérification, notes de sécurité
- [Doc du fournisseur Anthropic de LiteLLM](https://docs.litellm.ai/docs/providers/anthropic) — modèles Claude et options supportés
- [Mise à jour de sécurité : incident présumé de chaîne d'approvisionnement (mars 2026) — blog LiteLLM](https://docs.litellm.ai/blog/security-update-march-2026) — post officiel d'incident, conseils de version sûre, remédiation
- [Rapport d'incident : attaques de chaîne d'approvisionnement LiteLLM/Telnyx — blog PyPI](https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/) — chronologie et mitigations de PyPI
- [LiteLLM compromis sur PyPI — Datadog Security Labs](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-teampcp-supply-chain-campaign/) — analyse du malware (litellm_init.pth, domaines de sortie)
- [OpenRouter — documentation sur les basculements de modèles](https://openrouter.ai/docs/guides/routing/model-fallbacks) — le tableau models[], déclencheurs, règles de facturation
- [OpenRouter — préférences de fournisseur](https://openrouter.ai/docs/features/provider-routing) — contrôles de routage avancés
- [Portkey AI Gateway — doc officielle](https://portkey.ai/docs/product/ai-gateway) — mise en cache sémantique, garde-fous, canari
- [Portkey Gateway — GitHub (OSS)](https://github.com/Portkey-AI/gateway) — passerelle open source auto-hébergeable
- [Vercel AI Gateway — doc officielle](https://vercel.com/docs/ai-gateway) — modèles, fournisseurs, BYOK, observabilité
- [Vercel AI Gateway — compatibilité de l'API Anthropic Messages](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) — utiliser le SDK Anthropic via Vercel AI Gateway

En rapport sur ce site : [La porte dérobée .pth : LiteLLM 1.107.0](/docs/security/pth-backdoor-litellm-supply-chain) — la seconde compromission d'**octobre 2026**, le mécanisme `.pth` derrière les deux, et pourquoi la journalisation des corps de réponse sur une passerelle est un entrepôt d'identifiants · [Patterns de routage de modèles](/docs/models/model-routing-patterns) — le guide éditorial des *patterns* que votre passerelle exécute · [Claude + Modèles Locaux : Patterns Hybrides](/docs/models/claude-plus-local-models) · [Porter des prompts entre modèles](/docs/models/porting-prompts-across-models) · [Traduction cross-IA](/docs/prompting/cross-ai-translation) · [Évaluations](/docs/power-user/evals) · [Ce que l'IA coûte chez les différents fournisseurs](/docs/models/what-ai-costs-across-providers) · [Proxys IA du marché gris (« Poison Claude »)](/docs/security/gray-market-ai-proxies) — le même mécanisme de routage, transformé en arme


## Suite

- [Agents de code locaux (et comment ils s'associent à Claude)](/docs/models/local-coding-agents)
- [La porte dérobée .pth : LiteLLM 1.107.0 et le code qui s'exécute avant votre import](/docs/security/pth-backdoor-litellm-supply-chain) — avant de mettre une passerelle en production, lisez ce qui s'est produit deux fois en 2026 et quels contrôles ont réellement tenu
