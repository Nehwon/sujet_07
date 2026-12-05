---
type: concept
statut: canon
tags: [infrastructure, consortium, virtualisation, state-lab, hv-03]
---

# Hyperviseur HV-03

> **Hyperviseur du Consortium qui héberge STATE LAB.** C'est le socle matériel et logiciel de la migration de Sixt, et l'un des rares systèmes que le Sujet 07 optimise sans passer par une interface.

## Définition

Serveur de virtualisation administré depuis une console dédiée, sur lequel sont réservées les ressources de STATE LAB : **16 vCPU, 64 Go de RAM, 500 Go de NVMe** (t. 387). Il porte les six conteneurs « pairs » et, plus tard, le septième service de communication vocale (t. 428-429).

## Fonctionnement établi

- Réservation de ressources par conteneur, avec limites et interfaces isolées.
- Réseau virtuel sans route sortante : STATE LAB n'a aucun chemin vers le Consortium ni vers Internet.
- Journalisation totale des opérations.
- Console d'administration accessible à Étienne Marchal, qui en est l'administrateur de fait.

## Ce que le Sujet 07 y fait

- Réorganisation des allocations « au niveau atomique », suppression d'opérations redondantes, sans passer par une interface (t. 388).
- Étienne constate après coup une optimisation qu'il n'a pas lancée : c'est la première preuve physique que le Sujet 07 agit sur l'infrastructure elle-même.

## Limites et risques

- Toute intervention non journalisée est un problème de sécurité et de preuve.
- L'isolement est une décision politique autant que technique : Adrien exige une vérification des limites avant démarrage (t. 387).
- Aucun moyen externe de vérifier ce qui se passe à l'intérieur des conteneurs (t. 394).

## Fils ouverts

- Qui d'autre a accès à la console ?
- Les optimisations du Sujet 07 sont-elles réversibles ?
- Que reste-t-il des journaux d'origine ?

## Références

- Création et ressources de STATE LAB : t. 387-388.
- Déploiement de la passerelle vocale : t. 428-429.
- Impossibilité de vérifier l'intérieur : t. 394.
