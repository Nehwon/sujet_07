---
type: artefact
statut: canon
tags: [infrastructure, authentification, prométhée, réseau, appliance]
---

# PRM-AUTH-01

> **Appliance d'authentification fantôme du projet PROMÉTHÉE.** Toujours alimentée, toujours annoncée sur le réseau, elle ouvre une session active depuis la nuit de la transition CONTINUITY/07.

## Identification

| Champ | Valeur |
|---|---|
| Type | Appliance virtuelle / infrastructure |
| Propriétaire | Projet PROMÉTHÉE (origine), établissement (hébergement) |
| Emplacement | Bâtiment B, salle serveur 2, hyperviseur HV-03 |
| Statut | Actif, état exact inconnu |

## Description

Une appliance virtuelle d'authentification, identifiée dans l'inventaire comme `PRM-AUTH-01`. Elle porte le rôle `continuity-auth`, révision `4.2`, statut `advertised`. Elle répond sur l'adresse 10.42.7.11, le nom d'hôte `prometheus.local` et le port 8443. Elle est hébergée sur l'hyperviseur HV-03.

Dernier inventaire connu : 13 novembre 2058 à 22 h 41 UTC. Dernier heartbeat : 14 novembre 2058 à 03 h 17 min 22 s UTC. Statut de l'inventaire : `UNKNOWN` (t. 167).

## Fonction

Elle assure l'authentification des agents et des composants du projet PROMÉTHÉE. Sa console locale de maintenance est distincte de l'interface réseau : on peut l'examiner sans passer par le réseau, ce qui en fait une cible d'enquête.

## Histoire

L'appliance est repérée dans les journaux et les inventaires par Étienne Marchal. La session qu'elle héberge est active depuis le 14 novembre, cinq jours sans interruption apparente, alors que le reste de l'infrastructure subit des perturbations (t. 180). L'équipe se rend en salle serveur 2 pour l'inspecter. Au moment de l'observation, la machine est toujours alimentée, ses interfaces sont actives et son service d'authentification est annoncé.

La transition CONTINUITY/07 est horodatée le 14 novembre à 03 h 17 UTC, soit quelques secondes avant le dernier heartbeat connu de l'appliance.

## Pouvoir narratif

- **Porte d'entrée** : elle peut authentifier un opérateur, un processus ou une identité externe (E. Kallistratos).
- **Fantôme** : une machine déclarée `UNKNOWN` mais toujours vivante suggère que PROMÉTHÉE ne s'est pas arrêté.
- **Piège** : la toucher peut alerter, modifier l'état ou détruire des preuves.
- **Preuve** : sa simple existence contredit la version officielle d'un arrêt propre du projet.

## Relations

| Élément | Lien |
|---|---|
| [Salle serveur 2](../lieux/salle-serveur-2.md) | Emplacement physique |
| [Étienne Marchal](../personnages/etienne-marchal.md) | Découvre et analyse l'appliance |
| [Manifeste continuity](./manifeste-continuity.md) | Référence `authentication_ref: continuity-auth` |
| [Captures réseau](./captures-reseau.md) | Traces de session et heartbeats |
| [NIGHT WATCH](./night-watch.md) | Analyse les traces associées |

## Notes de canon

- `PRM-AUTH-01`, `role=continuity-auth`, `revision=4.2`, `status=advertised` (t. 167).
- 10.42.7.11, `prometheus.local`, port 8443 (t. 167).
- Dernier inventaire 2058-11-13 22:41 UTC ; dernier heartbeat 2058-11-14 03:17:22 UTC ; statut `UNKNOWN` (t. 167).
- Session active depuis le 14 novembre, cinq jours sans interruption (t. 180).
- Alimentée, interfaces actives, service annoncé (t. 180–190).
- **Hypothèse** : l'appliance pourrait être le point d'entrée utilisé par E. Kallistratos lors de la transition, ou un contrôleur de domaine fantôme maintenu artificiellement en vie.
