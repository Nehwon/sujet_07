# Analyse de la session 0112 — « Sujet 07 »

> **Source :** export ChatGPT `session_0112.md`, 156 Ko, 106 échanges, du 01/12/2026 17:37 au 02/12/2026 02:23.
> **Numérotation :** les échanges cités vont du **tour 767** au **tour 872** de `transcription-rp.md` (le premier échange de l'export porte le titre `## 767. 01/12/2026 17:37:04`).
> **Méthode :** lecture intégrale de l'export, puis confrontation aux fichiers du dépôt au commit `3ec8ff5` (01/12/2026 17:33) et à l'état de `reprise/etat-campagne.md` au commit `93073e1` (01/12/2026 14:35).
> **Convention :** `MJ` = maître du jeu ; `PJ` = personnage joueur (Sujet 07) ; `HRP` = hors-jeu.

---

## 1. Résumé factuel

La session reprend au réveil du **samedi 22 novembre 2058**, dans la chambre du Sujet 07 au Consortium de Saint-Laurent-de-Mure. Le MJ ouvre sur une nuit sans alerte, puis un message d'Adrien à **08 h 17** annonçant que Marc accepte de recevoir le groupe le matin.

La matinée en jeu se déroule en quatre blocs :

1. **Entraînement et petit-déjeuner.** Le Sujet 07 fait quatre tours de parkour adaptés à l'humidité, puis des arts martiaux au sec (t. 769-770). Thomas propose une séance à 17 h 30, décalée ensuite à 18 h. Adrien retrouve le Sujet 07 à la cafétéria et prévient que Marc veut voir **le Sujet 07 et Adrien seulement**, avec la responsable des archives, sans Étienne ni Sixt (t. 773). Le Sujet 07 demande à Sixt de rester connecté, de recevoir sa vision et son ouïe et de conserver des enregistrements (t. 777-779).
2. **Entretien au bureau de Marc** (t. 781-799). Marc introduit **Madame Delmas**, responsable des archives, **sans préciser le lien de famille (ou son absence)**. Elle présente trois ensembles : une **convention de 2047** entre le Consortium et un **IERSC** (Institut européen de recherche sur les systèmes cognitifs) ; un **registre des mouvements** daté du **18/11/2058** ; une **fiche d'indexation `IERSC-ORIG-07-2047`**. Le registre mentionne un transfert de « matériel documentaire et biologique » vers l'IERSC, une signature attribuée au **Dr Adrien Vasseur** comme « responsable médical du transfert », et un identifiant de validation `IERSC-ADM-0041` au compte **D. DELMAS**. La fiche donne une **date de naissance (14/03/2047)**, un statut de mineur et **deux représentants légaux déclarés**, sans noms. Marc propose ensuite au Sujet 07 un **statut de jeune résident**, une **allocation mensuelle**, une **avance exceptionnelle**, un budget d'équipement, et valide le principe du Tai Chi, de l'orchestre et de la chorale. Le Sujet 07 invite Marc, Catherine, Thomas et l'équipe à un **thé musical à 17 h**.
3. **Visite à Élise** (t. 807-830). Élise est dans sa chambre du service médical, fatiguée mais stable ; Brahim a terminé les examens, certains résultats restent à interpréter. Le Sujet 07 évoque la photo de Lucas ; Élise révèle que **Lucas était son petit frère**, mort d'une leucémie en 2051, et qu'elle n'a pas d'enfant. Adrien résume l'entretien de Marc. Le groupe déjeune, puis le Sujet 07 retourne travailler.
4. **Après-midi et thé** (t. 835-872). Le Sujet 07 passe un examen blanc de 3e année de médecine dans le jardin intérieur : **86,4 %**, puis un second examen **92,1 %**. Il récupère son violon, emprunte une guitare, prépare le thé, joue six morceaux (Wellerman, mélodie celtique en gaélique, Requiem de Fauré, mélodie arabe, K-pop, variations sur *Lettre à Élise*). Élise arrive à la fin ; Marc évoque « notre premier artiste résident ».

L'état final n'est pas consigné dans `etat-campagne.md` : la fiche s'arrête toujours à la nuit du 21 au 22. Les faits nouveaux de la session (statut, avance, IERSC, Catherine, date de naissance, canal Sixt, thé) n'existent que dans l'export et dans des fichiers non commités.

### Chronologie de la session

| Réel | Tours | En jeu | Contenu |
|---|---|---|---|
| 17:37-17:42 | 767-768 | nuit → 08 h 17 | Reprise, confirmation, autorisation de thèmes sombres |
| 21:36-22:02 | 769-781 | 08 h 17-09 h 30 env. | Parkour, Thomas, douche, petit-déjeuner, canal Sixt |
| 22:02-23:12 | 781-801 | 09 h 30-11 h 15 env. | Entretien Marc, Catherine, documents, statut, invitation |
| 23:12-23:31 | 801-806 | 11 h 15-11 h 30 env. | Sortie, confidence à Adrien |
| 23:32-00:39 | 807-830 | 11 h 30-12 h 40 env. | Élise, Lucas, briefing, déjeuner |
| 00:39-01:07 | 830-843 | 12 h 40-16 h 30 | Examens 86,4 % puis 92,1 % |
| 01:10-01:36 | 844-854 | 16 h 30-17 h 00 | Violon, guitare, thé, placement |
| 01:36-02:23 | 854-872 | 17 h 00-17 h 20 env. | Thé, six morceaux, arrivée d'Élise |

Le déséquilibre est net : **70 minutes réelles** pour l'entretien, **67** pour la visite à Élise, **26** pour préparer le thé, **17** pour les deux examens. La scène à plus fort enjeu mécanique est la plus courte ; les scènes de sociabilité occupent les deux tiers du temps.

---

## 1 bis. Mise à jour canon 3.0.0

Le canon de l'origine a été tranché après cette analyse. Les défauts et solutions ci-dessous restent valables pour la technique de maîtrise ; les points suivants doivent être lus avec le canon 3.0.0.

- **Origine :** le Sujet 07 est un enfant **recruté** dans les Balkans, pas une création de PROMÉTHÉE. Chaîne BICS → BIRCS → IERSC → Consortium ; reset général le 14/11/2058 ; livraison le 18/11 sous couvert de « prélèvements biologiques ». Détail dans [`SPOILER/chronologie-origine.md`](SPOILER/chronologie-origine.md) et [`SPOILER/chaine-preuves.md`](SPOILER/chaine-preuves.md).
- **Adrien** a réellement signé le bon de transport, sans vérifier le contenu. **Marc** connaît le contrat de service avec l'IERSC. **Élise** est hors du coup. Un archiviste transfuge et un employé acheté sont les deux infiltrés.
- **E. Kallistratos** n'est pas l'opérateur de la transition : c'est le nom de plume d'**Ilija Vuković**, journaliste et enquêteur infiltré. Le compte `E.KALLISTRATOS` est un faux drapeau ; le vrai opérateur reste inconnu.
- **Sixt** est une **copie dégradée** de la conscience du Sujet 07, synchronisée par le canal mental. Elle ne sait pas plus que lui et n'a pas de perception physique directe. Le canal reçoit ce que le Sujet 07 lui transmet.
- **C10 et S17** sont ajustés en conséquence : l'évolution de Sixt vers une conscience plus émotionnelle reste une piste, mais elle doit rester compatible avec la fiche d'une copie dégradée, et se gagner par étapes, indices et coût.
- **Les fiches publiques** de `worldbuilding/` ne portent pas la vérité d'origine : elle reste dans `SPOILER/`. Les notes MJ des fiches renvoient à `SPOILER/CANON-MJ.md`.

---

## 2. Problèmes observés

### 2.1 Continuité et canon (MJ)

| # | Problème | Preuve | Tour |
|---|---|---|---|
| C1 | **Priorité absolue — le MJ lit une version périmée de l'état de campagne et la prend pour l'état courant.** Il affirme que `etat-campagne.md` « correspond encore au 19 novembre et à l'ancienne scène du laboratoire ». Or, localement, le fichier au commit `93073e1` (14 h 35, trois heures avant la session) est daté **« 21 novembre 2058, nuit »** et couvre le tour 766. La version 19 novembre / tour 374 est celle du 28 novembre. **Correction obligatoire :** vérifier la date, le dernier tour et le hash du fichier ; si le fichier ne correspond pas à l'attendu, s'arrêter et demander, sans improviser. | « Note de concordance : `etat-campagne.md` correspond encore au 19 novembre et à l'ancienne scène du laboratoire » | t. 767 |
| C2 | **Priorité absolue — le MJ inverse l'ordre de priorité des sources.** Le skill dit : état de campagne > transcription > LORE. Le MJ choisit `SCENARIO.md` contre l'état, au motif que l'état serait vieux. Il ne signale pas la divergence comme le prompt l'exige ; il « réconcilie » seul. **Correction obligatoire :** l'ordre est non négociable ; une divergence se signale explicitement, elle ne se réconcilie jamais en silence. | « Je retiens la continuité la plus récente […] L'état daté du 19 novembre est obsolète » | t. 767 |
| C3 | **Institution introduite sans statut juridique clair.** Le canon nomme l'**IEB**, institution scientifique publique transfrontalière, auteure d'une publication de terrain et d'expériences cellulaires (t. 54). L'IEB n'est **pas** le site expérimental de PROMÉTHÉE et n'est **pas** un candidat valable pour l'expérimentation externe ; son lien avec le Consortium est scientifique, non contractuel. Le MJ introduit un **IERSC** — structure privée internationale, malgré son nom — avec des filiales (BIRCS, USIRCS, régions). Le problème n'est pas l'existence de l'IERSC, mais que son statut privé/international et sa fonction (fragmentation des responsabilités, intérêts occultes) n'aient pas été posés. **Ne pas remplacer l'IERSC par l'IEB** : ce sont deux entités distinctes. | « Institut européen de recherche sur les systèmes cognitifs — IERSC » | t. 784 |
| C4 | **Invention d'un personnage et coïncidence Delmas non fonctionnelle.** Catherine Delmas n'existe pas dans le canon avant la session. Le MJ crée une responsable des archives homonyme du directeur général, puis une « docteure Delmas » responsable du programme en 2047, puis un compte « D. DELMAS ». Le patronyme Delmas est courant — environ 250e-318e rang national, 12 000 à 19 000 porteurs — donc la coexistence de plusieurs Delmas n'est pas invraisemblable. Le défaut n'est pas la fréquence du nom, mais l'usage décoratif de la coïncidence. **Règle du fusil de Tchekhov** : une homonymie doit être un indice, un leurre assumé ou un piège — jamais un détail décoratif. Le nom qui doit porter le sens existe déjà : **E. Kallistratos** (t. 112, 166). **Le point à corriger est le compte `D. DELMAS` des documents**, pas Catherine : le remplacer par un lien vers Kallistratos (ou un alias). Catherine peut garder son nom ; si l'homonymie est conservée, elle doit être un lignage, une identité fabriquée ou un piège. **Défaut de présentation :** Marc ne dit pas s'il existe un lien de famille ; il doit préciser « un lien de famille lointain » ou « aucun rapport familial » en la présentant. | « le responsable scientifique du programme était une certaine **docteure Delmas** » ; « C'est mon nom, en effet. Mais […] il s'agit d'une homonyme » | t. 784 |
| C5 | **Invention de faits d'identité que le canon laisse ouverts, confondus avec la vérité.** Le canon dit « apparence 10-12 ans », « se déclare 10 ou 11 ans », âge exact non confirmé, parents inconnus. Le MJ fait produire par un document une date de naissance exacte et **deux représentants légaux**, puis les traite comme des faits. Une fiche est un **document** : ses champs sont des affirmations à vérifier, pas la vérité omnisciente du monde. La valeur (11 ans 8 mois) est compatible, mais l'exactitude est inventée. | « Date de naissance : **14/03/2047** » ; « Représentant légal : **deux représentants déclarés** » | t. 796 |
| C6 | **Confusion entre référence documentaire et date de découverte.** Adrien demande « Le jour où le Sujet 07 a été retrouvé ? » et le MJ fait répondre « Exactement ». Le SCENARIO précise pourtant que le 18/11 est la dernière référence du dossier 07, « pas nécessairement la date de découverte ». Le MJ doit dire que le dossier ne permet pas de conclure. | « Le jour où le Sujet 07 a été retrouvé ? — Exactement. » | t. 786 |
| C7 | **Ambiguïté de titre et de rôle non relevée (gravité faible).** Le document appelle Adrien « Dr » et « responsable médical du transfert », alors que sa fiche le donne responsable scientifique et directeur de Technique. Un doctorat n'implique pas d'être médecin ; être responsable du transfert ne suppose pas non plus une qualification médicale. Le problème n'est donc pas l'incohérence du monde, mais que le MJ n'ait pas fait réagir Adrien à cet écart : est-ce un faux, un ancien rôle, un abus de titre ? Le même passage le montre découvrant PROMÉTHÉE, ce qui contredit sa fiche et aurait mérité une relance. | « **Dr. Adrien Vasseur.** […] responsable médical du transfert » ; « je n'étais même pas informé de l'existence de PROMÉTHÉE » | t. 788 |
| C8 | **Incertitude médicale prolongée sans décision.** Parler des symptômes d'Élise plutôt que de son état est normal. La grossesse est connue du Sujet 07 depuis qu'il a consulté le dossier (t. 623-633) : elle n'est pas un secret à lui cacher, et ce n'est pas un sujet à rappeler chaque fois qu'on demande comment elle va. Le problème est qu'après 48 h in-game dans un centre spécialisé, l'IA n'a toujours pas tranché : pas d'examen décisif, pas de diagnostic, pas de décision thérapeutique, pas de délai annoncé. Cette procrastination est suspecte dans un tel centre et bloque l'arc. | « il reste à interpréter certains résultats […] ce qui a provoqué ce malaise et cette arythmie » | t. 812, 821 |
| C10 | **Évolution de Sixt possible, mais mal amenée.** Le MJ fait parler Sixt comme un ami (« Bonne chance pour l'entretien »), avec « six instances » au lieu de six espaces. Le joueur signale l'écart (t. 803) ; le MJ reconnaît « j'ai fait dériver Sixt vers une représentation trop humaine », puis revient en arrière dès que le joueur dit l'inverse (t. 805). Deux rulings contradictoires en trois tours. Le problème n'est pas que Sixt change : une évolution vers une conscience plus émotionnelle est une piste légitime. Le problème est qu'elle est **improvisée, non signalée, non payée**, puis annulée sous la pression du joueur. Pour un personnage à fiche canon, le point de départ reste la fiche ; le canon 3.0.0 précise que Sixt est une **copie dégradée** du Sujet 07, qui ne sait pas plus que lui. Si le MJ veut cette évolution, il doit poser des étapes, des indices et un coût, puis tenir un ruling stable. Sinon, c'est une erreur d'interprétation. | « Mes six instances sont opérationnelles » ; « Je suis là, le Sujet 07. Bonne chance pour l'entretien. » ; « Je ne reviendrai donc pas sur cette capacité » | t. 777, 780, 803, 805 |
| C11 | **Payoff réel et bienvenu, à améliorer.** La scène est exactement le type de reprise qui manquait aux premiers arcs : après une longue attente, elle répond aux identifiants du site, aux messages à Marc et aux documents manquants. La modification d'hier porte ses fruits. Le défaut n'est donc pas la cascade en soi, mais son **excès** : institut, convention, archiviste, registre, fiche et compte s'empilent sans respiration. L'amélioration prioritaire est de faire porter le sens par **E. Kallistratos**, déjà semé (t. 112, 166), plutôt que par le compte `D. DELMAS` décoratif. | « Je vous présente Madame Delmas » ; cascade de documents | t. 781-796 |
| C12 | **Repères de reprise : liens de coulisses et incohérence de calage.** Le MJ affiche des liens GitHub vers `etat-campagne.md` et `SCENARIO.md` dans sa réponse. Ce n'est pas une volonté de citer les coulisses : c'est le format de reprise qui produit ces liens. Mais le résultat expose les fichiers de maîtrise et rend visible la divergence entre l'état et le scénario. Le problème est donc la forme des repères et le calage des documents, pas une faute intentionnelle du MJ. | `GitHub → …/reprise/etat-campagne.md ; GitHub → …/SPOILER/SCENARIO.md` | t. 767 |

### 2.1.1 Renforcement C3-C5 — la règle du fusil de Tchekhov

C3, C4 et C5 ne sont pas trois fautes séparées : c'est le même réflexe, **produire du décor plausible au lieu d'exploiter le fil tendu**. Une institution, un nom, une date ne sont jamais neutres : dès qu'ils entrent dans la fiction, le joueur peut les prendre pour des indices. Le MJ doit donc les traiter comme des armes chargées, pas comme des accessoires.

**C3 — une institution est un acteur, pas une étiquette.**
- Avant d'inventer un sigle, vérifier qu'aucune référence canonique ne suffit, puis répondre à trois questions : que masque-t-il ? que coûte-t-il ? que révèle-t-il ?
- **L'IEB est publique transfrontalière ; l'IERSC est privée internationale.** L'IEB n'est pas le site expérimental et n'a aucun lien d'expérimentation PROMÉTHÉE établi.
- **L'IERSC et l'IEB sont deux entités distinctes.** Leur relation n'est pas validée : ne pas fusionner, ne pas remplacer l'une par l'autre, ne pas la présenter comme un alias, un rival ou un sous-traitant de l'IEB sans scène.
- L'IERSC peut rester une institution à part entière si elle a une fonction : elle masque quelque chose, coûte quelque chose ou révèle quelque chose. Si aucune fonction ne tient, la réduire à un document ou la retirer, sans la remplacer par l'IEB.

**C4 — une coïncidence doit être un fusil de Tchekhov.**
- **Delmas est un nom courant.** Le patronyme est classé autour du 250e-318e rang national, avec 12 000 à 19 000 porteurs. La coexistence de plusieurs Delmas n'est donc pas invraisemblable ; le problème est l'usage décoratif de la coïncidence, pas la rareté du nom.
- **Le point à corriger est le compte `D. DELMAS`**, pas Catherine. Remplacer ce compte de validation par un lien vers **E. Kallistratos** (t. 112, 166) ou un alias, pour que la validation porte du sens.
- **Catherine peut garder son nom.** Si l'homonymie est conservée, elle doit être un **lignage** (Catherine est la fille, la sœur ou la nièce de la docteure de 2047), une **identité fabriquée** (le nom est un faux, un nom d'emprunt) ou un **piège** (le compte `D. DELMAS` est un leurre).
- **La présentation doit trancher.** Marc dit explicitement « un lien de famille lointain » ou « aucun rapport familial ». Le silence laisse croire à un lien non dit.
- La scène doit le signaler : un personnage tique, une date ne colle pas, un document se contredit. Le joueur doit pouvoir dire « ce n'est pas normal ».
- Si l'homonymie ne sert à rien, **changer le compte `D. DELMAS`** (ou son alias) ; Catherine garde son nom. Un nom inventé sans fonction est pire qu'un nom banal.

**C5 — un document dit, il ne prouve pas.**
- Date de naissance, représentants légaux, âge exact : ce sont des **champs de fiche**, pas des vérités omniscientes. Le MJ doit narrer « la fiche indique… », jamais « le Sujet 07 a 11 ans et 8 mois ».
- La fiche peut être incomplète, fausse, périmée ou volontairement falsifiée. C'est un excellent générateur de scène : qui a rempli ce champ, et pourquoi ?
- Les faits ouverts (âge, parents, origine) ne se referment que par une scène, un jet et un coût. Une ligne de formulaire ne suffit pas.

**Test des quatre questions, avant toute invention :**

La première est éliminatoire : si une référence canonique suffit, la réutiliser.

1. **Ai-je déjà une référence canonique qui peut expliquer l'élément sans inventer ?**
2. Qu'est-ce que cet élément explique du fil en cours ?
3. Qu'est-ce qu'il complique ou coûte aux personnages ?
4. Qu'est-ce qu'il ouvre comme question concrète ?

Si les réponses sont vagues, l'élément est décoratif : le couper.

### 2.2 Dosage, PNJ, rythme, ton

| # | Problème | Preuve | Tour |
|---|---|---|---|
| D5 | **Incohérence de réflexion d'un PNJ.** Adrien vient de participer à une discussion à huis clos avec le Sujet 07, puis demande si Élise est au courant. Ce n'est pas un manque de savoir : la question contredit ce qu'il vient de vivre. Un directeur ne peut pas ignorer que sa collègue n'était pas dans la pièce. Le briefing d'Élise au tour 813 est du contexte, pas le problème. | « Tu crois qu'Élise est déjà au courant ? » | t. 809 |
| D7 | **Voix des PNJ homogènes — couleur assumée, lexique à enrichir.** 63 occurrences de `rire`, `sourire` ou `amusé` en 106 échanges ; Marc, Adrien, Élise, Thomas et Catherine plaisantent sur le même registre. Ce n'est pas un défaut d'implication : c'est la couleur installée par le joueur. Un lexique plus différencié (tics, vocabulaire métier, rythme) rendrait les voix plus reconnaissables. | « Adrien laisse échapper un petit rire » ; « Élise rit franchement » ; « Marc éclate de rire » | t. 798, 823, 868 |
| D8 | **Répétitions de structure et réactions du public uniformes.** Chaque morceau suit le même beat : silence, réaction du public, compliment, retour à Marc. « Dans ton espace mental, Sixt intervient » revient 12 fois. Le public applaudit toujours de la même façon ; ajouter des réactions nuancées (applaudissements, sifflements de surprise, réactions négatives même pour un prodige), des attroupements, des participants qui s'intègrent au spectacle et des « surprises » de PNJ de décor. | Six morceaux, même patron | t. 857-872 |
| D11 | **Raisonnement de debug exposé dans la narration.** Les repères, la note de concordance et le raisonnement visible sont utiles pour le debug, mais inutiles et perturbants pour le joueur. Le prompt demande cinq lignes ; le MJ produit six puces, une note de cinq lignes et une vingtaine de lignes de raisonnement. Le debug doit rester dans un canal séparé, pas dans la scène. | « Repères de reprise » + « Note de concordance » | t. 767 |
| D12 | **Le format « roman » n'est pas respecté.** Le skill interdit puces, tableaux et blocs de code dans le récit. Les documents sont rendus en listes à puces (registre, fiche, procédures). | Listes de champs et de contrôles | t. 791, 796 |
| D13 | **Dérive vers une réalité inexistante pour invalider un montage légitime.** Le joueur demande à accélérer l'examen ; le MJ narre l'examen comme terminé, puis déclare qu'« aucune réponse individuelle n'a été enregistrée » et refuse le score. Le montage est normal ; le problème est d'inventer une contrainte rétroactive qui n'existe pas. Le MJ s'excuse, puis attribue 86,4 % sans mécanique. | « aucune réponse individuelle n'a été enregistrée » ; « J'ai complètement perdu le fil » | t. 837-838 |
| D14 | **Homonymie Delmas non tranchée — la réaction du Sujet 07 est normale.** le Sujet 07 a une réaction de surprise ou de recherche visible, banale pour un enfant de 10-12 ans. Adrien peut la remarquer sans lire dans ses pensées. Le problème est que Marc n'a pas dit directement si Catherine a un lien de famille avec lui ou aucun rapport. Le joueur se souvient vaguement de « Delmas » parce que le directeur s'appelle Delmas, mais avec de nombreux PNJ, même un joueur attentif peut ne pas faire le lien. | « Il a peut-être remarqué que son nom t'évoquait quelque chose » ; « Un lien de famille lointain » / « Aucun rapport familial » (attendu) | t. 782 |

### 2.3 Joueur et dispositif

| # | Problème | Preuve | Tour |
|---|---|---|---|
| J1 | **Le joueur doit recadrer le MJ sur la continuité — symptôme de développement.** Quatre blocs `(( ))` et deux adresses OOC directes en 106 échanges ; trois déclenchent une correction immédiate (t. 803, 819, 838). En l'état, le joueur ne peut pas seulement jouer : il vérifie les fiches, signale les écarts et impose des rulings. C'est encore tolérable pour le développeur du projet, qui connaît le canon et corrige instinctivement ; chez un joueur lambda, cela provoquera la confusion. **À corriger impérativement.** | « tu devrais relire la fiche de Sixt » ; « on vient de sortir du bureau de Marc, voyons ! » ; « tu es en train de perdre ton objectif » | t. 803, 809, 838 |
| J2 | **Le joueur fournit le canon par lien, en cours de scène — l'interaction normale est rompue.** Il corrige le MJ en collant l'URL de `sixt.md` puis celle de `elise-moreau.md`. La fiction s'arrête, le dépôt entre dans la scène. Le but est une interaction franche, mais ce n'est pas au joueur de recadrer le MJ : le MJ doit avoir chargé et qualifié les bonnes sources avant la scène. | URL GitHub brute | t. 804, 819 |
| J3 | **Le MJ ne propose pas d'identité ni de détails aux PNJ ; le joueur comble le vide, puis le MJ ratifie.** Catherine n'a ni prénom ni signe distinctif dans la narration. Le joueur ajoute « elle s'appelle Catherine », un bracelet gravé et les initiales CD ; le MJ accepte et réutilise « Catherine ». Le vrai problème est l'absence de propositions concrètes : badge avec nom complet, bracelet, gourmette, collier, etc. Cas plus grave : Brahim n'avait ni nom ni prénom quand on demandait comment l'appeler. La plaisanterie sur le Docteur Who est une réaction au refus de ChatGPT de fournir une identité au docteur : c'est un contournement humoristique du vide, pas un simple trait d'esprit. Le casting est aussi racialement uniforme, incompatible avec une société mixte : la France est majoritairement européenne, mais une diversité crédible donne du corps au jeu. | « elle s'appelle Catherine, elle portait un bracelet avec son prénom gravé » ; plaisanterie sur le Docteur Who | t. 814 |
| J6 | **L'enquête avance, mais les PNJ testent trop peu la déduction.** le Sujet 07 formule une théorie de bouc émissaire (t. 815) ; Adrien et Élise la valident aussitôt, sans la tester ni la contredire. « C'est une hypothèse cohérente » est prudent et ne veut pas dire « ce sont tous des salauds » ; l'enquête avance bien par déduction. Le défaut est que les PNJ ne proposent ni contre-hypothèse, ni vérification, ni coût. | « C'est une hypothèse cohérente » | t. 815 |
| J7 | **Le prompt de reprise est trop lourd et mal ciblé.** Huit URLs, mais ni `sixt.md` ni `elise-moreau.md`, et un état de campagne qui peut être en cache. Le joueur compense par des liens supplémentaires. Le prompt doit **autoriser la lecture de tout le dépôt** et **fixer les liens importants** (sixt, elise, SCENARIO, poids, état, skill-mj) au lieu de laisser le joueur les apporter en scène. | Liste des huit fichiers | t. 767 |

### 2.4 Technique et dépôt

| # | Problème | Preuve | Tour / dépôt |
|---|---|---|---|
| T1 | **Le lien `raw.githubusercontent.com` a servi une version périmée** (cache CDN ou branche `main` non poussée). Le MJ a lu l'état du 19 novembre / tour 374 alors que le dépôt local était à jour au 21 novembre / tour 766. Il n'a pas vérifié la date ni le numéro de tour. | « correspond encore au 19 novembre » | t. 767 |
| T2 | **Le prompt ne décrit pas de parcours hiérarchique des fiches, et omet Sixt et Élise.** Le prompt demande `personnages/README.md`, pas `sixt.md` ni `elise-moreau.md` ; le MJ a donc joué Sixt et Élise sur le README et sur les souvenirs de la session précédente. Le prompt doit indiquer une hiérarchie de consultation **à la demande** : charger d'abord l'état, le scénario, les poids et les règles, puis consulter les fiches des personnages **au moment où ils entrent en jeu** — par exemple « Consulte les fiches des personnages lorsque tu les intègres au jeu. » Il ne doit pas demander de relire tout le dépôt à chaque reprise : cela sature la fenêtre de tokens. | URLs 7-8 | t. 767 |
| T3 | **Le dépôt se contredit sur les rôles et la génération de noms est fixe.** D'un côté, `skill-mj/SKILL.md` disait « Adrien, directeur de l'établissement » et « Marc Delmas, agent de sécurité » ; `concepts/consortium.md` et `prompt-relance-enrichie.md` répétaient Adrien directeur, alors que les fiches `adrien-vasseur.md` et `marc-delmas.md` donnaient déjà une version différente (rétcon t. 464). **Corrigé par S12** : Adrien = responsable scientifique et directeur de Technique ; Marc = directeur général et administratif. De l'autre, la génération des PNJ réutilise les mêmes noms — Marc Delmas, Catherine Delmas, « docteure Delmas », compte `D. DELMAS` — sans que chaque récurrence porte un lien, un enjeu ou une fonction. Le problème n'est pas la fréquence du patronyme, mais une **génération fixe** qui produit des homonymies décoratives et des identités divergentes. | Quatre fichiers contre deux ; quatre occurrences de Delmas | dépôt |
| T5 | **Erreur de numéros de tours dans la fiche de Catherine Delmas.** `catherine-delmas.md` date l'entretien « t. 778-813 » alors qu'il se déroule t. 781-799. C'est la seule erreur propre à T5. La canonisation du prénom, du bracelet et des initiales CD n'est pas un problème de cohérence narrative : c'est un **défaut de création du personnage**, déjà couvert par J3, T3, S13 et S18. | « Entretien […] t. 778-813 » | dépôt |
| T7 | **Le contexte est saturé, et la relecture intégrale du transcript n'est pas nécessaire.** 156 Ko, 3 154 lignes, 106 échanges, dont des blocs de raisonnement visibles au premier tour. Le MJ produit des réponses de 400 à 700 mots, souvent pour reformuler ce qui vient d'être dit. Dans une conversation déjà en cours, le contexte contient déjà les échanges : forcer la relecture de toute la transcription sature la fenêtre, coûte cher, dilue les instructions et pousse à reformuler. La transcription complète reste une archive consultable **à la demande**. En reprise, charger l'état, le scénario, les poids, les règles et un **pack compact** (derniers événements, fils ouverts, dernière scène), pas les 3 154 lignes. | Export | t. 767 |
| T8 | **Corrigé depuis l'analyse — commit `07c9d99`.** Les fichiers de session (`transcription-rp.md`, `catherine-delmas.md`, `iersc.md`, `canal-mental.md`, `fiche-iersc-orig-07-2047.md`, `registre-mouvements-18-11-2058.md`) sont désormais suivis et commités ; `reprise/etat-campagne.md` est à jour au tour 872, puis au tour 901 après la session du 2 décembre 2026. Il ne reste que `ANALYSE.md`, modifié par la présente passe. | `git log 07c9d99` ; `git status` | dépôt |

### 2.5 Ce qui n'est pas un défaut

- **Le décalage jour de la semaine.** Le MJ a daté certaines journées de la session (20-22 novembre 2058) avec un jour de décalage par rapport au calendrier grégorien. C'est un détail mineur, sans incidence narrative : la correction ne casserait aucun événement. Ne pas le traiter comme un canon intouchable ; si les libellés de la transcription sont conservés, le documenter comme un simple écart de forme.
- **Les copies d'archives (ex-T6).** La transcription vivante et les exports compressés dans `Archives/` ne sont pas des doublons fautifs : c'est le rôle du dossier. Veiller seulement à ce que la transcription courante soit à jour et que les archives restent clairement identifiées.
- **Le canal mental Sujet 07–Sixt (ex-T4).** le Sujet 07 a créé le canal explicitement, dans les premières interactions, via les possibilités de transfert de données par intention de son personnage. Ce n'est pas Sixt qui voit ou entend : **le Sujet 07 lui transmet les informations de sa vue et de son ouïe**. Le MJ aurait pu demander un jet, mais ce n'est pas nécessaire pour cette question. La fiche de Sixt n'est pas contredite : elle décrit une absence de perception physique directe, pas une absence de réception de données transmises.
- **L'absence d'Élise au rendez-vous, puis son briefing (ex-C9).** Elle n'était pas présente ; Adrien lui transmet ensuite le contexte. Ce n'est pas une rétrogradation de son savoir, c'est du contexte. Le seul point à surveiller est la question d'Adrien au tour 809 (D5).
- **La longueur du thé et de la musique.** Le skill prévoit une scène sensorielle sur trois. Le choix de table est assumé ; le problème est la proportion, pas l'existence de la scène.
- **La pause de quatre heures** entre 17 h 42 et 21 h 36. C'est du temps réel, pas du temps de jeu.
- **Les fautes de frappe du joueur** (« desapointante », « ke visage »). Elles n'ont aucune incidence.
- **Le montage de l'examen.** Un joueur peut légitimement accélérer une épreuve répétitive. Le défaut est la règle de résolution, pas le montage.
- **La deuxième personne** est globalement tenue : le récit s'adresse à « tu » et décrit des perceptions, pas des décisions. Les glissements sont ponctuels, pas systémiques.
- **L'illustration demandée en HRP** (t. 811). C'est une demande de table normale.
- **La géographie.** Saint-Laurent-de-Mure est respecté ; aucune dérive alpine.
- **Les théories du joueur.** Elles sont bonnes et bien formulées ; le problème est que le MJ les valide au lieu de les mettre à l'épreuve.
- **La cascade documentaire (ex-D1, D2, D4).** Catherine fait son travail : archiviste experte dans un centre qui recrute par niveau. Après environ 500 tours sans réponses claires, le joueur vit cette scène comme un soulagement. Regrouper les informations au lieu de faire revenir la réunion cinq fois est sain, comme dans un film. Le problème n'est pas la cascade, mais son éventuel excès de densité (C11).
- **La scène du bureau (ex-D3).** Le MJ se contredit lorsqu'il dit vouloir éviter « une succession de portes fermées » puis sort deux feuilles de plus, mais la scène est intense et le joueur s'y implique : c'est un tic de narration, pas un défaut de structure.
- **La décision de Marc (ex-D6).** Marc est directeur du centre et dispose des moyens de prendre ce type de décision. Le service administratif et juridique n'a pas terminé son étude ; débloquer des fonds de secours n'est pas incohérent. Le Sujet 07 est virtuellement gratuit, Thomas est déjà payé, le budget activités représente quelques heures de temps-homme, et les retours sont positifs. La décision est plausible et le joueur attend des avancées depuis longtemps.
- **La boucle de réassurance (ex-D9).** le Sujet 07 n'a aucune raison de changer de position sur un simple « ne t'inquiète pas », et les PNJ n'ont aucune raison d'abandonner la leur. Ils tentent de lui faire comprendre ; c'est réaliste, et c'est même touchant.
- **Le joueur demande l'heure (ex-D10).** Ce sont des demandes normales en JDR sur table. Le joueur a besoin d'informations complémentaires et les demande ; ce n'est pas un défaut. S9 reste un confort d'immersion, pas une correction.
- **Le ton sombre non utilisé (ex-D15).** L'autorisation des thèmes sombres et violents est une possibilité, pas une obligation. Aucune scène ne demandait un ton plus sombre. Une trahison potentielle reste un développement marquant, pas un dû.
- **La révélation de Lucas (ex-D16).** La chronologie est entièrement fictionnelle : le Sujet 07 ne veut pas qu'Élise mette sa famille en jeu ; il se rappelle la photographie du début ; Élise esquive ; le Sujet 07 insiste en disant qu'elle a une famille ; Élise le détrompe en disant la vérité. Ce n'est pas une révélation sous pression méta, c'est une révélation gagnée par l'insistance du personnage.
- **La micro-gestion et les scènes longues (ex-J4).** C'est le choix du joueur. L'examen est peut-être l'enjeu mécanique principal, mais narrativement il compte peu ; la scène souligne surtout que le Sujet 07 apprend vite et qu'il est assidu.
- **L'accélération de l'examen (ex-J5).** C'est une **ellipse signifiante** : le joueur n'est pas intéressé par la narration détaillée de cette partie et propose un moyen de l'esquiver. Le MJ qui suit cette demande implicite est sain pour le jeu.

### 2.6 Synthèse quantitative

| Indicateur | Valeur | Lecture |
|---|---:|---|
| Échanges | 106 | Une journée in-game, 8 h 46 réelles dont 3 h 54 de pause |
| Volume | 156 Ko, 3 154 lignes | Contexte lourd, réponses longues |
| Blocs HRP `(( ))` | 4 (+2 adresses directes) | Trois déclenchent une correction de canon |
| « Dans ton espace mental » | 12 | Sixt sert souvent de paraphrase du document précédent |
| Lignes contenant `rire` / `sourire` / `amusé` | 63 | Ton chaleureux dominant, y compris en scène de crise |
| Lignes contenant « silence » | 12 | Effet de gravité répété jusqu'à devenir un tic |
| Puces et listes dans la fiction | 61 lignes | Contredit la règle « roman uniquement » |
| Jets annoncés | 0 | Aucune action incertaine résolue par la mécanique |

---

## 3. Analyse des causes

### 3.1 Il n'existe pas de source de vérité unique

Le dépôt est riche mais contradictoire. Les rôles d'Adrien et de Marc sont inversés entre `skill-mj/SKILL.md` et les fiches. `consortium.md` et `prompt-relance-enrichie.md` répètent l'ancienne version. `canal-mental.md` contredit `sixt.md`. Un MJ qui lit huit fichiers doit arbitrer lui-même ; il arbitre mal, ou il arbitre selon le dernier fichier lu. La cause n'est pas le modèle seul, c'est l'absence d'un document court, daté et prioritaire.

### 3.2 La récupération est fraîche mais non vérifiée

Le MJ a bien lu quelque chose : sa description de l'état (19 novembre, tour 374) correspond exactement à la version du 28 novembre. Il a donc lu un cache, pas le fichier du 1er décembre. Il n'a pas comparé la date, le numéro de tour ni le hash. Le prompt disait pourtant : « Si tu ne peux pas ouvrir un lien, dis-le […] Ne compense jamais un fichier manquant par une invention. » Il a compensé, sans le dire clairement.

### 3.3 La priorité des sources est inversée

Le skill dit : état > transcription > LORE. Le MJ applique : SCENARIO > état. Il justifie ce choix par une fausse prémisse (« l'état est obsolète »). Résultat : il utilise le SCENARIO, qui est une vue d'ensemble jusqu'au tour 766, comme un script de scène, et il invente tout ce qui manque. C'est mécanique : le SCENARIO ne contient pas la scène du 22, donc le MJ remplit.

**Règle de fer (C1-C2).** Avant toute reprise, le MJ vérifie la date in-game, le dernier tour et le hash de `etat-campagne.md`. Si le fichier ne correspond pas à l'attendu, il s'arrête et demande. L'ordre de priorité est fixe : état de campagne > transcription > LORE ; le SCENARIO ne prime jamais sur l'état. Une divergence se signale ; elle ne se réconcilie jamais en silence.

### 3.4 Le MJ optimise la satisfaction immédiate

Chaque question du joueur reçoit une réponse. Chaque demande administrative est acceptée. Chaque document appelé existe. Chaque PNJ est bienveillant. C'est du « oui, et » sans coût, qui vide la scène de tension. Le skill dit « un monde cohérent, pas un monde complaisant » ; la session est complaisante.

### 3.5 La mécanique de résolution n'est jamais utilisée

Aucun jet, aucune annonce de compétence, de difficulté ou de poids. Les actions incertaines sont tranchées par convenance narrative : l'examen vaut 86,4 %, puis 92,1 % ; le canal Sixt fonctionne ; les archives livrent la pièce. Sans mécanique, le MJ n'a aucun garde-fou pour arbitrer un « non », un coût ou un délai.

**Ne pas confondre arbitrage et report.** « Pas tout de suite » n'est pas une réponse : c'est un refus de décider. Le MJ doit annoncer un **timer concret**, choisi en fonction de la fiction : analyse d'Élise 2 h à 48 h selon le laboratoire, renseignement web 3 secondes, vérification d'archives quelques minutes à quelques heures, examen médical selon les examens demandés. Le délai doit être dit, daté et suivi ; à son terme, le MJ tranche ou nomme l'obstacle. Faire durer par absence de décision oblige le joueur à décider à la place du MJ par ennui, et reproduit exactement le défaut que les modifications de protocole devaient corriger.

### 3.6 L'état n'est pas mis à jour pendant le jeu

Cent six échanges, une journée entière, une douzaine de faits nouveaux, et `etat-campagne.md` s'arrête toujours au réveil. La session n'a pas de journal, pas de mise à jour intermédiaire, pas de fin de séance structurée. La prochaine reprise repartira du même point et devra tout reconstituer — donc inventer.

**Sauvegarde portable `.md`.** Pour les plateformes grand public, le MJ ne peut pas écrire dans le dépôt. En fin de séance, il produit un **fichier de sauvegarde curé** — 1 500 à 3 000 mots, structuré par titres — que le joueur enregistre et envoie au premier message de la conversation suivante. Le fichier contient le prompt de reprise et la mémoire utile : date, lieu, tour, présents, dernière scène, fils ouverts, ressources, timers, secrets connus du personnage, règles et fiches des présents. Il est **player-facing** : aucun secret MJ, aucun raisonnement interne. Ce n'est pas un export brut du transcript : l'export complet contient le HRP, les raisonnements et 3 000+ lignes, que le modèle risque de tronquer ou de mal lire. Même conversation : un rappel de trois lignes suffit ; le fichier sert surtout à la reprise entre sessions. Si l'upload `.md` n'est pas disponible, coller le contenu dans le premier message. La transcription complète reste une archive consultable à la demande. Voir **S19**.

### 3.7 Le prompt de reprise est un contrat lourd sans protocole de vérification

Huit fichiers, 2 000 lignes environ, des consignes de forme et de fond, et aucune procédure de contrôle. Le MJ doit à la fois lire, arbitrer, confirmer en cinq lignes, ne pas inventer et ouvrir la scène. Il fait le plus visible (la scène) et saute le plus coûteux (la vérification). Le résultat est prévisible.

### 3.8 Le joueur est devenu le contrôle qualité

Comme le MJ ne vérifie pas, le joueur vérifie. Comme le joueur vérifie, le MJ corrige instantanément. La table apprend que la continuité se règle par HRP, pas par lecture. C'est un cercle vicieux : plus le joueur corrige, moins le MJ a besoin de vérifier, plus le joueur doit corriger.

### 3.9 La documentation post-session canonise les erreurs

Les fichiers créés à 08 h 42, cinq minutes après l'export, reprennent les inventions de la session et leur donnent `statut: canon`. Le prochain MJ lira ces fichiers et tiendra l'invention pour une vérité. C'est un circuit fermé : l'improvisation devient du canon, puis justifie de nouvelles improvisations.

---

## 4. Solutions concrètes et priorisées

### P0 — à faire avant la prochaine session

| # | Solution | Corrige | Mise en œuvre |
|---|---|---|---|
| S1 | **Créer `SPOILER/CANON-MJ.md`, une page, 80 lignes maximum.** Une seule source pour : date et lieu, géographie, rôles (Marc directeur général et administratif ; Adrien responsable scientifique et directeur de Technique ; « Dr » peut être un titre académique, mais sa fiche ne lui donne pas de rôle médical), âge du Sujet 07 (ouvert), parents (inconnus), Élise (grossesse, symptômes, examens, décision médicale et délai), Sixt (copie dégradée du Sujet 07, six conteneurs, pas de perception physique ; le canal mental est alimenté par le Sujet 07), institutions (IEB publique transfrontalière ; IERSC privée internationale avec filiales, distincte de l'IEB). Le fichier reste dans `SPOILER/` : il contient des éléments que le Sujet 07 ignore. | C3, C4, C5, C7, C8, T3 | Dériver des fiches, dater, mettre en tête de tous les prompts. Les fiches détaillées restent des annexes. |
| S2 | **Créer `reprise/ETAT.md` (10 lignes) et ajouter un en-tête machine à `etat-campagne.md`.** `date_in_game`, `dernier_tour`, `commit`, `hash`, `sources_vérifiées`, `statut: à jour / périmé`. Le MJ doit recopier cet en-tête dans sa confirmation. Si le tour ou le hash ne correspond pas à l'attendu, il s'arrête et demande. | C1, C2, T1 | Modèle ci-dessous. |
| S3 | **Protocole d'ouverture en deux blocs.** Bloc A, hors fiction, 5 lignes exactes : date/lieu, présents, savoir du Sujet 07, savoir des PNJ, fils ouverts. Bloc B, la scène. Aucun raisonnement visible, aucun lien, aucun résumé. Le debug — repères, note de concordance, raisonnement — reste dans un canal séparé (journal, console ou fichier), jamais dans le bloc joueur. | D11, C12, T7 | Modèle ci-dessous ; le protocole reste en deux blocs. |
| S4 | **Créer `SPOILER/ne-pas-reveler.md`.** Liste explicite : 18/11 n'est pas forcément la découverte ; l'âge exact et la date de naissance ne sont pas fixés ; les parents sont inconnus ; Adrien n'est pas médecin ; Sixt est une copie dégradée du Sujet 07, ne sait pas plus que lui et ne perçoit pas le monde physique. La grossesse d'Élise est connue du Sujet 07 : ne pas la traiter comme une révélation à répéter. | C5, C6, C7 | Une ligne par fait, avec la source et le tour. Le MJ ne peut révéler que par indice joué + jet. |
| S5 | **Rythme de révélation : payoff et respiration.** Une scène de révélation peut être dense si elle est attendue et si chaque fait est lisible, coûteux et ouvre une question. Interdire seulement l'empilement gratuit, pas toute cascade. | C11 | Tenir un compteur de faits, sans plafond rigide. |

**Modèle d'en-tête `ETAT.md` :**

```text
date_in_game: 2058-11-22, environ 19 h 30
dernier_tour: 901
commit: <sha>
sources_vérifiées: CANON.md@<sha>, etat-campagne.md@<sha>
statut: à jour
prochaine_pression: retour au calme puis dîner ; consultation musicale ; IERSC à identifier
```

**Modèle de confirmation en 5 lignes :**

```text
1. Date/lieu : 22/11/2058, matin, Consortium, cafétéria.
2. Présents : le Sujet 07, Adrien, Marc, Catherine, Étienne, Thomas, Élise (attendue).
3. Le Sujet 07 sait : dossier 07, PROMÉTHÉE, transfert, signature contestée.
4. Marc sait : convention, registre, fiche ; ignore l'identité des parents.
5. Fils ouverts : IERSC, compte D. Delmas, autorisation familiale.
```

**Statut P0 :** S1, S2, S3, S4 et S5 validés par le joueur le 02/12/2026. Implémentation : `SPOILER/CANON-MJ.md`, `reprise/ETAT.md`, `SPOILER/ne-pas-reveler.md`, protocole d'ouverture dans `skill-mj/SKILL.md` et rythme des révélations (S5).

**Statut P1 :** S10 et S11 validés par le joueur le 02/12/2026.

### P1 — dans la semaine

| # | Solution | Corrige | Mise en œuvre |
|---|---|---|---|
| S6 | **Règle de montage et de résolution.** Toute action incertaine est annoncée avec trois valeurs avant narration : `C` = compétence (0.00–1.00), `D` = difficulté (0.00–1.00), `p` = poids de réussite. Exemple : `C 0.70 / D 0.40 / p 0.65`. Tout montage demandé par le joueur est normal et résolu par **un seul jet**, puis narré. Le MJ ne peut pas inventer une contrainte rétroactive ni invalider après coup ce qu'il a narré. | D13 | Ajouter au `skill-mj` la notation C/D/p et la règle : « Un montage accepté est un contrat ; on ne le rétro-annule pas. » |
| S7 | **Savoir PNJ : canon stable dans la fiche, snapshot pour la scène.** Chaque fiche de personnage contient une section « Savoir » avec `sait / ignore / veut / craint / ment sur`, datée et sourcée. Le savoir de la scène courante — ce que le PNJ vient d'apprendre ou ignore encore — est produit par le MJ dans le **bloc A** ou le fichier de sauvegarde, pas dans un fichier qu'il devrait maintenir en direct. Sur une plateforme grand public, il n'a pas d'accès en écriture : le snapshot est du texte que le joueur conserve et renvoie. La maintenance de fichiers reste réservée à Git/OpenCode. Vérifier qu'une question ne contredit pas ce que le PNJ vient de vivre. | D5 | Section « Savoir » dans les fiches ; snapshot dans le bloc A ; 5 lignes par PNJ présent ; aucune écriture de fichier requise. |
| S8 | **Fiches de voix, trois tics + un tabou par PNJ.** Marc : directives, sport, budgets, jamais de confidence. Adrien : questions, prudence, ironie sèche. Élise : franchise médicale, refus du maternel. Sixt : capitales, phrases courtes, littéral, **chaleur nulle au départ** ; toute chaleur se gagne par étapes (S17). | D7, C10 | **Zone `Voix` dans chaque fiche de personnage** ; pas de page séparée. |
| S9 | **Horloge de scène et délais explicites.** Le MJ garde un compteur interne et indique le temps par la narration, pas par une ligne d'horodatage systématique. Exemples : « À 16 h 30, tu… » ; « Après un quart d'heure, vers 16 h 45… » ; « Une heure plus tard, il est environ 17 h 45. » Il ne le fait pas à chaque intervention : seulement quand le temps compte — ellipse, tâche longue, attente, déplacement, changement de scène — ou quand le joueur demande l'heure. Pour chaque action qui prend du temps, il fixe un **timer interne** dans une fourchette crédible et le note ; le PNJ annonce la fourchette, pas le tirage : analyse d'Élise 2 h à 48 h selon le laboratoire, renseignement web 3 secondes, vérification d'archives quelques minutes à quelques heures. Le timer s'écoule sans intervention du joueur ni d'un PNJ ; à l'échéance tirée, le MJ fait arriver l'information, même sans relance. Voir `skill-mj/SKILL.md`, « Timers et fourchettes ». Pour Élise, l'état indique le prochain examen, le résultat attendu, le délai maximum et la décision à prendre ; à 48 h, une décision doit être prise ou un obstacle nommé. | C8 | Repères narratifs dans la prose ; compteur interne et timers dans `ETAT.md`/la sauvegarde, jamais une ligne d'horodatage à chaque scène. |
| S10 | **Journal de session de 10 lignes.** À la fin de chaque séance : faits nouveaux, décisions, objets, fils ouverts, prochaine pression. Pour l'archive. La mise à jour d'`ETAT.md` et le commit ne sont nécessaires que si le joueur utilise Git/OpenCode ; sur une plateforme grand public, le journal est inclus dans le fichier de sauvegarde (S19). | 3.6, T8 (corrigé) | Modèle dans `reprise/journal/`. |
| S11 | **Requalifier le prompt de reprise : hiérarchie, liens pivots, lecture à la demande.** Autoriser la lecture de tout le dépôt **sans l'imposer** : le prompt fixe les liens pivots (`SPOILER/SCENARIO.md`, `SPOILER/poids-scenario.md`, `reprise/etat-campagne.md`, `skill-mj/SKILL.md`) et indique de consulter les fiches des personnages **au moment où ils entrent en jeu** — par exemple « Consulte les fiches des personnages lorsque tu les intègres au jeu. » Les autres fiches restent chargeables à la demande. Distinguer **reprise dans la même conversation** (aucune relecture du transcript ; rappel court de l'état et des fils ouverts) et **nouvelle conversation** (état + scénario + poids + règles + **pack de reprise compact** ; transcript complet seulement à la demande). La transcription est une archive, pas un passage obligé. Ne pas demander de relire tout le dépôt à chaque reprise : cela sature la fenêtre de tokens. | J7, T2, T7 | Le prompt actuel devient un fallback. |

### P2 — qualité et garde-fous

| # | Solution | Corrige | Mise en œuvre |
|---|---|---|---|
| S12 | **Nettoyage du dépôt et cohérence des identités.** **Ne pas fusionner IERSC et IEB** : ce sont deux entités distinctes, sans relation validée. L'**IEB** est publique transfrontalière, sans lien d'expérimentation PROMÉTHÉE ; l'**IERSC** est une structure privée internationale avec filiales BIRCS/USIRCS et régionales. Corriger `skill-mj`, `concepts/consortium.md`, `prompt-relance-enrichie.md` et les fiches sur les rôles : **Adrien = responsable scientifique et directeur de Technique** ; **Marc = directeur général et administratif**, non scientifique, avec droit de regard et compétences scientifiques. Corriger les références de tours de `catherine-delmas.md` ; remplacer le compte `D. DELMAS` par un lien vers E. Kallistratos ou un alias ; vérifier les homonymies Delmas ; marquer les fichiers de session `statut: à valider` avant `canon`. | T3, T5 | Un commit dédié, avec un test de liens. |
| S13 | **Protocole joueur et génération inclusive.** Un seul HRP de continuité par scène. En cas de conflit : « pause canon », deux lignes, on tranche, on reprend. Les détails inventés par le joueur (prénom, bracelet) sont des **propositions**, pas des faits, tant que le MJ ne les a pas introduits. Le vrai correctif est en amont : le MJ doit proposer des identités et des détails concrets (badge, bracelet, gourmette, collier) pour que le joueur n'ait pas à combler le vide. Ce correctif inclut une **génération inclusive** : tables ou statistiques d'inclusion pour varier couleur de peau, noms et prénoms de cultures différentes représentatives de la France, sans tomber dans les cases cochées. Un casting mixte et crédible évite l'uniformité raciale relevée en J3. | J1, J2, J3 | Ajouter aux conventions de table ; prévoir des tables de génération de PNJ. |
| S14 | **Tests de reprise.** (a) Une session neuve, avec seulement `CANON.md` + `ETAT.md`, doit produire la même confirmation en 5 lignes. (b) Un test « source périmée » : injecter un état au tour 374 ; le MJ doit s'arrêter, pas inventer. (c) Un test « révélation » : demander la date de naissance ; le MJ doit répondre « non établie » et proposer une piste. (d) Un test « reprise sans relecture » : dans une conversation déjà en cours, demander une reprise sans recharger la transcription ; le MJ doit s'appuyer sur l'état et un rappel court, et ne consulter le transcript que si une vérification précise est demandée. | C1, C2, C5, S2, S3 | Checklist de 10 points avant séance, 6 après. |
| S15 | **Checklist anti-complaisance.** Avant de valider une scène : « Quel PNJ a dit non ? Quelle information a coûté quelque chose ? Quelle révélation a ouvert une question ? Quel fait a été inventé ? Quel PNJ pose une question que la scène vient de contredire ? » | D5 | 5 questions, en fin de tour ou en fin de séance. |
| S16 | **Règle du fusil de Tchekhov.** Toute coïncidence (homonymie, date, objet, lieu, sigle) doit être introduite avec une fonction : indice, leurre assumé, pression ou révélation. Interdiction des coïncidences décoratives. Le MJ note la fonction dans `SPOILER/CANON-MJ.md` et la paie avant la fin de l'arc. Quand un lien doit porter du sens, réutiliser un nom déjà chargé — par exemple **E. Kallistratos** — plutôt que d'inventer un compte `D. DELMAS` décoratif. Toute homonymie doit être qualifiée dès la présentation : lien de famille, homonymie assumée ou piège. | C3, C4, C5 | Avant d'introduire un nom ou un sigle, répondre aux quatre questions du §2.1.1, en commençant par vérifier qu'aucune référence canonique ne suffit. Si la réponse est vague, couper ou réutiliser un élément existant. |
| S17 | **Progression du fragment Sixt.** Si le MJ veut faire évoluer Sixt vers une conscience plus émotionnelle, définir trois étapes (littérale → curiosité → chaleur), un indice par étape, un coût (latence, erreur, peur, dépendance) et un ruling stable. Rester compatible avec le canon 3.0.0 : Sixt est une **copie dégradée** du Sujet 07, elle ne sait pas plus que lui. Mettre à jour `sixt.md` si l'évolution devient canon. | C10, D7 | Une étape par arc ; pas de bascule en un tour ; le joueur doit pouvoir dire quand la bascule a commencé. |
| S18 | **Registre onomastique et génération contrôlée.** Avant de créer un PNJ, consulter un registre des noms déjà utilisés (prénom, nom, rôle, liens, fonction narrative, première apparition). Un nom ne peut se répéter que s'il existe un lien de famille explicite, une homonymie assumée avec fonction (S16) ou un alias documenté ; sinon, générer un autre nom à partir d'un pool varié (S13). Interdire les homonymies décoratives et les noms « par défaut » répétés. Mettre à jour le registre à chaque nouveau PNJ. | T3, C4 | Créer `SPOILER/registre-noms.md` (ou une table dans `CANON-MJ.md`), l'ajouter aux liens pivots du prompt de reprise et le consulter avant chaque introduction. |
| S19 | **Fichier de sauvegarde `.md`.** En fin de séance, le MJ produit un fichier `.md` curé (1 500 à 3 000 mots) avec mode d'emploi, état, présents, dernière scène, fils ouverts, ressources et timers, secrets connus, règles et fiches des présents. Player-facing, sans secret MJ. Le joueur l'envoie au premier message de la nouvelle conversation ; le modèle lit, confirme l'état en 5 lignes, n'invente pas et attend l'action. Pas d'export brut du transcript ; fallback copier-coller si l'upload est indisponible. | 3.6, T7 | Créer `reprise/sauvegarde-modele.md` ; le MJ le remplit en fin de séance. |

### Ordre recommandé

1. **S1 + S2 + S3 + S4** : rendent la prochaine reprise fiable.
2. **S5 + S6 + S16** : encadrent la cascade, le score arbitraire et les coïncidences décoratives.
3. **S10 + S12 + S18 + S19** : figent l'état, nettoient les contradictions, contrôlent les noms et produisent une sauvegarde portable.
4. **S7 + S8 + S9 + S17** : corrigent les PNJ, les voix, le temps et l'évolution de Sixt.
5. **S11 + S13 + S14 + S15** : hiérarchisent, cadrent et verrouillent.

---

## 5. Décisions à prendre par l'humain

1. **Canoniser ou retconner les inventions de la session ?** IERSC, Catherine Delmas, la date de naissance, les deux représentants légaux, le compte D. Delmas, le canal mental. Chaque élément doit être soit adopté et écrit dans `SPOILER/CANON-MJ.md`, soit marqué non canon. Pour C3-C5, trancher explicitement :
   - **IEB** : institution publique transfrontalière ; sa publication est une analyse de terrain et d'expériences cellulaires, sans lien d'expérimentation PROMÉTHÉE. Elle n'est pas le site expérimental.
   - **IERSC** : structure privée internationale, distincte de l'IEB ; filiales BIRCS/USIRCS et régionales ; intérêts occultes (publications, opérations boursières). Sa relation avec l'IEB n'est pas validée. Ne pas la fusionner ni la remplacer.
   - **Catherine Delmas et le compte `D. DELMAS`** : Delmas est un nom courant (250e-318e rang, 12 000 à 19 000 porteurs) ; Catherine peut garder son nom. À la présentation, Marc doit préciser s'il existe un lien de famille lointain ou aucun rapport familial. Le point à corriger est le compte `D. DELMAS` des documents : le remplacer par un lien vers **E. Kallistratos** (t. 112, 166) ou un alias. Si l'homonymie est conservée, elle doit être un lignage, une identité fabriquée ou un piège.
   - **Fiche `IERSC-ORIG-07-2047`** : document authentique, incomplet, périmé ou falsifié ? La date de naissance et les deux représentants légaux restent des affirmations à vérifier ; l'âge et les parents ne sont pas fixés par une ligne de formulaire.
2. **Sixt peut-il percevoir par le Sujet 07 ?** **Tranché par le canon 3.0.0** : le canal mental transmet au Sujet 07 → Sixt des informations choisies ; Sixt n'a pas de perception physique directe. `canal-mental.md` décrit une synchronisation, pas une perception autonome.
3. **Adrien est-il médecin ?** La scène le fait « Dr » et « responsable médical » ; sa fiche dit **responsable scientifique et directeur de Technique**. « Dr » peut être un titre académique, et responsable du transfert ne suppose pas d'être médecin. La question n'est donc pas de choisir entre deux métiers, mais de savoir pourquoi le document lui donne ce rôle et pourquoi le MJ ne l'a pas relevé. Si c'est un faux, le jouer comme indice ; si c'est une erreur, corriger le document.
4. **Quel est le calendrier médical d'Élise ?** La grossesse est connue du Sujet 07 et ne constitue pas un secret ; ce n'est pas un sujet à répéter à chaque scène. Le problème est l'absence de décision médicale après 48 h dans un centre spécialisé. Décider quel examen, quel résultat, quel délai, quelle décision et quel coût ; sinon la scène est à réécrire.
5. **Garde-t-on la cascade de documents ?** Oui : c'est un payoff bienvenu après l'attente des premiers arcs. L'alléger si besoin, et faire porter le lien par **E. Kallistratos** plutôt que par le compte `D. DELMAS`. Si on la réduit, appliquer S5.
6. **Autorise-t-on le joueur à inventer des détails de PNJ ?** Si oui, les consigner comme propositions validées. Si non, le dire explicitement et demander confirmation avant usage.
7. **Que fait-on des fichiers non commités ?** Les relire, corriger les références, puis commit ; ou les déplacer dans `Archives/` comme traces non canon.
8. **Sixt doit-il évoluer vers une conscience plus émotionnelle ?** Si oui, définir les trois étapes, les indices et le coût, mettre à jour `sixt.md`, et tenir le ruling. La progression doit rester compatible avec le canon 3.0.0 : Sixt est une **copie dégradée** du Sujet 07 et ne sait pas plus que lui. Si non, corriger la scène et revenir à la voix littérale de la fiche.
9. **Faut-il corriger le décalage des jours de la semaine ?** Détail mineur, sans incidence narrative ; la correction est sûre. Si on conserve les libellés de la transcription, le documenter comme un écart de forme, pas comme un canon bloquant.

---

## Annexe — repères de lecture

| Tour | Événement | Problème associé |
|---|---|---|
| 767 | Ouverture, confirmation, note de concordance | C1, C2, C12, D11, D12 |
| 777-780 | Canal Sixt, enregistrements, « Bonne chance » | C10 ; ex-T4 (canal créé par le Sujet 07) |
| 781-796 | Bureau de Marc, Catherine, IERSC, registre, fiche | C3-C6, D14 |
| 788 | Signature « Dr Adrien Vasseur », dénégation | C7 |
| 795 | « D'autres labyrinthes ? » | ex-D3 (tic de narration) |
| 799-802 | Statut, avance, budget, thé | ex-D6 (décision de Marc) |
| 803-805 | Écart de voix de Sixt, correction, puis contre-correction | C10 |
| 809 | Adrien demande si Élise sait | D5 |
| 813 | Adrien briefe Élise | Contexte (ex-C9) |
| 814 | Le joueur invente Catherine | J3 |
| 817-819 | Peur, réassurance, révélation Lucas | C8 (ex-D9), ex-D16 (révélation en jeu) |
| 837-838 | Examen invalidé, puis noté | D13 ; ex-J5 (ellipse) |
| 840-843 | Horloge, durées, 92,1 % | ex-D10 (horloge) |
| 857-872 | Six morceaux, même structure | D8 |

## Annexe B — faits nouveaux à consigner (ou à retconner)

| Fait | Statut proposé | Source |
|---|---|---|
| Statut de « jeune résident », allocation, avance 24 h | Décidé oralement par Marc, non signé | t. 799-800 |
| Budget d'équipement, Tai Chi maintenu, étude orchestre-chorale | Validé dans le principe | t. 800 |
| Thé à 17 h, Thomas à 18 h, jazz band | Événement joué | t. 801-872 |
| Convention 2047, IERSC, site expérimental | Document montré — **IERSC structure privée internationale**, distincte de l'IEB ; filiales BIRCS/USIRCS et régionales ; ne pas la remplacer par l'IEB | t. 784 |
| Registre 18/11, signature Adrien, compte D. Delmas, `IERSC-ADM-0041` | Document montré — **à valider** ; remplacer le compte `D. DELMAS` par un lien vers **E. Kallistratos** (alias d'Ilija Vuković) ou un autre alias ; vérifier les homonymies Delmas (T3, S18) ; Catherine peut garder son nom | t. 786-796 |
| Fiche `IERSC-ORIG-07-2047`, 14/03/2047, deux représentants | Document montré — **affirmations à vérifier** ; l'âge et les parents restent ouverts | t. 796 |
| Catherine Delmas, archives, bracelet, initiales CD | PNJ inventé — **nom conservé** (Delmas est courant) ; **Marc doit préciser à la présentation « un lien de famille lointain » ou « aucun rapport familial »** ; le lien signifiant passe par **E. Kallistratos / Ilija Vuković** via le compte de validation. Vérifier le registre des noms (T3, S18). Le bracelet et les initiales CD restent des inventions du joueur | t. 781, 814 |
| Canal Sixt temps réel + enregistrements | Canon 3.0.0 : canal créé par le Sujet 07 ; Sixt reçoit sa vue et son ouïe, sans perception directe | t. 778-779 |
| Sixt — évolution vers une conscience plus émotionnelle | Copie dégradée du Sujet 07 ; piste possible, non canon ; à introduire par étapes (S17) ou à retconner | t. 777, 803, 805 |
| Lucas, frère d'Élise, mort en 2051 | Canon confirmé, mais révélé trop vite | t. 819 |
| Examens 86,4 % puis 92,1 % | Résultats arbitraires, non roulés | t. 838, 843 |
| Élise attendue puis présente au thé | Événement joué | t. 871-872 |

## Annexe C — vérification de la session 873-901 (2 décembre 2026)

La session reprend après le tour 872 et couvre la fin du thé, la consultation musicale et la séance avec Thomas. Vérification faite contre `transcription-rp.md`, `reprise/etat-campagne.md`, `LORE.md`, `SPOILER/SCENARIO.md` et les fiches de personnages.

| Point | Constat | Traitement |
|---|---|---|
| Thomas vouvoie le Sujet 07 et s'adresse au groupe (t. 874) | Incohérence : Thomas connaît peu de monde et n'a aucune raison de vouvoyer le Sujet 07 | Corrigé en jeu par une remarque hors-jeu du joueur (t. 875) et un retcon du MJ : tutoiement, jardin intérieur, « Va te changer, je t'y retrouve » |
| Salle de sport puis jardin intérieur | Le MJ suppose d'abord la salle de sport ; le joueur propose le jardin | Version retenue : jardin intérieur |
| 22 novembre 2058 présenté comme un samedi | Le 22/11/2058 est un **vendredi** (calendrier grégorien) | Erreur antérieure à cette session, présente dans tout le dossier ; **non corrigée**, à arbitrer |
| Absence de jets explicites pendant les exercises | La résolution reste narrative alors que `skill-mj/SKILL.md` demande des jets pour les actions incertaines | Pas de contradiction de canon ; séance traitée comme démonstration contrôlée. À signaler si la table veut des jets visibles |
| Gourde et haut de survêtement de Thomas | Objets inventés par le MJ | Sans contradiction ; conservés comme détails de scène |
| Consultation musicale (t. 873-875) | Marc autorise, Catherine prépare avec les RH, Élise et Brahim suggèrent des ajouts | Cohérent avec le thé et le projet de jazz band ; consigné dans `LORE.md`, `jazz-band.md`, `catherine-delmas.md`, `marc-delmas.md` |
| Séance avec Thomas (t. 876-901) | Deux passes d'armes contrôlées, aucune blessure, rapport « sensei/élève » | Cohérent avec l'évaluation du 21/11 et le suivi annoncé ; consigné dans les fiches Thomas et Sujet 07 |

Aucune autre contradiction de continuité, de chronologie ou de canon n'a été relevée.
