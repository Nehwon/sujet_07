# AGENTS.md — Règles de la campagne Sujet 07

> Fichier d'instructions pour travailler sur la campagne de référence.
>
> **Campagne** : Sujet 07, Earth-2569, 2058
> **Racine** : `campagnes/sujet-07/`
> **Version de campagne** : voir [`manifeste.md`](manifeste.md)
> **Moteur** : voir [`../../moteur/`](../../moteur/)

---

## 1. Périmètre

Ce dossier contient la campagne de référence qui a servi à écrire le moteur :

| Élément | Rôle |
|---|---|
| [`LORE.md`](LORE.md) | Canon du monde et chronologie |
| [`SPOILER/`](SPOILER/) | Coulisses, scénario, poids et secrets |
| [`worldbuilding/`](worldbuilding/) | Fiches de personnages, lieux, concepts et artefacts |
| [`instructions-mj.md`](instructions-mj.md) | Consignes historiques du joueur, extraites de la transcription |
| [`module-mj.md`](module-mj.md) | Canon minimal chargé par le moteur |
| [`ambiance.md`](ambiance.md) | Réglages images et musique de la campagne |
| [`skill-sujet-07/`](skill-sujet-07/) | Fiche du personnage joueur |
| [`skill-demarrage/`](skill-demarrage/) | Ouverture concrète de la campagne |
| [`reprise/`](reprise/) | Surcharge de reprise de la campagne |
| [`relais/demarrer.md`](relais/demarrer.md) | Départ public de la campagne |
| [`sessions/`](sessions/) | Parties jouées, dont `campagne-001/` |

Les règles du dépôt, le versionnement et les commits sont dans
[`../../AGENTS.md`](../../AGENTS.md).

---

## 2. Ordre de vérification du canon

Pour toute nouvelle information, vérifier dans cet ordre :

1. [`SPOILER/CANON-MJ.md`](SPOILER/CANON-MJ.md) — source courte de vérité.
2. [`sessions/campagne-001/etat-campagne.md`](sessions/campagne-001/etat-campagne.md) — vérité au dernier tour joué.
3. [`sessions/campagne-001/derniers-tours.md`](sessions/campagne-001/derniers-tours.md) — instantané de reprise.
4. [`SPOILER/SCENARIO.md`](SPOILER/SCENARIO.md), [`SPOILER/poids-scenario.md`](SPOILER/poids-scenario.md), [`SPOILER/ne-pas-reveler.md`](SPOILER/ne-pas-reveler.md).
5. [`LORE.md`](LORE.md) et les fiches de [`worldbuilding/`](worldbuilding/).
6. [`sessions/campagne-001/transcription-rp.md`](sessions/campagne-001/transcription-rp.md) — source historique.

En cas de divergence, `CANON-MJ.md` prime sur les fiches détaillées. Si la
source courte ne tranche pas, s'arrêter et demander hors-jeu.

---

## 3. Cohérence narrative

- Ne pas inventer un fait présenté comme établi. Distinguer explicitement
  « canon », « proposition » et « piste ouverte ».
- Ne pas modifier rétroactivement
  [`sessions/campagne-001/transcription-rp.md`](sessions/campagne-001/transcription-rp.md) :
  c'est une source, pas un brouillon.
- Toute réécriture du canon est un changement **MAJEUR** et doit être validée.
- Ne pas révéler les secrets du dossier 07, de PROMÉTHÉE ou de Sixt dans les
  documents destinés au joueur ; ces informations restent dans les fichiers de
  maîtrise.
- Les noms propres, lieux, dates et chiffres du canon ne se traduisent pas.
- Les interventions hors-jeu du joueur sont signalées `(( ... ))` ; le MJ ne
  les met pas en scène.

---

## 4. Mécaniques Earth-2569

- Respecter les mécaniques Earth-2569 et la résolution probabiliste 0–1 décrite
  dans [`../../moteur/skill-mj/SKILL.md`](../../moteur/skill-mj/SKILL.md).
- Ne pas réintroduire de d20 ni de système de dés incompatible.
- Une action incertaine annonce compétence, difficulté, poids de réussite, puis
  résout.
- Les questions de canon utilisent les candidats, poids et déclencheurs de
  [`SPOILER/poids-scenario.md`](SPOILER/poids-scenario.md).
- Ne pas résoudre un fil ouvert sans indice joué ; toute révélation doit ouvrir
  une question.

---

## 5. Fichiers core de la campagne

| Fichier | Rôle | Fréquence de mise à jour |
|---|---|---|
| [`SPOILER/README.md`](SPOILER/README.md) | Avertissement et consignes sur les coulisses | À chaque changement de contenu ou de règle |
| [`SPOILER/CANON-MJ.md`](SPOILER/CANON-MJ.md) | Source courte de vérité pour le MJ | À chaque changement de canon ou de rôle |
| [`SPOILER/ne-pas-reveler.md`](SPOILER/ne-pas-reveler.md) | Faits à ne pas révéler ni canoniser | Après chaque session, si un fait nouveau est verrouillé |
| [`SPOILER/SCENARIO.md`](SPOILER/SCENARIO.md) | Scénario de référence | À chaque décision narrative structurante |
| [`SPOILER/poids-scenario.md`](SPOILER/poids-scenario.md) | Pondérations secrètes des questions de canon | À chaque nouvelle question ou pondération |
| [`SPOILER/chronologie-origine.md`](SPOILER/chronologie-origine.md) | Chronologie canon 3.0.0 de l'origine | À chaque précision sur la chaîne BICS/BIRCS/IERSC |
| [`SPOILER/chaine-preuves.md`](SPOILER/chaine-preuves.md) | Tableau des preuves et points de rupture | À chaque nouvelle preuve ou indice |
| [`SPOILER/registre-noms.md`](SPOILER/registre-noms.md) | Registre onomastique | À chaque nouveau PNJ ou renommage |
| [`LORE.md`](LORE.md) | Canon du monde et chronologie | À chaque ajout ou correction de lore |
| [`ambiance.md`](ambiance.md) | Réglages images et musique de la campagne | À chaque évolution des réglages |
| [`module-mj.md`](module-mj.md) | Canon minimal chargé par le moteur | À chaque changement de canon minimal |
| [`sessions/campagne-001/ETAT.md`](sessions/campagne-001/ETAT.md) | En-tête de reprise machine | Après chaque session de jeu |
| [`sessions/campagne-001/etat-campagne.md`](sessions/campagne-001/etat-campagne.md) | Vérité au dernier tour joué | Après chaque session de jeu |
| [`sessions/campagne-001/derniers-tours.md`](sessions/campagne-001/derniers-tours.md) | Instantané des derniers tours | Après chaque session de jeu |

Toute modification d'un fichier core de campagne doit être **présentée et
validée** avant commit, comme pour les fichiers core du dépôt.

---

## 6. Git et validation

- Les commits suivent Conventional Commits avec le scope `sujet-07`.
- Un commit = un changement cohérent.
- Ne pas committer ni pousser un fichier core sans validation humaine explicite.
- Ne pas réécrire l'historique (pas de `rebase`, `amend` ou `push --force`) sans
  demande explicite.
- Les nouveaux binaires de plus de 5 Mo doivent être signalés avant ajout.

---

## 7. Après une session de jeu

1. Mettre à jour
   [`sessions/campagne-001/etat-campagne.md`](sessions/campagne-001/etat-campagne.md)
   avant toute autre documentation.
2. Mettre à jour
   [`sessions/campagne-001/ETAT.md`](sessions/campagne-001/ETAT.md) :
   date, dernier tour, statut, lieu, dernière action, prochaine pression.
3. Mettre à jour
   [`sessions/campagne-001/derniers-tours.md`](sessions/campagne-001/derniers-tours.md)
   avec les deux derniers tours et le point de reprise.
4. Mettre à jour [`SPOILER/CANON-MJ.md`](SPOILER/CANON-MJ.md) si un fait de canon
   a changé.
5. Vérifier [`SPOILER/ne-pas-reveler.md`](SPOILER/ne-pas-reveler.md) si un fait
   nouveau doit rester secret.
6. Ajouter une entrée dans `CHANGELOG.md` si le changement est significatif.

---

## 8. Checklist campagne

- [ ] Le changement respecte le canon et les sources vérifiées.
- [ ] Les liens relatifs fonctionnent.
- [ ] Les secrets restent dans `SPOILER/`.
- [ ] La transcription n'a pas été modifiée rétroactivement.
- [ ] L'état de campagne est à jour si une session a été jouée.
- [ ] Aucun secret ni donnée personnelle n'a été ajouté.
