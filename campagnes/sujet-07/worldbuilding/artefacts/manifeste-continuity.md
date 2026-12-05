---
type: artefact
statut: canon
tags: [document, json, prométhée, transition, continuity]
---

# Manifeste continuity_manifest.json

> **Acte de naissance administratif du Sujet 07.** Le manifeste décrit la transition CONTINUITY/07 : une source perdue, un réceptacle BIO-HOST-07, et une mémoire autobiographique volontairement exclue.

## Identification

| Champ | Valeur |
|---|---|
| Type | Document / manifeste JSON |
| Propriétaire | Projet PROMÉTHÉE |
| Emplacement | Paquet `PROMETHEE_CONTINUITY`, copie isolée |
| Statut | Lu, intégrité vérifiée |

## Description

Un fichier JSON structuré, signé et versionné, appartenant au paquet `PROMETHEE_CONTINUITY`, révision 4.2, phase IV, séquence `CONTINUITY/07`. Il contient les champs de la transition, les capacités préservées ou perdues, l'architecture de synchronisation et les règles de récupération.

Champs principaux :

- Transition : `2058-11-14T03:17:06Z`.
- Source : `BIO-NET-03`, instance `AUTONOMOUS`, statut `LOST`, lieu `UNKNOWN`.
- Destination : `BIO-HOST-07`, instance `AUTONOMOUS`, statut `ACTIVE`, compatibilité `0.9987`.
- Mémoire : sémantique `PRESERVED`, procédurale `PRESERVED`, épisodique `PARTIAL`, autobiographique `EXCLUDED`.
- Adaptation : apprentissage adaptatif `true`, modèle de soi `RECONFIGURED`.
- Architecture : pas de contrôleur central, autonomie locale, synchronisation `ACCEPTED`, six paires, groupe `PROMETHEE/PHASE-IV`.
- Profil biologique : `GENOME`, `NEURAL`, protocole `PHASE-IV/07`, modification `INTEGRATED`.
- Récupération : aucune restauration d'origine, aucun rollback, identité précédente `NOT_RETAINED`.
- Autorisation : opérateur `E.KALLISTRATOS`, mode `EXTERNAL`, référence d'authentification `continuity-auth`.

## Fonction

Le manifeste autorise et décrit le transfert d'une organisation cognitive vers un substrat biologique. Il fixe ce qui est conservé, ce qui est effacé et ce qui ne pourra jamais être restauré.

## Histoire

Le fichier est découvert dans le paquet `PROMETHEE_CONTINUITY` lors de l'analyse des archives numériques (t. 164). Il est déchiffré et lu par l'équipe. Il relie directement le Sujet 07 à BIO-HOST-07 et explique son amnésie autobiographique : elle n'est pas un accident, elle est spécifiée.

## Pouvoir narratif

- **Identité** : le Sujet 07 apprend qu'il est la destination d'une transition, pas un enfant ordinaire.
- **Irréversibilité** : `NOT_RETAINED` et l'absence de rollback donnent au passé une valeur tragique.
- **Responsabilité** : l'opérateur E. Kallistratos devient un nom à retrouver.
- **Doute** : le manifeste décrit une procédure, pas son succès complet ; la source est `LOST`, pas « morte ».

## Relations

| Élément | Lien |
|---|---|
| [Sujet 07](../personnages/sujet-07.md) | Destination `BIO-HOST-07` |
| [Dossier BIO-HOST-07](./dossier-bio-host-07.md) | Dossier biologique correspondant |
| [PRM-AUTH-01](./prm-auth-01.md) | Référence d'authentification `continuity-auth` |
| [PRM-COM](./prm-com.md) | Dépôt de la phase IV |
| [Concepts : PROMÉTHÉE](../concepts/README.md) | Programme d'origine |
| [Concepts : CONTINUITY/07](../concepts/README.md) | Séquence de transition |

## Notes de canon

- Transition `2058-11-14T03:17:06Z` (t. 164).
- BIO-NET-03 `LOST` / `UNKNOWN` vers BIO-HOST-07 `ACTIVE`, compatibilité 0.9987 (t. 164).
- Autobiographique `EXCLUDED`, épisodique `PARTIAL`, sémantique et procédurale `PRESERVED` (t. 164).
- Six paires, groupe `PROMETHEE/PHASE-IV` (t. 164).
- Opérateur `E.KALLISTRATOS`, mode `EXTERNAL` (t. 164).
- Aucune restauration d'origine, aucun rollback, `previous_identity NOT_RETAINED` (t. 164).
- **Hypothèse** : « source LOST » peut signifier une déconnexion, une destruction ou une perte de trace ; le manifeste ne tranche pas.
