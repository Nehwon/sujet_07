# Sujet 07 — campagne « Maîtriser un jeu de rôle »

Dossier de campagne issu d'une partie jouée avec ChatGPT du 24 au 27 novembre 2026. Le joueur incarne Will, dit Sujet 07, dans un thriller de science-fiction en 2058.

## Contenu

| Fichier | Rôle |
|---|---|
| `LORE.md` | Définitions du monde en 2058, extension proposée 2058–2068 et raccord avec Earth-2569. |
| `transcription-rp.md` | Transcription complète et nettoyée de la partie : 374 tours, du réveil de Will au test du percolateur. |
| `instructions-mj.md` | Consignes verbatim données au MJ : narration, conventions, corrections, aléatoire. |
| `skill-mj/SKILL.md` | Skill opérationnel pour reprendre la campagne ou masteriser dans le même style. |
| `skill-demarrage/SKILL.md` | Skill de démarrage : jouer Sujet 07 depuis le début, un membre de l'équipe avec Sujet 07 en PNJ, ou un personnage libre. |
| `reprise/SKILL.md` | Skill de reprise : continuer la campagne en cours, avec les ajustements de conduite et de monde. |
| `reprise/etat-campagne.md` | État exact de la campagne au dernier tour joué : lieu, présents, objets, savoirs, fils ouverts. |
| `prompts-images.md` | Demandes et prompts de génération d'images (Qwen 2.1, Wan 2.2), avec paramètres. |
| `worldbuilding/` | Base de connaissances : [personnages](worldbuilding/personnages/README.md), lieux, artefacts, concepts. |
| `assets/` | Images de la campagne, renommées et référencées dans la transcription. |
| `ChatGPT-Maîtriser un jeu de rôle-20261127-1404.md` | Export brut d'origine, conservé comme source. |


## Démarrer une nouvelle partie — ChatGPT, Claude, Gemini

**Solution simple :** ouvre un nouveau chat et colle le prompt ci-dessous. Le modèle lit les fichiers publics du dépôt GitHub, puis lance la session zéro.

```text
Tu es le maître du jeu de la campagne « Sujet 07 », un thriller de science-fiction en 2058.

Lis d'abord ces fichiers, dans cet ordre :
1. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-demarrage/SKILL.md
2. https://raw.githubusercontent.com/Nehwon/sujet_07/main/LORE.md
3. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-mj/SKILL.md
4. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/will.md
5. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/README.md

Si tu ne peux pas ouvrir un lien, dis-le et demande-moi de joindre les fichiers.

Applique le skill de démarrage. Commence par me demander qui je veux incarner :
- le Sujet 07, depuis le début ;
- un membre de l'équipe, avec Sujet 07 en PNJ ;
- un personnage libre.

N'ouvre pas la scène avant ma réponse. Ne me révèle pas les secrets du dossier 07.
```

Choisis ensuite l'option 1 pour rejouer Sujet 07 depuis le début.

### Si le LLM ne lit pas les liens

1. Télécharge le dépôt : `https://github.com/Nehwon/sujet_07/archive/refs/heads/main.zip`
2. Ouvre un **Projet** ChatGPT, un **Project** Claude, ou un **Gem** Gemini.
3. Joins au minimum :
   - `skill-demarrage/SKILL.md`
   - `LORE.md`
   - `skill-mj/SKILL.md`
   - `worldbuilding/personnages/will.md`
4. Colle le prompt ci-dessus sans les liens, en disant : « Utilise les fichiers joints. »

### Version minimale

Si tu ne veux joindre que trois fichiers :

1. `skill-demarrage/SKILL.md` — les règles de démarrage et les trois modes.
2. `LORE.md` — le monde, les lieux, les institutions, le ton.
3. `skill-mj/SKILL.md` — la narration et la résolution des actions.

Sujet 07 est décrit dans `worldbuilding/personnages/will.md` ; ajoute-le si le joueur choisit ce personnage.

## Reprendre la partie en cours — ChatGPT, Claude, Gemini

**Solution simple :** quand la conversation d'origine sature, ouvre un nouveau chat et colle le prompt ci-dessous. Le modèle lit l'état de la campagne et les ajustements de conduite, puis reprend exactement au point d'arrêt, sans rejouer le début.

```text
Tu es le maître du jeu de la campagne « Sujet 07 », un thriller de science-fiction en 2058.

La campagne est déjà en cours. Tu ne la redémarres pas : tu la reprends exactement à son point d'arrêt, le 19 novembre 2058 dans l'après-midi, au laboratoire central, au moment où Étienne sauvegarde la dernière séquence des essais du percolateur.

Lis d'abord ces fichiers, dans cet ordre :
1. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/SKILL.md
2. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/etat-campagne.md
3. https://raw.githubusercontent.com/Nehwon/sujet_07/main/LORE.md
4. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-mj/SKILL.md
5. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/will.md
6. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/README.md

Si tu ne peux pas ouvrir un lien, dis-le et demande-moi de joindre le fichier. Ne compense jamais un fichier manquant par une invention.

Applique le skill de reprise. Je suis Will, Sujet 07 : ne me demande pas qui je veux incarner, ne rejoue pas la session zéro et ne recommence pas l'histoire.

Avant d'ouvrir la scène, confirme en cinq lignes maximum : la date et le lieu, les personnes présentes, l'état du percolateur et ce que chaque PNJ sait. Puis enchaîne immédiatement sur la scène, à la deuxième personne, sans résumé de la partie et sans rappeler les règles.

N'ouvre pas une nouvelle intrigue : poursuis celle qui est en cours. Ne me révèle pas les secrets du dossier 07. Ne décide jamais de ce que Will pense, ressent, dit ou fait. Mes parenthèses sont hors-jeu.
```

### Si le LLM ne lit pas les liens

Joins au minimum :

- `reprise/SKILL.md` — la reprise, les ajustements de conduite et de monde.
- `reprise/etat-campagne.md` — la vérité de l'instant : lieu, présents, objets, savoirs, fils ouverts.
- `skill-mj/SKILL.md` — la narration et la résolution des actions.

Puis colle le prompt ci-dessus sans les liens, en disant : « Utilise les fichiers joints. »

## La campagne en bref

Will se réveille amnésique dans une chambre blanche. Il est Sujet 07, un garçon d'une douzaine d'années au corps et au cerveau anormaux, capable de percevoir et d'influencer les systèmes électroniques. Le docteur Élise Moreau le prend en charge ; le professeur Adrien Vasseur dirige l'établissement ; Étienne Marchal en gère l'informatique.

Très vite, la question dépasse celle de l'identité de Will : les réseaux mondiaux dérivent, le projet Prométhée cache des BIO-HOST et des « états persistants », et des messages circulent dans le bruit des trames. Will, Élise, Adrien et Étienne enquêtent entre laboratoires, archives, salle serveur et repas en ville, jusqu'à tester les capacités de Will sur un percolateur.

**Dernier état connu :** 19 novembre 2058, après-midi. Will vient de remettre le percolateur en veille par la seule intention, sous les mesures d'Étienne. La série d'essais est terminée.

## Reprise locale — même conversation

1. Lire `skill-mj/SKILL.md`.
2. Lire les derniers tours de `transcription-rp.md` (à partir du tour 360 environ).
3. Ouvrir `assets/will-reference.png` pour garder Will en tête.
4. Reprendre la scène au moment où Étienne sauvegarde la dernière séquence.

## Notes

- Les tours sont numérotés et datés dans la transcription. Les interventions hors-jeu du joueur sont signalées.
- Les prompts d'image sont en anglais, tels que fournis par le MJ.
- Certaines images d'ambiance sont des vignettes de recherche web, pas des illustrations originales.
