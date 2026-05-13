---
name: evalue-ta-niche-ia
description: >
  Evalue ta niche et ton positionnement pour vendre des systemes IA et de l'automatisation.
  Le skill mene une mini-interview structuree (6 questions), puis produit un rapport PDF
  brande Aura Academie avec une note globale /10, des sous-scores par critere (potentiel
  marche, accessibilite, douleur automatisable, concurrence, clarte du positionnement,
  quick wins), une analyse detaillee, les points forts, les points a ameliorer et un plan
  d'action.
  Le rapport est genere en HTML local (style Aura : gradient rose / blanc / bleu) puis
  s'ouvre automatiquement dans le navigateur ; l'utilisateur fait Cmd+P pour l'enregistrer
  en PDF.
  Utilise ce skill quand tu veux valider ta niche avant de prospecter, savoir si ton
  positionnement IA tient la route, ou avoir un audit honnete de ton offre.
  Triggers : "evalue ma niche", "valide ma niche", "audit ma niche IA", "mon positionnement",
  "est-ce que ma niche est bonne", "feedback sur ma niche", "evalue mon offre IA".
---

# Evalue ta niche IA

Skill open source par Baptiste Simard ([Aura Academie](https://aura-academie.com)).

Ce skill audite ta niche IA et ton positionnement comme on le fait dans Aura Academie avec
les eleves. Il pose 6 questions, croise tes reponses avec une grille a 6 criteres, puis
te produit un **rapport PDF brande Aura** avec note globale, analyse, points forts, points
faibles et plan d'action.

**Langue de sortie** : francais.
**Output** : un fichier HTML local que tu ouvres dans ton navigateur et que tu exportes en
PDF via Cmd+P. **Format 16:9 paysage** (297mm x 167mm), branding Aura (rose -> blanc -> bleu),
8 pages.
**Pas d'emojis** dans le rapport.

---

## Etape 1 — Lancer l'interview

Demarrer par un message d'accueil court :

> Salut. Je vais auditer ta niche IA en 6 questions et te sortir un rapport PDF 16:9 brande
> Aura Academie. Sois le plus concret possible — plus tu es precis, plus l'analyse sera
> juste. C'est parti.

Poser ensuite les 6 questions **une par une** (attendre la reponse avant de passer a la
suivante). Si la reponse est trop vague, reformuler ou demander un exemple concret avant
de continuer.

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

Une fois les 6 reponses recoltees, evaluer chaque critere sur 10. Ponderation egale. Note
globale = moyenne des 6 (arrondi a 1 decimale).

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

## Etape 3 — Generer le rapport HTML

### 3.1 — Preparer toutes les variables

Pour chaque variable, generer le texte exact (en francais, sans emoji, ton bienveillant
mais direct, toujours s'adresser au user avec "tu") :

| Variable | Contenu |
|---|---|
| `{{USER_NAME}}` | Prenom du user s'il a ete donne, sinon "Toi" |
| `{{DATE_LONG}}` | Date du jour format "13 mai 2026" |
| `{{DATE_SHORT}}` | Date du jour format "13/05/2026" |
| `{{NICHE_SUMMARY}}` | Niche resumee en une phrase concise (ex : "Agences immobilieres independantes en France, 5-20 personnes") |
| `{{GLOBAL_SCORE}}` | Note globale, format "X.X" |
| `{{SCORE_C1}}` a `{{SCORE_C6}}` | Note de chaque critere (entier 0-10) |
| `{{SCORE_CLASS_C1}}` a `{{SCORE_CLASS_C6}}` | "score-high" si >=8, "score-mid" si 5-7, "score-low" si <5 |
| `{{COMMENT_C1}}` a `{{COMMENT_C6}}` | Commentaire court 2-3 phrases pour le tableau |
| `{{ANALYSIS_C1}}` a `{{ANALYSIS_C6}}` | Analyse longue 2-3 paragraphes `<p>...</p>` |
| `{{STRENGTHS_BLOCKS}}` | 3 blocs `<div class="point-block">...</div>` pour les points forts |
| `{{WEAKNESSES_BLOCKS}}` | 3 blocs `<div class="point-block weakness">...</div>` pour les points faibles |
| `{{VERDICT_TEXT}}` | Paragraphe de synthese honnete et motivant |
| `{{NEXT_STEP_1}}` `{{NEXT_STEP_2}}` `{{NEXT_STEP_3}}` | 3 actions concretes specifiques a la niche |

### 3.2 — Format des blocs strengths / weaknesses

Pour chaque point fort :
```html
<div class="point-block">
  <div class="point-title">[Titre court du point fort]</div>
  <div class="point-text">[Paragraphe developpe expliquant ce qui est solide]</div>
</div>
```

Pour chaque point faible (3 max) :
```html
<div class="point-block weakness">
  <div class="point-title">[Titre court du point faible]</div>
  <div class="point-text">[Paragraphe : pourquoi c'est un risque + comment y remedier]</div>
</div>
```

### 3.3 — Format des analyses par critere

Chaque `{{ANALYSIS_CX}}` doit etre 2-3 paragraphes `<p>...</p>` :

```html
<p>Premier paragraphe : raisonnement derriere la note.</p>
<p>Deuxieme paragraphe : signaux concrets observes + risques.</p>
```

### 3.4 — Generer le fichier HTML final

Lire le template :

```bash
TEMPLATE_PATH="$HOME/.claude/skills/evalue-ta-niche-ia/template.html"
OUTPUT_PATH="./audit-niche-$(date +%Y-%m-%d).html"
```

Si le fichier existe deja, suffixer avec `-2`, `-3`, etc.

Lire `template.html`, remplacer toutes les variables `{{...}}` par leurs valeurs reelles,
puis ecrire le resultat dans `$OUTPUT_PATH`. Utiliser l'outil Edit ou Write apres avoir lu
le template via Read.

**IMPORTANT** : Le HTML reference `assets/logo.png`. Copier le logo a cote du HTML :

```bash
ASSETS_DIR="$(dirname "$OUTPUT_PATH")/assets"
mkdir -p "$ASSETS_DIR"
cp "$HOME/.claude/skills/evalue-ta-niche-ia/assets/logo.png" "$ASSETS_DIR/logo.png"
```

### 3.5 — Ouvrir le rapport dans le navigateur

```bash
open "$OUTPUT_PATH"  # macOS
# ou : xdg-open "$OUTPUT_PATH"  # Linux
# ou : start "$OUTPUT_PATH"  # Windows
```

---

## Etape 4 — Confirmer au user

Afficher dans le chat :

> Ton audit est pret. Le rapport vient de s'ouvrir dans ton navigateur.
>
> **Note globale : X.X / 10**
>
> [2-3 phrases sur les conclusions principales]
>
> **Pour le sauvegarder en PDF (format 16:9)** :
> 1. Dans le navigateur, fais Cmd+P (Mac) ou Ctrl+P (Windows)
> 2. Choisis "Enregistrer en PDF" comme destination
> 3. Mets l'orientation sur **Paysage**
> 4. Dans "Mise en page" / "Format papier" : choisis **Personnalise** -> 297mm x 167mm (ou choisis "A4 paysage" si Personnalise n'est pas dispo)
> 5. Decoche "En-tetes et pieds de page"
> 6. Clique sur "Enregistrer"
>
> Tu veux que je t'aide a travailler sur un point faible specifique ?

---

## Regles importantes

- **Toujours s'adresser au user avec "tu"**, jamais a la troisieme personne
- **Pas d'emojis** dans le rapport
- **Pas d'invention** : si l'utilisateur a ete vague sur un critere, le dire dans le commentaire
  ("Tu n'as pas precise X, ce qui limite ma capacite a evaluer Y")
- **Honnetete > complaisance** : si la niche est faible, le dire clairement avec bienveillance
- **Concret > theorique** : chaque commentaire doit etre actionnable
- **Rester ancre dans le marche IA/automation B2B en France et en Europe**
- **Texte HTML-safe** : echapper les caracteres speciaux (`<` -> `&lt;`, `&` -> `&amp;`) dans
  les variables qu'on injecte

---

## Pour aller plus loin

Si tu veux apprendre la methode complete pour vendre des systemes IA (positionnement,
prospection, closing, delivery, scale) : [**Aura Academie**](https://aura-academie.com).

Et si tu veux apprendre a installer/utiliser Claude Code et les skills (comme celui-ci) :
[**Aura OS**](https://os.aura-academie.com).

Si tu as une boite et que tu veux qu'on installe ton systeme IA pour toi :
[**Velios AI**](https://velios.ai).
