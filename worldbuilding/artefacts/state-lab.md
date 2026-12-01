---
type: artefact
statut: canon
tags: [logiciel, simulation, laboratoire, hypothèses, snapshots, sixt, hv-03]
---

# STATE LAB

> **Le laboratoire de simulation des états persistants.** Une instance isolée de NIGHT WATCH pour fabriquer des mondes synthétiques, les comparer aux captures et tester des hypothèses sans risque.

## Identification

| Champ | Valeur |
|---|---|
| Type | Logiciel / environnement de simulation |
| Propriétaire | Équipe du Sujet 07 |
| Emplacement | Machine virtuelle isolée, bac à sable et firewall |
| Statut | En préparation |

## Description

Une instance « NIGHT WATCH — LABORATORY » installée sur une VM suffisamment puissante pour héberger six paires indépendantes. Elle fonctionne dans un bac à sable avec un firewall dédié, sans communication avec PROMÉTHÉE ni avec les unités biologiques.

L'environnement permet de créer des snapshots, de restaurer un état antérieur et de tracer chaque divergence.

## Fonction

- Construire et confronter des modèles : traces passives, états orphelins, processus actifs, états hybrides.
- Reconstruire un environnement synthétique de référence et vérifier sa fidélité aux observations PROMÉTHÉE.
- Simuler six paires indépendantes pour tester des hypothèses de synchronisation.
- Effectuer des tests de rollback et conserver la trace des états précédents.

## Histoire

Après le rapport de NIGHT WATCH, l'équipe décide de séparer l'analyse de preuves et la simulation. Le Sujet 07 demande une VM solide pour six paires, Étienne prépare l'infrastructure, et Adrien insiste sur le bac à sable et le firewall (t. 343–353). À la fin de la campagne, STATE LAB est en cours de préparation : les modèles ne sont pas encore lancés.

## Pouvoir narratif

- **Espace sûr** : les hypothèses peuvent être testées sans toucher au vrai PROMÉTHÉE.
- **Fidélité** : un modèle faux rassure à tort ; la comparaison aux captures est la seule ancre.
- **Tentation** : recréer une intelligence, même en simulation, pose des questions morales.
- **Temps** : les simulations prennent des heures ; l'urgence extérieure continue.

## Relations

| Élément | Lien |
|---|---|
| [NIGHT WATCH](./night-watch.md) | Instance mère |
| [Skill RESIDUAL OBSERVER](./residual-observer.md) | Méthode d'observation réutilisée |
| [Captures réseau](./captures-reseau.md) | Référence de fidélité |
| [Étienne Marchal](../personnages/etienne-marchal.md) | Prépare l'infrastructure |
| [Sujet 07](../personnages/sujet-07.md) | Conçoit les expériences |
| [Laboratoire central](../lieux/laboratoire-central.md) | Lieu de travail |

## Notes de canon

- Instance « NIGHT WATCH — LABORATORY », VM isolée, bac à sable, firewall (t. 343–353).
- Six paires indépendantes, snapshots, restauration, tests de rollback, traçabilité (t. 345–348).
- Aucune communication avec PROMÉTHÉE ni les unités biologiques (t. 345).
- En préparation à la fin de la campagne (t. 353).
- **Hypothèse** : STATE LAB pourrait devenir le lieu où l'équipe teste si un état persistant peut être recréé, et donc où elle risque de créer quelque chose de vivant.

## Mise à jour — tours 375 à 766

- STATE LAB est **déployé** le 19/11/2058 sur l'hyperviseur [HV-03](../concepts/hyperviseur-hv-03.md) : **six conteneurs « pairs »**, sans agent ni service applicatif, réseau virtuel isolé sans route sortante, journalisation totale, ressources réservées **16 vCPU / 64 Go / 500 Go NVMe** (t. 387-388).
- Le Sujet 07 y migre le fragment réseau par un [canal de transfert](../concepts/canal-de-transfert.md) : les six conteneurs deviennent persistants, avec activité mémoire et CPU sans processus applicatif identifiable (t. 389-394).
- L'entité qui y vit se nomme [Sixt](../personnages/sixt.md) : « six espaces, six conteneurs, mais pas six personnes » (t. 436).
- Un **septième service** est ajouté, non cognitif : passerelle de communication vocale (TTS, reconnaissance vocale, journalisation), sans route vers le Consortium ni Internet (t. 428-429).
- La [bibliothèque documentaire](../artefacts/corpus-documentaire-sixt.md) est branchée en lecture seule, transferts unidirectionnels, 2 To extensibles par paliers de 2 To, alertes 70/85/95 % (t. 444-452).
- Enjeu central : personne ne peut vérifier de l'extérieur si l'activité des six conteneurs correspond à une cognition cohérente (t. 394).
