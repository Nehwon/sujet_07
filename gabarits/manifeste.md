# Manifeste de campagne — gabarit

> Copier ce fichier dans `campagnes/<id>/manifeste.md` et remplacer les valeurs.
> Les chemins sont relatifs au manifeste.

```yaml
id: <campagne-id>
titre: <titre lisible>
version_campagne: 1
moteur_min: 1.0.0
canon: <version du canon>

module_mj: module-mj.md
agents: AGENTS.md
ambiance: ambiance.md

lore: LORE.md
scenario: SPOILER/SCENARIO.md
poids: SPOILER/poids-scenario.md
personnages: worldbuilding/personnages/

skill_personnage: skill-personnage/SKILL.md
skill_demarrage: skill-demarrage/SKILL.md
reprise: reprise/SKILL.md
relais_reprise: ../../moteur/relais/reprendre-dropbox.md
depart: relais/demarrer.md

etat: sessions/<session>/ETAT.md
derniers_tours: sessions/<session>/derniers-tours.md
transcription: sessions/<session>/transcription.md
```

## Champs obligatoires

| Champ | Rôle |
|---|---|
| `id` | Identifiant court, utilisé pour les sauvegardes et le préfixe Dropbox. |
| `titre` | Nom affiché de la campagne. |
| `module_mj` | Canon minimal chargé par le skill MJ. |
| `agents` | Règles de travail de la campagne. |
| `lore` | Canon du monde. |
| `scenario` | Scénario de référence. |
| `poids` | Pondérations des questions de canon. |
| `skill_personnage` | Fiche du personnage joueur. |
| `skill_demarrage` | Ouverture concrète de la campagne. |
| `reprise` | Surcharge de reprise de la campagne. |
| `etat` | État courant de la session. |
| `derniers_tours` | Instantané des derniers tours. |
| `transcription` | Transcription complète, si elle existe. |

## Champs facultatifs

| Champ | Rôle |
|---|---|
| `ambiance` | Réglages images et musique propres à la campagne. |
| `personnages` | Dossier des fiches de PNJ. |
| `relais_reprise` | Relais de reprise générique à utiliser. |
| `depart` | Relais de démarrage concret. |
