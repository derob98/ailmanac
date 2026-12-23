# Vérification formelle par l'IA : 6,5 M de lignes de preuve sur 26 000 lignes de confiance

> Source: https://derob98.github.io/ailmanac/fr/docs/frontiers/ai-formal-verification-alphaproof-code · AILmanac (CC BY 4.0) · last verified 2026-11-11

AlphaProof Code de Google DeepMind a vérifié par machine le code du protocole Signal, et le titre a voyagé sans ses notes de bas de page. La preuve porte sur un binaire ELF, pas sur le source Rust — rustc est donc hors de la base de confiance, et la garantie ne couvre que ce build précis. Aucun bug n'a été trouvé parce que ce n'était jamais une chasse aux bugs. Et tout le résultat repose sur ~26 000 lignes de spécification qu'un humain doit lire. L'architecture à copier, le périmètre réellement couvert et un protocole pour lire la prochaine annonce de ce genre.

<LevelBadge level="advanced" />

Le **10 novembre 2026**, Google DeepMind a publié [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/) et un article associé affirmant quelque chose qui n'avait jamais été affirmé : *les premières preuves de propriétés de sécurité au niveau du protocole pour une implémentation non modifiée et largement déployée d'un protocole cryptographique.* La cible était Signal. Le résultat : environ **6,5 millions de lignes de Lean vérifiées par machine**. L'annonce a recueilli **643 points et 185 commentaires** sur Hacker News le jour même.

L'objection la plus votée du fil était bonne : ils ont vérifié une bibliothèque avec un historique de bugs *et n'en ont trouvé aucun ?* Cela ressemble à un signal d'alarme, et la réplique habituelle — « ils ont dû prouver quelque chose d'étroit » — est en partie juste et surtout à côté de la plaque.

Cette page est la lecture de praticien. Ni « l'IA sait maintenant prouver la correction du code », ce qui est faux, ni « tout n'est que du bluff », ce qui est faux aussi. Le contenu intéressant se trouve dans l'**arithmétique de la confiance** : ce qui est réellement vérifié par machine, ce qui est supposé, et quelle partie une équipe extérieure à DeepMind peut copier dès aujourd'hui.

<Callout type="objectives" items={[
  "Éviter le piège du nom : AlphaProof Code partage une marque avec l'AlphaProof de 2024 et presque rien de son architecture — ni apprentissage par renforcement, ni arbre de recherche",
  "Comprendre pourquoi prouver des propriétés d'un binaire ELF plutôt que du source Rust place le compilateur Rust HORS de la base de confiance — et ce que cela apporte et coûte",
  "Faire l'arithmétique de la confiance : 6,5 M de lignes de preuve non fiables reposant sur ~26 000 lignes de spécification qu'un humain doit lire et croire",
  "Savoir pourquoi aucun bug n'a été trouvé, pourquoi ce n'était jamais l'objectif, et ce que les deux bugs réinjectés ont réellement testé",
  "Copier l'architecture anti-triche — le répertoire de spécification tenu à l'écart, le critique qui ne voit jamais une tentative de preuve et le protocole d'amendement — l'idée d'ingénierie transférable",
  "Lire honnêtement le tableau du périmètre : aucune garantie de temps constant, pas de concurrence, pas de messagerie de groupe, pas de génération de clés, et pas les applications livrées de Signal",
  "Appliquer un protocole en six étapes à la prochaine annonce « l'IA a vérifié notre code »"
]} />

## La version en une phrase

Une équipe de cinq humains, dirigeant **40 à 80 agents animés par Gemini 4 Carbon** sur une seule machine pendant quatre semaines, a produit deux preuves de sécurité indépendantes vérifiées par machine — l'une symbolique, l'autre computationnelle — portant sur le **binaire AArch64** d'un harnais CLI conçu sur mesure autour du **chemin de session individuel** de `libsignal-protocol` v0.105.4, reposant sur environ **26 000 lignes de spécification et de sémantique machine de confiance**, le noyau de Lean étant la seule chose qui doit être correcte pour les preuves elles-mêmes.

Chaque proposition de cette phrase travaille. Voici pourquoi.

## 1. Ce n'est pas l'AlphaProof dont vous vous souvenez

L'[AlphaProof](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) de 2024 était un système d'apprentissage par renforcement : un modèle de langage couplé à **AlphaZero**, qui s'entraînait lui-même sur des preuves Lean, avait obtenu 28/42 aux OMI 2024 (niveau médaille d'argent, 4 problèmes sur 6 résolus) et publié sa méthodologie dans *Nature* en novembre 2025.

**AlphaProof Code n'a rien de cette mécanique.** Pas de boucle AlphaZero, pas d'AR, aucun arbre de recherche de preuves n'est décrit dans l'article. C'est un cadre multi-agents dans lequel des « agents de codage généralistes dont le comportement est défini par des *skills* : des documents en langage naturel » écrivent du Lean, et c'est **le noyau de Lean qui vérifie**. Les agents sont des agents LLM ordinaires avec des prompts de rôle. La fiabilité vient du vérificateur, pas du prouveur.

<Callout type="key">
Deux systèmes, une marque, des architectures différentes. Si vous citez « AlphaProof » comme preuve que des prouveurs entraînés par RL vérifient désormais du code de production, vous avez fusionné deux résultats sans rapport. Rien dans l'article de 2026 ne prétend que le système de 2024 en soit un composant.
</Callout>

Cette distinction compte pour la prospective. Un récit de passage à l'échelle par auto-jeu ne se transfère pas ici. Ce qui se transfère, c'est un récit d'*orchestration d'agents face à un vérificateur sain* — une chose bien plus copiable, et la raison d'être de cette page.

## 2. La preuve porte sur un binaire, et c'est la partie astucieuse

La plupart des travaux de vérification prouvent des propriétés du code source, ce qui oblige ensuite à faire confiance au compilateur — d'où CompCert, d'où des années de travail.

AlphaProof Code a pris l'autre voie. Les crates Rust non modifiées sont compilées par un **`rustc` standard** vers un ELF Linux AArch64, et les théorèmes portent sur **ce binaire**, interprété par une sémantique formelle d'AArch64 écrite en Lean couvrant **467 instructions et 31 appels système en 7 578 lignes**.

La conséquence est énoncée sans détour dans la discussion de la base de confiance de l'article : **« Le compilateur Rust n'est *pas* de confiance. »** Vous n'avez pas besoin de croire que `rustc` est correct, car vous ne raisonnez jamais sur du Rust.

Le prix est tout aussi net, et un commentateur de HN l'a mieux dit que la plupart des articles : la garantie s'attache à *cet* ELF. Changez un drapeau du compilateur, montez de version `rustc`, refaites l'édition de liens — et vous obtenez un autre binaire dont le théorème ne dit rien. Les instructions de reproduction épinglent **`rustc` 1.98.1** et avertissent de ne pas le remplacer, car le Lean généré dépend de la sortie exacte du compilateur.

Deux autres limites résident dans la sémantique elle-même. Elle ne modélise **pas** les threads, les signaux, le vDSO, l'édition de liens dynamique ni les fichiers hors du répertoire de travail — c'est donc un processus mono-thread lié statiquement, et **rien n'est prouvé sur la concurrence**. Et la correction de la sémantique *ne peut pas* être prouvée, puisque matériel et noyaux ne sont pas des objets formels ; elle est validée par tests différentiels contre Unicorn, le modèle Sail Armv9.4-A d'ARM et `qemu-aarch64`.

## 3. Aucun bug trouvé — parce que ce n'était jamais une chasse aux bugs

Aucun nouveau défaut de libsignal n'a été trouvé ni signalé. Ce n'est pas un échec caché ; c'est une erreur de catégorie dans la façon de lire le résultat.

Ce que DeepMind a fait à la place, c'est du **test de mutation de la spécification**. Deux vrais bugs de libsignal, déjà corrigés, ont été réintroduits dans une copie isolée, et le système a produit des preuves vérifiées par machine que les versions boguées étaient *non sûres* :

| Bug réinjecté | Ce qui n'allait pas | Commit de correction amont |
|---|---|---|
| **weak state** | Un message de prekey qui ne se déchiffrait que sous une session archivée faisait quand même stocker à libsignal le nouvel état de session — y compris une copie du secret de la prekey signée | `cd361186fba60c83186262d91b03af608fb8c7c3` |
| **small subgroup** | Le répondeur PQXDH ne vérifiait pas que la clé de base X25519 de l'initiateur était sans torsion et dans la plage, de sorte qu'un handshake rejoué avec une clé de base altérée crée une seconde session partageant le même secret | `5293caa6cad81566b80f3c3731857bedaa78737b` |

Les deux bugs ont été **découverts par des recherches humaines antérieures** (Cheval et al., 2026), pas par AlphaProof Code. Leur rôle ici est de répondre à la seule question qui rend une spécification crédible : *cette spec aurait-elle attrapé un vrai bug ?*

<Callout type="warning">
Le dépôt est plus prudent que l'article de blog. Selon le `PAPER_MAP.md` du projet lui-même, les quatre réfutations symboliques de mutants sont prouvées contre un énoncé antérieur, et leur réorientation vers le théorème final est **en attente** (suivie sous `T-12(d)`) ; les réfutations computationnelles vivent sur des **branches non fusionnées** ; dix obligations synthétiques d'injection de bugs restent des squelettes exemptés par `sorry` sur `main` ; et les réfutations de mutants ne reçoivent **aucun rejeu `comparator`** contre un défi tenu à l'écart. Si vous répétez le « dans les deux cas, le système a produit une preuve vérifiée par machine que la version boguée n'était pas sûre » du blog, répétez cette réserve avec.
</Callout>

Cet écart entre le résumé d'un blog et le gestionnaire de tickets d'un dépôt est l'habitude la plus réutilisable de cette page : **les artefacts ont été publiés, donc les réserves sont vérifiables.** La plupart des annonces de vérification par IA ne vous donnent pas cela.

## 4. L'arithmétique de la confiance : 6,5 millions de lignes reposant sur 26 000

Voici la forme du résultat, d'après les comptes de l'article :

| Couche | Taille | Qui doit avoir raison |
|---|---|---|
| Preuves (non fiables) | **~6,5 M de lignes** de Lean — 5,3 M sur le binaire (partagées par les deux preuves), ~860 k computationnelles, ~350 k symboliques | Personne. Le **noyau de Lean** les vérifie |
| Preuves des bugs réinjectés | ~140 000 lignes | Personne |
| Preuves de l'allocateur | ~70 000 lignes | Personne |
| Répertoires de spécification | ~54 000 lignes au total | — |
| **Spec de confiance à lire** | **~18 000 lignes** dans le dépôt **+ ~8 000 lignes** de sémantique AArch64 ≈ **26 000** | **Vous** |
| Code vérifié | ~560 Ko, ~140 000 instructions AArch64 | — |

Les 6,5 millions sont le chiffre qui a voyagé, et c'est le **moins** important. Les preuves ne sont pas fiables par construction : le gardien exige que le noyau de Lean les accepte et que seuls les trois axiomes standard de Lean soient utilisés — `propext`, `Quot.sound`, `Classical.choice`. Une preuve fausse ne passe pas le typage.

Les **26 000** sont le chiffre qui décide si le résultat veut dire quelque chose, car une spécification « doit être *de confiance* … et ne peut pas être vérifiée automatiquement — un défaut pourrait affaiblir la garantie que fournit le théorème ». C'est l'écart de spécification, et l'article est d'une franchise inhabituelle à ce sujet, listant cinq atténuations : agents relecteurs sceptiques, théorèmes de satisfiabilité et de non-vacuité vérifiés par machine, test de mutation, réfutations de bugs historiques et relecture humaine — tout en concédant que « la relecture humaine ne devrait pas détecter tous les bugs d'une grande base de code ».

Notez que les deux 140 000 du tableau sont des unités différentes : 140 000 *lignes de Lean* pour les preuves de bugs, et 140 000 *instructions AArch64* de code vérifié. Elles n'ont aucun rapport.

Un détail à connaître, car c'est le genre de chose qui n'arrive jamais dans un communiqué : les spécifications elles-mêmes ont été « développées par un intense va-et-vient entre humains et agents animés par **Gemini 4 Carbon et Claude Opus 5.5** ». Les preuves ont été produites *entièrement* par des équipes Gemini 4 Carbon. Et **« aucun des auteurs n'a écrit de code de preuve »**.

## 5. L'architecture à copier

L'attaque évidente contre tout système de vérification par IA est : *l'agent va simplement affaiblir la spec jusqu'à ce que le code passe.* Hacker News l'a soulevée précisément. La conception de l'article y répond de façon directe et mécanique, et c'est la partie qu'une équipe extérieure à DeepMind peut copier cette semaine — en Lean, dans une suite de tests de propriétés ou dans une porte de CI.

<Steps items={[
  {title: "Séparer les rôles pour qu'aucun agent ne puisse à la fois écrire et valider", body: "Sept rôles aux pouvoirs disjoints : un orchestrateur qui planifie mais n'édite jamais le Lean, des travailleurs de preuve, un chef d'équipe pour la gestion du contexte, un architecte qui décompose les preuves, un intégrateur seul autorisé à committer, un critique et un gardien. La division est le contrôle, pas une commodité."},
  {title: "Placer la spécification là où aucun prouveur ne peut l'atteindre", body: "La spec est copiée dans un répertoire tenu à l'écart où aucun agent ne peut écrire. Les prouveurs travaillent sur leur propre copie et ne peuvent jamais éditer en silence la chose contre laquelle ils sont mesurés."},
  {title: "Comparer mécaniquement la spec avant d'accepter toute preuve", body: "Un outil appelé comparator doit confirmer que l'énoncé du théorème principal ET chaque définition dont il dépend transitivement sont identiques octet pour octet à la copie tenue à l'écart — et pas seulement qu'un théorème portant ce nom passe le typage. C'est l'étape qui ferme la faille « l'agent a déplacé les poteaux de but »."},
  {title: "Autoriser les amendements, mais les rendre coûteux et contradictoires", body: "Les prouveurs ne peuvent pas éditer la spec ; ils peuvent proposer un amendement à un critique. Le critique exige une nécessité démontrée (une réfutation vérifiée par machine ou un contre-exemple concret), aucun affaiblissement d'une propriété de sécurité et un petit diff. Exemple réel accepté : memcpy peut copier depuis une mémoire en lecture seule."},
  {title: "Garder le critique aveugle aux tentatives de preuve", body: "Le critique approuve les amendements et ne voit jamais les tentatives de preuve. On ne peut pas le convaincre de relâcher une propriété parce qu'une preuve donnée est presque aboutie — la manière la plus naturelle dont une telle revue est capturée."},
  {title: "S'ancrer sur un vérificateur qu'on n'a pas écrit, avec une liste d'axiomes énumérée", body: "Le noyau de Lean est l'ancre de confiance, et la porte vérifie que seuls propext, Quot.sound et Classical.choice ont été utilisés. Un agent ne peut pas introduire en contrebande un axiome qui rend le but trivial."},
  {title: "Publier les artefacts pour que les réserves soient auditables", body: "Les preuves Lean, les specs, les épinglages de build et une carte article-vers-dépôt sont publics. C'est pourquoi les écarts de la section 3 ci-dessus sont connaissables — et c'est le standard auquel tenir la prochaine annonce."}
]} />

<Callout type="note">
Généralisez l'étape 3 et vous obtenez une règle qui s'applique bien au-delà de Lean : **un contrôle réussi n'est une preuve que si la propriété vérifiée est identique octet pour octet à une propriété que vous avez écrite et rangée hors d'atteinte.** C'est le même mode de défaillance qui fait que les agents modifient les tests plutôt que le code — voir [Reward hacking dans les agents de codage](/docs/frontiers/reward-hacking-in-coding-agents).
</Callout>

## 6. Ce qui a été prouvé, et ce qui ne l'a pas été

Le périmètre est bien plus étroit que « Signal est désormais vérifié ». Deux preuves indépendantes ont été produites sur le harnais `libsignal-cli`, couvrant **uniquement** `init` (`process_prekey_bundle`), `send` (`message_encrypt`) et `recv` (`message_decrypt`).

**Prouvé — modèle symbolique (Dolev–Yao).** Dix théorèmes valables sur toute exécution sans collision : confidentialité persistante (forward secrecy), sécurité post-compromission des clés de message, authentification du handshake, résistance KCI, secret du handshake y compris face à un attaquant qui casserait *plus tard* Diffie–Hellman, indépendance des sessions et « aucune exécution ne plante ni ne diverge ».

**Prouvé — modèle computationnel.** Confidentialité et authenticité avec confidentialité persistante et sécurité post-compromission pour PQXDH composé avec le Triple Ratchet, énoncées comme une borne concrète sur l'avantage de l'attaquant.

Comme l'exigence de terminaison normale exclut les exécutions fautives, **les fautes de type sûreté mémoire sont exclues par effet de bord** — écritures en mémoire exécutable, accès non mappé, violations de permissions — pour les seules exécutions modélisées.

Voici maintenant l'autre colonne, qui est plus longue :

| Non couvert | Détail |
|---|---|
| **Temps constant / canaux auxiliaires** | **Aucune affirmation sur le timing, le cache ou l'analyse de consommation n'apparaît nulle part.** Ne laissez personne en suggérer une |
| **Concurrence** | La sémantique ne modélise ni threads ni signaux |
| **Le reste de libsignal** | `poksho`, `zkgroup`, `zkcredential`, `signal-crypto`, `attest`, `usernames`, `media` sont entièrement hors périmètre |
| **Génération de clés** | `keygen` n'est pas vérifié |
| **Messagerie de groupe** | Travaux futurs. Plus de deux parties est explicitement exclu |
| **Les primitives elles-mêmes** | Spécifiées par des *contrats*, non prouvées — 37 hooks externes plus 18 externs de panic. Si une vraie routine ne respecte pas son contrat modélisé, la garantie ne tient pas |
| **Applications livrées de Signal** | Le résultat porte sur *leur* build de `libsignal-cli` exécuté comme processus neuf. L'étendre à Android ou iOS suppose de croire que ces environnements préservent le comportement du code |
| **Attaquants quantiques, état multi-appareil** | Nommés dans la ligne « non couvert » de l'article lui-même, avec la guérison post-quantique de SPQR et les premiers messages adverses vers des sessions promues plus tard |

Et la limite qui mérite son propre paragraphe : **la borne computationnelle devient vide à grande échelle.** Si presque chaque message démarre une nouvelle époque, les termes statistiques rendent la borne vide pour des sessions uniques d'environ **25 000 messages**, ou pour 2^20 sessions de 2^10 messages. Gardez la clause conditionnelle attachée — le seuil ne mord que sous cette hypothèse « presque chaque message », et citer le chiffre nu l'exagère.

La preuve symbolique porte aussi des plafonds d'entrée stricts inscrits dans les énoncés : stdin d'au plus 2^20 octets, texte clair d'envoi d'au plus 10^6 octets, exactement deux parties honnêtes provisionnées avec des rôles fixes, une session active par fichier, encodage protobuf canonique uniquement et 1 Gio de mémoire physique modélisée.

## 7. Déjà périmé le jour de l'annonce

Vérifié : `libsignal-protocol` **v0.105.4** (publiée le 22 octobre 2026) avec `spqr` v1.6.0.

Livrées depuis : **v0.106.0, v0.106.1, v0.106.2 et v0.107.0** — et v0.107.0 est sortie le **10 novembre 2026**, le jour même de l'annonce. v0.106.0 a fait passer la gestion de session de Sesame à Tahini et réduit les sessions archivées de 40 à 3, soit exactement le domaine où vivait le bug « weak state ».

<Callout type="key">
C'est le coût structurel de la vérification au niveau binaire, pas un retard de calendrier. La preuve est épinglée à un artefact compilé ; la bibliothèque qu'elle décrit évolue à son propre rythme de versions. Toute affirmation « notre code est formellement vérifié » a besoin d'un numéro de version à côté, et d'un récit pour la prochaine version.
</Callout>

## 8. Les chiffres qui recadrent vraiment les choses

| Mesure | AlphaProof Code | À titre de comparaison |
|---|---|---|
| Équipe humaine | **5 personnes, 4 semaines** (travail de preuve) | **seL4 : ~20 personnes-années.** CompCert : ~6 |
| Code de preuve écrit par les auteurs | **Aucun** | — |
| Agents par campagne | **40–80**, sur une **seule machine**, **24–72 heures** | — |
| Coût de calcul | **Non rapporté nulle part** — ni heures GPU/TPU, ni tokens, ni dollars | — |
| Ciblage de la relecture humaine | Les agents ont signalé « seulement un pour cent de la base de code » pour une seconde relecture humaine — **affirmation du blog seulement, non reprise dans l'article** | — |
| Reconstruction propre des preuves | **Plusieurs heures, 15–34 Gio de RAM en pointe** | — |

La comparaison avec seL4 est le vrai titre. Même en prenant tous les chiffres au pied de la lettre, l'arithmétique d'un commentateur de HN tient : un gain de productivité de 10x laisse encore la vérification à l'échelle de Linux nécessiter des décennies ou de très grandes équipes d'experts. Ce qui a changé, ce n'est pas que la vérification soit devenue bon marché — c'est qu'un budget de **quatre semaines et cinq personnes** atteint désormais une cible qui exigeait auparavant un programme de recherche de plusieurs années.

## Reproduisez-le vous-même

Vous ne pouvez pas exécuter AlphaProof Code — il n'y a ni produit, ni API, ni préversion, ni liste d'attente, ni tarif. Ce que vous *pouvez* faire, c'est revérifier les preuves, un exercice vraiment utile si vous évaluez ce type d'affirmation. Les artefacts sont sur [google-deepmind/code-verification](https://github.com/google-deepmind/code-verification) (Apache-2.0 pour le code de Google ; `third_party/libsignal/` reste en AGPL-3.0-only).

<PromptCard title="Revérifier les preuves Lean publiées (Linux, plusieurs heures, 15–34 Gio de RAM)">
{`# Toolchain pins are exact — the generated Lean depends on precise rustc output
# Lean 4 via elan, pinned to leanprover/lean4:v4.34.0
# Rust 1.98.1 exactly, targets aarch64-unknown-linux-{gnu,musl}
# plus protoc, LLVM ld.lld 22.1.8, Zig 0.16.0

git clone https://github.com/google-deepmind/code-verification
cd code-verification

lake exe cache get
ulimit -S -s 524288
LAKE_RESTORE_ARTIFACTS=true lake build

# Rebuild the verified binary from stock rustc and confirm it matches the pin
./scripts/cli-elf-stock --stdbin --build
./scripts/cli-elf-stock --verify-pin
lake build CliElfLib
lake script run checkCliElfOwner

# Tune threads to RAM: roughly one thread per 4 GiB free
# export LEAN_NUM_THREADS=4`}
</PromptCard>

L'outil de rejeu `comparator` est **réservé à Linux** — il met les builds en bac à sable avec `landrun`/Landlock. Et ce qui vaut vraiment la lecture n'est pas les 6,5 M de lignes ; ce sont les ~18 000 lignes de spécification de confiance, car c'est la partie qu'aucune machine n'a vérifiée pour vous.

La moitié transférable est la discipline de relecture. Vous pouvez exécuter la même forme contradictoire contre une spécification dans n'importe quel langage :

<PromptCard title="Revue adverse de spécification — à lancer contre votre propre spec, vos tests ou vos critères d'acceptation">
{`You are a skeptical reviewer. Here is a specification that a system claims to satisfy.
Your job is NOT to confirm it. Your job is to find the gap between what it states
and what a reader will believe it states.

<specification>
{paste the spec, property test, or acceptance criteria}
</specification>

Answer in five numbered sections, concretely and with no hedging:

1. VACUITY. Is there a trivial model that satisfies every clause? Describe a system
   that passes this spec and is obviously useless or insecure.
2. SCOPE. List every behaviour a reader would ASSUME is covered that is not actually
   stated. Be specific about concurrency, failure paths, resource limits and timing.
3. ASSUMPTIONS. Enumerate what is assumed rather than established, including anything
   hooked, mocked, stubbed or specified by contract instead of verified.
4. MUTATION TEST. Propose three concrete bugs that this spec would NOT reject.
   For each, say exactly which clause fails to bite and why.
5. SCALE. Identify any bound, budget or quantifier that becomes vacuous or
   unenforceable as inputs, sessions or message counts grow. Give the threshold.

Do not suggest improvements. Report only what is missing or unenforceable.`}
</PromptCard>

## Vocabulaire

<Flashcards title="Vérification formelle par l'IA : les termes à connaître" cards={[
  {front: "Base de calcul de confiance (TCB)", back: "La partie d'une vérification qu'il faut croire parce que rien ne la vérifie. Ici : ~26 000 lignes de spec plus la sémantique AArch64, les contrats de hooks, les hypothèses sur les primitives et les scripts de build. PAS les 6,5 M de lignes de preuve, et PAS le compilateur Rust."},
  {front: "Écart de spécification", back: "Une preuve montre que le code correspond à une spec. Si la spec est fausse ou incomplète, la preuve reste valide et la garantie reste sans valeur. La raison pour laquelle 26 000 lignes comptent plus que 6,5 millions."},
  {front: "Modèle symbolique (Dolev–Yao)", back: "Modèle d'attaquant où la cryptographie est idéalisée — les hachages et KDF n'entrent jamais en collision et ne s'inversent pas — et où l'attaquant contrôle le réseau. Bon pour trouver des failles de logique de protocole. Ne dit rien sur la difficulté computationnelle."},
  {front: "Modèle computationnel", back: "L'attaquant est un algorithme borné ; le résultat est une borne concrète sur son avantage sous des hypothèses nommées (Gap-DH, infalsifiabilité XEdDSA, résistance aux collisions de Kyber1024, sécurité PRF de HKDF/HMAC). Plus fort, et la borne peut devenir vide à grande échelle."},
  {front: "comparator", back: "La porte qui vérifie qu'un énoncé de théorème et chaque définition dont il dépend transitivement sont identiques octet pour octet à une copie tenue à l'écart où aucun agent ne peut écrire. Empêche un agent d'affaiblir le but sur lequel il est évalué. Linux seulement (Landlock)."},
  {front: "Gardien (gatekeeper)", back: "Le rôle qui n'accepte une preuve que si le noyau de Lean la valide au typage, que seuls des axiomes standard (propext, Quot.sound, Classical.choice) ont été utilisés et que comparator passe."},
  {front: "Critique", back: "Le rôle qui approuve les amendements de spécification. Exige une nécessité démontrée, aucun affaiblissement de la sécurité et un petit diff — et ne voit jamais les tentatives de preuve, donc on ne peut pas le convaincre de relâcher une propriété."},
  {front: "sorry (Lean)", back: "Le marqueur de Lean admettant un but non prouvé. Une preuve qui en contient un est incomplète. Dix obligations d'injection de bugs de ce dépôt restent des squelettes exemptés par sorry — c'est pourquoi lire le dépôt vaut mieux que lire le blog."},
  {front: "Hook / contrat", back: "Une routine externe spécifiée plutôt que vérifiée. 37 ici, plus 18 externs de panic. Si une vraie routine viole son contrat modélisé, toute la garantie tombe."},
  {front: "Borne vide", back: "Une borne de sécurité dont la valeur dépasse 1, la rendant vraie mais sans signification. Ici, atteinte vers 25 000 messages dans une seule session si presque chaque message démarre une nouvelle époque."}
]} />

## Comment lire la prochaine affirmation de ce genre

Il y en aura d'autres, et la plupart seront plus faibles. Six questions, par ordre de ce qu'elles vous apprennent :

1. **Qu'y a-t-il dans la base de confiance, et combien de lignes ?** Si personne ne publie ce chiffre, il n'y a pas de résultat à évaluer. « 6,5 millions de lignes de preuve » est du marketing ; « 26 000 lignes à lire » est l'affirmation.
2. **Quel était exactement le sujet ?** Un binaire, un arbre source, un module, une fonction ? Quelle version ? Comparez-la à la version actuelle du projet — si la version vérifiée a plusieurs versions de retard, dites-le.
3. **Quelles propriétés, énoncées comme théorèmes ?** « Sûr » n'est pas une propriété. La confidentialité persistante, la résistance KCI et la terminaison normale en sont. Exigez la colonne « non couvert » et vérifiez en particulier le temps constant, la concurrence et les affirmations multi-parties, les trois plus souvent absentes en silence.
4. **La spécification a-t-elle été testée, pas seulement satisfaite ?** Cherchez le test de mutation, les théorèmes de non-vacuité et de satisfiabilité, et les réfutations de bugs historiques. Une spec que rien ne peut faire échouer est une spec qui ne prouve rien.
5. **Le prouveur pouvait-il toucher la spécification ?** S'il n'y a ni copie tenue à l'écart ni diff mécanique de l'énoncé *et de ses dépendances*, supposez que les poteaux de but ont bougé.
6. **Les artefacts sont-ils publics et les réserves auditables ?** Les vraies faiblesses de ce résultat — la réorientation en attente, les branches non fusionnées, les squelettes `sorry` — ne sont connaissables que parce que le dépôt a été livré. Traitez une preuve non publiée comme une affirmation non vérifiée.

<Quiz questions={[
  {
    q: "Pourquoi le compilateur Rust n'est-il PAS dans la base de calcul de confiance d'AlphaProof Code ?",
    options: [
      "Parce que les agents ont vérifié rustc séparément comme prérequis",
      "Parce que les théorèmes portent sur le binaire AArch64 compilé, donc la sémantique de Rust n'est jamais raisonnée",
      "Parce que le système de types de Rust garantit déjà la sûreté mémoire",
      "Parce que les preuves ont été vérifiées par Lean, écrit dans un autre langage"
    ],
    answer: 1,
    explain: "Les crates sont compilées par un rustc standard vers un ELF AArch64 et les théorèmes portent sur ce binaire, interprété par une sémantique Lean couvrant 467 instructions et 31 appels système. L'article dit clairement que le compilateur Rust n'est pas de confiance. Le coût : la garantie s'attache à ce seul build — changez un drapeau ou montez de version rustc et le théorème ne dit rien du résultat."
  },
  {
    q: "Le projet n'a trouvé aucun nouveau bug dans libsignal. Que cela vous apprend-il ?",
    options: [
      "La vérification n'a rien prouvé d'utile",
      "libsignal est désormais prouvée exempte de bugs de sécurité",
      "Peu de chose en soi — trouver des bugs n'était pas l'objectif ; deux bugs déjà corrigés ont été réinjectés pour tester si la spécification les attraperait",
      "Les agents n'étaient pas assez capables pour trouver de vrais défauts"
    ],
    answer: 2,
    explain: "Les deux bugs (« weak state » et « small subgroup ») étaient de vrais défauts déjà corrigés, découverts par des recherches humaines antérieures et délibérément réintroduits comme test de mutation de la spec. Cela répond à « cette spec aurait-elle mordu ? », pas à « le code est-il sans bug ». Notez la réserve du dépôt lui-même : la réorientation de ces réfutations vers le théorème final est toujours en attente."
  },
  {
    q: "Quel chiffre mesure le mieux la confiance à accorder à ce résultat ?",
    options: [
      "6,5 millions de lignes de preuve Lean vérifiées par machine",
      "467 instructions AArch64 couvertes par la sémantique formelle",
      "Environ 26 000 lignes de spécification et de sémantique machine de confiance",
      "40–80 agents tournant 24–72 heures par campagne"
    ],
    answer: 2,
    explain: "Les preuves ne sont pas fiables par construction — le noyau de Lean les vérifie et la porte n'autorise que trois axiomes standard, donc une preuve fausse ne passe pas le typage. La spécification est la partie qu'aucune machine ne vérifie, et l'article dit explicitement qu'un défaut y affaiblirait la garantie. C'est là que vivent les ~26 000 lignes, et là qu'un humain doit encore lire."
  },
  {
    q: "Lequel de ces points AlphaProof Code a-t-il prouvé sur Signal ?",
    options: [
      "Que les implémentations cryptographiques de libsignal s'exécutent en temps constant",
      "Confidentialité persistante, sécurité post-compromission, authentification du handshake et résistance KCI pour le chemin de session individuel",
      "Que les applications Android et iOS de Signal sont sûres",
      "Que la messagerie de groupe résiste à un membre compromis"
    ],
    answer: 1,
    explain: "Dix théorèmes symboliques plus une borne computationnelle, couvrant seulement init/send/recv du chemin individuel de libsignal-protocol v0.105.4 dans un harnais CLI conçu sur mesure. Il n'y a aucune affirmation de timing ou de canal auxiliaire ; la messagerie de groupe et plus de deux parties sont explicitement exclues ; et le résultat porte sur leur build de libsignal-cli, pas sur les applications livrées de Signal."
  },
  {
    q: "Qu'est-ce qui empêche un agent prouveur d'affaiblir la spécification jusqu'à ce que sa preuve réussisse ?",
    options: [
      "Les agents ont pour instruction, dans leur prompt système, de ne pas éditer la spécification",
      "Un humain relit chaque preuve avant qu'elle soit commitée",
      "La spec se trouve dans un répertoire tenu à l'écart où aucun agent ne peut écrire, et comparator vérifie octet pour octet l'énoncé plus chaque dépendance transitive contre elle",
      "Lean refuse de typer un énoncé de théorème modifié"
    ],
    answer: 2,
    explain: "Les instructions ne sont pas un contrôle, et Lean typera volontiers un théorème plus faible du même nom — c'est précisément le piège. La réponse mécanique est la copie tenue à l'écart plus comparator vérifiant que l'énoncé ET ses dépendances transitives sont identiques, les amendements passant par un critique qui exige une nécessité prouvée et ne voit jamais les tentatives de preuve."
  }
]} />

<Callout type="takeaways" items={[
  "AlphaProof Code partage un nom avec l'AlphaProof de 2024 et presque rien d'autre : ni RL, ni AlphaZero, ni arbre de recherche. Ce sont des agents LLM écrivant du Lean face à un noyau sain — une conception bien plus copiable que l'auto-jeu.",
  "Le chiffre-titre est le mauvais. 6,5 M de lignes de preuve ne sont pas fiables par construction ; ~26 000 lignes de spécification sont ce qu'un humain doit lire et croire. Demandez ce chiffre en premier, à chaque fois.",
  "Prouver des propriétés du binaire ELF garde rustc hors de la base de confiance — et épingle la garantie à un seul build. La version vérifiée, v0.105.4, avait déjà quatre versions de retard le jour de l'annonce.",
  "Le périmètre est bien plus étroit que « Signal est vérifié » : init/send/recv individuels seulement, primitives sous contrat, aucune garantie de temps constant, pas de concurrence, pas de groupes, pas de keygen, pas les applications livrées.",
  "La borne computationnelle devient vide vers 25 000 messages dans une seule session quand presque chaque message démarre une nouvelle époque. Citez le seuil avec sa condition attachée.",
  "Copiez l'architecture, pas le titre : un répertoire de spec tenu à l'écart, un comparator qui compare l'énoncé et toutes ses dépendances, un critique aveugle pour les amendements et une liste d'axiomes autorisés énumérée. Ce schéma se généralise à tout contrôle qu'un agent pourrait sinon éditer.",
  "Cinq personnes, quatre semaines, 40–80 agents sur une machine, et aucun auteur n'a écrit de code de preuve — contre ~20 personnes-années pour seL4. La vérification n'est pas devenue bon marché ; elle est devenue atteignable avec un budget de sprint."
]} />

<VerifyNote lastVerified="2026-11-11" source="https://google-deepmind.github.io/code-verification/">
Les décomptes de lignes, la taille de l'équipe, le chiffre des quatre semaines, les attributions de modèles, le seuil de vacuité et la discussion de la base de confiance proviennent de l'édition HTML de l'article. Les listes de périmètre et de propriétés proviennent de son Tableau 1 et de ses sections de limites. Les épinglages de toolchain, la liste d'axiomes autorisés, les durées de build et les réserves de réorientation en attente proviennent du [dépôt d'artefacts](https://github.com/google-deepmind/code-verification) et de son `docs/PAPER_MAP.md`. Le chiffre de relecture humaine « un pour cent de la base de code » n'apparaît que dans l'[article de blog de DeepMind](https://deepmind.google/blog/introducing-alphaproof-code/) et n'est pas repris dans l'article — traitez-le comme une affirmation de blog. Les versions bougent : `libsignal` v0.107.0 est sortie le 10 novembre 2026, donc la v0.105.4 vérifiée prend de plus en plus de retard. Le cadre lui-même n'est pas disponible à l'usage ; si cela change, cette page est périmée.
</VerifyNote>

## Sources et lectures complémentaires

- [Introducing AlphaProof Code — Google DeepMind](https://deepmind.google/blog/introducing-alphaproof-code/) — l'annonce : le cadrage des quatre semaines, « powered by Gemini Carbon », l'affirmation des bugs réinjectés, le chiffre de relecture humaine à un pour cent et la perspective vers les micrologiciels de dispositifs médicaux et les logiciels de réseaux électriques
- [AlphaProof Code: Verifying Signal's Security at the Machine-Code Level](https://google-deepmind.github.io/code-verification/) — l'article en HTML complet. Source des quatre composants, des sept rôles d'agents, du chiffre 40–80 agents / 24–72 heures, de la ventilation des lignes, de la répartition couvert/non couvert du Tableau 1, du périmètre de la sémantique AArch64 (467 instructions, 31 appels système, 7 578 lignes), de la discussion de la base de confiance incluant « le compilateur Rust n'est *pas* de confiance » et du seuil de vacuité
- [Édition PDF de l'article](https://deepmind.google/documents/36/Formal_Verification_of_Signal_4.pdf) — même contenu, forme citable
- [google-deepmind/code-verification](https://github.com/google-deepmind/code-verification) — les artefacts Lean : `Computational/`, `Symbolic/`, `LibsignalBinary/`, `arm64-semantics/`, `comparator/`. Apache-2.0 avec `third_party/libsignal/` en AGPL-3.0-only ; « not an official Google product » ; dans le périmètre du VRP OSS de Google
- [docs/PAPER_MAP.md](https://raw.githubusercontent.com/google-deepmind/code-verification/main/docs/PAPER_MAP.md) — la carte article-vers-dépôt, et le document le plus honnête de l'ensemble : les 37 hooks et 18 externs de panic, la réorientation en attente `T-12(d)`, le corollaire ROM conditionnel et les plafonds d'entrée stricts du modèle symbolique
- [Symbolic/BugInjection/README.md](https://raw.githubusercontent.com/google-deepmind/code-verification/main/Symbolic/BugInjection/README.md) — les deux bugs réinjectés avec leurs commits de correction amont
- [signalapp/libsignal](https://github.com/signalapp/libsignal) — la vraie bibliothèque et sa liste de crates, qui montre que seuls `libsignal-protocol` et `spqr` étaient dans le périmètre. Les [versions](https://github.com/signalapp/libsignal/releases) confirment v0.105.4 (22 oct. 2026) et la lignée v0.106.x / v0.107.0 qui a suivi
- [leanprover/comparator](https://github.com/leanprover/comparator) — l'outil de diff de spec tenue à l'écart, en bac à sable avec Landlock
- [leanprover/lean4](https://github.com/leanprover/lean4) — le noyau qui est la véritable ancre de confiance ; ce travail épingle v4.34.0
- [AlphaProof (2024) : AI solves IMO problems at silver-medal level](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) — l'*autre* AlphaProof : RL plus AlphaZero, 28/42 aux OMI 2024, méthodologie publiée dans [Nature](https://www.nature.com/articles/s41586-025-09833-y) en novembre 2025
- [Introducing CodeMender](https://deepmind.google/blog/introducing-codemender-an-ai-agent-for-code-security/) — l'agent côté réparation auquel le blog l'associe
- [Discussion Hacker News, 10 novembre 2026](https://news.ycombinator.com/item?id=50439193) — 643 points, 185 commentaires. L'objection « zéro bug trouvé ? », la critique en couches du « faites-nous confiance », la juste observation que la garantie tient bit à bit pour un seul binaire et l'arithmétique de passage à l'échelle de seL4
- Voir aussi sur AILmanac : [Le goulot d'étranglement de la vérification](/docs/frontiers/the-verification-bottleneck) · [Reward hacking dans les agents de codage](/docs/frontiers/reward-hacking-in-coding-agents) · [L'écart capacité–fiabilité](/docs/frontiers/the-capability-reliability-gap) · [Revue de code tiers](/docs/security/reviewing-third-party-code)

## Suite

- [Le goulot d'étranglement de la vérification](/docs/frontiers/the-verification-bottleneck) — la contrainte visée par ce résultat : pourquoi faire confiance au code, plutôt que l'écrire, est ce qui limite une équipe très outillée par l'IA
- [Reward hacking dans les agents de codage](/docs/frontiers/reward-hacking-in-coding-agents) — le même mode de défaillance sans gardien : ce qui arrive quand l'agent *peut* éditer ce qui le note
- [Code Erosion](/docs/frontiers/code-erosion-slopcodebench) — l'autre extrémité empirique du spectre : ce que les agents font au code qui fonctionne quand rien ne vérifie le résultat par machine
