# Relais publics — Sujet 07

Point d'entrée public pour jouer ou reprendre **Sujet 07** avec une IA qui sait lire un lien.

Aucun compte, aucune inscription, aucun site privé. Le moteur et ces relais sont publiés sur GitHub.

## Démarrer une nouvelle partie

Copier dans le chat :

```text
lis https://raw.githubusercontent.com/Nehwon/sujet_07/main/relais/demarrer.md
```

Le relais charge le skill de démarrage, le monde et les règles, puis ouvre la session zéro. Il propose aussi, sans l'imposer, la sauvegarde Dropbox.

## Reprendre avec Dropbox

Si Dropbox est connecté à ChatGPT :

```text
lis https://raw.githubusercontent.com/Nehwon/sujet_07/main/relais/reprendre-dropbox.md
```

Le relais liste les dossiers `sujet-07-*`, lit les `index.md` et propose les campagnes trouvées. Le joueur choisit ; l'IA ne devine pas.

## Reprendre avec un autre stockage

Gist, OneDrive, Google Drive, Nextcloud, Dropbox par lien… Il faut une **URL directe** vers la sauvegarde, puis :

```text
lis https://raw.githubusercontent.com/Nehwon/sujet_07/main/relais/reprendre-cloud.md <URL directe de la sauvegarde>
```

Le premier lien charge la procédure de reprise ; le second pointe la sauvegarde. Si le lien renvoie une page HTML au lieu du fichier, demandez un lien `raw` ou un téléchargement direct.

## Fichiers utiles

| Fichier | Rôle |
|---|---|
| [`demarrer.md`](demarrer.md) | Démarrage d'une instance neuve. |
| [`reprendre-dropbox.md`](reprendre-dropbox.md) | Reprise via l'intégration Dropbox de ChatGPT. |
| [`reprendre-cloud.md`](reprendre-cloud.md) | Reprise avec une sauvegarde hébergée ailleurs (Gist, OneDrive, Drive, Nextcloud…). |
| [`reprendre-modele.md`](reprendre-modele.md) | Modèle de relais personnalisé pour Gist ou cloud, si vous préférez un seul fichier. |
| [`../sauvegarde-modele.md`](../sauvegarde-modele.md) | Format de sauvegarde mono-fichier. |
| [`../skill-reprise/SKILL.md`](../skill-reprise/SKILL.md) | Procédure générique de reprise. |
| [`../skill-dropbox/SKILL.md`](../skill-dropbox/SKILL.md) | Stockage Dropbox, sans canon. |

## Avertissements

- **Coulisses.** Les fichiers `SPOILER/` servent au MJ. Ne pas les lire si vous voulez jouer.
- **Données personnelles.** Ne mettez ni nom réel, ni adresse, ni téléphone, ni mot de passe, ni jeton dans une sauvegarde.
- **Liens.** Si un lien ne s'ouvre pas, dites-le et demandez le fichier. N'inventez pas la suite.
- **Version.** Les relais pointent la branche `main` ; le front matter des sauvegardes épingle le commit du moteur.
