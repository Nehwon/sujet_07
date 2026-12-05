# Demandes de génération d'images et prompts

> Demandes extraites de la transcription, avec les prompts fournis par le MJ. Les images correspondantes sont dans `assets/`.
>
> La section 6 ajoute le protocole d'illustration en cours de partie ; les réglages complets sont dans [`AMBIANCE.md`](../../moteur/AMBIANCE.md).
>
> Les prompts sont reproduits tels quels. Quand aucun prompt n'a été fourni (génération directe par ChatGPT), c'est signalé.
>
> **Apparence.** Les prompts ci-dessous décrivent le Sujet 07, un garçon. Pour une nouvelle partie, adapter le prénom et l'apparence au sexe et au prénom choisis par le joueur.

---

## 1. Le Sujet 07 — image de référence (Qwen 2.1 / ComfyUI)

**Demande — tour 176, 26/11/2026 15:45**

> (hors jeu : pourrais-tu créer un prompt en anglais pour générer le personnage principal (sujet 07 ou le Sujet 07) dans QWEN 2.1 sous ComfyUI ?

**Intention du MJ**

Représenter le Sujet 07 comme un garçon de 10 à 12 ans dont l'apparence physique contraste avec ses capacités cognitives et physiques inhabituelles. Il doit rester visiblement humain, préadolescent, sans apparence de cyborg ni de super-héros. Éléments établis dans l'histoire : musculature étonnamment développée mais naturelle, proportions humaines normales, absence de cicatrices ou d'implants visibles, bracelet d'identification médical au poignet droit.

### Positive prompt

```text
A realistic hand-drawn illustration for a mature science-fiction graphic novel, depicting a young human boy known as Subject 07.

Character appearance:

A boy approximately 10 to 12 years old, clearly preadolescent, with natural human proportions and an unmistakably youthful face. His physical appearance is that of an ordinary human child, not an android, cyborg, mutant or artificially enhanced humanoid.

His physique is unexpectedly athletic for his age: a lean, well-conditioned body with clearly defined but natural musculature, particularly around the shoulders, arms, abdomen and legs. His muscles are developed through extensive physical conditioning, not exaggerated bodybuilding. He has normal anatomical proportions, a slender waist, balanced limbs and a naturally upright posture.

His face is youthful and relatively serious, with an attentive, observant expression. His features should suggest intelligence, analytical attention and quiet self-possession rather than aggression or hostility. He does not look intimidating, threatening or unnaturally emotionless.

His body shows no visible surgical scars, prosthetic components, mechanical implants or obvious artificial modifications. His skin is intact and natural.

Clothing and identifying details:

He wears simple, practical clothing appropriate to a research facility: a plain, understated T-shirt, comfortable trousers and ordinary footwear. No military equipment, armor, futuristic exoskeleton or decorative accessories.

On his right wrist, he wears a white medical identification bracelet with a small black rectangular electronic module integrated into it. The bracelet looks like a functional piece of medical monitoring equipment rather than a futuristic weapon or a glowing technological device.

Pose and composition:

Full-body character portrait, standing naturally, with relaxed but balanced posture. His hands are visible and anatomically correct. His physique should be clearly readable without exaggerated poses or heroic gestures.

The character is the central focus of the image. Keep his proportions consistent with a real preadolescent boy.

Art direction:

Realistic drawn illustration for a mature graphic novel, made by hand. Fine and precise ink linework, including subtle lines in the shadows, combined with restrained, slightly uneven watercolor and gouache washes.

Naturalistic anatomy, believable skin texture, subtle fabric details, carefully observed facial features and realistic lighting. Muted colors, understated contrasts, restrained highlights and a sophisticated science-fiction atmosphere.

The final image should feel like an illustrated character study from a serious science-fiction graphic novel, not a photograph, not a children's book illustration and not a conventional fantasy character design.
```

### Negative prompt

```text
adult man, teenager, mature facial features, exaggerated muscular body, bodybuilder physique, oversized muscles, superhero anatomy, broad exaggerated shoulders, oversized hands, unrealistic proportions, childlike cartoon proportions, android, cyborg, robot, mechanical limbs, visible implants, glowing circuits, cybernetic eyes, artificial skin, metallic body parts, mutations, monster features, scars, wounds, gore, military armor, tactical equipment, weapons, superhero costume, fantasy clothing, exaggerated facial expression, angry expression, sinister expression, smiling hero pose, anime, manga, cartoon, comic-book exaggeration, children's book illustration, photorealistic photography, 3D render, plastic skin, glossy surfaces, excessive visual effects, oversaturated colors, dramatic cinematic explosions, text, labels, watermark.
```

### Précautions données par le MJ

- Le terme *preadolescent* est important : il évite que le modèle transforme le Sujet 07 en adolescent de 16 ans.
- *Lean, well-conditioned body* et *natural musculature* devraient limiter les musculatures disproportionnées.
- Les cheveux, les yeux et l'origine ethnique sont volontairement indéterminés : ils n'avaient pas encore été établis dans l'histoire.
- Le bracelet est un détail d'identification important, mais il ne doit pas devenir l'élément dominant de l'image.

### Référence validée en jeu

Image produite puis validée comme référence canonique du Sujet 07 (tour 176). Traits retenus :

- Âge apparent : environ 10–12 ans.
- Cheveux : brun foncé, courts, légèrement en bataille.
- Visage : traits fins et juvéniles, peau claire, regard attentif, expression sérieuse et réservée.
- Silhouette : mince et athlétique, musculature discrète, proportions naturelles.
- Vêtements : T-shirt gris-beige, pantalon sombre, chaussures usées.
- Équipement : bracelet blanc avec module noir au poignet droit.
- Style : illustration réaliste dessinée à la main, encrage fin et lavis aquarelle, fond ivoire.

**Fichier :** image de référence fournie par le joueur, le cas échéant.

---

## 2. Le Sujet 07 — animation I2V (Wan 2.2 / ComfyUI)

**Demande — tour 178, 26/11/2026 15:57**

> Peux-tu me proposer un prompt I2V pour animer le Sujet 07 pendant sa session de mouvement d'art martiaux (en me donnant les paramètres ? ) pour Wan 2.2 sous comfyUI ?

**Intention :** séquence de 5 secondes, taï-chi lent puis kung-fu rapide, caméra fixe, plan pied, cohérence du personnage et du bracelet.

### Positive prompt

```text
A full-body shot of the same preadolescent boy from the reference image, practicing martial arts alone in a quiet indoor training gym.

He begins standing naturally, then smoothly transitions into a controlled traditional Tai Chi sequence. His movements are fluid, deliberate and continuous: gentle circular arm movements, subtle changes of weight, coordinated rotations of the torso, precise foot placement and balanced transitions between stances.

Gradually, his movements become faster and more dynamic, transitioning naturally into Chinese Kung Fu techniques. He performs a sequence of precise open-hand strikes, controlled punches, circular blocks, evasive movements and quick changes of direction. His feet move in small, agile circular steps, his body pivots naturally, and his weight shifts fluidly between his legs.

His movements are not repetitive or mechanically choreographed. He continuously varies the timing, rhythm, direction and combination of techniques, as if adapting spontaneously to an imaginary opponent. Every movement flows naturally into the next, with accurate martial arts biomechanics, excellent coordination and precise control.

He demonstrates remarkable balance, agility, body awareness and fluidity for his age. His movements are confident and technically refined, without exaggerated strength or theatrical gestures.

At the end of the sequence, he completes a final controlled defensive movement and settles into a relaxed, balanced martial arts stance.

Character consistency: Preserve exactly the same boy, youthful facial features, short slightly tousled dark-brown hair, light skin, natural preadolescent proportions, slim athletic physique, grey-beige T-shirt, dark trousers, worn trainers and white medical identification bracelet with a small black rectangular module on his right wrist. His appearance must remain consistent throughout the entire sequence.

Camera: Static full-body camera, frontal three-quarter view. Keep the entire character visible at all times, including his feet and hands. No camera cuts, no zoom, no camera shake, no reframing.

Environment: A simple, understated indoor martial arts training area with a clean floor and a few subtle gym details in the background. No other people.

Visual style: Realistic hand-drawn illustration for a mature graphic novel, fine ink linework over restrained watercolor and gouache washes, natural anatomy, subtle fabric movement, muted colors, soft neutral lighting. Preserve the exact illustrated aesthetic of the reference image throughout the animation.

Smooth continuous motion, realistic human movement, coherent anatomy and natural motion transitions.
```

### Negative prompt

```text
photorealistic, 3D render, anime, manga, cartoon, superhero movements, exaggerated martial arts choreography, acrobatics, flying kicks, excessive jumping, impossible body rotations, exaggerated speed, unnatural movement, stiff movements, robotic motion, repetitive looping movements, teleportation, sudden pose changes, character morphing, face changing, age changing, adult proportions, muscular bodybuilding physique, changing clothes, changing hair, missing medical bracelet, bracelet changing wrists, duplicated character, extra arms, extra legs, extra fingers, fused fingers, deformed hands, malformed feet, distorted anatomy, floating limbs, body stretching, disappearing objects, flickering, frame inconsistency, motion artifacts, excessive motion blur, camera movement, camera cuts, zoom, cropped feet, cropped hands, other people, text, subtitles, watermark, oversaturated colors, harsh lighting.
```

### Paramètres de génération

| Paramètre | Valeur |
|---|---|
| Modèle | Wan 2.2 I2V A14B |
| Résolution de travail | 480 × 832 |
| Résolution finale | 720 × 1280 |
| Frames | 81 |
| Framerate | 16 FPS |
| Durée | 5,06 secondes |
| Sampling steps | 20 |
| CFG | 3.5 |
| Batch size | 1 |
| Seed | Aléatoire au premier essai |
| Format vidéo | MP4 |
| Audio | Désactivé |

**Variante rapide (LoRA Lightning 4-step) :** steps 4, CFG 1, activer les LoRA High Noise et Low Noise.

### Conseils du MJ

- Utiliser l'illustration du Sujet 07 comme image d'entrée (format portrait 2:3) ; ajouter de l'espace plutôt que rogner la tête ou les pieds.
- Caméra fixe, amplitude modérée, gestes bien distincts, accélération progressive, posture finale stable.
- Commencer à 81 frames ; 121 frames pour une séquence plus développée.
- Vérifier le bracelet au poignet droit : les mains et poignets sont les zones les plus sujettes aux déformations.
- Deux générations séparées (taï-chi lent, puis kung-fu rapide) seront plus cohérentes qu'une longue séquence.

**Image d'entrée :** image de référence fournie par le joueur.

---

## 3. Le Sujet 07 — essayage vintage en boutique

**Demande — tour 276, 26/11/2026 22:09**

> Pourrais-tu générer une image du résultat ?

**Contexte :** le Sujet 07 essaie une tenue composée d'un pantalon à pinces en laine, d'une chemise à col Mao, d'un gilet à boutons en laine, d'un manteau, et de chaussures noires et blanches type 1920.

**Réponse :** ChatGPT a généré l'image directement, sans fournir de prompt exploitable.

**Fichier :** conservé dans les archives privées de la campagne.

**Note :** si tu veux régénérer cette scène, réutilise le prompt de référence du Sujet 07 et ajoute la description de la tenue ci-dessus, plus le décor (boutique élégante, miroir, vendeuse, Élise et les autres en arrière-plan).

---

## 4. Vignettes d'ambiance de la transcription

Ces images proviennent des recherches web intégrées par ChatGPT. Elles illustrent les lieux et le contexte, mais ne sont pas des générations originales. Les fichiers téléchargés sont classés dans `assets/`.

| Fichier | Tour | Sujet |
|---|---|---|
| `assets/prologue-salle-reveil.jpg` | 3 | Chambre blanche, lit médical, prologue |
| `assets/porte-hermetique.jpg` | 9 | Porte hermétique coulissante |
| `assets/laboratoire-central.jpg` | 21 | Laboratoire central, parois vitrées |
| `assets/laboratoire-imagerie.jpg` | 27 | Salle d'imagerie cérébrale |
| `assets/contexte-reseau-mondial.jpg` | 77 | Carte mondiale des perturbations réseau |
| `assets/carte-sanitaire-mondiale.jpg` | 81 | Carte des signalements sanitaires |
| `assets/salle-de-sport.jpg` | 142 | Salle de sport du niveau inférieur |

**Images non téléchargées** (liens distants conservés dans la transcription) : les quatre vignettes de choix d'origine, tour 1 (Archologue, Terremortien, Mercenaire, Autre).

---

## 5. Modèle réutilisable

Pour toute nouvelle illustration du Sujet 07 :

1. Partir de votre image de référence en img2img ou I2V, si vous en avez une.
2. Conserver le style : encrage fin, lavis aquarelle/gouache, couleurs désaturées, fond ivoire.
3. Rappeler explicitement : préadolescent de 10–12 ans, proportions naturelles, pas de cyborg, bracelet médical au poignet droit.
4. Adapter la tenue et le décor à la scène, sans changer le visage ni la silhouette.
5. Vérifier les mains, les pieds et le bracelet sur chaque résultat.

---

## 6. En cours de partie — protocole d'illustration

Les prompts ci-dessus servent à préparer les visuels. En partie, l'illustration reste **facultative** et ne doit pas interrompre la narration.

1. Demander le réglage au joueur : `(( Ambiance : texte seul / images / musique / les deux ))`.
2. Proposer une image **après** un beat, jamais au milieu d'un dialogue.
3. Montrer uniquement ce que le Sujet 07 perçoit : pas de personnage caché, pas de document non lu, pas de scène future.
4. Donner le prompt utilisé, même si l'image n'a pas pu être générée.
5. Pour une image web, donner la source et préciser « image d'ambiance, non canonique ».
6. Pour le Sujet 07, rester en illustration : pas de rendu photoréaliste d'un enfant réel, pas de visage d'enfant existant, pas de pose ou de tenue sexualisée.

Format de sortie :

```text
🖼️ Illustration — [titre court]
[image ou lien]
Prompt : [prompt réutilisable]
Note : image d'ambiance, non canonique / générée par IA.
```

Le protocole complet, les sources libres et la banque de thèmes musicales sont dans [`AMBIANCE.md`](../../moteur/AMBIANCE.md).
