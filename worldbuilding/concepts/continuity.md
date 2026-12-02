---
type: concept
statut: canon
tags: [protocole, continuite, transfert, promethee]
---

# CONTINUITY

> **Protocole de transfert de continuité cognitive entre substrats.** Il définit ce qui est préservé — et ce qui est délibérément abandonné — lorsqu'une organisation cognitive passe d'une unité biologique à une autre.

## Définition

| Champ | Valeur |
|---|---|
| Catégorie | Protocole technique |
| Première mention | t. 162 (26/11/2058) |
| Statut | Confirmé, révision 4.2 |

## Ce qui est établi

- CONTINUITY est le protocole de transfert de continuité cognitive entre substrats (t. 162).
- Il est livré sous forme de paquet `CONTINUITY_PAYLOAD`, classé `PHASE IV / RESTRICTED`, révision 4.2, statut `PRESERVED` (t. 162).
- Le paquet contient au minimum `README.txt`, `continuity_manifest.json`, `state/`, `protocols/` et `logs/last_transition.log` (t. 162).
- Principes explicitement documentés :
  - préserver l'organisation cognitive active ;
  - conserver les structures sémantiques acquises ;
  - maintenir l'apprentissage adaptatif ;
  - ne pas reconstruire l'état d'origine ;
  - assurer la continuité à travers les substrats successifs (t. 162).
- La mémoire autobiographique n'est pas requise pour la continuité ; la mémoire sémantique et procédurale reste disponible ; les nouvelles mémoires épisodiques sont encodées normalement après le bootstrap (t. 162).
- La transition `CONTINUITY/07` applique ce protocole de BIO-NET-03 vers BIO-HOST-07 (t. 164).

## Mise à jour — canon 3.0.0

- La transition du 14/11/2058 est un **reset général** : la mémoire autobiographique est effacée, pas seulement mise de côté.
- Elle est suivie d'une **implantation massive** d'un corpus filtré et consolidé : connaissances, savoir-faire, langues, fragments de vies.
- Le **catalogue** du corpus est verrouillé : le sujet peut parler plusieurs langues sans savoir tout faire, ni retrouver une connaissance à volonté.
- Les **copies** sont produites par synchronisation et incrémentation ; elles sont dédupliquées et dorment tant que l'hôte envoie des synchronisations.
- Le compte `E.KALLISTRATOS` qui apparaît dans les logs est un **faux drapeau** : il utilise le nom de plume du journaliste Ilija Vuković. Le véritable opérateur reste inconnu. Voir [`e-kallistratos.md`](e-kallistratos.md).

## Ce qui est supposé

- L'absence de mémoire autobiographique chez le Sujet 07 n'est donc pas un accident : elle est **prévue par le protocole** (t. 162–164).
- CONTINUITY pourrait être appliqué à d'autres sujets que le Sujet 07, mais aucun autre transfert nominatif n'a encore été identifié.
- Le protocole suppose qu'une organisation cognitive peut survivre à un changement complet de substrat ; cette hypothèse n'est pas validée scientifiquement aux yeux des personnages.

## Implications

- Le Sujet 07 est un cas d'application réussi — ou du moins déclaré tel — de CONTINUITY.
- La question de son identité ne se réduit pas à « qui était-il avant » : le protocole a explicitement exclu de restaurer cette identité.
- Si le protocole est rejouable, il peut créer d'autres continuités, ou écraser celle du Sujet 07.

## Acteurs liés

| Personnage / groupe | Lien |
|---|---|
| [Sujet 07](../personnages/sujet-07.md) | Instance transférée par CONTINUITY/07 |
| [E. Kallistratos](e-kallistratos.md) | Alias d'opérateur ; faux drapeau utilisé pour la transition |
| [Étienne Marchal](../personnages/etienne-marchal.md) | A déchiffré et analysé le payload |
| [PROMÉTHÉE](promethee.md) | Programme porteur du protocole |
| [Substrat biologique](substrat-biologique.md) | Support d'accueil des continuités |

## Questions ouvertes

- Le protocole a-t-il déjà été utilisé avant le 14 novembre 2058 ?
- Que devient la continuité si le substrat cible est déconnecté ?
- Existe-t-il une version de CONTINUITY sans exclusion autobiographique ?

## Notes de canon

- Ne pas confondre le protocole CONTINUITY avec l'événement [Transition CONTINUITY/07](transition-continuity-07.md).
- Le paquet est aussi appelé `PROMETHEE_CONTINUITY` dans le manifeste.
- Le nom de plume `E. Kallistratos` appartient à [Ilija Vuković](../personnages/ilija-vukovic.md), journaliste et témoin infiltré ; il n'a pas opéré la transition.
- Références : t. 161–164, 257.
