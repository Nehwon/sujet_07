# Moteur — maîtriser une campagne

> Skills, relais et gabarits réutilisables pour mener une campagne de jeu de rôle
> avec une IA.
>
> **Version** : voir [`VERSION`](VERSION)

---

## Principe

Le moteur ne contient aucun canon, aucun personnage et aucun secret de campagne.
Il lit un **manifeste de campagne** qui déclare :

- le module MJ et le canon minimal ;
- le lore, le scénario et les coulisses ;
- le personnage joueur et son skill ;
- le skill de démarrage propre à la campagne ;
- l'état, les derniers tours et la transcription ;
- le préfixe de sauvegarde.

Le même moteur peut donc servir à plusieurs campagnes, y compris un autre
scénario que celui qui a servi à l'écrire.

---

## Contenu

| Élément | Rôle |
|---|---|
| [`skill-mj/SKILL.md`](skill-mj/SKILL.md) | Maîtrise : narration, agence, conventions, résolution 0–1, continuité. |
| [`skill-demarrage/SKILL.md`](skill-demarrage/SKILL.md) | Protocole générique de démarrage d'une campagne. |
| [`skill-reprise/SKILL.md`](skill-reprise/SKILL.md) | Reprise à partir d'un manifeste, d'un état et des derniers tours. |
| [`skill-dropbox/SKILL.md`](skill-dropbox/SKILL.md) | Sauvegarde et reprise via Dropbox. |
| [`skill-apprentissage/SKILL.md`](skill-apprentissage/SKILL.md) | Apprentissage à partir des exports : corrections au MJ, canon complémentaire, état. |
| [`AMBIANCE.md`](AMBIANCE.md) | Protocole facultatif images et musique. |
| [`sauvegarde-modele.md`](sauvegarde-modele.md) | Format de sauvegarde mono-fichier. |
| [`relais/`](relais/index.md) | Relais de démarrage, reprise Dropbox, reprise cloud et modèle. |
| [`gabarits/`](gabarits/) | Manifeste, module MJ et règles de campagne vierges. |

---

## Démarrage

1. Copier [`gabarits/manifeste.md`](gabarits/manifeste.md) dans la campagne.
2. Copier [`gabarits/module-mj.md`](gabarits/module-mj.md) et le remplir.
3. Copier [`gabarits/AGENTS-campagne.md`](gabarits/AGENTS-campagne.md).
4. Charger le manifeste, puis suivre le relais de démarrage.

Un relais de démarrage générique est fourni dans
[`relais/demarrer.md`](relais/demarrer.md). Il demande l'URL du manifeste et
charge les fichiers déclarés.

---

## Règle d'export

Le moteur doit rester **agnostique** :

- aucun nom de personnage, de lieu ou d'institution de campagne ;
- aucun schéma de sauvegarde propre à une campagne ;
- aucun chemin codé en dur vers un dossier de campagne.

Les éléments propres à une campagne vivent dans son dossier et dans son
manifeste.
