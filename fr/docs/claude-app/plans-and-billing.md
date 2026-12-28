# Formules, limites et facturation

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/plans-and-billing · AILmanac (CC BY 4.0) · last verified 2026-10-20

Free, Pro, Max, Team ou Enterprise — à quoi sert réellement chaque palier, quelles capacités dépendent de quelle formule, ce que l'on ressent face aux limites d'usage, et pourquoi abonnements d'application et facturation API sont deux choses différentes.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-10-20" source="https://claude.com/pricing">
Les noms de formules, les prix et les limites changent régulièrement — consultez toujours la page officielle des tarifs pour les chiffres à jour. **Nous ne citons volontairement aucun montant en dollars ici**, afin que cette page reste vraie quand la grille tarifaire bouge. La répartition des capacités ci-dessous s'appuie sur l'[article du Centre d'aide sur les artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) et reflète les changements des **8 au 15 octobre 2026** ; ces restrictions évoluent aussi, confirmez donc avant de prendre un palier pour une seule fonctionnalité.
</VerifyNote>

De quelle formule Claude avez-vous besoin ? Voici comment y réfléchir — sans citer de prix qui seraient périmés le mois prochain (consultez les [tarifs officiels](https://claude.com/pricing) pour cela).

<Callout type="objectives" items={[
  "Faire correspondre un palier à un usage plutôt qu'à un prix",
  "Voir quelles capacités sont réellement soumises à la formule — et lesquelles ne le sont pas",
  "Savoir ce que l'on ressent en atteignant une limite d'usage, et les moyens les moins chers de ne plus l'atteindre",
  "Cesser de confondre un abonnement d'application avec la facturation API"
]} />

## Les paliers, par usage

| Palier | À peu près pour |
|---|---|
| **Free** | Essayer Claude, usage personnel léger |
| **Pro** | Usage individuel régulier — plus d'usage, plus de capacités |
| **Max** | Utilisateurs individuels intensifs qui atteignent les limites de Pro |
| **Team** | Petites équipes — espace de travail partagé et gestion |
| **Enterprise** | Organisations qui ont besoin d'administration, de sécurité, d'échelle et de contrôles |

(Les noms exacts et la structure peuvent changer — confirmez sur la page des tarifs.)

## Ce qui dépend réellement de la formule

La plupart du temps, la réponse concerne l'*usage*, pas les *fonctionnalités* — c'est pourquoi passer à un palier supérieur pour une seule capacité est généralement une mauvaise raison. Voici les exceptions à connaître, en octobre 2026 :

| Capacité | Free | Pro | Max | Team | Enterprise |
|---|---|---|---|---|---|
| Artifacts, code, graphiques | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Création de fichiers](/docs/claude-app/generating-files) (docx/pptx/xlsx/pdf) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Docs, Slides, Design](/docs/claude-app/one-claude-docs-and-slides) | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Dashboards](/docs/claude-app/dashboards-and-motion) (bêta) | ❌ | ✅ | ✅ | ✅ | ✅ |
| [Motion](/docs/claude-app/dashboards-and-motion) (bêta) | ❌ | ❌ | ❌ | ✅ | ✅ |
| Contrôles d'administration à l'échelle de l'organisation sur ce qui précède | — | — | — | ✅ | ✅ |

Deux schémas se dégagent de ce tableau, et ils se généralisent :

<Steps items={[
  {title: "Les nouvelles surfaces arrivent payantes puis descendent", body: "Docs, Slides et Design ont été lancés en bêta sur les formules payantes et sont arrivés sur Free le 8 octobre 2026, une fois sortis de la bêta. Dashboards et Motion en sont à une étape plus précoce du même parcours. Si une bêta qui vous intéresse est au-dessus de votre palier, attendre est souvent le bon choix."},
  {title: "Enterprise démarre volontairement de façon restrictive", body: "Une capacité activée par défaut sur Pro, Max et Team est souvent désactivée sur Enterprise tant qu'un propriétaire ne l'active pas dans les paramètres de l'organisation — et les propriétaires peuvent la limiter à certains groupes via des rôles personnalisés. Sur Enterprise, « ma formule l'inclut » et « je peux l'utiliser » sont deux questions différentes."},
  {title: "Les interrupteurs ne concernent pas que les administrateurs", body: "Certaines capacités doivent être activées même sur les formules individuelles — la création de fichiers se trouve derrière Settings → Capabilities sur Free, Pro et Max. Avant de conclure que votre formule manque de quelque chose, vérifiez l'interrupteur."}
]} />

## Ce que sont les « limites » en pratique

Les formules grand public plafonnent **ce que vous pouvez utiliser sur une période** (messages et usage qui se réinitialisent avec le temps), et les paliers supérieurs relèvent ces plafonds. Quand vous atteignez une limite, on vous demande en général d'attendre la réinitialisation ou de passer à un palier supérieur — **votre travail n'est pas perdu, vous faites simplement une pause**.

Les modèles plus lourds et les conversations plus longues consomment votre quota plus vite. Et depuis la [fusion de septembre 2026](/docs/claude-app/one-claude-docs-and-slides), une autre chose est vraie : **une demande formulée à la légère dans la zone de discussion ordinaire peut lancer une longue exécution agentique** qui cherche sur le web, exécute du code et écrit des fichiers. Le signal de coût est passé de la porte au prompt ; il est donc utile d'être explicite dans les deux sens.

<PromptCard title="Garder une demande peu coûteuse quand vous voulez seulement une réponse">{`Answer from this conversation only. Do not search the web, do not
run code, and do not create any files or artifacts. Two paragraphs.`}</PromptCard>

Quatre habitudes qui regagnent plus de quota qu'une mise à niveau — toutes des variantes de la [gestion du contexte](/docs/foundations/tokens-and-context) :

<Steps items={[
  {title: "Ouvrez une nouvelle conversation par sujet", body: "Chaque tour renvoie toute la conversation. Un long fil dont vous vous êtes éloigné est un pur surcoût — voir Tokens & Context."},
  {title: "Dites quand vous n'avez pas besoin de la mécanique", body: "Le prompt ci-dessus mérite d'être enregistré comme extrait. La plupart des questions n'ont pas besoin d'une recherche web et d'une exécution de code."},
  {title: "Adaptez le modèle à la tâche", body: "Prendre le modèle le plus capable pour une simple reformulation consomme du quota pour rien. Voir Models & Pricing pour la gamme actuelle."},
  {title: "Regroupez vos modifications", body: "Trois petites corrections dans un seul message coûtent à peu près le contexte d'un tour ; trois messages séparés renvoient le fil trois fois. L'exception concerne les artifacts, où une modification à la fois aboutit plus sûrement."}
]} />

## Comment choisir

<Steps items={[
  {title: "Commencez par Free", body: "Apprenez à quoi vous utilisez réellement Claude avant de payer pour un volume d'usage que vous devinez."},
  {title: "Passez à Pro quand les limites interrompent un vrai travail", body: "Pas quand vous atteignez une limite une fois — quand l'interruption vous coûte plus cher que l'abonnement."},
  {title: "Prenez Max si vous êtes un utilisateur intensif qui atteint encore les plafonds", body: "C'est une décision d'usage, pas de capacité."},
  {title: "Team ou Enterprise quand d'autres personnes sont impliquées", body: "Espace de travail partagé, contrôles d'administration, conformité — et les deux bêtas réservées aux organisations. Le déclencheur, ce sont les collègues et la gouvernance, pas le volume brut."}
]} />

## Applications et facturation API — deux choses différentes

- **Formules d'application** = un abonnement forfaitaire avec des limites d'usage (cette page).
- **Facturation API** = paiement par [token](/docs/api/tokens-and-pricing) pour ce que vous construisez. Autre modèle, autre page.

Elles ne partagent ni solde, ni limite, ni facture. Payer Max ne vous donne aucun crédit API, et les dépenses d'API ne relèvent pas vos limites de discussion. Claude Code peut puiser dans l'une ou l'autre, selon la manière dont vous l'authentifiez.

## Quiz

<Quiz questions={[
  {q: "Vous êtes sur Pro et voulez créer une vidéo explicative animée avec Claude Motion. Quelle est la situation ?", options: ["L'activer dans Settings → Capabilities", "Motion est en bêta sur Team et Enterprise uniquement — Pro ne peut pas encore l'utiliser", "Elle est disponible sur toutes les formules depuis le 8 octobre 2026", "Elle exige la facturation API en plus de Pro"], answer: 1, explain: "Motion est en bêta sur les formules Team et Enterprise uniquement (activé par défaut sur Team, désactivé sur Enterprise jusqu'à ce qu'un propriétaire l'active). Dashboards est la bêta qui atteint Pro et Max. Docs, Slides et Design sont sortis de la bêta le 8 octobre 2026 et sont sur toutes les formules, Free compris."},
  {q: "Vous atteignez votre limite d'usage au milieu d'un long travail. Qu'advient-il du travail ?", options: ["Il est supprimé et vous recommencez après la réinitialisation", "Rien — vous faites une pause jusqu'à la réinitialisation de la limite ou jusqu'à ce que vous passiez à un palier supérieur", "Il se termine avec une qualité réduite sur un modèle plus petit", "Il est mis en file d'attente et se termine automatiquement plus tard"], answer: 1, explain: "Atteindre une limite vous met en pause ; cela ne détruit pas votre travail. Vous attendez la réinitialisation de la période ou vous passez à un palier supérieur. Le remède le moins cher est généralement en amont : une nouvelle conversation par sujet, un « ne cherche pas et n'exécute pas de code » explicite quand vous voulez seulement une réponse, et un modèle adapté à la tâche."},
  {q: "Vous payez Claude Max. Combien de crédit API cela vous donne-t-il ?", options: ["Un quota mensuel de tokens proportionnel à la formule", "Aucun — abonnements d'application et facturation API sont séparés et ne partagent pas de solde", "Un accès API illimité pour les projets personnels", "Un accès API à un tarif réduit par token"], answer: 1, explain: "Une formule d'application est un abonnement forfaitaire avec des limites d'usage ; la facturation API se paie au token pour ce que vous construisez. Elles ne partagent ni solde, ni limite, ni facture. Claude Code peut s'authentifier auprès de l'une ou de l'autre, et c'est de là que vient d'ordinaire la confusion."}
]} />

<Callout type="takeaways" items={[
  "Les formules limitent surtout l'usage, pas les fonctionnalités. Monter de palier pour une seule capacité est généralement une mauvaise raison — vérifiez d'abord l'interrupteur.",
  "Les exceptions actuelles : Dashboards est en bêta sur Pro et au-dessus, Motion est en bêta sur Team et Enterprise uniquement. Docs, Slides, Design et la création de fichiers sont sur toutes les formules, Free compris.",
  "Sur Enterprise, « inclus dans ma formule » et « disponible pour moi » sont deux questions différentes — les propriétaires activent les capacités par organisation, et peuvent les limiter à des groupes.",
  "Atteindre une limite vous met en pause, cela ne fait pas perdre votre travail. Des conversations neuves, une consigne explicite de ne pas chercher et un modèle à la bonne taille regagnent plus de quota qu'une mise à niveau.",
  "Abonnements d'application et facturation API sont deux systèmes distincts, avec des soldes distincts. Max ne vous donne aucun crédit API."
]} />

## Ensuite

- [Premiers pas avec Claude.ai](/docs/claude-app/getting-started) — si vous hésitez encore sur ce que vous en feriez
- [Tokens, Context & Pricing (API)](/docs/api/tokens-and-pricing) — l'autre modèle de facturation, expliqué
- [Models & Pricing](/docs/whats-new/models-and-pricing) — la gamme actuelle, pour adapter la taille du modèle
- [Privacy & Data Handling](/docs/foundations/privacy) — ce qui diffère entre les paliers grand public et entreprise
