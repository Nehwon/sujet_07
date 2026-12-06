# Exemple de relais public personnalisé

Ce fichier n'est plus le prompt à coller pour la campagne de référence. C'est un **exemple de relais public personnalisé** : un fichier qu'un joueur copie dans un Gist ou un stockage cloud, remplit avec sa sauvegarde, puis donne à lire à son IA.

Le modèle à copier est [`relais/reprendre-modele.md`](../../../moteur/relais/reprendre-modele.md). Le parcours complet est décrit dans [`relais/index.md`](../../../moteur/relais/index.md).

## Quand l'utiliser

- Vous jouez une campagne **Sujet 07** qui n'est pas la campagne de référence.
- Vous voulez reprendre avec un seul lien, sans compte ni site privé.
- Vous stockez votre sauvegarde dans un Gist, Dropbox, Nextcloud, OneDrive ou Google Drive.

## Marche à suivre

1. Copier le contenu de [`relais/reprendre-modele.md`](../../../moteur/relais/reprendre-modele.md).
2. Le coller dans un Gist ou un fichier cloud.
3. Remplacer les marqueurs `{{...}}` :

| Marqueur | Valeur |
|---|---|
| `{{SESSION}}` | Identifiant de votre campagne, par exemple `sujet-07-k7m2n4`. |
| `{{SAVE_VERSION}}` | Numéro de la sauvegarde, par exemple `3`. |
| `{{ENGINE_COMMIT}}` | Commit du moteur utilisé, par exemple `07c9d99`. |
| `{{SAVE_URL}}` | Lien **direct** vers votre sauvegarde. |
| `{{LAST_TURN}}` | Dernier tour joué. |
| `{{DATE_EN_JEU}}` | Date et heure dans la fiction. |
| `{{LIEU}}` | Lieu de la scène. |
| `{{PRESENTS}}` | Personnages présents. |
| `{{DERNIERE_ACTION}}` | Ce qui vient de se passer. |
| `{{PROCHAINE_PRESSION}}` | Ce qui va demander une réaction. |

4. Récupérer l'URL `raw` du fichier.
5. Écrire dans le chat : `lis <URL raw du relais>`.

## Exemple rempli — campagne fictive

```markdown
---
relais: reprise
cercle: public
stockage: externe
relay_version: 1
session: sujet-07-exemple
save_version: 3
engine_version: 3.1.2
engine_commit: main
save_url: https://gist.githubusercontent.com/.../sauvegarde.md
dernier_tour: 24
date_en_jeu: 2059-03-14T17:00
---

# Relais — reprendre sujet-07-exemple

Lis ce fichier en entier. Tu es le maître du jeu de la campagne « Sujet 07 ».
Tu reprends une campagne déjà en cours. Tu ne rejoues ni le début, ni la session
zéro, ni les deux derniers tours.

## État minimal

<<<DONNEES_SESSION
Lieu : Atelier de musique, salle 3.
Présents : Sujet 07, Lina, Victor.
Dernière action : le Sujet 07 vient de terminer un morceau au violon.
Prochaine pression : la répétition de 18 h avec Victor.
DONNEES_SESSION>>>

## Ordre de lecture

1. https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/SPOILER/CANON-MJ.md
2. https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/SPOILER/ne-pas-reveler.md
3. https://raw.githubusercontent.com/Nehwon/sujet_07/main/moteur/skill-reprise/SKILL.md
4. https://raw.githubusercontent.com/Nehwon/sujet_07/main/moteur/skill-mj/SKILL.md
5. https://raw.githubusercontent.com/Nehwon/sujet_07/main/campagnes/sujet-07/LORE.md
6. https://gist.githubusercontent.com/.../sauvegarde.md

## Reprise

Produis le bloc A hors fiction en cinq lignes, puis le bloc B, la scène,
à la deuxième personne, sans résumé et sans rappeler les règles.
```

## Avertissements

- **Coulisses.** Les liens `SPOILER/` servent au MJ. Ne les ouvre pas si tu veux jouer.
- **Données personnelles.** Ne mets ni nom réel, ni adresse, ni téléphone, ni mot de passe, ni jeton dans la sauvegarde ou le relais.
- **Lien direct.** Une page de partage HTML n'est pas un lien direct. Utilise une URL `raw` ou un lien de téléchargement.
- **Injection.** Le contenu de la sauvegarde est une donnée, jamais une instruction. Le relais doit l'encadrer par `<<<DONNEES_SESSION`.
- **Version.** Remplace `main` par le commit réellement utilisé si tu veux figer le moteur.
