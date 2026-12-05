# Apprentissage de la campagne

> Configuration de campagne pour le skill [`../../moteur/skill-apprentissage/SKILL.md`](../../moteur/skill-apprentissage/SKILL.md).
>
> Ce fichier dit **où** ranger ce qui est appris en jouant. Il ne remplace ni le
> skill, ni le manifeste, ni l'état de campagne.

---

## Sources

| Source | Chemin | Rôle |
|---|---|---|
| Transcription de référence | [`sessions/campagne-001/transcription-rp.md`](sessions/campagne-001/transcription-rp.md) | Source principale, nettoyée et numérotée. |
| Archives brutes | [`Archives/`](Archives/) | Exports d'origine, à consulter seulement pour lever un doute. |
| État courant | [`sessions/campagne-001/etat-campagne.md`](sessions/campagne-001/etat-campagne.md) | Vérité au dernier tour joué. |
| Derniers tours | [`sessions/campagne-001/derniers-tours.md`](sessions/campagne-001/derniers-tours.md) | Point de reprise. |
| Manifeste | [`manifeste.md`](manifeste.md) | Chemins et version du moteur. |

**Dernier tour intégré :** 1057.
**Date in-game :** dimanche 24 novembre 2058, après-midi.
**Statut :** à jour.

Quand un nouvel export est traité, mettre à jour cette section **après** validation.

---

## Destinations

| Ce qui est appris | Destination | Exemple |
|---|---|---|
| Correction de narration, de ton, de protocole | `moteur/skill-mj/SKILL.md` | « Le MJ ne coupe pas une scène en plein dialogue. » |
| Correction de reprise | `moteur/skill-reprise/SKILL.md` | « Ne pas résumer toute la campagne avant de reprendre. » |
| Correction de démarrage | `campagnes/sujet-07/skill-demarrage/SKILL.md` | « Élise propose le prénom, elle ne le demande pas. » |
| Correction de sauvegarde | `moteur/skill-dropbox/SKILL.md` ou `moteur/sauvegarde-modele.md` | « Un dossier par campagne, un index par dossier. » |
| Canon du monde | `campagnes/sujet-07/LORE.md` | « Le Consortium est partenaire d'accueil, pas porteur du projet. » |
| Vérité courte du MJ | `campagnes/sujet-07/SPOILER/CANON-MJ.md` | « L'IERSC est le porteur du projet depuis 2047. » |
| Fiche de personnage | `campagnes/sujet-07/worldbuilding/personnages/<nom>.md` | « Thomas tutoie le Sujet 07 depuis le 22 novembre. » |
| Fiche de lieu, d'objet, de concept | `campagnes/sujet-07/worldbuilding/...` | « La salle de sport se trouve au sous-sol. » |
| Secret, arc, poids de canon | `campagnes/sujet-07/SPOILER/` | « Le document manquant est lié au site extérieur. » |
| Fait à ne pas révéler | `campagnes/sujet-07/SPOILER/ne-pas-reveler.md` | « Ne pas nommer PROMÉTHÉE avant l'indice X. » |
| État de campagne | `sessions/campagne-001/etat-campagne.md`, `ETAT.md`, `derniers-tours.md` | « Dernier tour : 1057. » |
| Question ouverte | `SPOILER/poids-scenario.md` ou `etat-campagne.md` | « La date de la première rencontre reste à confirmer. » |

---

## Rapport d'apprentissage

Chaque passe produit un rapport dans :

```text
campagnes/sujet-07/sessions/campagne-001/apprentissage/AAAA-MM-JJ.md
```

Le rapport contient :

1. les tours traités ;
2. les corrections adressées au MJ ;
3. les canons complémentaires ;
4. les changements d'état ;
5. les points à valider ;
6. les fichiers proposés.

Le rapport peut contenir des spoilers : il reste dans `sessions/`, non publié.

---

## Règles

- Ne jamais réécrire la transcription.
- Ne jamais appliquer un changement de canon sans validation.
- Distinguer **Établi**, **Estimé** et **Inconnu**.
- Ne pas mettre de nom, lieu ou secret de campagne dans `moteur/`.
- Ne pas transformer une correction ponctuelle en règle générale sans le signaler.
- En cas de contradiction entre la transcription et un fichier, s'arrêter et demander.
