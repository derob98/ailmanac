# Confidentialité et traitement des données

> Source: https://derob98.github.io/ailmanac/fr/docs/foundations/privacy · AILmanac (CC BY 4.0) · last verified 2026-11-09

Ce qu'on peut coller sans risque, l'entraînement sur vos données, et quand exécuter en local.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Mener un audit en cinq questions sur n'importe quel outil d'IA avant d'y coller quoi que ce soit de sensible",
  "Comprendre pourquoi une garantie de confidentialité s'attache en général à une SURFACE ou à une OFFRE, pas au sujet dont vous parlez",
  "Distinguer les quatre questions séparées — entraînement, conservation, accès et résidence — car un outil peut être bon sur l'une et mauvais sur l'autre",
  "Reconnaître les trois surfaces de confidentialité au-delà de votre prompt : comptes connectés, mémoire, et tout ce que vous publiez ou partagez",
  "Décider quand le local ou l'auto-hébergé est réellement la bonne réponse plutôt que la réponse réflexe",
]} />

<VerifyNote lastVerified="2026-11-09" source="https://www.anthropic.com/legal/privacy">
Les politiques de traitement des données et d'entraînement diffèrent selon le fournisseur, le produit et l'offre (grand public, API ou entreprise) et évoluent avec le temps. Rien sur cette page ne remplace la lecture des conditions actuelles de votre propre fournisseur — considérez-la comme la liste des questions à poser, pas des réponses.
</VerifyNote>

Une question simple aux enjeux réels : **que devient le texte que vous envoyez à une IA ?** La réponse dépend du fournisseur, du produit et de votre offre — la bonne habitude est donc de *savoir avant de coller*.

L'erreur la plus courante est de croire que la garantie suit le **sujet traité**. Elle ne le fait presque jamais. Les garanties s'attachent à une **surface** (cette fonctionnalité, ce hub, cette API) ou à une **offre** (entreprise, zéro conservation) — ce qui veut dire que la même phrase sur votre salaire peut être traitée de deux façons complètement différentes selon l'endroit de la même application où vous l'avez saisie.

## Quatre questions, pas une

« Est-ce privé ? » recouvre quatre propriétés indépendantes. Un outil peut bien se placer sur l'une et mal sur une autre ; posez-les donc séparément.

<Steps items={[
  {title: "Entraînement — mes données servent-elles à améliorer le modèle ?", body: "Cela varie énormément selon l'offre. De nombreuses offres API et entreprise n'entraînent PAS sur vos données par défaut ; les réglages grand public dépendent souvent d'un interrupteur que vous avez peut-être modifié ou non. Vérifiez le réglage réel dans votre compte, pas la page marketing."},
  {title: "Conservation — combien de temps est-ce gardé, et supprimer supprime-t-il vraiment ?", body: "Retirer une conversation de votre historique et la retirer du stockage en arrière-plan sont deux événements différents, avec deux calendriers différents. Demandez les deux durées. Demandez séparément ce qu'il en est des données signalées pour examen de conformité, qui sont généralement conservées bien plus longtemps."},
  {title: "Accès — qui, chez le fournisseur, peut le lire, et sur quel déclencheur ?", body: "L'examen de sécurité, les enquêtes sur les abus et les escalades du support font partie du fonctionnement normal d'un service. La question n'est pas de savoir si des humains peuvent un jour le voir, mais ce qui les y conduit."},
  {title: "Résidence — où est-ce traité, et est-ce chiffré ?", body: "Important pour le RGPD, les règles sectorielles et les contrats clients. Si une région précise est exigée, c'est généralement une fonctionnalité de l'offre entreprise, pas un réglage grand public."},
  {title: "Enfin : existe-t-il une option zéro conservation ou professionnelle ?", body: "Si le travail sensible est courant pour vous, la réponse aux quatre questions précédentes devrait être « nous sommes sur l'offre où c'est contractuel » plutôt que « nous avons vérifié l'interrupteur »."}
]} />

<PromptCard title="Collez ceci dans la recherche de la documentation d'un éditeur d'IA, ou envoyez-le à son équipe commerciale">
{`For the specific product and plan we would be on:
1. Is customer input used for model training by default? Is it a per-user or
   per-organization setting, and who can change it?
2. What are the two retention windows — removal from the user-visible history,
   and deletion from back-end storage? What is retained longer, and why?
3. Under what triggers can your staff read customer conversations?
4. Can processing be pinned to a specific region, and on which plan?
5. Do you offer a zero-retention mode, and what does it disable?
Please point to the documentation for each answer rather than summarizing.`}
</PromptCard>

Si un éditeur ne peut pas répondre aux cinq questions avec des liens, c'est en soi la réponse.

## La garantie suit la surface, pas le sujet

L'exemple vivant le plus clair est la fonctionnalité **Finances personnelles** d'Anthropic. Les conversations au sein du hub Finances personnelles ne sont pas utilisées pour entraîner les modèles d'Anthropic, et sont tenues à l'écart de la mémoire et de votre récapitulatif mensuel. Collez le même relevé bancaire dans une conversation Claude ordinaire et ce sont vos **réglages de confidentialité habituels** qui s'appliquent — l'exclusion voyage avec le hub, pas avec le fait que vous parliez d'argent.

<Callout type="warning" items={[
  "Généralisez la leçon, pas l'exemple : quand vous lisez une promesse de confidentialité, trouvez le nom auquel elle est rattachée. « Dans cet espace de travail », « sur cette offre », « via cette API », « dans ce hub » — ce nom est la vraie frontière. Une promesse sans nom de portée est généralement une promesse sur les intentions de l'éditeur plutôt que sur vos données."
]} />

## Règles pratiques

- **Ne collez pas de secrets** — clés d'API, mots de passe, jetons — dans un outil d'IA, jamais. Non pas parce que l'éditeur n'est pas digne de confiance, mais parce qu'un secret dans une transcription est un secret dans un journal, une sauvegarde, un lien partagé et peut-être un ticket de support.
- **Minimisez les données personnelles.** N'envoyez que ce dont la tâche a besoin ; masquez noms, identifiants et numéros de compte quand vous le pouvez. Un modèle a rarement besoin de l'identifiant pour raisonner.
- **Les données des autres sont les leurs.** Soyez prudent avec les données personnelles de clients, de santé ou financières — il peut exister des obligations légales (RGPD, HIPAA, etc.) que votre confort personnel ne remplace pas.
- **Utilisez la bonne offre.** Pour un travail réglementé ou confidentiel, utilisez une option professionnelle/entreprise/zéro conservation, pas un compte personnel. C'est le geste le plus efficace de cette page.
- **Envisagez les modèles locaux/auto-hébergés** quand les données ne peuvent vraiment pas quitter votre environnement — vous sacrifiez un peu de capacité contre un contrôle total. Voir [une pile d'IA locale privée](/docs/models/private-local-ai-stack).

## Trois surfaces que l'on oublie

Votre prompt est la surface évidente. Ces trois-là fuient de façons qui surprennent.

| Surface | Pourquoi on la manque facilement | Que faire |
| --- | --- | --- |
| **Comptes connectés** (banques, e-mail, drive, CRM) | L'autorisation vit chez l'*agrégateur ou le fournisseur OAuth*, pas dans l'application d'IA. Résilier votre abonnement ou supprimer l'application laisse souvent la connexion active. | Auditez et révoquez à la source — le portail de l'agrégateur, la liste des applications tierces de votre compte Google/Microsoft. Considérez l'interrupteur de l'application d'IA comme un simple confort. Voir [Connecteurs](/docs/claude-app/connectors). |
| **Mémoire** | Elle est conçue pour transporter le contexte *d'une conversation à l'autre*, ce qui fait justement qu'une confidence faite une fois se retrouve dans des conversations où vous ne l'attendiez pas. | Sachez si votre outil en a une, ce qu'elle a stocké, et comment effacer une seule entrée plutôt que tout. Voir [La mémoire entre les conversations](/docs/claude-app/memory). |
| **Tout ce qui est publié ou partagé** | Un lien partagé ou un artefact publié est souvent un *objet distinct* avec sa propre durée de vie — il peut survivre à la conversation d'origine, et un artefact interactif peut lire les données connectées du lecteur. | Avant de partager, demandez-vous ce que la copie du destinataire peut faire, pas seulement ce qu'elle montre. Supprimer la conversation n'est souvent pas un nettoyage. |

## Sur l'appareil vs cloud

| | Cloud (hébergé) | Local / auto-hébergé |
|---|---|---|
| Capacité | La plus élevée | Plus basse (mais en progrès) |
| Les données quittent votre machine | Oui (selon les conditions du fournisseur) | Non |
| Mise en place/coût | Simple, paiement à l'usage | Plus d'efforts, votre matériel |
| En qui vous devez avoir confiance | Les conditions et contrôles du fournisseur | Votre propre machine, ses mises à jour et ses sauvegardes |

Le local n'est pas automatiquement plus privé — il l'est *différemment*. Un portable non chiffré contenant deux ans de transcriptions est un moins bon résultat qu'un fournisseur réputé sur une offre zéro conservation. Choisissez le local quand l'exigence est réellement « cela ne doit pas quitter le réseau », pas par réflexe.

## Quiz

<Quiz questions={[
  {
    q: "Un outil promet que les conversations de son espace Finances dédié ne servent jamais à l'entraînement. Vous collez plutôt un relevé bancaire dans une conversation normale de la même application. Qu'est-ce qui s'applique ?",
    options: [
      "La même promesse — elle concerne clairement les données financières",
      "Vos réglages de confidentialité habituels du compte",
      "Rien ; les documents collés sont toujours exclus",
      "La politique la plus stricte du produit s'applique automatiquement"
    ],
    answer: 1,
    explain: "Les garanties de confidentialité s'attachent à une surface ou à une offre, pas à un sujet. Le nom de portée dans la promesse était « l'espace Finances » — en dehors, vos réglages habituels s'appliquent. Quand vous lisez un engagement de confidentialité, trouvez le nom auquel il est rattaché ; ce nom est la vraie frontière."
  },
  {
    q: "Vous résiliez votre abonnement à l'IA. Que devez-vous supposer à propos d'un compte que vous aviez connecté via un agrégateur de données ?",
    options: [
      "Il a été révoqué automatiquement quand la facturation s'est arrêtée",
      "Il reste connecté tant que vous ne le révoquez pas chez l'agrégateur",
      "Il devient une autorisation en lecture seule",
      "Il expire après 30 jours"
    ],
    answer: 1,
    explain: "L'autorisation vit chez l'agrégateur ou le fournisseur OAuth, pas avec votre abonnement. Perdre l'accès à une fonctionnalité n'est pas la même chose que révoquer la connexion aux données. Auditez les accès tiers à la source — le portail de l'agrégateur, ou la liste des applications connectées de votre fournisseur d'identité."
  },
  {
    q: "Quelle paire d'informations de conservation devez-vous demander séparément ?",
    options: [
      "Le chiffrement au repos et en transit",
      "Le retrait de votre historique visible, et la suppression du stockage en arrière-plan",
      "Les limites de l'offre gratuite et de l'offre payante",
      "La version du modèle et sa date limite d'entraînement"
    ],
    answer: 1,
    explain: "Ce sont deux événements différents sur deux horloges différentes — une conversation peut disparaître de votre historique immédiatement et persister dans les systèmes en arrière-plan pendant des semaines. Les données signalées pour examen de conformité constituent généralement une troisième fenêtre, bien plus longue. Un seul chiffre de « durée de conservation » n'est presque jamais toute la réponse."
  }
]} />

<Callout type="takeaways" items={[
  "Posez quatre questions, pas une : entraînement, conservation, accès, résidence. Un outil peut réussir l'une et échouer sur une autre.",
  "Trouvez le nom de portée dans toute promesse de confidentialité — le hub, l'offre, l'espace de travail ou l'API auxquels elle s'applique. Ce nom est la frontière, pas le sujet dont vous parlez.",
  "Le geste le plus efficace est d'être sur la bonne offre, pas d'être malin sur ce que vous collez.",
  "Auditez les comptes connectés chez l'agrégateur ou le fournisseur d'identité, pas dans l'application d'IA.",
  "Supprimer une conversation ne supprime souvent pas l'artefact ou le lien partagé qui en est issu.",
  "Le local est différemment privé, pas automatiquement plus privé. Choisissez-le pour une vraie exigence."
]} />

## Pour aller plus loin

- [Finances personnelles dans Claude](/docs/claude-app/personal-finance) — l'exemple détaillé de chaque principe de cette page, avec les champs exacts, les frontières et les modes de défaillance
- [Qui lit vos conversations avec l'IA](/docs/security/who-reads-your-ai-chats-safety-review-escalation) — la version avancée de la question de l'*accès* : examen de sécurité, signalement aux autorités et conservation qui survit à la suppression d'une conversation
- [Ce que les conversations avec l'IA divulguent aux traqueurs](/docs/security/what-ai-chats-leak-to-trackers) — la surface qu'aucune des politiques ci-dessus ne couvre
- [Usage responsable, éthique et vérification](/docs/security/responsible-use)
