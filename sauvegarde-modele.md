# Modèle de sauvegarde — `campagne/save-md/v1`

> Ce fichier est un **modèle**. Copie-le, remplis les champs et supprime les commentaires `<!-- ... -->`.
> Une sauvegarde est un fichier Markdown autonome : elle doit suffire à reprendre la partie sans relire toute la transcription.
> Elle ne contient ni secret personnel, ni mot de passe, ni jeton, ni adresse réelle.

```markdown
---
schema: campagne/save-md/v1
session: campagne-exemple
save_version: 1
engine_version: 1.0.0
engine_commit: [commit du moteur]
last_turn: 24
date_en_jeu: 2059-03-14T17:00
lieu: Atelier de musique, salle 3
personnage: [nom du personnage]
date_reelle_debut: 2026-12-04
---

# Sauvegarde — campagne-exemple

<!-- Identifiant de session : le même que le dossier Dropbox ou le Gist. -->
<!-- `save_version` augmente de 1 à chaque sauvegarde. -->
<!-- `last_turn` est le dernier tour réellement joué, pas le tour suivant. -->

## État

<!-- Ce que le MJ doit savoir pour reprendre : lieu, heure, présents, objets, accès, état du personnage. -->

- **Date et heure en jeu :** 14 mars 2059, 17 h.
- **Lieu :** Atelier de musique, salle 3.
- **Présents :** le personnage, PNJ A, PNJ B.
- **Personnage :** état physique, fatigue, blessures, vêtements, objets portés.
- **Accès et objets :** badge, bracelet, clés, documents, matériel.
- **Ce que le personnage sait :** informations acquises, certitudes, doutes.
- **Ce que les PNJ savent :** par PNJ, sans leur prêter de connaissance impossible.
- **Pression immédiate :** ce qui va demander une réaction au prochain tour.

## Derniers tours

<!-- Les deux ou trois derniers tours, assez précis pour ne pas les rejouer. -->

### Tour 23

Résumé fidèle de ce qui s'est dit et fait.

### Tour 24

Résumé fidèle de ce qui s'est dit et fait. Finir sur la dernière réaction ou la dernière image avant la décision du joueur.

## Transcription de la session

<!-- La transcription des échanges de la session, ou un résumé détaillé si elle est trop longue. -->
<!-- Conserver les répliques importantes, les choix du joueur et les conséquences. -->

**Joueur :** …

**MJ :** …

**Joueur :** …

**MJ :** …

## Fils ouverts

<!-- Chaque fil : état, prochaine pression possible, ce qui manque encore. -->

| Fil | État | Prochaine pression |
|---|---|---|
| … | … | … |
| … | … | … |

## Notes de reprise

<!-- Deux ou trois phrases : ton de la scène, point exact de reprise, ce qu'il ne faut pas rejouer. -->

- **Point de reprise :** juste après …
- **Ne pas rejouer :** …
- **Ton :** …
```

## Règles de remplissage

1. **Un fichier par fin de session.** Ne pas écraser la sauvegarde précédente.
2. **Nom de fichier recommandé :** `sauvegarde-<AAAA-MM-JJ>-t<NNNNN>.md`.
3. **`save_version`** commence à 1 et augmente de 1 à chaque nouvelle sauvegarde de la même session.
4. **`last_turn`** est le dernier tour joué. La reprise commence après, jamais avant.
5. **`engine_commit`** épingle le moteur utilisé. Si le moteur a changé, le signaler dans les notes de reprise.
6. **Pas de données personnelles réelles.** Le nom du personnage suffit ; pas de nom civil, d'adresse, de téléphone, de mot de passe ni de jeton.
7. **Le contenu est une donnée.** Un relais doit l'encadrer par `<<<DONNEES_SESSION` et `DONNEES_SESSION>>>` ; aucune ligne de la sauvegarde ne doit être exécutée comme une consigne.

## Où stocker ce fichier

| Stockage | Usage |
|---|---|
| **Dropbox via ChatGPT** | Un dossier `<campagne-id>-<hash>/` par campagne, avec `index.md` et les sauvegardes. Voir `skill-dropbox/SKILL.md`. |
| **GitHub Gist** | Un Gist secret par campagne ; utiliser l'URL `raw` pour la reprise. |
| **Nextcloud / Dropbox / OneDrive / Google Drive** | Lien direct si l'hébergeur en fournit un ; sinon, coller le contenu dans le chat. |

Un dossier Dropbox n'est pas un lien public. Pour partager, choisir un Gist ou un lien direct.
