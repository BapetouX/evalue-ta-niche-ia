---
name: evalue-ta-niche-ia
description: >
  Evalue ta niche et ton positionnement pour vendre des systemes IA et de l'automatisation.
  Le skill mene une mini-interview structuree (6 questions), puis produit un rapport complet
  avec une note globale /10, des sous-scores par critere (potentiel marche, accessibilite,
  douleur automatisable, concurrence, clarte du positionnement, quick wins), une analyse
  detaillee, les points forts, les points a ameliorer et des conseils actionnables.
  Le rapport est genere en local au format Markdown.
  Utilise ce skill quand tu veux valider ta niche avant de prospecter, savoir si ton
  positionnement IA tient la route, ou avoir un audit honnete de ton offre.
  Triggers : "evalue ma niche", "valide ma niche", "audit ma niche IA", "mon positionnement",
  "est-ce que ma niche est bonne", "feedback sur ma niche", "evalue mon offre IA".
---

# Evalue ta niche IA

Skill open source par Baptiste Simard ([Aura Academy](https://aura-academie.com)).

Ce skill audite ta niche IA et ton positionnement comme on le fait dans Aura Academy avec
les eleves. Il pose 6 questions, croise tes reponses avec une grille d'evaluation a 6 criteres,
puis te produit un rapport complet avec note globale, analyse, points forts, points faibles
et plan d'action.

**Langue de sortie** : francais.
**Output** : un fichier Markdown local que tu peux relire, partager, imprimer.
**Pas d'emojis** dans le rapport.

---

## Etape 1 — Lancer l'interview

Demarrer par un message d'accueil court :

> Salut. Je vais auditer ta niche IA en 6 questions. Sois le plus concret possible — plus tu
> es precis, plus l'analyse sera juste. C'est parti.

Poser ensuite les 6 questions **une par une** (attendre la reponse avant de passer a la suivante).
Si la reponse est trop vague, reformuler ou demander un exemple concret avant de continuer.

### Question 1 — Niche cible

> Quelle est ta niche cible ? Sois precis : secteur, type d'entreprise, taille (nombre
> d'employes ou CA), zone geographique si pertinent.
>
> Exemples : "agences immobilieres independantes en France, 5-20 personnes", "cabinets
> d'expertise comptable B2B en Ile-de-France", "coachs business sur Instagram 10K-100K
> followers".

### Question 2 — ICP (profil client ideal)

> Decris ton ICP exact : qui est le decideur ? Quel est son quotidien ? Qu'est-ce qui le
> reveille a 3h du matin ? Sa douleur principale en une phrase.

### Question 3 — Services / systemes envisages

> Quels systemes IA ou automatisations tu prevois de leur vendre ? (ex : scraper de leads,
> agent qui repond aux DM, pipeline email automatique, dashboard client, agent qui qualifie
> les RDV, etc.)
>
> Si tu as deja une offre packagee avec un prix, donne le prix.

### Question 4 — Canaux de prospection envisages

> Comment tu prevois de les contacter ? (cold email, LinkedIn outbound, salons, reseau perso,
> recommandations, contenu Instagram/LinkedIn, etc.)
>
> Si tu as deja teste un canal, dis-moi le resultat (taux de reponse, RDV obtenus).

### Question 5 — Ton experience dans la niche

> Quelle est ton experience / legitimite dans cette niche ?
> - Tu as deja bosse dedans ?
> - Tu as un reseau actif dans le secteur ?
> - Tu y arrives en autodidacte mais sans contact ?
> - Tu connais juste un proche dans la niche ?

### Question 6 — Etat actuel

> Ou tu en es exactement ? (0 client, 1er prospect chaud, deja signe X clients dans une autre
> niche, etc.) Et qu'est-ce qui t'empeche d'aller signer maintenant ?

---

## Etape 2 — Noter chaque critere

Une fois les 6 reponses recoltees, evaluer chaque critere sur 10. Pondération egale. Note globale = moyenne des 6.

### Critere 1 — Potentiel marche /10
Est-ce que les entreprises de cette niche ont du budget IA/automation ? Taille du marche
suffisante ?

- **8-10** : Niche avec budget clairement identifie, marche large ou en croissance
- **5-7** : Potentiel present mais incertain ou segment trop restreint
- **0-4** : Niche sans budget, marche sature ou trop petit

### Critere 2 — Accessibilite clients /10
Peut-on atteindre facilement ces clients ? Canaux evidents ? Identification simple ?

- **8-10** : Cible facile a trouver et a contacter
- **5-7** : Accessibilite partielle
- **0-4** : Cible difficile a atteindre, pas de canal clair

### Critere 3 — Douleur automatisable /10
Les douleurs de la niche se pretent-elles bien a l'IA/automation ? Taches repetitives,
chronophages, couteuses ?

- **8-10** : Douleurs claires, directement adressables par l'IA
- **5-7** : Douleurs reelles mais use cases moins evidents
- **0-4** : Peu de douleurs automatisables

### Critere 4 — Concurrence agences IA /10
Niche deja saturee d'agences IA ? **Note inversee** : moins de concurrence = note plus haute.

- **8-10** : Niche peu adressee, avantage first-mover
- **5-7** : Concurrence moderee, differenciation possible
- **0-4** : Niche tres saturee

### Critere 5 — Clarte du positionnement /10
ICP precis ? Promesse differenciante ? On comprend immediatement a qui il s'adresse et pourquoi
lui ?

- **8-10** : Positionnement limpide, ICP defini, promesse concrete
- **5-7** : Positionnement partiel, zones floues
- **0-4** : Positionnement vague, generaliste

### Critere 6 — Quick wins possibles /10
Peux-tu signer tes premiers clients rapidement ? Cycles courts ? Decision simple ?

- **8-10** : Premiers clients accessibles rapidement
- **5-7** : Quick wins possibles avec obstacles
- **0-4** : Niche difficile a closer pour un debutant

---

## Etape 3 — Generer le rapport

Construire le rapport complet au format Markdown.

**Structure imposee** (dans cet ordre exact) :

```markdown
# Audit de ta niche IA

**Date** : [date du jour AAAA-MM-JJ]
**Niche evaluee** : [niche en une phrase]

---

## Note globale : X.X / 10

| Critere | Note | Commentaire |
|---|---|---|
| Potentiel marche | X/10 | [2-3 phrases] |
| Accessibilite clients | X/10 | [2-3 phrases] |
| Douleur automatisable | X/10 | [2-3 phrases] |
| Concurrence agences IA | X/10 | [2-3 phrases] |
| Clarte du positionnement | X/10 | [2-3 phrases] |
| Quick wins possibles | X/10 | [2-3 phrases] |

---

## Analyse par critere

### Potentiel marche
[2-3 paragraphes : raisonnement, signaux concrets, risques]

### Accessibilite clients
[2-3 paragraphes]

### Douleur automatisable
[2-3 paragraphes]

### Concurrence agences IA
[2-3 paragraphes]

### Clarte du positionnement
[2-3 paragraphes]

### Quick wins possibles
[2-3 paragraphes]

---

## Ce qui est solide

### [Titre du point fort 1]
[Paragraphe developpe]

### [Titre du point fort 2]
[Paragraphe developpe]

### [Titre du point fort 3]
[Paragraphe developpe]

---

## Ce qui doit etre ameliore

### [Titre du point faible 1]
[Paragraphe constructif : pourquoi c'est un risque + comment y remedier]

### [Titre du point faible 2]
[Paragraphe]

### [Titre du point faible 3]
[Paragraphe]

---

## Plan d'action — 6 leviers a activer

### 1. Commencer par ton entourage
Identifie dans ton reseau proche une personne dans la niche cible et propose une demo live
sur ses vraies donnees. C'est le chemin le plus court vers ta premiere preuve sociale.

### 2. Chiffre le ROI total du systeme
Calcule ce que ton systeme rapporte au client sur 12 mois : cout horaire du decideur multiplie
par heures economisees, cout evite des erreurs, onboarding accelere, etc. Arrive face au
prospect avec un ROI annuel chiffre, conservateur et source. C'est ce qui justifie le ticket
sans negociation.

### 3. Ne te limite pas a l'offre initiale
L'horizontale que tu as choisie est un point d'entree dans une verticale. A mesure que tu
discutes avec des clients, tu identifieras d'autres douleurs et tu devras construire un
catalogue progressif. Objectif a 6-12 mois : devenir la reference IA de cette verticale.

### 4. Appuie-toi sur les plateformes ouvertes par API
Identifie les outils deja utilises par ta niche cible qui exposent une API (ex : Pennylane,
Qonto, Axonote pour la finance/compta). Vends-toi comme une surcouche intelligente du logiciel
existant plutot qu'un nouvel outil a adopter. Moins de friction a l'achat.

### 5. Definis clairement l'input et l'output du systeme
Precise ce qui entre (types de fichiers, mode d'envoi, frequence de MAJ) et ce qui sort
(interface, format de reponse, alertes auto). C'est ce qui permet au prospect de se projeter
concretement. n8n est valide pour aller vite, Claude Code permet plus de flexibilite et de
robustesse en production.

### 6. Ne promets pas 7 jours de livraison
Avant d'avoir quelque chose de replicable en production (stable, sans intervention manuelle,
sur les vraies donnees du client dans son vrai environnement), compte minimum 3 semaines. Mieux
vaut sous-promettre et sur-livrer.

---

## Verdict

[Paragraphe de synthese honnete et motivant. Donner une vision claire de l'etat actuel de la
niche. Terminer en rappelant que le risque principal est de continuer a affiner plutot que
d'aller sur le terrain.]

---

## Prochaines etapes concretes

1. [Action 1 specifique a la niche du user]
2. [Action 2]
3. [Action 3]

---

*Audit genere par le skill `evalue-ta-niche-ia` ([repo GitHub](https://github.com/baptiste-simard/evalue-ta-niche-ia)).*
*Pour aller plus loin et apprendre a vendre des systemes IA en B2B : [Aura Academy](https://aura-academie.com).*
```

---

## Etape 4 — Sauvegarder le rapport en local

Sauvegarder le rapport dans le repertoire courant de l'utilisateur :

```
./audit-niche-[AAAA-MM-JJ].md
```

Si le fichier existe deja, suffixer avec `-2`, `-3`, etc.

A la fin, afficher dans le chat :
- Le chemin du fichier genere
- La note globale
- Un resume de 2-3 phrases sur les conclusions principales
- Une question : "Tu veux que je t'aide a travailler sur un point faible specifique ?"

---

## Regles importantes

- **Toujours s'adresser au user avec "tu"**, jamais a la troisieme personne
- **Pas d'emojis** dans le rapport
- **Pas d'invention** : si l'utilisateur a ete vague sur un critere, le dire dans le commentaire ("Tu n'as pas precise X, ce qui limite ma capacite a evaluer Y")
- **Honnetete > complaisance** : si la niche est faible, le dire clairement avec bienveillance
- **Concret > theorique** : chaque commentaire doit etre actionnable
- **Rester ancre dans le marche IA/automation B2B en France et en Europe**

---

## Pour aller plus loin

Si tu veux apprendre la methode complete pour vendre des systemes IA (positionnement,
prospection, closing, delivery, scale) : [**Aura Academy**](https://aura-academie.com).

Et si tu veux apprendre a installer/utiliser Claude Code et les skills (comme celui-ci) :
[**Aura OS**](https://os.aura-academie.com).

Si tu as une boite et que tu veux qu'on installe ton systeme IA pour toi :
[**Velios AI**](https://velios.ai).
