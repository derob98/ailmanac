# Reflect et Focus

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

Le récapitulatif mensuel de Claude, les rappels de pause et les heures calmes — ce qu'ils affichent, comment ils dépendent de la mémoire et le compromis de confidentialité à connaître.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
Le récapitulatif mensuel est disponible pour tous, mais les rappels de pause et les heures calmes sont encore en bêta, et la disposition des Paramètres évolue. Les chemins exacts, la disponibilité selon les offres et le contenu du récapitulatif peuvent changer — consultez les Paramètres et le centre d'aide pour le comportement actuel.
</VerifyNote>

<Callout type="objectives" items={["Comprendre ce que Claude Reflect affiche dans votre récapitulatif mensuel — et ce qu'il n'affiche pas", "Voir pourquoi il dépend de l'activation de la mémoire", "Configurer les rappels de pause et les heures calmes dans Settings → Wellbeing", "Peser le véritable compromis de confidentialité avant de l'activer", "Savoir lire les statistiques d'usage sans se laisser influencer"]} />

Le **9 juillet 2026**, Claude a ajouté en bêta deux fonctions discrètement personnelles : **Reflect** (un récapitulatif mensuel de votre usage de Claude) et les **rappels de pause et heures calmes**. Le récapitulatif est devenu disponible pour tous le **24 novembre 2026**, en arrivant aussi sur les applications iPhone et Android. Elles occupent peu de place, mais méritent d'être comprises, car elles reposent sur votre **mémoire** et déterminent la part de votre usage que Claude analyse.

## Ce que Reflect vous montre

Reflect se trouve dans **Settings → Wellbeing → Reflect** (sélectionnez « View ») ; dans l'ancienne disposition des Paramètres, c'est **Settings → Reflect**. Une fois par mois, il affiche :

- les **sujets sur lesquels vous avez passé du temps**,
- votre **jour le plus actif et votre heure de pointe**, et
- des **observations sur votre façon de travailler** avec Claude.

Il est disponible avec les offres **Free, Pro, Max et Ultra** — pas Team ni Enterprise — sur le **web, Claude Desktop et les applications iOS et Android**. Le déploiement est progressif, donc tous les comptes ne le voient pas encore.

Tout ne compte pas : le travail qui s'exécute uniquement sur votre propre ordinateur, comme les sessions locales de Claude Code, n'est pas inclus, pas plus que les conversations en navigation privée ou celles qui ont utilisé une intégration de santé.

<Callout type="warning">
Reflect **exige que la [mémoire](/docs/claude-app/memory) soit activée.** C'est la dépendance clé : le récapitulatif est généré à partir de ce que Claude retient de vos conversations. Pas de mémoire, pas de récapitulatif — et activer la mémoire pour l'obtenir signifie aussi que Claude conserve des faits sur vous d'une conversation à l'autre. Décidez d'abord du compromis sur la mémoire ; le récapitulatif en découle.
</Callout>

## Rappels de pause et heures calmes

Séparément, **Settings → Wellbeing** (**Settings → Time and focus** dans l'ancienne disposition) permet de configurer des **rappels de pause facultatifs** et des **heures calmes** pour gérer vos propres rythmes de travail. Ils sont **en bêta sur Free, Pro, Max et Ultra**. Vous les réglez sur le web ou dans Claude Desktop, et ils s'appliquent sur le web, le bureau et le mobile.

- Un **rappel de pause** vous prévient quand vous avez atteint le temps quotidien que vous avez choisi ; vous pouvez l'arrêter, le reporter ou l'ignorer.
- Les **heures calmes** couvrent les jours et les heures de début et de fin que vous choisissez. Ouvrir Claude dans cette plage affiche un rappel indiquant que vous avez réservé ce temps, et vous pouvez choisir « Continue ».

Aucun des deux n'est un verrou strict, et tous deux sont distincts des limites d'usage de votre offre. Désactiver le récapitulatif ne les efface pas.

<Steps items={[{title: "Activer la mémoire (si vous voulez Reflect)", body: "Reflect est généré à partir de la mémoire, activez-la donc d'abord — ou ignorez Reflect et n'utilisez que les rappels de pause et les heures calmes."}, {title: "Ouvrir Settings → Wellbeing → Reflect", body: "Sur le web, Claude Desktop ou les applications mobiles, ouvrez votre récapitulatif mensuel (Settings → Reflect dans l'ancienne disposition)."}, {title: "Lire votre premier récapitulatif d'un œil critique", body: "Considérez les sujets, l'heure de pointe et les « observations » comme un miroir, pas comme un tableau de scores."}, {title: "Régler rappels de pause et heures calmes", body: "Dans Settings → Wellbeing, ajoutez des rappels de pause et des heures calmes qui correspondent à votre façon de vouloir vraiment travailler."}]} />

## Le compromis qu'il faut nommer

Les fonctions de statistiques d'usage sont utiles et aussi, par conception, **orientées vers l'engagement** : un récapitulatif qui célèbre votre « jour le plus actif » est un miroir, mais peut aussi inciter à revenir. Les articles sur le lancement de Reflect l'ont présenté comme un moyen d'encourager *discrètement* un plus grand usage de l'IA. Ce n'est pas une raison de l'éviter — c'est une raison de le lire avec discernement.

<Callout type="tip">
Une bonne façon d'utiliser Reflect : parcourir les *sujets* pour repérer où est réellement allée votre attention, ignorer la mise en scène de séries et de pics, et laisser les heures calmes — pas un récapitulatif — décider du moment où vous vous arrêtez. La valeur est dans l'éclairage ; la ludification est facultative.
</Callout>

## Lien avec les autres fonctions de mémoire

Ne confondez pas les différentes choses que Claude qualifie de « proches de la mémoire » :

| Fonction | Ce qu'elle fait | Mémoire requise ? |
|---|---|---|
| [Mémoire](/docs/claude-app/memory) | Conserve des faits sur vous d'une conversation à l'autre | — (c'est la mémoire) |
| **Reflect** | Récapitulatif mensuel des sujets, de l'heure de pointe et des observations de travail | **Oui** |
| **Rappels de pause et heures calmes** | Rappels facultatifs, réglés dans Settings → Wellbeing | Non |
| [Projets](/docs/claude-app/projects) | Contexte délimité pour un ensemble de travaux | Non |

<Quiz title="Testez-vous" questions={[{q: "Pourquoi Claude Reflect exige-t-il que la mémoire soit activée ?", options: ["La mémoire rend l'application plus rapide", "Le récapitulatif est généré à partir de ce que Claude retient de vos conversations", "C'est une restriction arbitraire"], answer: 1, explain: "Reflect résume les sujets, les heures de pointe et les habitudes de travail — tout est tiré de la mémoire. Sans mémoire, il n'y a rien à analyser."}, {q: "Quelle fonction ne dépend PAS de l'activation de la mémoire ?", options: ["Le récapitulatif mensuel de Reflect", "Les rappels de pause et les heures calmes", "Les deux dépendent de la mémoire"], answer: 1, explain: "Les rappels de pause et les heures calmes sont de simples rappels facultatifs ; seul le récapitulatif de Reflect est généré à partir de la mémoire."}, {q: "Quelle est la manière lucide de lire un récapitulatif Reflect ?", options: ["Traiter le « jour le plus actif » comme un record à battre", "Utiliser les sujets comme un miroir de votre attention et ignorer la mise en scène de séries", "Désactiver toutes les statistiques"], answer: 1, explain: "La répartition par sujets est réellement instructive ; la mise en scène de pics et de séries est orientée vers l'engagement. Gardez l'éclairage, laissez la ludification."}]} />

<Callout type="takeaways" items={["Reflect (Settings → Wellbeing → Reflect) fournit un récapitulatif mensuel des sujets, du jour le plus actif, de l'heure de pointe et des observations de travail — disponible pour tous sur Free, Pro, Max et Ultra, sur le web, Desktop et mobile.", "Il exige que la mémoire soit activée, car le récapitulatif est construit à partir de ce que Claude retient sur vous.", "Les rappels de pause et les heures calmes (encore en bêta) sont distincts et n'exigent pas la mémoire.", "Les récapitulatifs d'usage sont orientés vers l'engagement par conception — lisez les sujets comme un miroir et laissez les heures calmes, pas les séries, régir vos pauses."]} />

## Sources et lectures complémentaires

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — où se trouve le récapitulatif, disponibilité par offre et contenu affiché.
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — les paramètres Wellbeing, pas à pas.
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — l'entrée de disponibilité générale du 24 novembre 2026.
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — le lancement en bêta du 9 juillet 2026.
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — l'article qui a cadré l'angle d'engagement de Reflect.
- Voir aussi sur AILmanac : [Memory Across Chats](/docs/claude-app/memory), [Projects](/docs/claude-app/projects) et [Privacy](/docs/foundations/privacy).


## Suite

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)
