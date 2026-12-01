---
type: artefact
statut: canon
tags: [données, réseau, captures, preuve, prométhée]
---

# Captures réseau

> **Matière première de l'enquête.** Des paquets apparemment banals, des séquences répétitives et un datagramme grec qui n'était pas du bruit.

## Identification

| Champ | Valeur |
|---|---|
| Type | Jeu de données / captures de trafic |
| Propriétaire | Établissement (copies de travail) |
| Emplacement | Postes isolés, hors réseau |
| Statut | Partielles, en cours d'analyse |

## Description

Des fichiers de capture réseau, des journaux et des métadonnées exportés depuis l'infrastructure de l'établissement et du consortium. Les captures contiennent du trafic ordinaire, des annonces de supervision, des broadcasts légitimes, mais aussi :

- des séquences répétitives à intervalles réguliers ;
- des paquets ordinaires encapsulant des données suspectes ;
- trois familles de séquences persistantes ;
- un datagramme dont le contenu ressemble à du grec ancien, d'abord pris pour du bruit.

Les captures sont incomplètes : tous les horodatages ne sont pas couverts et certaines métadonnées de transport manquent.

## Fonction

Elles servent de base à la détection des anomalies, à la reconstruction de la chronologie du 11 au 15 novembre 2058 et à l'alimentation de NIGHT WATCH. Elles permettent de distinguer ce qui relève du bruit, d'une trace passive, d'un état orphelin ou d'un processus actif.

## Histoire

Étienne Marchal fournit des copies de travail à l'équipe (t. 82). Le Sujet 07 et Étienne filtrent le bruit, conservent les horodatages et les identifiants de flux, puis repèrent les séquences répétitives (t. 82–92). Plus tard, le datagramme grec est identifié comme un message structuré, et non comme une anomalie de transport (t. 160–170).

Les captures originales restent intactes sur les systèmes sources ; les analyses travaillent sur des copies.

## Pouvoir narratif

- **Preuve fragile** : une capture peut être incomplète, altérée ou mal interprétée.
- **Message caché** : le datagramme grec est une invitation à décoder, pas une réponse.
- **Volume** : les données sont trop nombreuses pour être lues à la main ; elles justifient NIGHT WATCH.
- **Conflit** : demander plus de captures soulève des questions de confidentialité et d'accès.

## Relations

| Élément | Lien |
|---|---|
| [Étienne Marchal](../personnages/etienne-marchal.md) | Fournit et analyse les captures |
| [Sujet 07](../personnages/sujet-07.md) | Perçoit certains échanges directement |
| [NIGHT WATCH](./night-watch.md) | Outil d'analyse principal |
| [PRM-COM](./prm-com.md) | Fournit le protocole de décodage |
| [PRM-AUTH-01](./prm-auth-01.md) | Source de heartbeats et de sessions |
| [Monde extérieur](../lieux/monde-exterieur.md) | Les anomalies ne sont pas limitées au site |

## Notes de canon

- Captures brutes, journaux et métadonnées fournis par Étienne (t. 82).
- Séquences répétitives, paquets encapsulant des données, trois familles persistantes (t. 82–92, t. 160–170).
- Datagramme grec d'abord pris pour du bruit (t. 160–170).
- Captures incomplètes, horodatages partiels, métadonnées de transport manquantes (t. 316).
- **Hypothèse** : les trois familles pourraient correspondre aux traces passives, aux états orphelins et aux processus actifs décrits dans les documents de phase IV.
