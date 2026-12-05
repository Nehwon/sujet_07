---
type: concept
statut: canon
tags: [phenomene, reseau, messages, promethee]
---

# Bruit réseau porteur de messages

> **Des séquences qui ressemblent à du bruit mais encodent des informations.** Le code de PRM-COM sélectionne une phrase à partir d'un datagramme répété ; le chemin `CONTINUITY/07` y apparaît.

## Définition

| Champ | Valeur |
|---|---|
| Catégorie | Phénomène réseau |
| Première mention | t. 160 (26/11/2058) |
| Statut | Hypothèse forte |

## Ce qui est établi

- Les captures réseau contiennent des séquences répétitives à intervalles réguliers, des paquets ordinaires encapsulant des données suspectes et trois familles de séquences persistantes (t. 160–170).
- Un datagramme d'apparence grecque, d'abord pris pour du bruit, s'est révélé porteur d'information ; il est identique dans les dix cycles et dans les captures historiques, seule sa position varie (t. 160–170).
- Le code `src/auth/phrase_provider.rs` du dépôt `PRM-COM` sélectionne une phrase à partir de la séquence brute, avec `preserve_unicode_order` (t. 166).
- Le sélecteur `SEQUENCE_SELECTOR` référence le chemin `CONTINUITY/07` et une origine `FORBIDDEN` (t. 166).
- L'analyse de NIGHT WATCH confirme des récurrences et des corrélations temporelles inexpliquées, sans activité persistante confirmée (t. 316).

## Ce qui est supposé

- Le bruit pourrait être un **canal de commande ou de synchronisation** utilisé par PROMÉTHÉE ou par des états persistants.
- Les messages pourraient être adressés à des unités précises, ou diffusés à l'ensemble du réseau.
- Le terme « FORBIDDEN » suggère que ce canal était connu et interdit, ou qu'il devait rester caché.

## Implications

- Une partie de la crise réseau pourrait être une **communication**, pas une panne.
- Si le Sujet 07 peut percevoir ce bruit, il peut intercepter des messages que personne d'autre ne voit.
- Le code de PRM-COM est une preuve technique exploitable, mais aussi une cible à protéger.

## Acteurs liés

| Personnage / groupe | Lien |
|---|---|
| [Étienne Marchal](../personnages/etienne-marchal.md) | A découvert le code et le datagramme |
| [Sujet 07](../personnages/sujet-07.md) | Perçoit les échanges électroniques |
| [PRM-COM](../artefacts/prm-com.md) | Dépôt contenant le sélecteur |
| [Captures réseau](../artefacts/captures-reseau.md) | Corpus de preuves |
| [NIGHT WATCH](../artefacts/night-watch.md) | Analyse les récurrences |

## Questions ouvertes

- Qui émet ces messages, et à qui ?
- Que signifie le chemin `CONTINUITY/07` dans un sélecteur de phrase ?
- Le bruit est-il antérieur à la transition, ou contemporain ?

## Notes de canon

- Le datagramme est stable ; c'est sa position dans le flux qui change.
- Références : t. 160–170, 316.
