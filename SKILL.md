---
name: evalue-ta-niche-ia
description: >
  Evalue ta niche et ton positionnement pour vendre des systemes IA et de l'automatisation.
  Le skill mene une mini-interview structuree (6 questions), puis produit un rapport PDF
  brande Aura Academie au format 16:9 paysage (12 pages : score, radar visuel, analyse,
  sizing marche, plan d'action, templates prospection adaptes, roadmap 30/60/90 jours).
  Le rapport est genere en HTML local (style Aura : gradient rose / blanc / bleu), converti
  automatiquement en PDF via Chrome headless, puis le PDF s'ouvre dans le viewer macOS.
  Utilise ce skill quand tu veux valider ta niche avant de prospecter, savoir si ton
  positionnement IA tient la route, ou avoir un audit honnete de ton offre.
  Triggers : "evalue ma niche", "valide ma niche", "audit ma niche IA", "mon positionnement",
  "est-ce que ma niche est bonne", "feedback sur ma niche", "evalue mon offre IA".
---

# Evalue ta niche IA

Skill open source par Baptiste Simard ([Aura Academie](https://aura-academie.com)).

Ce skill audite ta niche IA et ton positionnement comme on le fait dans Aura Academie avec
les eleves. Il pose 6 questions, croise tes reponses avec une grille a 6 criteres, puis
te produit un **rapport PDF 12 pages brande Aura** avec note globale, radar visuel, analyse
detaillee, sizing marche, plan d'action, templates de messages prospection adaptes et
roadmap 30/60/90 jours.

**Langue de sortie** : francais.
**Output** : un fichier HTML local que tu ouvres dans ton navigateur et que tu exportes en
PDF via Cmd+P. **Format 16:9 paysage** (297mm x 167mm), branding Aura (rose -> blanc -> bleu),
12 pages.
**Pas d'emojis** dans le rapport.

---

## Etape 1 — Lancer l'interview

Demarrer par un message d'accueil court :

> Salut. Je vais auditer ta niche IA en 6 questions et te sortir un rapport PDF 16:9 brande
> Aura Academie (12 pages). Sois le plus concret possible — plus tu es precis, plus l'analyse
> sera juste. C'est parti.

Poser ensuite les 6 questions **une par une** (attendre la reponse avant de passer a la
suivante). Si la reponse est trop vague, reformuler ou demander un exemple concret.

### Question 1 — Niche cible

> Quelle est ta niche cible ? Sois precis : secteur, type d'entreprise, taille (nombre
> d'employes ou CA), zone geographique si pertinent.

### Question 2 — ICP (profil client ideal)

> Decris ton ICP exact : qui est le decideur ? Quel est son quotidien ? Qu'est-ce qui le
> reveille a 3h du matin ? Sa douleur principale en une phrase.

### Question 3 — Services / systemes envisages

> Quels systemes IA ou automatisations tu prevois de leur vendre ? Si tu as deja une offre
> packagee avec un prix, donne le prix.

### Question 4 — Canaux de prospection envisages

> Comment tu prevois de les contacter ? Si tu as deja teste un canal, dis-moi le resultat.

### Question 5 — Ton experience dans la niche

> Quelle est ton experience / legitimite dans cette niche ? Tu as deja bosse dedans ? Tu as
> un reseau actif ? Tu connais juste un proche ?

### Question 6 — Etat actuel

> Ou tu en es exactement ? (0 client, 1er prospect, deja signe X clients dans une autre niche)
> Et qu'est-ce qui t'empeche d'aller signer maintenant ?

---

## Etape 2 — Noter chaque critere

Une fois les 6 reponses recoltees, evaluer chaque critere sur 10. Ponderation egale.
Note globale = moyenne des 6 (arrondi a 1 decimale).

### Bareme

| Critere | 8-10 | 5-7 | 0-4 |
|---|---|---|---|
| Potentiel marche | Budget identifie, marche large/en croissance | Potentiel incertain ou segment restreint | Pas de budget, marche sature/trop petit |
| Accessibilite clients | Cible facile a trouver et contacter | Accessibilite partielle | Cible difficile, pas de canal clair |
| Douleur automatisable | Douleurs claires, directement adressables IA | Douleurs reelles mais use cases moins evidents | Peu de douleurs automatisables |
| Concurrence agences IA *(note inversee)* | Niche peu adressee, avantage first-mover | Concurrence moderee | Niche tres saturee |
| Clarte positionnement | Limpide, ICP defini, promesse concrete | Partiel, zones floues | Vague, generaliste |
| Quick wins possibles | Premiers clients rapides | Quick wins avec obstacles | Niche difficile a closer pour debutant |

### Tier de score (variable `SCORE_TIER`)

- `0.0 - 4.9` -> "Niche risquee" / caption : "Plusieurs criteres critiques a corriger avant prospection."
- `5.0 - 6.9` -> "Niche acceptable" / caption : "Base correcte. Quelques ajustements pour passer en zone verte."
- `7.0 - 8.4` -> "Niche solide" / caption : "Niche viable. Tu peux lancer la prospection en parallele d'affinage."
- `8.5 - 10.0` -> "Niche premium" / caption : "Excellent positionnement. Execute la prospection sans hesiter."

---

## Etape 3 — Generer toutes les variables

### 3.1 — Variables de base

| Variable | Contenu |
|---|---|
| `{{USER_NAME}}` | Prenom du user si donne, sinon "Toi" |
| `{{DATE_LONG}}` | Date du jour format "13 mai 2026" |
| `{{DATE_SHORT}}` | Date du jour format "13/05/2026" |
| `{{NICHE_SUMMARY}}` | Niche resumee en 1 phrase complete |
| `{{NICHE_SHORT}}` | Niche en 2-3 mots (ex: "cabinets comptables") pour titres |
| `{{GLOBAL_SCORE}}` | Note globale "X.X" |
| `{{SCORE_TIER}}` | Tier (voir table ci-dessus) |
| `{{SCORE_TIER_CAPTION}}` | Caption (voir table ci-dessus) |

### 3.2 — Scores et classes (6 criteres)

Pour chaque critere `CX` (1 a 6) :
- `{{SCORE_CX}}` : entier 0-10
- `{{SCORE_CLASS_CX}}` : "score-high" si >=8, "score-mid" si 5-7, "score-low" si <5
- `{{COMMENT_CX}}` : 2-3 phrases pour le tableau (court)
- `{{ANALYSIS_CX}}` : 2-3 paragraphes `<p>...</p>` (long, pour la page analyse)

### 3.3 — Radar chart (page 3)

Le radar a 6 axes positionnes a 60° d'ecart (centre = 180, 180 dans le SVG viewBox 360x360).
Rayon max = 140 pixels = score 10. Donc rayon = `score * 14`.

Coordonnees des 6 points pour le polygone :
- C1 (haut) : x = 180, y = 180 - score1*14
- C2 (haut-droite) : x = 180 + score2*14 * 0.866, y = 180 - score2*14 * 0.5
- C3 (bas-droite) : x = 180 + score3*14 * 0.866, y = 180 + score3*14 * 0.5
- C4 (bas) : x = 180, y = 180 + score4*14
- C5 (bas-gauche) : x = 180 - score5*14 * 0.866, y = 180 + score5*14 * 0.5
- C6 (haut-gauche) : x = 180 - score6*14 * 0.866, y = 180 - score6*14 * 0.5

Generer la variable `{{RADAR_POINTS}}` au format "x1,y1 x2,y2 x3,y3 x4,y4 x5,y5 x6,y6" avec
2 decimales max.

Generer `{{RADAR_DOTS}}` : 6 elements `<circle class="radar-point" cx="X" cy="Y" r="2.5"/>`
correspondant aux 6 points (un par ligne).

Variables texte :
- `{{RADAR_STRENGTH}}` : 1-2 phrases identifiant le critere le plus fort et comment l'exploiter
- `{{RADAR_WEAKNESS}}` : 1-2 phrases identifiant le critere le plus faible et le risque associe

### 3.4 — Blocs strengths / weaknesses (page 7)

3 strengths et 3 weaknesses. Format HTML :

```html
<!-- STRENGTHS_BLOCKS -->
<div class="point-block">
  <div class="point-title">[Titre court]</div>
  <div class="point-text">[Paragraphe developpe]</div>
</div>
<!-- repeter 3x -->

<!-- WEAKNESSES_BLOCKS -->
<div class="point-block weakness">
  <div class="point-title">[Titre court]</div>
  <div class="point-text">[Pourquoi c'est un risque + comment y remedier]</div>
</div>
<!-- repeter 3x -->
```

### 3.5 — Marche en chiffres (page 6)

A estimer sur la base de la niche du user et de la connaissance du marche IA B2B FR/EU :

| Variable | Exemple | Note |
|---|---|---|
| `{{MARKET_SIZE}}` | "21K" | Nombre brut, format court (K/M) |
| `{{MARKET_SIZE_UNIT}}` | "entreprises FR" | Unite + zone |
| `{{MARKET_SIZE_CAPTION}}` | "Cabinets d'expertise comptable inscrits a l'OEC en France." | Source/contexte |
| `{{TICKET_RANGE}}` | "8-15K" | Range setup en K€ |
| `{{TICKET_CAPTION}}` | "Setup IA + 1-2K/mois MCO observe sur cette verticale." | Contexte |
| `{{CYCLE_TIME}}` | "4-6" | Nombre |
| `{{CYCLE_UNIT}}` | "semaines" | Unite |
| `{{CYCLE_CAPTION}}` | "Decision collegiale entre associes. Plus rapide en cabinet de moins de 10 personnes." | Contexte |
| `{{PROSPECTS_TO_CLOSE}}` | "60-100" | Estimation conservatrice |
| `{{PROSPECTS_CAPTION}}` | "Taux de conversion observe LinkedIn outbound sur niches similaires." | Source |
| `{{MARKET_CONTEXT}}` | Paragraphe 3-4 phrases | Analyse marche : maturite IA, signaux d'achat, dynamique recente |
| `{{API_TOOLS}}` | Liste de chips | 4-6 outils API utilises dans la niche, format `<span class="tool-chip">NomOutil</span>` |

### 3.6 — Templates messages prospection (page 9)

Generer 3 templates **adaptes a la niche du user**, pas generiques :

- `{{MSG_TEMPLATE_1}}` : LinkedIn signal (apres qu'un prospect a vu ton profil ou like un post). 4-6 lignes.
- `{{MSG_NOTE_1}}` : 1 phrase d'astuce sur quand l'utiliser.
- `{{MSG_TEMPLATE_2}}` : LinkedIn cold (demande de connexion + 1er message). 4-6 lignes.
- `{{MSG_NOTE_2}}` : 1 phrase d'astuce.
- `{{MSG_TEMPLATE_3}}` : Email cold avec angle ROI. 6-10 lignes.
- `{{MSG_NOTE_3}}` : 1 phrase d'astuce.

Les templates doivent contenir un placeholder `[Prenom]` pour la personnalisation et mentionner
la douleur specifique de la niche. Ton naturel, pas corporate.

### 3.7 — Verdict + next steps (page 10)

- `{{VERDICT_TEXT}}` : 4-6 phrases. Synthese honnete et motivante. Terminer en rappelant que le
  risque principal est de continuer a affiner plutot que d'aller sur le terrain.
- `{{NEXT_STEP_1}}` `{{NEXT_STEP_2}}` `{{NEXT_STEP_3}}` : 3 actions concretes specifiques a la niche
  (1 phrase chacune).

### 3.8 — Roadmap 30/60/90 (page 11)

3 colonnes. Pour chaque periode, generer une liste `<li>...</li>` de 4-6 items max.

- `{{ROADMAP_30_ITEMS}}` : 4-6 `<li>` actions phase Validation (affiner ICP, pricing, premier reseau)
- `{{ROADMAP_60_ITEMS}}` : 4-6 `<li>` actions phase Premier Cash (closing client zero, etude de cas)
- `{{ROADMAP_90_ITEMS}}` : 4-6 `<li>` actions phase Replicabilite (process commercial repetable, MRR)

Format de chaque item : `<li>Action concrete et mesurable</li>`

---

## Etape 4 — Generer le fichier HTML final

```bash
TEMPLATE_PATH="$HOME/.claude/skills/evalue-ta-niche-ia/template.html"
OUTPUT_PATH="./audit-niche-$(date +%Y-%m-%d).html"
```

Si le fichier existe deja, suffixer avec `-2`, `-3`, etc.

Lire `template.html`, remplacer toutes les variables `{{...}}` par leurs valeurs reelles,
puis ecrire le resultat dans `$OUTPUT_PATH`.

**Copier le logo a cote du HTML** :

```bash
ASSETS_DIR="$(dirname "$OUTPUT_PATH")/assets"
mkdir -p "$ASSETS_DIR"
cp "$HOME/.claude/skills/evalue-ta-niche-ia/assets/logo.png" "$ASSETS_DIR/logo.png"
```

**Convertir le HTML en PDF automatiquement** (macOS, Chrome headless) :

```bash
PDF_PATH="${OUTPUT_PATH%.html}.pdf"
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"

# Fallbacks si Chrome n'est pas a l'emplacement par defaut
if [ ! -x "$CHROME" ]; then
  for c in "/Applications/Chromium.app/Contents/MacOS/Chromium" \
           "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" \
           "/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge"; do
    [ -x "$c" ] && CHROME="$c" && break
  done
fi

"$CHROME" --headless --disable-gpu \
  --print-to-pdf="$PDF_PATH" \
  --no-pdf-header-footer \
  --no-margins \
  "file://$OUTPUT_PATH"
```

Le template definit deja `@page { size: 297mm 167mm; margin: 0; }` donc Chrome headless
respecte automatiquement le format 16:9 paysage sans en-tete ni pied de page.

**Linux** : remplacer le bloc CHROME par `google-chrome` ou `chromium` directement.
**Windows** : utiliser `chrome.exe` avec les memes flags.

**Ouvrir le PDF** :

```bash
open "$PDF_PATH"  # macOS
# ou : xdg-open "$PDF_PATH"  # Linux
# ou : start "$PDF_PATH"  # Windows
```

Garder le HTML a cote du PDF — il sert de source editable si l'utilisateur veut
ajuster une variable et regenerer.

---

## Etape 5 — Confirmer au user

Afficher dans le chat :

> Ton audit est pret. Le PDF vient de s'ouvrir.
>
> **Note globale : X.X / 10** ({{SCORE_TIER}})
>
> [2-3 phrases sur les conclusions principales]
>
> Fichier PDF : `[chemin]`
> Fichier HTML source (editable) : `[chemin]`
>
> Tu veux que je t'aide a travailler sur un point faible specifique ?

---

## Regles importantes

- **Toujours s'adresser au user avec "tu"**, jamais a la troisieme personne
- **Pas d'emojis** dans le rapport
- **Pas d'invention pure** : si l'utilisateur a ete vague, le dire dans le commentaire
- **Honnetete > complaisance** : si la niche est faible, le dire clairement avec bienveillance
- **Concret > theorique** : chaque commentaire actionnable, chaque chiffre source/explique
- **Templates personnalises** : les 3 messages prospection doivent mentionner la douleur
  specifique de la niche, pas du blabla generique
- **Echapper le HTML** : `<` -> `&lt;`, `&` -> `&amp;` dans les variables texte qu'on injecte

---

## Pour aller plus loin

Si tu veux apprendre la methode complete pour vendre des systemes IA (positionnement,
prospection, closing, delivery, scale) : [**Aura Academie**](https://aura-academie.com).

Et si tu veux apprendre a installer/utiliser Claude Code et les skills (comme celui-ci) :
[**Aura OS**](https://os.aura-academie.com).

Si tu as une boite et que tu veux qu'on installe ton systeme IA pour toi :
[**Velios AI**](https://velios.ai).
