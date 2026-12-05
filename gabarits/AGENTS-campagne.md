# AGENTS.md — règles de campagne — gabarit

> Copier ce fichier dans `campagnes/<id>/AGENTS.md`. Il complète le
> [`AGENTS.md`](../../AGENTS.md) racine, qui reste la gouvernance du dépôt.

## 1. Périmètre

Cette campagne contient :

- son canon, ses coulisses et ses fiches ;
- ses sessions jouées ;
- ses skills et relais propres ;
- ses sources historiques.

Le moteur générique vit dans [`moteur/`](../../moteur/).

## 2. Ordre de vérification du canon

1. `module-mj.md`
2. `sessions/<session>/ETAT.md`
3. `sessions/<session>/etat-campagne.md`
4. `sessions/<session>/derniers-tours.md`
5. `SPOILER/SCENARIO.md`, `SPOILER/poids-scenario.md`, `SPOILER/ne-pas-reveler.md`
6. `LORE.md` et `worldbuilding/`
7. `sessions/<session>/transcription.md`

En cas de divergence, l'état de session prime sur la transcription, et la
transcription prime sur les fiches de lore.

## 3. Cohérence narrative

- Ne pas inventer un fait présenté comme établi.
- Distinguer canon, proposition et piste ouverte.
- Ne pas modifier rétroactivement la transcription.
- Ne pas révéler les secrets de la campagne dans les documents destinés au
  joueur.
- Respecter les mécaniques du moteur, notamment la résolution 0–1.
- Après une session, mettre à jour l'état avant toute autre documentation.

## 4. Fichiers core de la campagne

| Fichier | Rôle |
|---|---|
| `manifeste.md` | Points d'entrée de la campagne. |
| `module-mj.md` | Canon minimal chargé par le moteur. |
| `AGENTS.md` | Règles de campagne. |
| `sessions/<session>/ETAT.md` | En-tête de reprise machine. |
| `sessions/<session>/etat-campagne.md` | Vérité au dernier tour joué. |
| `sessions/<session>/derniers-tours.md` | Instantané des derniers tours. |

## 5. Git et validation

- Les règles Git du dépôt s'appliquent : Conventional Commits, scope du dépôt,
  validation humaine avant commit et push.
- Les fichiers core de la campagne sont présentés avant commit.
- Aucun push sans validation explicite.

## 6. Checklist après session

- [ ] L'état de campagne est à jour.
- [ ] Les derniers tours sont à jour.
- [ ] Les fils ouverts et les pressions sont cohérents.
- [ ] La transcription n'a pas été réécrite.
- [ ] Aucun secret n'a fuité dans un document joueur.
