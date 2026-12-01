# Sujet 07 — campagne « Maîtriser un jeu de rôle »

Dossier de campagne issu d'une partie jouée avec ChatGPT du 24 au 27 novembre 2026. Le joueur incarne **toujours le Sujet 07** dans un thriller de science-fiction en 2058.

## Contenu

| Fichier | Rôle |
|---|---|
| [`SPOILER/`](SPOILER/README.md) | **Coulisses réservées au MJ** : scénario complet et poids. Ne pas ouvrir si vous jouez. |
| [`SPOILER/SCENARIO.md`](SPOILER/SCENARIO.md) | Scénario complet : prémisse, arcs, distribution, lieux, thèmes, mystères ouverts et conseils de maîtrise. |
| `LORE.md` | Définitions du monde en 2058, extension proposée 2058–2068 et raccord avec Earth-2569. |
| `transcription-rp.md` | Transcription complète et nettoyée de la partie : 766 tours, du réveil du Sujet 07 au coucher du 21 novembre 2058. |
| `instructions-mj.md` | Consignes verbatim données au MJ : narration, conventions, corrections, aléatoire. |
| `skill-mj/SKILL.md` | Skill opérationnel pour reprendre la campagne ou masteriser dans le même style. |
| `skill-demarrage/SKILL.md` | Skill de démarrage : jouer le Sujet 07 depuis le début, protocole de messages (`(( ))`, `( )`, `(VOILE)`) et cadre sensible. |
| `skill-sujet-07/SKILL.md` | Dossier détaillé sur le Sujet 07 : identité, capacités, limites, relations, chronologie, lacunes du canon et pistes non canon pour les combler. |
| `reprise/SKILL.md` | Skill de reprise : continuer la campagne en cours, avec les ajustements de conduite et de monde. |
| `reprise/etat-campagne.md` | État exact de la campagne au dernier tour joué : lieu, présents, objets, savoirs, fils ouverts. |
| `prompts-images.md` | Demandes et prompts de génération d'images (Qwen 2.1, Wan 2.2), avec paramètres. |
| `worldbuilding/` | Base de connaissances : [personnages](worldbuilding/personnages/README.md), lieux, artefacts, concepts. |
| `assets/` | Images de la campagne, renommées et référencées dans la transcription. |

## Écrire ses messages

Le joueur incarne **toujours le Sujet 07**. Trois écritures suffisent :

- `(( ... ))` : **hors-jeu (HRP)**. Question de règle, pause, correction, méta. Le MJ répond sans narrer.
- `( ... )` : **action ou demande d'information**. Le joueur décrit ce que fait le Sujet 07, ou demande ce qu'il perçoit ou sait. Le MJ résout dans la fiction.
- `(VOILE)` : **signal de sécurité**. Le joueur est mal à l'aise ; le MJ arrête la scène, retire le sujet difficile ou la solution agressive et propose une sortie douce.

Le détail du protocole et le cadre sensible sont dans [`skill-demarrage/SKILL.md`](skill-demarrage/SKILL.md).

## Démarrer une nouvelle partie — ChatGPT, Claude, Gemini

**Solution simple :** ouvre un nouveau chat et colle le prompt ci-dessous. Le modèle lit les fichiers publics du dépôt GitHub, puis lance la session zéro.

```text
Tu es le maître du jeu de la campagne « Sujet 07 », un thriller de science-fiction en 2058.

Lis d'abord ces fichiers, dans cet ordre :
1. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-demarrage/SKILL.md
2. https://raw.githubusercontent.com/Nehwon/sujet_07/main/LORE.md
3. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-mj/SKILL.md
4. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/SCENARIO.md
5. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/poids-scenario.md
6. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/sujet-07.md
7. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/README.md

Les fichiers `SPOILER/` sont les coulisses : lis-les pour maîtriser, ne les cite jamais et ne révèle jamais leur contenu au joueur.

Si tu ne peux pas ouvrir un lien, dis-le et demande-moi de joindre les fichiers.

Applique le skill de démarrage. Je joue toujours le Sujet 07, jamais un autre personnage. Commence par la session zéro : demande-moi le sexe du Sujet 07, puis ouvre la chambre blanche et laisse Élise proposer un prénom.

Rappelle-moi le protocole de messages :
- `(( ))` = hors-jeu (HRP) ;
- `( )` = action ou demande d'information ;
- `(VOILE)` = je suis mal à l'aise, corrige le tir et propose une sortie douce.

N'ouvre pas la scène avant mon choix de sexe. Ne me révèle pas les secrets du dossier 07.
```

### Si le LLM ne lit pas les liens

1. Télécharge le dépôt : `https://github.com/Nehwon/sujet_07/archive/refs/heads/main.zip`
2. Ouvre un **Projet** ChatGPT, un **Project** Claude, ou un **Gem** Gemini.
3. Joins au minimum :
   - `skill-demarrage/SKILL.md`
   - `LORE.md`
   - `skill-mj/SKILL.md`
   - `SPOILER/SCENARIO.md`
   - `SPOILER/poids-scenario.md`
   - `worldbuilding/personnages/sujet-07.md`
4. Colle le prompt ci-dessus sans les liens, en disant : « Utilise les fichiers joints. »

### Version minimale

Si tu veux réduire au strict nécessaire :

1. `skill-demarrage/SKILL.md` — le démarrage, le protocole de messages et le cadre sensible.
2. `LORE.md` — le monde, les lieux, les institutions, le ton.
3. `skill-mj/SKILL.md` — la narration et la résolution des actions.
4. `SPOILER/SCENARIO.md` — les arcs et les conseils de maîtrise.
5. `SPOILER/poids-scenario.md` — les pondérations secrètes des questions de canon.

Le personnage joueur est toujours le Sujet 07, décrit dans `worldbuilding/personnages/sujet-07.md`.

## Reprendre la partie en cours — ChatGPT, Claude, Gemini

**Solution simple :** quand la conversation d'origine sature, ouvre un nouveau chat et colle le prompt ci-dessous. Le modèle lit l'état de la campagne et les ajustements de conduite, puis reprend exactement au point d'arrêt, sans rejouer le début.

```text
Tu es le maître du jeu de la campagne « Sujet 07 », un thriller de science-fiction en 2058.

La campagne est déjà en cours. Tu ne la redémarres pas : tu la reprends exactement à son point d'arrêt, dans la nuit du vendredi 21 au samedi 22 novembre 2058, dans la chambre du Sujet 07 au Consortium, au moment où il s'endort après la découverte des documents PROMÉTHÉE.

Lis d'abord ces fichiers, dans cet ordre :
1. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/SKILL.md
2. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/etat-campagne.md
3. https://raw.githubusercontent.com/Nehwon/sujet_07/main/LORE.md
4. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-mj/SKILL.md
5. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/SCENARIO.md
6. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/poids-scenario.md
7. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/sujet-07.md
8. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/README.md

Les fichiers `SPOILER/` sont les coulisses : lis-les pour maîtriser, ne les cite jamais et ne révèle jamais leur contenu au joueur.

Si tu ne peux pas ouvrir un lien, dis-le et demande-moi de joindre le fichier. Ne compense jamais un fichier manquant par une invention.

Applique le skill de reprise. Je suis Sujet 07 : ne me demande pas qui je veux incarner, ne rejoue pas la session zéro et ne recommence pas l'histoire.

Avant d'ouvrir la scène, confirme en cinq lignes maximum : la date et le lieu, les personnes présentes ou joignables, ce que le Sujet 07 a appris la veille (PROMÉTHÉE, dossier 07, site expérimental) et ce que chaque PNJ sait. Puis enchaîne immédiatement sur la scène, à la deuxième personne, sans résumé de la partie et sans rappeler les règles.

N'ouvre pas une nouvelle intrigue : poursuis celle qui est en cours. Ne me révèle pas ce que le Sujet 07 ne sait pas encore : l'identité du site extérieur, celle du promoteur, le contenu du document manquant sur l'origine du Sujet 07, l'identité de ses parents. Ne décide jamais de ce que le Sujet 07 pense, ressent, dit ou fait.

Protocole de messages : `(( ))` = hors-jeu (HRP) ; `( )` = action ou demande d'information ; `(VOILE)` = je suis mal à l'aise, arrête la scène et propose une sortie douce.
```

### Si le LLM ne lit pas les liens

Joins au minimum :

- `reprise/SKILL.md` — la reprise, les ajustements de conduite et de monde.
- `reprise/etat-campagne.md` — la vérité de l'instant : lieu, présents, objets, savoirs, fils ouverts.
- `skill-mj/SKILL.md` — la narration et la résolution des actions.
- `SPOILER/SCENARIO.md` — les arcs et les conseils de maîtrise.
- `SPOILER/poids-scenario.md` — les pondérations secrètes des questions de canon.

Puis colle le prompt ci-dessus sans les liens, en disant : « Utilise les fichiers joints. »

## La campagne en bref

Le Sujet 07 se réveille amnésique dans une chambre blanche. C'est un enfant d'une douzaine d'années au corps et au cerveau anormaux, capable de percevoir et d'influencer les systèmes électroniques. Le sexe et le prénom sont choisis à l'introduction. Le docteur Élise Moreau le prend en charge ; Adrien Vasseur est responsable technique et sécurité des systèmes ; Marc Delmas dirige le complexe ; Étienne Marchal est chercheur en systèmes cognitifs distribués.

Très vite, la question dépasse celle de l'identité du Sujet 07 : les réseaux mondiaux dérivent, le programme PROMÉTHÉE cache une architecture de communication bidirectionnelle entre cognition biologique et processus numériques, et des documents relient le Sujet 07 au dossier 07. Le Sujet 07, Élise, Adrien et Étienne enquêtent entre laboratoires, archives, salle serveur et repas en ville, jusqu'à tester ses capacités sur un percolateur, puis à accueillir dans STATE LAB une entité numérique nommée Sixt.

**Dernier état connu :** nuit du 21 au 22 novembre 2058. Le Sujet 07 s'endort dans sa chambre après avoir appris de Sixt que son dossier est lié à PROMÉTHÉE version 4.7, qu'il a été « identifié, puis recruté », qu'un site expérimental extérieur existe et que le document « Origine et statut du sujet avant intégration » manque. Marc Delmas a accusé réception d'un message confidentiel et veut en parler de vive voix. Élise est enceinte (β-hCG 1 860 UI/L), suivie par le docteur Brahim Malime.

## Reprise locale — même conversation

1. Lire `skill-mj/SKILL.md`.
2. Lire les derniers tours de `transcription-rp.md` (à partir du tour 740 environ).
3. Ouvrir `assets/will-reference.png` pour garder le Sujet 07 en tête.
4. Reprendre la scène au moment où le Sujet 07 s'endort, tour 766.

## Notes

- Les tours sont numérotés et datés dans la transcription. Les interventions hors-jeu du joueur sont signalées.
- Les prompts d'image sont en anglais, tels que fournis par le MJ.
- Certaines images d'ambiance sont des vignettes de recherche web, pas des illustrations originales.
