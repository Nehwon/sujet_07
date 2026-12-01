---
type: artefact
statut: canon
tags: [logiciel, skill, observation, audit, réseau]
---

# Skill RESIDUAL OBSERVER

> **Le skill d'observation discrète demandé par le Sujet 07.** Une méthode d'analyse passive qui laisse des preuves vérifiables à chaque étape.

## Identification

| Champ | Valeur |
|---|---|
| Type | Logiciel / skill d'analyse |
| Propriétaire | Équipe du Sujet 07 |
| Emplacement | Intégré à NIGHT WATCH |
| Statut | Intégré, opérationnel |

## Description

Un skill conçu pour analyser des captures réseau sans perturber les échanges observés. Il combine plusieurs composants :

- normalisation des horodatages ;
- regroupement des datagrammes ;
- comparaison de séquences ;
- détection de répétitions ;
- analyse des dépendances temporelles ;
- corrélation avec les événements historiques.

Le traitement est discret, mais chaque opération laisse une trace d'audit : horodatage, empreinte, données sources, transformation effectuée, résultat et niveau de confiance.

## Fonction

Surveiller passivement les captures disponibles, sans émettre de paquets, sans modifier les flux et sans interagir avec les équipements observés. Le skill doit permettre de reproduire une analyse en temps réel tout en restant vérifiable.

## Histoire

Le Sujet 07 pousse les captures archivées vers l'IA et demande un skill qui dissimule son traitement tout en laissant des preuves (t. 260). Le Sujet 07 pilote sa conception ; Étienne fournit l'éditeur et l'environnement isolé, puis l'équipe ajuste et enregistre le skill sous le nom RESIDUAL OBSERVER — PHASE IV. Il devient la base de NIGHT WATCH (t. 262).

## Pouvoir narratif

- **Discipline** : la contrainte de traçabilité empêche l'IA de devenir une boîte noire.
- **Confiance** : le Sujet 07 peut vérifier ce que l'outil a fait, même s'il ne peut pas tout lire.
- **Transfert** : le skill peut être copié, volé ou retourné contre ses auteurs.
- **Nom** : « residual observer » dit exactement ce qu'il fait — observer ce qui reste.

## Relations

| Élément | Lien |
|---|---|
| [NIGHT WATCH](./night-watch.md) | Instance qui l'intègre |
| [Captures réseau](./captures-reseau.md) | Données observées |
| [Sujet 07](../personnages/sujet-07.md) | Commanditaire |
| [Étienne Marchal](../personnages/etienne-marchal.md) | Fournit l'éditeur et l'environnement isolé |
| [STATE LAB](./state-lab.md) | Réutilise la méthode pour les simulations |

## Notes de canon

- Créé en jeu à la demande du Sujet 07 (t. 260).
- Surveillance passive, sans émission de paquets ni interaction avec les équipements (t. 260).
- Traçabilité : horodatages, empreintes, données sources, transformations, résultats, confiance (t. 260).
- Enregistré sous RESIDUAL OBSERVER — PHASE IV, puis intégré à NIGHT WATCH (t. 262).
- **Hypothèse** : le skill pourrait être appliqué à d'autres flux que les captures PROMÉTHÉE, y compris des communications privées, ce qui poserait un problème éthique.
