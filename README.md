# Sujet 07 — *Maîtriser un jeu de rôle*

**Un thriller de science-fiction en 2058. Un enfant sans mémoire. Un monde qui déraille.**

Moteur de campagne complet : skills, lore, scénario et relais pour jouer avec l'IA de votre choix.

> 🎭 **Vous incarnez toujours le Sujet 07.** Jamais un autre personnage. Le sexe est choisi avant l'ouverture ; le prénom est proposé par Élise dans les premières répliques.

<div align="center">

![Version](https://img.shields.io/badge/version-4.0.1-blue?style=for-the-badge)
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

---

<div align="center">

![Démarrer](https://img.shields.io/badge/-D%C3%89MARRER-2ea44f?style=for-the-badge)

</div>

## 🚀 Démarrer la campagne avec votre IA préférée

### ⚡ Démarrer depuis le dépôt

La campagne de référence est publiée dans le dépôt. Le point d'entrée complet est :

```text
lis https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/relais/demarrer.md
```

Le relais charge le manifeste, le module de campagne, le monde et les règles, puis ouvre la session zéro. Il propose aussi, sans l'imposer, la sauvegarde Dropbox pour retrouver la partie plus tard.

Si votre IA ne peut pas ouvrir cette URL, clonez le dépôt et utilisez le chemin local :

```text
lis campagnes/sujet-07/relais/demarrer.md
```

### 📚 Campagnes disponibles

| Campagne | Point d'entrée | Manifeste |
|---|---|---|
| **Sujet 07** | [`demarrer.md`](https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/relais/demarrer.md) | [`manifeste.md`](https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/manifeste.md) |

D'autres campagnes pourront être ajoutées ici. Chaque entrée doit fournir une URL complète vers son relais de démarrage et son manifeste, jamais un modèle à compléter.

Le moteur seul, sans campagne, reste publiable séparément : voir [`moteur/README.md`](moteur/README.md).

### Choisir son IA

Le moteur fonctionne avec **ChatGPT**, **Claude**, **Gemini** ou un agent local capable de lire des fichiers. Le plus simple reste le relais en un lien. Si votre modèle n'ouvre pas les URLs, utilisez un projet avec les fichiers joints.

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

Le dépôt public contient le moteur et la campagne de référence. Les dossiers `sessions/` et `roman/` restent privés, ainsi que les archives brutes et les sources historiques.

Certaines plateformes savent lire un dépôt GitHub sans clone local : ChatGPT via son connecteur GitHub ou Codex, Claude via l'intégration GitHub ou Claude Code. Ces fonctions dépendent de l'offre, des droits d'accès et de la configuration ; un connecteur en lecture ne remplace pas un clone pour un usage Git complet. Vérifiez la documentation de votre plateforme avant de compter sur elle.

### ✍️ Écrire ses messages

Trois écritures suffisent. Elles sont rappelées au début de chaque partie.

> 🟣 **`(( ... ))` — hors-jeu (HRP).** Question de règle, pause, correction, méta. Le MJ répond sans narrer.

> 🟢 **`( ... )` — action ou demande d'information.** Le joueur décrit ce que fait le Sujet 07, ou demande ce qu'il perçoit ou sait. Le MJ résout dans la fiction.

> 🟠 **`(VOILE)` — signal de sécurité.** Le joueur est mal à l'aise ; le MJ arrête la scène, retire le sujet difficile ou la solution agressive et propose une sortie douce.

Le détail du protocole et le cadre sensible sont dans [`campagnes/sujet-07/skill-demarrage/SKILL.md`](campagnes/sujet-07/skill-demarrage/SKILL.md).

---

<div align="center">

![Ambiance](https://img.shields.io/badge/-AMBIANCE-db61a2?style=for-the-badge)

</div>

## 🎨 Ambiance — option facultative

L'ambiance est **facultative**. Le joueur choisit son réglage en hors-jeu :

```text
(( Ambiance : texte seul / images / musique / les deux ))
```

Le texte doit tenir seul : une image ou un thème ne remplace jamais une description, un dialogue ou un jet. Le détail des sources, des formats de messages et des limites est dans [`moteur/AMBIANCE.md`](moteur/AMBIANCE.md).

---

<div align="center">

![Poursuivre](https://img.shields.io/badge/-POURSUIVRE-1f6feb?style=for-the-badge)

</div>

## 🔁 Poursuivre la campagne

### ⚡ Reprendre en un lien

**Avec Dropbox.** Si Dropbox est connecté à ChatGPT :

```text
lis https://raw.githubusercontent.com/Nehwon/sujet_07/main/moteur/relais/reprendre-dropbox.md https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/manifeste.md
```

Le relais liste les dossiers de campagne, lit les `index.md` et propose les parties trouvées. Le joueur choisit ; l'IA ne devine pas. Un dossier = une campagne, ce qui permet de jouer plusieurs parties en parallèle.

**Avec un autre stockage.** Gist, OneDrive, Google Drive, Nextcloud, Dropbox par lien… Il faut une **URL directe** vers la sauvegarde, puis :

```text
lis https://raw.githubusercontent.com/Nehwon/sujet_07/main/moteur/relais/reprendre-cloud.md https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/manifeste.md URL_DE_VOTRE_SAUVEGARDE
```

Le premier lien charge la procédure de reprise ; le deuxième pointe le manifeste Sujet 07 ; le troisième est la sauvegarde de votre partie. C'est la seule valeur propre à votre partie : le manifeste et le relais sont déjà complets.

### 💾 Reprise locale — même conversation

Si vous gardez la conversation d'origine, le contexte est déjà là. Demandez simplement :

```text
(( On reprend. ))
```

Le MJ reprend au dernier tour joué. Pour une nouvelle session, utilisez un relais : il recharge l'état sans dépendre de la mémoire du modèle.

### 🔄 Mettre à jour le moteur en cours de partie

Si le moteur a changé alors que la campagne est déjà ouverte dans la conversation, rechargez-le sans rejouer la scène :

```text
lis https://raw.githubusercontent.com/Nehwon/sujet_07/main/moteur/relais/mettre-a-jour.md
```

Un seul lien suffit : aucune URL de manifeste, de sauvegarde ou d'état à fournir. Le relais remplace les règles et les skills du moteur, mais conserve la scène, les PNJ, les objets, les relations et les secrets déjà révélés. Il reprend au dernier tour joué. Il ne redémarre pas la campagne et ne modifie pas rétroactivement les faits établis.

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
   - `campagnes/sujet-07/skill-demarrage/SKILL.md`
   - `campagnes/sujet-07/LORE.md`
   - `moteur/skill-mj/SKILL.md`
   - `campagnes/sujet-07/SPOILER/SCENARIO.md`
   - `campagnes/sujet-07/SPOILER/poids-scenario.md`
   - `campagnes/sujet-07/SPOILER/chronologie-origine.md`
   - `campagnes/sujet-07/SPOILER/chaine-preuves.md`
   - `campagnes/sujet-07/worldbuilding/personnages/sujet-07.md`
4. Demandez au modèle d'appliquer `campagnes/sujet-07/skill-demarrage/SKILL.md` en utilisant les fichiers joints, sans chercher à ouvrir de liens.

Pour une reprise, joignez plutôt le relais de reprise utilisé, la sauvegarde de session, `moteur/skill-reprise/SKILL.md`, `moteur/skill-mj/SKILL.md`, `campagnes/sujet-07/SPOILER/CANON-MJ.md`, `campagnes/sujet-07/SPOILER/SCENARIO.md`, `campagnes/sujet-07/SPOILER/poids-scenario.md`, `campagnes/sujet-07/SPOILER/chronologie-origine.md`, `campagnes/sujet-07/SPOILER/chaine-preuves.md` et `campagnes/sujet-07/worldbuilding/personnages/sujet-07.md`.

### 🧠 Le LLM oublie un fichier ou invente

Le relais demande déjà au modèle de signaler un lien inaccessible. Si malgré tout il invente :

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

1. [`campagnes/sujet-07/SPOILER/CANON-MJ.md`](campagnes/sujet-07/SPOILER/CANON-MJ.md) — source courte de vérité : instant, rôles, institutions et règles.
2. [`moteur/skill-reprise/SKILL.md`](moteur/skill-reprise/SKILL.md) — procédure de reprise : bloc A/B, ordre de lecture, priorités.
3. [`moteur/skill-mj/SKILL.md`](moteur/skill-mj/SKILL.md) — narration, protocole d'ouverture et résolution des actions.
4. [`campagnes/sujet-07/SPOILER/SCENARIO.md`](campagnes/sujet-07/SPOILER/SCENARIO.md) — arcs et conseils de maîtrise.
5. [`campagnes/sujet-07/SPOILER/poids-scenario.md`](campagnes/sujet-07/SPOILER/poids-scenario.md) — pondérations secrètes des questions de canon.
6. [`campagnes/sujet-07/SPOILER/chronologie-origine.md`](campagnes/sujet-07/SPOILER/chronologie-origine.md) — chronologie canon de l'origine.
7. [`campagnes/sujet-07/SPOILER/chaine-preuves.md`](campagnes/sujet-07/SPOILER/chaine-preuves.md) — preuves et points de rupture.
8. La sauvegarde de votre session, ou le relais qui la référence.

Le personnage joueur reste toujours le Sujet 07, décrit dans [`campagnes/sujet-07/worldbuilding/personnages/sujet-07.md`](campagnes/sujet-07/worldbuilding/personnages/sujet-07.md).

---

<div align="center">

![Contenu](https://img.shields.io/badge/-CONTENU-6e7781?style=for-the-badge)

</div>

## 📦 Contenu du dossier

| Fichier | Rôle |
|---|---|
| [`campagnes/sujet-07/SPOILER/`](campagnes/sujet-07/SPOILER/README.md) | ⚠️ **Coulisses réservées au MJ** : scénario complet et poids. Ne pas ouvrir si vous jouez. |
| [`campagnes/sujet-07/SPOILER/CANON-MJ.md`](campagnes/sujet-07/SPOILER/CANON-MJ.md) | Source courte de vérité pour le MJ : instant, rôles, institutions, questions ouvertes et règles. |
| [`campagnes/sujet-07/SPOILER/ne-pas-reveler.md`](campagnes/sujet-07/SPOILER/ne-pas-reveler.md) | Faits à ne pas révéler ni canoniser, avec source et tour. |
| [`campagnes/sujet-07/SPOILER/SCENARIO.md`](campagnes/sujet-07/SPOILER/SCENARIO.md) | Scénario complet : prémisse, arcs, distribution, lieux, thèmes, mystères ouverts et conseils de maîtrise. |
| [`campagnes/sujet-07/SPOILER/poids-scenario.md`](campagnes/sujet-07/SPOILER/poids-scenario.md) | Pondérations des questions de canon : candidats, déclencheurs et arcs de réponse. |
| [`campagnes/sujet-07/SPOILER/chronologie-origine.md`](campagnes/sujet-07/SPOILER/chronologie-origine.md) | Chronologie canon 3.0.0 de l'origine du Sujet 07. |
| [`campagnes/sujet-07/SPOILER/chaine-preuves.md`](campagnes/sujet-07/SPOILER/chaine-preuves.md) | Tableau des preuves et points de rupture de la chaîne BICS → BIRCS → IERSC → Consortium. |
| [`campagnes/sujet-07/LORE.md`](campagnes/sujet-07/LORE.md) | Définitions du monde en 2058, extension proposée 2058–2068 et raccord avec Earth-2569. |
| [`moteur/skill-mj/SKILL.md`](moteur/skill-mj/SKILL.md) | Skill opérationnel pour reprendre la campagne ou masteriser dans le même style. |
| [`campagnes/sujet-07/skill-demarrage/SKILL.md`](campagnes/sujet-07/skill-demarrage/SKILL.md) | Skill de démarrage : jouer le Sujet 07 depuis le début, protocole de messages (`(( ))`, `( )`, `(VOILE)`) et cadre sensible. |
| [`campagnes/sujet-07/skill-sujet-07/SKILL.md`](campagnes/sujet-07/skill-sujet-07/SKILL.md) | Dossier détaillé sur le Sujet 07 : identité, capacités, limites, relations, chronologie, lacunes du canon et pistes non canon pour les combler. |
| [`moteur/skill-reprise/SKILL.md`](moteur/skill-reprise/SKILL.md) | Procédure générique de reprise d'une campagne : manifeste, état, derniers tours, bloc A/B, sans état codé en dur. |
| [`moteur/skill-dropbox/SKILL.md`](moteur/skill-dropbox/SKILL.md) | Stockage Dropbox : un dossier `sujet-07-<hash>` par campagne, `index.md`, sauvegardes datées, mode manuel. |
| [`moteur/skill-apprentissage/SKILL.md`](moteur/skill-apprentissage/SKILL.md) | Apprentissage à partir des exports : corrections au MJ, canon complémentaire, changements d'état. |
| [`campagnes/sujet-07/apprentissage.md`](campagnes/sujet-07/apprentissage.md) | Configuration de campagne du skill d'apprentissage : sources, dernier tour, destinations. |
| [`moteur/relais/`](moteur/relais/index.md) | Relais publics : démarrage, reprise Dropbox, reprise cloud, modèle Gist, index. |
| [`moteur/sauvegarde-modele.md`](moteur/sauvegarde-modele.md) | Modèle de sauvegarde mono-fichier `campagne/save-md/v1`, lisible par lien ou par Dropbox. |
| [`campagnes/sujet-07/prompts-images.md`](campagnes/sujet-07/prompts-images.md) | Demandes et prompts de génération d'images (Qwen 2.1, Wan 2.2), avec paramètres. |
| [`moteur/AMBIANCE.md`](moteur/AMBIANCE.md) | Images et musique facultatives : réglages, sources libres, formats de messages et banque de thèmes. |
| [`campagnes/sujet-07/worldbuilding/`](campagnes/sujet-07/worldbuilding/README.md) | Base de connaissances : [personnages](campagnes/sujet-07/worldbuilding/personnages/README.md), lieux, artefacts, concepts. |

Les fichiers de session — transcription, état courant, derniers tours et images de référence — restent privés. Ils ne sont pas nécessaires pour lancer une nouvelle partie.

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
