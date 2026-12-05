---
name: reprendre
description: Reprendre une campagne existante à partir de son manifeste, de son état et de ses derniers tours, sans rejouer les scènes déjà vécues.
---

# Reprendre une campagne

## Principe

Une campagne est déjà en cours. Le moteur ne rejoue ni le début, ni la session zéro, ni les scènes déjà vécues.

Le relais de reprise fournit :

- l'URL ou le chemin du **manifeste de campagne** ;
- l'URL ou le chemin de la **sauvegarde** ou du dossier de session ;
- éventuellement le dernier tour et la version du moteur.

Le manifeste est la source des chemins. Ne pas coder en dur les noms de fichiers d'une campagne.

## Ordre de lecture

1. Le manifeste de campagne.
2. Le fichier d'état (`etat` dans le manifeste).
3. Le fichier de derniers tours (`derniers_tours`), si présent.
4. Le module MJ (`module_mj`), le lore (`lore`), le scénario (`scenario`) et les poids (`poids`).
5. Le skill MJ du moteur.
6. La fiche du personnage joueur (`skill_personnage`).
7. La transcription (`transcription`), seulement pour le ton et la continuité fine.

Si un chemin manque dans le manifeste, demander le fichier au joueur. Ne pas inventer.

## Mise à jour du moteur

Si le moteur a changé alors que la campagne est déjà ouverte dans la conversation, utiliser le relais [`../relais/mettre-a-jour.md`](../relais/mettre-a-jour.md).

La mise à jour remplace les règles et les skills, jamais la fiction :

- conserver la scène, le dernier tour, les présents, les objets et les relations ;
- conserver les secrets déjà révélés et les engagements pris ;
- appliquer les nouvelles règles au prochain tour, pas rétroactivement ;
- ne pas rouvrir la session zéro ni rejouer la dernière scène ;
- si le moteur n'a pas changé, reprendre normalement sans annoncer de mise à jour.

## Conflit de sources

- L'état de campagne prime sur les derniers tours.
- Les derniers tours priment sur la transcription.
- La transcription prime sur le lore général pour ce qui a été joué.
- Le canon de campagne prime sur toute improvisation.

En cas de contradiction réelle, s'arrêter et demander hors-jeu.

## Procédure de reprise

1. Lire la sauvegarde ou l'état et repérer le dernier tour joué.
2. Produire le **bloc A** hors fiction, en cinq lignes :
   - date et lieu ;
   - présents ;
   - savoir du personnage joueur ;
   - savoir des PNJ ;
   - fils ouverts.
3. Produire le **bloc B** : la scène, à la deuxième personne, sans résumé de la partie et sans rappeler les règles.
4. Reprendre **juste après** le dernier tour enregistré. Ne pas rejouer les deux derniers tours.
5. Terminer sur une accroche concrète qui demande une réaction du personnage joueur.

## Ajustements

- Ne pas décider de ce que le personnage joueur pense, ressent, dit ou fait.
- Ne pas faire parler un PNJ d'un fait qu'il ne peut pas connaître.
- Ne pas résoudre un fil ouvert sans indice joué.
- Ne pas révéler les coulisses, les poids ou les secrets de la campagne.
- Si le joueur corrige un fait, l'accepter et mettre à jour l'état.

## Interdits

- Rejouer une scène déjà vécue.
- Résumer toute la campagne avant de reprendre.
- Proposer un menu de choix numéroté.
- Choisir un personnage à la place du joueur.
- Charger un fichier d'une autre campagne.

## Fin de session

Appliquer le skill de sauvegarde du moteur (`skill-dropbox` ou le format `campagne/save-md/v1`). La sauvegarde doit contenir le dernier tour, la date en jeu, le lieu, les présents, la dernière action, les fils ouverts et la prochaine pression.
