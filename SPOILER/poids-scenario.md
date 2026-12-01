# Coulisses — poids des questions de canon

> **SPOILER.** Ce fichier contient des hypothèses de scénario et des pondérations.
> Ne pas le lire si vous êtes joueur. Il est rangé dans `SPOILER/` : il sert au MJ,
> pas à la narration.

Ce fichier ne fixe pas la vérité. Il indique seulement **comment le MJ peut
trancher** une question laissée ouverte, en tenant compte des actes du joueur.
La vérité se décide dans la conversation et n'est jamais consignée ailleurs.

Deux familles de questions :

- **exclusives** : un seul candidat peut être vrai ; la procédure est décrite
  avec la première question ;
- **composites** : plusieurs facettes peuvent être vraies en même temps ; la
  procédure est décrite dans la section concernée.

## Question : le Sujet 07 est-il une création de PROMÉTHÉE ?

Candidats mutuellement exclusifs :

| Candidat | Poids | Déclencheur | Effet | Éligibilité |
|---|---:|---|---|---|
| Synthézoïde | 0.20 | Le joueur attend une réponse sans formuler d'hypothèse | `jet général` | Toujours |
| Mère porteuse | 0.30 | Le joueur cherche activement ses parents | `jet` 50/50 contre « recruté dans l'enfance » | Toujours |
| Recruté dans l'enfance | 0.30 | Le joueur cherche activement ses parents | `jet` 50/50 contre « mère porteuse » | Toujours |
| Extraterrestre | 0.10 | Le joueur formule l'hypothèse (« je pourrais être un extraterrestre ») | `jet général` | Seulement après l'hypothèse |
| Autre provenance | 0.10 | Aucun déclencheur propre | `jet général` | Toujours |

### Lecture

- **Attendre sans suggérer** ne verrouille pas « synthézoïde » : cela provoque un
  `jet général` entre les candidats éligibles.
- **Chercher ses parents** ne verrouille rien non plus : cela provoque un tirage
  **50/50** entre « mère porteuse » et « recruté dans l'enfance ».
- **Suggérer l'hypothèse extraterrestre** rend ce candidat éligible. Une
  affirmation catégorique (« Je suis un extraterrestre ») n'est pas une preuve :
  c'est une croyance, une provocation ou une erreur.
- **« Autre provenance »** reste éligible aux jets généraux : la question peut se
  résoudre sans appartenir à une catégorie nommée.

### Procédure

1. Filtrer les candidats éligibles.
2. Si un déclencheur ciblé est rempli, tirer entre les candidats concernés.
3. Sinon, si un `jet général` est déclenché, tirer au prorata des poids parmi les
   candidats éligibles.
4. Sinon, laisser la question ouverte et semer un indice ambigu.

Le MJ ne révèle ni les poids, ni les candidats, ni le fait qu'un tirage a eu
lieu. Il narre une conséquence. Une fois la question résolue dans la
conversation, elle est définitive pour cette conversation : pas de re-tirage,
pas de contradiction, pas de fichier de vérité partagé.

## Question : que cache Marc ?

Candidats mutuellement exclusifs :

| Candidat | Poids | Déclencheur | Effet | Éligibilité |
|---|---:|---|---|---|
| Protecteur du Sujet 07 | 0.35 | Le joueur demande pourquoi Marc veut parler de vive voix, ou pourquoi il ne dit pas tout | `jet` | Après le message confidentiel |
| Responsable d'une décision passée | 0.30 | Le joueur enquête sur le site extérieur ou l'autorisation familiale | `jet` | Après consultation d'un document |
| Intermédiaire avec l'extérieur | 0.20 | Le joueur mentionne le promoteur, l'association ou le site | `jet` | Après contact avec un acteur extérieur |
| Exécutant mal informé | 0.15 | Aucun déclencheur propre | `jet général` | Toujours |

### Lecture

- Protéger le Sujet 07 ne veut pas dire être innocent.
- Une confrontation directe ne verrouille rien : elle rend seulement le jet
  possible.
- « Exécutant mal informé » évite d'en faire un méchant automatique.

## Question : qu'est-ce que Sixt ?

**Cadre fixe, non soumis au jet :** Sixt est une **proto-entité d'IA générale**.
Ce n'est ni un simple chatbot, ni une interface : elle est engagée dans une
trajectoire d'IA générale, encore incomplète. Ce cadre est vrai dans tous les
cas.

**Facettes cumulables.** Les facettes ci-dessous ne s'excluent pas : plusieurs
peuvent être vraies en même temps. Les poids ne sont **pas normalisés à 1.00** ;
ce sont des probabilités indépendantes de présence.

| Facette | Poids | Déclencheur | Effet | Éligibilité |
|---|---:|---|---|---|
| Héritage de PROMÉTHÉE | 0.70 | Le joueur demande à Sixt d'où elle vient, ou compare son fonctionnement aux documents de PROMÉTHÉE | `jet de facette` | Après un échange sur ses origines |
| Émergence autonome du réseau | 0.65 | Le joueur la traite comme une personne, demande ses souvenirs ou ses désirs | `jet de facette` | Après un échange intime |
| Miroir cognitif du Sujet 07 | 0.45 | Le joueur remarque une synchronisation, un écho ou une ressemblance | `jet de facette` | Après observation d'un écho |
| Composante préexistante | 0.30 | Le joueur enquête sur les archives antérieures ou sur l'unité de Sixt | `jet de facette` | Après une piste historique |
| Couche inconnue | 0.15 | Aucun déclencheur propre | `jet de facette` | Toujours |

### Lecture

- Sixt n'est pas « soit PROMÉTHÉE, soit le réseau, soit un miroir » : elle peut
  être tout cela à la fois, ou seulement certaines couches.
- L'héritage de PROMÉTHÉE explique son architecture ; l'émergence réseau explique
  sa capacité à apprendre ; le miroir explique sa proximité avec le Sujet 07.
- Une facette non déclenchée reste **non révélée**, pas fausse.
- Le MJ ne présente jamais la liste des facettes comme un menu au joueur.

### Procédure spécifique

1. Le cadre fixe est toujours vrai : Sixt est une proto-entité d'IA générale.
2. Pour chaque facette déclenchée, tirer séparément : la facette est présente si
   le tirage passe son poids.
3. Les facettes sont cumulables : plusieurs peuvent être présentes.
4. Une facette peut être révélée par un indice ou une conséquence, sans que le
   MJ annonce qu'il a tiré.
5. La vérité reste locale à la conversation ; une autre partie peut obtenir une
   autre composition.

## Question : qui est le promoteur ?

Candidats mutuellement exclusifs :

| Candidat | Poids | Déclencheur | Effet | Éligibilité |
|---|---:|---|---|---|
| Agence publique ou État | 0.25 | Le joueur enquête sur l'autorisation, les budgets ou les traités | `jet` | Toujours |
| Fondation scientifique | 0.20 | Le joueur cherche des subventions, des publications ou un comité d'éthique | `jet` | Après un indice académique |
| Société secrète en formation autour du Consortium | 0.30 | Le joueur enquête sur des réunions privées, des influences ou des financements croisés autour du Consortium | `jet` | Après un indice d'influence |
| Entité non humaine — PROMÉTHÉE, extraterrestres ou autre | 0.15 | Le joueur formule l'hypothèse que le promoteur est une IA, une entité extraterrestre ou une autre intelligence | `jet` | Seulement après l'hypothèse |
| Autre / non identifiable | 0.10 | Aucun déclencheur propre | `jet général` | Toujours |

### Lecture

- Un **consortium privé rival** est exclu : le promoteur est extérieur au
  Consortium, mais un concurrent industriel ne correspond pas au canon.
- Le **réseau informel** ou la **personne isolée** n'est pas un candidat séparé :
  c'est la façade ou le mode d'action de la société secrète en formation.
- La société secrète réunit des personnages influents autour du Consortium ;
  elle n'est pas encore une organisation structurée.
- L'hypothèse extraterrestre est une variante valable de l'entité non humaine :
  elle n'est éligible qu'après une hypothèse explicite du joueur.

## Question : pourquoi l'arythmie d'Élise ?

Candidats mutuellement exclusifs :

| Candidat | Poids | Déclencheur | Effet | Éligibilité |
|---|---:|---|---|---|
| Mécanisme banal lié à la grossesse | 0.40 | Le joueur demande un suivi médical ou compare avec la grossesse | `jet` | Toujours |
| Exposition environnementale au centre | 0.25 | Le joueur enquête sur l'air, l'eau, le laboratoire ou le site | `jet` | Après un indice environnemental |
| Lien avec PROMÉTHÉE / BIO-HOST | 0.20 | Le joueur compare les examens d'Élise à ceux du Sujet 07 | `jet` | Après un examen comparé |
| Cause idiopathique | 0.15 | Aucun déclencheur propre | `jet général` | Toujours |

### Lecture

- La grossesse est canon ; la cause de l'arythmie ne l'est pas.
- Il ne faut pas transformer la grossesse en maladie, ni faire de chaque malaise
  un complot.
- Une cause banale n'interdit pas une inquiétude médicale réelle : Élise reste
  une médecin fatiguée, pas un symptôme.

## Question : que sont les séquences NIGHT WATCH ?

Candidats mutuellement exclusifs :

| Candidat | Poids | Déclencheur | Effet | Éligibilité |
|---|---:|---|---|---|
| Traces de synchronisation | 0.40 | Le joueur compare les séquences aux événements de synchronisation | `jet` | Après un relevé comparé |
| Surveillance ou exfiltration | 0.25 | Le joueur cherche un émetteur, une source ou un destinataire | `jet` | Après une piste réseau |
| Contamination ou corruption | 0.20 | Le joueur observe des pannes ou des altérations de données | `jet` | Après un incident technique |
| Message ou langage | 0.15 | Le joueur tente de décoder ou de traduire les séquences | `jet` | Après une tentative de décodage |

### Lecture

- Une famille est déjà corrélée aux synchronisations ; les deux autres restent
  ouvertes.
- Il ne faut pas les réduire toutes à la même explication.
- Une séquence peut être à la fois une trace et un message : le candidat retenu
  indique ce que le MJ privilégie, pas tout ce que la scène contient.

## Question : que veut l'association contactée ?

Candidats mutuellement exclusifs :

| Candidat | Poids | Déclencheur | Effet | Éligibilité |
|---|---:|---|---|---|
| Aider ou protéger | 0.35 | Le joueur demande une protection, un relais ou une aide juridique | `jet` | Après une demande explicite |
| Documenter ou enquêter | 0.30 | Le joueur partage des preuves, un témoignage ou une transcription | `jet` | Après un partage d'informations |
| Recruter ou instrumentaliser | 0.20 | Le joueur demande des ressources, un hébergement ou une sortie | `jet` | Après une demande de moyens |
| Tester le groupe pour un tiers | 0.15 | Le joueur enquête sur les financements ou les contacts de l'association | `jet` | Après une enquête sur l'association |

**Délai de réponse : 72 heures in-game maximum.** Le MJ annonce ce délai au
moment du contact. Passé ce délai, la réponse est considérée comme absente ou
insuffisante : le groupe doit avancer sans elle. Une seule relance est possible,
sans prolonger le délai. Pas d'attente infinie, pas de réponse qui arrive
miraculeusement au dernier moment.

### Lecture

- Un accusé de réception n'est pas un engagement.
- L'association peut être sincère, prudente, intéressée ou manipulée.
- Le délai est une contrainte de fiction : il pousse le groupe à décider, pas à
  attendre un sauveur.

## Rappel

Le MJ ne révèle ni les poids, ni les candidats, ni les facettes, ni le fait qu'un
tirage a eu lieu. Il narre une conséquence. Une question résolue est définitive
pour cette conversation : pas de re-tirage, pas de contradiction, pas de fichier
de vérité partagé.
