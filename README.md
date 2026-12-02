# Sujet 07 — *Maîtriser un jeu de rôle*

**Un thriller de science-fiction en 2058. Un enfant sans mémoire. Un monde qui déraille.**

Dossier de campagne issu d'une partie jouée avec ChatGPT du 24 novembre au 2 décembre 2026 (872 tours).

> 🎭 **Vous incarnez toujours le Sujet 07.** Jamais un autre personnage. Le sexe est choisi avant l'ouverture ; le prénom est proposé par Élise dans les premières répliques.

<div align="center">

![Version](https://img.shields.io/badge/version-3.1.2-blue?style=for-the-badge)
![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-6f42c1?style=for-the-badge)
![Genre](https://img.shields.io/badge/genre-thriller%20SF-8a2be2?style=for-the-badge)
![Joueur](https://img.shields.io/badge/joueur-Sujet%2007-2ea44f?style=for-the-badge)
![Statut](https://img.shields.io/badge/statut-pr%C3%AAt%20%C3%A0%20jouer-brightgreen?style=for-the-badge)

</div>

---

<div align="center">

![Teaser](https://img.shields.io/badge/-TEASER-6f42c1?style=for-the-badge)

</div>

## 🎬 La campagne en bref

Une chambre blanche. Un enfant se réveille sans savoir qui il est. Autour de lui, des adultes qui l'observent, un bracelet médical, et des machines qui semblent réagir à sa présence.

2058, à l'est de Lyon. Un centre de recherche veille sur lui. Dehors, les réseaux mondiaux se dérèglent ; dedans, les questions s'accumulent. Qui est cet enfant ? Que lui a-t-on fait ? Et pourquoi certains documents semblent-ils avoir été écrits pour ne jamais être lus ?

Le Sujet 07 devra apprendre à connaître ses capacités, choisir à qui faire confiance et décider ce qu'il veut savoir de lui-même. Les réponses existent. Elles se découvrent en jouant.

*Le sexe du Sujet 07 est choisi avant l'ouverture ; son prénom lui est proposé par Élise dans les premières répliques.*

> 📍 **Point de reprise.** La transcription couvre **872 tours**, jusqu'au **22 novembre 2058**. La reprise se fait **après le tour 872** : lire les tours 871-872 dans [`reprise/derniers-tours.md`](reprise/derniers-tours.md), puis reprendre sans rejouer la scène. Au dernier tour : cafétéria, thé musical, Élise vient d'arriver, le Sujet 07 vient de jouer cinq variations de la *Lettre à Élise*, et Marc parle d'un premier artiste résident.

---

<div align="center">

![Démarrer](https://img.shields.io/badge/-D%C3%89MARRER-2ea44f?style=for-the-badge)

</div>

## 🚀 Démarrer la campagne avec votre IA préférée

Le protocole fonctionne avec **ChatGPT**, **Claude**, **Gemini** ou un agent local capable de lire des fichiers. Le plus simple : ouvrir un nouveau chat, coller le prompt ci-dessous, et laisser le modèle charger les fichiers du dépôt.

| IA | Mode recommandé |
|---|---|
| **ChatGPT** | Nouveau chat ou **Projet** avec les fichiers joints |
| **Claude** | Nouveau chat ou **Project** avec les fichiers joints |
| **Gemini** | Nouveau chat ou **Gem** avec les fichiers joints |
| **Agent local** | Dossier cloné, ou lecture directe des URLs |

### 🧰 Utilisation avec Git

**Le clone local est obligatoire** pour toute utilisation Git : historique, branches, commits, push, hooks, travail hors ligne. Sans clone, vous pouvez lire le dépôt via un connecteur, mais vous ne pouvez pas le versionner localement.

```bash
git clone https://github.com/Nehwon/sujet_07.git
```

Certaines plateformes savent lire un dépôt GitHub sans clone local : ChatGPT via son connecteur GitHub ou Codex, Claude via l'intégration GitHub ou Claude Code. Ces fonctions dépendent de l'offre, des droits d'accès et de la configuration ; un connecteur en lecture ne remplace pas un clone pour un usage Git complet. Vérifiez la documentation de votre plateforme avant de compter sur elle.

### Le prompt de démarrage

```text
Tu es le maître du jeu de la campagne « Sujet 07 », un thriller de science-fiction en 2058.

Lis d'abord ces fichiers, dans cet ordre :
1. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-demarrage/SKILL.md
2. https://raw.githubusercontent.com/Nehwon/sujet_07/main/LORE.md
3. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-mj/SKILL.md
4. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/SCENARIO.md
5. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/poids-scenario.md
6. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/chronologie-origine.md
7. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/chaine-preuves.md
8. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/sujet-07.md
9. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/README.md

Les fichiers `SPOILER/` sont les coulisses : lis-les pour maîtriser, ne les cite jamais et ne révèle jamais leur contenu au joueur.

Si tu ne peux pas ouvrir un lien, dis-le et demande-moi de joindre les fichiers.

Applique le skill de démarrage. Je joue toujours le Sujet 07, jamais un autre personnage. Commence par la session zéro : demande-moi le sexe du Sujet 07, puis ouvre la chambre blanche et laisse Élise proposer un prénom.

Rappelle-moi le protocole de messages :
- `(( ))` = hors-jeu (HRP) ;
- `( )` = action ou demande d'information ;
- `(VOILE)` = je suis mal à l'aise, corrige le tir et propose une sortie douce.

Après mon choix de sexe, demande-moi mon réglage d'ambiance : texte seul, images, musique, ou les deux.

N'ouvre pas la scène avant mon choix de sexe. Ne me révèle pas les secrets du scénario.
```

### ✍️ Écrire ses messages

Trois écritures suffisent. Elles sont rappelées au début de chaque partie.

> 🟣 **`(( ... ))` — hors-jeu (HRP).** Question de règle, pause, correction, méta. Le MJ répond sans narrer.

> 🟢 **`( ... )` — action ou demande d'information.** Le joueur décrit ce que fait le Sujet 07, ou demande ce qu'il perçoit ou sait. Le MJ résout dans la fiction.

> 🟠 **`(VOILE)` — signal de sécurité.** Le joueur est mal à l'aise ; le MJ arrête la scène, retire le sujet difficile ou la solution agressive et propose une sortie douce.

Le détail du protocole et le cadre sensible sont dans [`skill-demarrage/SKILL.md`](skill-demarrage/SKILL.md).

---

<div align="center">

![Ambiance](https://img.shields.io/badge/-AMBIANCE-db61a2?style=for-the-badge)

</div>

## 🎨 Ambiance — images et musique

L'ambiance est **facultative**. Le texte doit tenir seul ; une image ou un thème ne remplace jamais une description, un dialogue ou un jet. Le joueur choisit son réglage en hors-jeu :

```text
(( Ambiance : texte seul / images / musique / les deux ))
```

> 🖼️ **Images.** Deux sources : une recherche web (source et lien donnés, mention « image d'ambiance, non canonique ») ou une génération IA dans la limite du compte utilisé. Le MJ donne aussi le **prompt** pour que l'image puisse être refaite ailleurs. Une image ne montre que ce que le Sujet 07 perçoit : pas de personnage caché, pas de document non lu, pas de scène future.

> 🎵 **Musique.** Le MJ ne peut pas lancer l'audio : il donne un titre, un lien et le moment. YouTube, Bandcamp, Free Music Archive, Pixabay, Musopen ou Internet Archive suffisent. Un seul thème par scène, sans paroles qui racontent l'intrigue. Les morceaux joués par le Sujet 07 sont canoniques ; les enregistrements proposés sont des interprétations.

> ⚖️ **Limites.** Pas de visage d'enfant réel, pas de rendu photoréaliste du Sujet 07, pas de téléchargement ni de réupload d'un morceau protégé. Si le compte n'a plus de quota ou si l'outil refuse, le MJ propose le prompt ou une alternative ; il ne contourne ni le filtre, ni le paywall, ni les droits.

Le protocole complet, les formats de messages et la banque de thèmes sont dans [`AMBIANCE.md`](AMBIANCE.md).

---

<div align="center">

![Poursuivre](https://img.shields.io/badge/-POURSUIVRE-1f6feb?style=for-the-badge)

</div>

## 🔁 Poursuivre la campagne

Quand la conversation d'origine sature, ou quand vous voulez reprendre plus tard, ouvrez un nouveau chat et collez le prompt ci-dessous. Le modèle lit l'état de la campagne et les ajustements de conduite, puis reprend exactement au point d'arrêt, sans rejouer le début.

### Le prompt de reprise

```text
Tu es le maître du jeu de la campagne « Sujet 07 », un thriller de science-fiction en 2058.

La campagne est déjà en cours. Tu ne la redémarres pas : tu la reprends exactement après le tour 872, le samedi 22 novembre 2058 en fin d'après-midi, à la cafétéria du Consortium, pendant le thé musical. Les tours 871 et 872 sont la référence : Élise vient d'arriver, le Sujet 07 vient de jouer cinq variations de la *Lettre à Élise*, et Marc parle d'un premier artiste résident. Ne rejoue pas ces deux tours.

Lis d'abord ces fichiers, dans cet ordre :
1. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/CANON-MJ.md
2. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/ne-pas-reveler.md
3. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/ETAT.md
4. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/etat-campagne.md
5. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/SKILL.md
6. https://raw.githubusercontent.com/Nehwon/sujet_07/main/LORE.md
7. https://raw.githubusercontent.com/Nehwon/sujet_07/main/skill-mj/SKILL.md
8. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/SCENARIO.md
9. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/poids-scenario.md
10. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/chronologie-origine.md
11. https://raw.githubusercontent.com/Nehwon/sujet_07/main/SPOILER/chaine-preuves.md
12. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/sujet-07.md
13. https://raw.githubusercontent.com/Nehwon/sujet_07/main/worldbuilding/personnages/README.md
14. https://raw.githubusercontent.com/Nehwon/sujet_07/main/reprise/derniers-tours.md

Les fichiers `SPOILER/` sont les coulisses : lis-les pour maîtriser, ne les cite jamais et ne révèle jamais leur contenu au joueur.

Si tu ne peux pas ouvrir un lien, dis-le et demande-moi de joindre le fichier. Ne compense jamais un fichier manquant par une invention.

Applique le skill de reprise. Je suis Sujet 07 : ne me demande pas qui je veux incarner, ne rejoue pas la session zéro et ne recommence pas l'histoire.

Avant d'ouvrir la scène, produis le bloc A hors fiction en cinq lignes maximum : la date et le lieu, les personnes présentes ou joignables, ce que le Sujet 07 sait, ce que chaque PNJ sait et les fils ouverts. Puis le bloc B : la scène, à la deuxième personne, sans résumé de la partie et sans rappeler les règles. Aucun raisonnement ou lien dans le bloc joueur.

N'ouvre pas une nouvelle intrigue : poursuis celle qui est en cours. Ne me révèle pas ce que le Sujet 07 ne sait pas encore. Ne décide jamais de ce que le Sujet 07 pense, ressent, dit ou fait.

Protocole de messages : `(( ))` = hors-jeu (HRP) ; `( )` = action ou demande d'information ; `(VOILE)` = je suis mal à l'aise, arrête la scène et propose une sortie douce.
```

### 💾 Reprise locale — même conversation

Si vous gardez la conversation d'origine, pas besoin de prompt de reprise :

1. Lire [`skill-mj/SKILL.md`](skill-mj/SKILL.md).
2. Lire les derniers tours de [`transcription-rp.md`](transcription-rp.md) — à partir du tour 740 environ, jusqu'au tour 872.
3. Ouvrir [`assets/will-reference.png`](assets/will-reference.png) pour garder le Sujet 07 en tête.
4. Lire [`reprise/derniers-tours.md`](reprise/derniers-tours.md) pour les tours 871-872, puis reprendre juste après le tour 872, sans rejouer la scène.

---

<div align="center">

![Dépannage](https://img.shields.io/badge/-D%C3%89PANNAGE-d29922?style=for-the-badge)

</div>

## 🧰 Dépannage — troubleshooting

### 📎 Le LLM ne lit pas les liens

Certains modèles n'ouvrent pas les URLs, ou refusent de le faire. Dans ce cas :

1. Téléchargez le dépôt : [`Nehwon/sujet_07/main.zip`](https://github.com/Nehwon/sujet_07/archive/refs/heads/main.zip).
2. Ouvrez un **Projet** ChatGPT, un **Project** Claude, ou un **Gem** Gemini.
3. Joignez au minimum :
   - `skill-demarrage/SKILL.md`
   - `LORE.md`
   - `skill-mj/SKILL.md`
   - `SPOILER/SCENARIO.md`
   - `SPOILER/poids-scenario.md`
   - `SPOILER/chronologie-origine.md`
   - `SPOILER/chaine-preuves.md`
   - `worldbuilding/personnages/sujet-07.md`
4. Collez le prompt de démarrage **sans les liens**, en disant : « Utilise les fichiers joints. »

Pour une reprise, joignez plutôt `reprise/SKILL.md`, `reprise/etat-campagne.md`, `reprise/derniers-tours.md`, `skill-mj/SKILL.md`, `SPOILER/SCENARIO.md`, `SPOILER/poids-scenario.md`, `SPOILER/chronologie-origine.md`, `SPOILER/chaine-preuves.md` et `worldbuilding/personnages/sujet-07.md`.

### 🧠 Le LLM oublie un fichier ou invente

Le prompt demande déjà au modèle de signaler un lien inaccessible. Si malgré tout il invente :

> `(( Tu as inventé une information absente des fichiers. Reprends uniquement ce que disent les documents, et dis-moi ce qui manque. ))`

Ne laissez pas le modèle « compenser » un fichier manquant : cela crée du faux canon.

### 🎲 Le MJ esquive les choix

Si le MJ décrit l'ambiance sans jamais trancher, rappelez-lui la règle du skill :

> `(( Le MJ doit conclure la scène et proposer une avancée. Ne me laisse pas tourner en rond. ))`

Le protocole privilégie les **scènes qui tranchent** : une décision, une conséquence, un indice, un déplacement. Pas de « il ne se passe rien ».

### 🔒 Le LLM révèle les secrets

Les fichiers `SPOILER/` sont réservés au MJ. Si le modèle les cite :

> `(( Ne cite jamais le contenu de SPOILER/. Tu peux t'en servir pour maîtriser, mais le joueur ne doit voir que ce que le Sujet 07 perçoit. ))`

Si le problème persiste, changez de session ou de modèle : un modèle qui a déjà mélangé les couches aura du mal à revenir en arrière.

### 🪶 Version minimale

Pour réduire au strict nécessaire :

1. [`SPOILER/CANON-MJ.md`](SPOILER/CANON-MJ.md) — source courte de vérité : instant, rôles, institutions et règles.
2. [`reprise/ETAT.md`](reprise/ETAT.md) — date, tour, commit et statut de reprise.
3. [`reprise/derniers-tours.md`](reprise/derniers-tours.md) — les tours 871-872, référence de reprise.
4. [`skill-mj/SKILL.md`](skill-mj/SKILL.md) — narration, protocole d'ouverture et résolution des actions.
5. [`SPOILER/SCENARIO.md`](SPOILER/SCENARIO.md) — arcs et conseils de maîtrise.
6. [`SPOILER/poids-scenario.md`](SPOILER/poids-scenario.md) — pondérations secrètes des questions de canon.
7. [`SPOILER/chronologie-origine.md`](SPOILER/chronologie-origine.md) — chronologie canon de l'origine.
8. [`SPOILER/chaine-preuves.md`](SPOILER/chaine-preuves.md) — preuves et points de rupture.

Le personnage joueur reste toujours le Sujet 07, décrit dans [`worldbuilding/personnages/sujet-07.md`](worldbuilding/personnages/sujet-07.md).

---

<div align="center">

![Contenu](https://img.shields.io/badge/-CONTENU-6e7781?style=for-the-badge)

</div>

## 📦 Contenu du dossier

| Fichier | Rôle |
|---|---|
| [`SPOILER/`](SPOILER/README.md) | ⚠️ **Coulisses réservées au MJ** : scénario complet et poids. Ne pas ouvrir si vous jouez. |
| [`SPOILER/CANON-MJ.md`](SPOILER/CANON-MJ.md) | Source courte de vérité pour le MJ : instant, rôles, institutions, questions ouvertes et règles. |
| [`SPOILER/ne-pas-reveler.md`](SPOILER/ne-pas-reveler.md) | Faits à ne pas révéler ni canoniser, avec source et tour. |
| [`SPOILER/SCENARIO.md`](SPOILER/SCENARIO.md) | Scénario complet : prémisse, arcs, distribution, lieux, thèmes, mystères ouverts et conseils de maîtrise. |
| [`SPOILER/poids-scenario.md`](SPOILER/poids-scenario.md) | Pondérations des questions de canon : candidats, déclencheurs et arcs de réponse. |
| [`SPOILER/chronologie-origine.md`](SPOILER/chronologie-origine.md) | Chronologie canon 3.0.0 de l'origine du Sujet 07. |
| [`SPOILER/chaine-preuves.md`](SPOILER/chaine-preuves.md) | Tableau des preuves et points de rupture de la chaîne BICS → BIRCS → IERSC → Consortium. |
| [`LORE.md`](LORE.md) | Définitions du monde en 2058, extension proposée 2058–2068 et raccord avec Earth-2569. |
| [`transcription-rp.md`](transcription-rp.md) | Transcription complète et nettoyée de la partie : 872 tours, du réveil du Sujet 07 au thé musical du 22 novembre 2058. |
| [`instructions-mj.md`](instructions-mj.md) | Consignes verbatim données au MJ : narration, conventions, corrections, aléatoire. |
| [`skill-mj/SKILL.md`](skill-mj/SKILL.md) | Skill opérationnel pour reprendre la campagne ou masteriser dans le même style. |
| [`skill-demarrage/SKILL.md`](skill-demarrage/SKILL.md) | Skill de démarrage : jouer le Sujet 07 depuis le début, protocole de messages (`(( ))`, `( )`, `(VOILE)`) et cadre sensible. |
| [`skill-sujet-07/SKILL.md`](skill-sujet-07/SKILL.md) | Dossier détaillé sur le Sujet 07 : identité, capacités, limites, relations, chronologie, lacunes du canon et pistes non canon pour les combler. |
| [`reprise/SKILL.md`](reprise/SKILL.md) | Skill de reprise : continuer la campagne en cours, avec les ajustements de conduite et de monde. |
| [`reprise/ETAT.md`](reprise/ETAT.md) | En-tête de reprise machine : date, tour, commit, sources vérifiées et statut. |
| [`reprise/etat-campagne.md`](reprise/etat-campagne.md) | État exact de la campagne au dernier tour joué : lieu, présents, objets, savoirs, fils ouverts. |
| [`reprise/derniers-tours.md`](reprise/derniers-tours.md) | Instantané des tours 871-872 pour reprendre après le thé musical sans recharger la transcription. |
| [`prompts-images.md`](prompts-images.md) | Demandes et prompts de génération d'images (Qwen 2.1, Wan 2.2), avec paramètres. |
| [`AMBIANCE.md`](AMBIANCE.md) | Images et musique facultatives : réglages, sources libres, formats de messages et banque de thèmes. |
| [`worldbuilding/`](worldbuilding/README.md) | Base de connaissances : [personnages](worldbuilding/personnages/README.md), lieux, artefacts, concepts. |
| [`assets/`](assets/README.md) | Images de la campagne, renommées et référencées dans la transcription. |

---

<div align="center">

![Vos parties](https://img.shields.io/badge/-VOS%20PARTIES-e85d75?style=for-the-badge)

</div>

## 💌 Vos parties m'intéressent

Vous avez joué avec ce protocole ? Vous avez une **transcription**, un **extrait**, un **compte rendu** ou une **partie complète** ? Cela m'aide énormément à améliorer les skills, les prompts, la résolution des actions et la tenue des arcs.

Le plus simple : ouvrir une issue sur le dépôt et y déposer votre retour, un lien ou un extrait.

→ [`Nehwon/sujet_07/issues`](https://github.com/Nehwon/sujet_07/issues)

Même un retour court est utile : ce qui a bien marché, ce qui a dérapé, où le MJ a esquivé, où le rythme a cassé.

---

## 🤝 Contribuer

Les **forks** et les **pull requests** sont bienvenus, en particulier :

- les ajouts au moteur (skills, prompts, résolution des actions, reprise, gestion du canon) ;
- les traductions et adaptations linguistiques ;
- les correctifs de continuité et les tests de reprise.

Ouvrez une PR sur [`Nehwon/sujet_07`](https://github.com/Nehwon/sujet_07), ou une issue pour discuter d'une idée avant de modifier le moteur. Les contributions doivent rester compatibles avec le canon du Sujet 07 et ne pas révéler les coulisses de `SPOILER/`.

---

## 📝 Notes

- Les tours sont numérotés et datés dans la transcription. Les interventions hors-jeu du joueur sont signalées.
- Les prompts d'image sont en anglais, tels que fournis par le MJ.
- Certaines images d'ambiance sont des vignettes de recherche web, pas des illustrations originales.
- `SPOILER/` est une barrière de bonne foi, pas un chiffrement : un joueur déterminé peut encore lire les coulisses. Ne l'ouvrez pas si vous voulez garder les surprises.
