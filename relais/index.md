# Relais publics — moteur

Point d'entrée public pour démarrer ou reprendre une campagne avec une IA qui sait lire un lien.

Aucun compte, aucune inscription, aucun site privé. Le moteur et ces relais sont publiés sur GitHub. Les campagnes, leurs secrets et leurs sessions restent privés.

## Démarrer une nouvelle partie

Le relais a besoin de l'**URL du manifeste de campagne**. Ce manifeste décrit le protagoniste, le module MJ, le lore, le scénario, les coulisses et le skill de démarrage propres à la campagne.

```text
lis https://raw.githubusercontent.com/<compte>/<depot>/main/relais/demarrer.md <URL du manifeste de campagne>
```

Sans manifeste, le relais demande où le trouver. Il ne devine ni le monde, ni le personnage, ni les secrets.

## Reprendre avec Dropbox

Si Dropbox est connecté à ChatGPT :

```text
lis https://raw.githubusercontent.com/<compte>/<depot>/main/relais/reprendre-dropbox.md <URL du manifeste de campagne>
```

Le relais liste les dossiers `<campagne-id>-*`, lit les `index.md` et propose les campagnes trouvées. Le joueur choisit ; l'IA ne devine pas.

## Reprendre avec un autre stockage

Gist, OneDrive, Google Drive, Nextcloud, Dropbox par lien… Il faut une **URL directe** vers la sauvegarde, puis :

```text
lis https://raw.githubusercontent.com/<compte>/<depot>/main/relais/reprendre-cloud.md <URL du manifeste> <URL directe de la sauvegarde>
```

Le premier lien charge la procédure de reprise ; le second pointe la sauvegarde. Si le lien renvoie une page HTML au lieu du fichier, demander un lien `raw` ou un téléchargement direct.

## Mettre à jour le moteur en cours de partie

Quand le moteur change alors que la campagne est déjà ouverte dans une conversation :

```text
lis https://raw.githubusercontent.com/<compte>/<depot>/main/relais/mettre-a-jour.md
```

Un seul lien suffit. Le relais recharge les règles du moteur, conserve la scène, les PNJ, les objets et les secrets déjà révélés, puis reprend au dernier tour joué. Il ne demande ni manifeste, ni sauvegarde, ni état de campagne.

## Fichiers utiles

| Fichier | Rôle |
|---|---|
| [`demarrer.md`](demarrer.md) | Démarrage d'une campagne à partir de son manifeste. |
| [`reprendre-dropbox.md`](reprendre-dropbox.md) | Reprise via l'intégration Dropbox de ChatGPT. |
| [`reprendre-cloud.md`](reprendre-cloud.md) | Reprise avec une sauvegarde hébergée ailleurs (Gist, OneDrive, Drive, Nextcloud…). |
| [`mettre-a-jour.md`](mettre-a-jour.md) | Mise à jour du moteur dans une conversation déjà en cours, sans rejouer la scène. |
| [`reprendre-modele.md`](reprendre-modele.md) | Modèle de relais personnalisé pour Gist ou cloud, si vous préférez un seul fichier. |
| [`../sauvegarde-modele.md`](../sauvegarde-modele.md) | Format de sauvegarde mono-fichier. |
| [`../skill-reprise/SKILL.md`](../skill-reprise/SKILL.md) | Procédure générique de reprise. |
| [`../skill-dropbox/SKILL.md`](../skill-dropbox/SKILL.md) | Stockage Dropbox, sans canon. |

## Avertissements

- **Coulisses.** Les fichiers de coulisses servent au MJ. Ne pas les lire si vous voulez jouer.
- **Données personnelles.** Ne mettez ni nom réel, ni adresse, ni téléphone, ni mot de passe, ni jeton dans une sauvegarde.
- **Liens.** Si un lien ne s'ouvre pas, dites-le et demandez le fichier. N'inventez pas la suite.
- **Version.** Les relais pointent la branche `main` ; le front matter des sauvegardes épingle le commit du moteur.
