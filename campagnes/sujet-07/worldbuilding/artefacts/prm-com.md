---
type: artefact
statut: canon
tags: [dépôt-git, logiciel, protocole, prométhée, preuve]
---

# PRM-COM

> **Dépôt Git du protocole de communication de PROMÉTHÉE.** Une branche expérimentale cachée et trois objets non référencés y dorment depuis la transition.

## Identification

| Champ | Valeur |
|---|---|
| Type | Dépôt Git / logiciel |
| Propriétaire | Projet PROMÉTHÉE |
| Emplacement | Copie isolée des archives, hors réseau |
| Statut | Copie vérifiée, lecture seule |

## Description

L'un des trois dépôts archivés du projet, avec `PRM-COG` et `PRM-BIO`. Il contient le code du protocole de communication inter-agents, les schémas de messages, les tests et une branche expérimentale `phase4/continuity` qui n'apparaît pas dans les références visibles.

Trois objets Git ne sont référencés par aucune branche visible. Le dépôt contient notamment `src/auth/phrase_provider.rs`, responsable de la sélection d'une phrase à partir d'un datagramme.

## Fonction

- Décrire comment les agents PROMÉTHÉE se parlent.
- Fournir les règles d'authentification et de dérivation de phrase.
- Conserver l'historique des modifications, y compris celles qui devaient rester cachées.

## Histoire

Étienne Marchal récupère une copie des dépôts sur un poste isolé, sans accès Internet. Il vérifie l'intégrité de la copie, ouvre `PRM-COM`, consulte les branches, puis découvre `phase4/continuity` et les objets orphelins (t. 110, t. 126). L'analyse du code permet de comprendre que les trames répétitives contiennent des messages structurés et que le datagramme grec n'est pas du bruit.

## Pouvoir narratif

- **Clé de décodage** : sans PRM-COM, les captures restent opaques.
- **Preuve de dissimulation** : une branche cachée et des objets non référencés impliquent une intention.
- **Piège** : exécuter du code inconnu peut être dangereux, même hors ligne.
- **Chaîne de possession** : savoir qui a poussé quoi, et quand, peut désigner un opérateur.

## Relations

| Élément | Lien |
|---|---|
| [Étienne Marchal](../personnages/etienne-marchal.md) | Découvre et analyse le dépôt |
| [Captures réseau](./captures-reseau.md) | Les messages décodés proviennent des captures |
| [Manifeste continuity](./manifeste-continuity.md) | Même phase, même transition |
| [NIGHT WATCH](./night-watch.md) | Exploite les résultats du décodage |
| [Archives papier](../lieux/archives-papier.md) | Contexte documentaire du projet |

## Notes de canon

- Dépôts archivés : `PRM-COG`, `PRM-COM`, `PRM-BIO` (t. 110).
- Branche expérimentale cachée `phase4/continuity` (t. 110).
- Trois objets Git non référencés dans les branches visibles (t. 110, t. 126).
- Contient `src/auth/phrase_provider.rs` et le mécanisme de sélection de phrase (t. 164).
- **Hypothèse** : les objets orphelins pourraient contenir le manifeste de transition ou les identités des six paires BIO-HOST.
