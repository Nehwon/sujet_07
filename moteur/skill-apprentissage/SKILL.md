---
name: apprendre
description: Analyser un export de session et mettre à jour le moteur ou la campagne à partir des corrections, règles et canons apparus en jeu, avec preuves et validation humaine.
---

# Apprendre d'une session

## Principe

Une session jouée contient trois choses différentes :

1. des **corrections au MJ** : une règle mal appliquée, une scène mal cadrée, une formulation à éviter ;
2. du **canon complémentaire** : un lieu, un PNJ, un objet, une date, une capacité ou un fait nouveau ;
3. de l'**état de campagne** : ce qui a changé pour le personnage, les PNJ, les relations et les fils ouverts.

Le skill ne confond pas ces trois niveaux. Il ne réécrit jamais la transcription. Il ne transforme pas une hypothèse en canon. Il ne modifie aucun fichier sans validation humaine.

## Entrées

- L'export brut de la session, ou la transcription nettoyée.
- Le dernier tour déjà traité.
- Le manifeste de campagne.
- Le moteur courant (`moteur/`).
- L'état de campagne et les derniers tours.

Si le dernier tour traité n'est pas connu, le demander. Ne pas rejouer ni réanalyser tout l'export par défaut.

## Procédure

### 1. Délimiter

Repérer le premier et le dernier tour nouveaux. Ignorer les blocs déjà traités.

### 2. Extraire

Pour chaque tour utile, relever :

| Catégorie | Signes |
|---|---|
| Correction au MJ | `(( ... ))`, « non », « tu te trompes », « ce n'est pas ce que j'ai dit », retcon explicite, règle rappelée. |
| Canon nouveau | Nom, lieu, date, objet, capacité, relation, événement, document, institution. |
| Mécanique | Résolution, difficulté, poids, protocole de table, format de message, sauvegarde. |
| État | Déplacement, blessure, promesse, rendez-vous, objet obtenu ou perdu, information révélée. |
| Question ouverte | Élément volontairement non tranché, à ne pas canoniser. |

Chaque entrée porte :

- le numéro de tour ;
- une citation courte et exacte ;
- la source ;
- la catégorie ;
- le fichier candidat.

### 3. Classer la destination

| Type de changement | Destination |
|---|---|
| Règle de maîtrise générique | `moteur/skill-mj/SKILL.md` ou un autre skill du moteur. |
| Protocole de table, sécurité, reprise, sauvegarde | Skill du moteur concerné. |
| Canon du monde | `lore` du manifeste. |
| Canon court de maîtrise | `module_mj` ou `scenario` du manifeste. |
| PNJ, lieu, artefact, concept | `worldbuilding` ou `personnages` du manifeste. |
| Scénario, poids, secrets | `scenario` et `poids` du manifeste. |
| État de campagne | `etat` et `derniers_tours` du manifeste. |
| Fait à ne pas révéler | `ne_pas_reveler` du manifeste, si présent. |

Une correction au MJ qui ne vaut que pour cette campagne ne doit pas entrer dans le moteur générique.

### 4. Produire le rapport

Écrire un rapport dans le dossier `sessions/<campagne>/apprentissage/` de la campagne :

```markdown
# Apprentissage — tours N à M

## Corrections au MJ

| Tour | Citation | Problème | Fichier | Proposition |
|---|---|---|---|---|

## Canon complémentaire

| Tour | Élément | Statut | Fichier | Proposition |
|---|---|---|---|---|

## Mécanique

| Tour | Règle | Portée | Fichier | Proposition |
|---|---|---|---|---|

## État de campagne

| Tour | Changement | Fichier | Proposition |
|---|---|---|---|

## Questions ouvertes

- ...

## Rien à faire

- ...
```

Statut obligatoire pour le canon : **Établi**, **Estimé** ou **Inconnu**. Ne jamais présenter une estimation comme un fait.

### 5. Faire valider

Présenter le rapport. Attendre une validation explicite, item par item ou globale.

Ne pas appliquer :

- une correction qui contredit le canon sans décision humaine ;
- un fait seulement supposé ;
- un secret dans le moteur générique ;
- une modification rétroactive de la transcription.

### 6. Appliquer

Pour chaque item validé :

1. modifier un seul fichier ou un seul groupe cohérent ;
2. garder la formulation du canon ;
3. ajouter la référence du tour ;
4. mettre à jour l'état de campagne si l'item change la fiction ;
5. vérifier les liens ;
6. mettre à jour `CHANGELOG.md` et `VERSION` si nécessaire.

### 7. Clore

Indiquer :

- tours traités ;
- items appliqués ;
- items refusés ou reportés ;
- fichiers modifiés ;
- prochain tour à traiter.

## Garde-fous

- Ne pas inventer un fait pour combler un export incomplet.
- Ne pas confondre une correction de table avec un événement de fiction.
- Ne pas mettre un nom, un lieu ou un secret de campagne dans `moteur/`.
- Ne pas réécrire la transcription.
- Ne pas appliquer une règle rétroactivement : elle vaut pour les prochains tours.
- Ne pas créer de canon à partir d'une plaisanterie, d'une hypothèse ou d'une question du joueur.
- Si une correction contredit un fichier de campagne, s'arrêter et demander.

## Sortie courte

À la fin, produire :

```text
Bilan d'apprentissage
- Tours traités : N-M
- Corrections appliquées : ...
- Canon ajouté : ...
- État mis à jour : ...
- Points à valider : ...
- Prochain tour : M+1
```
