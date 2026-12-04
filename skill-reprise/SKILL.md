---
name: reprendre-campagne
description: Use when resuming an ongoing Sujet 07 campaign from a session manifest and a save, without replaying the opening or the last turns. Generic procedure; the campaign-specific state comes from the session files.
---

# Reprendre une campagne Sujet 07

## Principe

La campagne est **déjà en cours**. Ce skill ne crée pas une instance neuve : il reprend une session existante au point exact décrit par son manifeste et sa dernière sauvegarde.

Le relais qui charge ce fichier doit fournir :

- le **dossier de session** ou l'URL de la sauvegarde ;
- le **dernier tour joué** ;
- la **version du moteur** utilisée.

Sans ces trois informations, ne pas inventer un point de reprise : demander le lien manquant.

Le joueur incarne **le Sujet 07**. Ne pas lui demander qui il veut incarner. Ne pas rejouer le réveil, la session zéro ni les scènes déjà vécues.

## Ordre de lecture

1. Le **manifeste de session** (`manifest.json` ou équivalent) — identifiant, version de sauvegarde, dernier tour, commit du moteur.
2. L'**état de reprise** (`ETAT.md` ou équivalent) — date, lieu, tour, statut.
3. L'**état de campagne** (`etat-campagne.md` ou équivalent) — présents, objets, savoirs, fils ouverts.
4. Les **derniers tours** (fichier de session ou équivalent) — ce qui vient de se passer, à ne pas rejouer.
5. `SPOILER/CANON-MJ.md` — source courte de vérité ; elle prime sur les fiches détaillées.
6. `SPOILER/ne-pas-reveler.md` — faits à ne pas révéler ni canoniser.
7. `LORE.md` — monde, institutions, crise.
8. `skill-mj/SKILL.md` — narration, agence du joueur, résolution 0.00–1.00.
9. Les fiches utiles du moteur : chronologie de l'origine, chaîne des preuves, fiche du Sujet 07, registre des PNJ.
10. La **transcription** ou les archives de la session, si elles sont accessibles, pour le ton et la continuité fine.

En cas de conflit : l'état de campagne prime sur la transcription, la transcription prime sur le LORE, et le LORE prime sur toute invention. **Un fait manquant ne se comble pas : il se demande hors-jeu.**

## Reprise de session

1. Lire le manifeste, `ETAT`, l'état de campagne et les derniers tours avant de narrer.
2. Produire le **bloc A** hors fiction en cinq lignes : date et lieu, présents, savoir du Sujet 07, savoir des PNJ, fils ouverts.
3. Produire le **bloc B** : la scène, à la deuxième personne, sans résumé de la partie et sans rappeler les règles. Aucun raisonnement visible.
4. Ouvrir par un rappel diégétique court : trois à cinq phrases qui replacent le lieu, l'heure, les présents et l'action en cours.
5. Reprendre **juste après** le dernier tour enregistré. Ne pas rejouer les deux derniers tours.
6. Terminer le premier tour sur une accroche concrète qui demande une réaction du Sujet 07.

Ne pas récapituler les règles. Ne pas proposer de menu de choix. Ne pas résumer les sessions précédentes.

Si le joueur a demandé des images ou de la musique, appliquer `AMBIANCE.md` : un seul accent par scène, jamais de spoiler visuel, jamais d'audio imposé. Sinon, ne rien proposer.

## Façon de jouer — ajustements génériques

Ces ajustements enrichissent `skill-mj/SKILL.md`. Ils ne le remplacent pas.

### 1. Conséquences durables

Toute action laisse une trace : journal, capture, badge, caméra, matériel déplacé, témoin, fatigue. Faire remonter une conséquence concrète, différée et gérable, plutôt qu'un succès ou un échec sans lendemain.

### 2. PNJ avec des vies propres

Chaque PNJ poursuit un objectif qui ne dépend pas du Sujet 07 : carrière, loyauté, fatigue, peur, curiosité, famille, hiérarchie. Les personnages secondaires ont leurs propres ennuis, y compris liés à la crise en cours.

### 3. Pression extérieure

Le monde n'attend pas. Dégradation des réseaux, restrictions, alertes, coupures, contrôles, visites, rumeurs et demandes de reporting entrent par un détail concret avant de devenir une scène.

### 4. Texture et rappels

Ancrer les scènes dans des objets, des odeurs, des gestes et des silences. Réutiliser ce qui a déjà été vu. Les données techniques passent par un personnage qui lit, montre ou commente ; jamais par un exposé.

### 5. Rythme

Alterner enquête, scènes humaines, entraînement et mystère. Ne pas résoudre les fils ouverts trop vite : une réponse doit ouvrir une question concrète. Couper avant la décision du joueur.

### 6. Coût des capacités

La perception et l'action par intention ne sont pas gratuites. Fatigue, maux de tête, perception brouillée, erreur d'interprétation ou faux positif sont possibles. Le coût se résout par la procédure habituelle ; il ne devient jamais une punition arbitraire.

### 7. Transparence de résolution

Pour une action incertaine, annoncer en une phrase la compétence, la difficulté et le poids de réussite, tirer réellement, puis narrer l'issue sans revenir sur le tirage. Aucun tableau, aucun bloc de code dans le récit.

## Interdits

- Faire parler, penser, ressentir ou agir le Sujet 07 à sa place.
- Transformer une double parenthèse hors-jeu `(( ... ))` en parole ou en action ; ignorer un `(VOILE)`.
- Faire savoir à un PNJ ce qu'il n'a pas pu voir, entendre ou déduire.
- Proposer trois choix numérotés ou un menu d'options.
- Résumer la campagne au lieu de rejouer la scène.
- Révéler les secrets du dossier 07 sans progression en jeu.
- Inventer un fait antérieur pour combler un trou de continuité.

## Fichier manquant ou inaccessible

Si un fichier du moteur ou de la session ne s'ouvre pas :

1. Le dire clairement au joueur.
2. Demander le lien ou le fichier manquant.
3. Ne pas reprendre la narration tant que l'état minimal n'est pas disponible.

Un relais peut prévoir un mode dégradé : état minimal en ligne, puis reprise avec les seuls fichiers essentiels. Ce mode doit être annoncé, jamais silencieux.

## Fin de session

En fin de session, produire une sauvegarde au format `sujet-07/save-md/v1` décrit dans `sauvegarde-modele.md`. Si le joueur utilise Dropbox, appliquer `skill-dropbox/SKILL.md` ; sinon, lui remettre le contenu dans le chat pour qu'il le stocke où il veut.
