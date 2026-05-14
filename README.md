# Evalue ta niche IA

> Le skill open source pour auditer ta niche IA avant de prospecter.
> Meme grille d'evaluation que celle utilisee dans Aura Academie avec les eleves.
> Genere un rapport PDF brande Aura.

Tu hesites sur ta niche ? Tu as un positionnement IA mais tu doutes ? Ce skill te pose
6 questions, croise tes reponses avec une grille a 6 criteres (potentiel marche,
accessibilite, douleur automatisable, concurrence, clarte du positionnement, quick wins),
et te sort **un rapport PDF de 7 pages brande Aura** avec note globale, analyse, points
forts, points faibles et plan d'action.

**Sortie** : un PDF brande Aura (gradient rose -> blanc -> bleu, format 16:9 paysage)
genere automatiquement via Chrome headless. Le HTML source reste a cote si tu veux
editer une variable et regenerer.
**Duree** : 5-10 minutes.
**Cout** : gratuit (faut juste avoir Claude Code + Chrome installes).

---

## Installation (2 minutes)

### Pre-requis

Avoir **Claude Code** installe sur ton Mac ou Windows.
Si c'est pas le cas → [os.aura-academie.com](https://os.aura-academie.com) pour apprendre
a l'installer pas a pas.

### Etape 1 — Cloner le repo

Ouvre ton terminal et tape :

```bash
git clone https://github.com/BapetouX/evalue-ta-niche-ia.git ~/.claude/skills/evalue-ta-niche-ia
```

Si tu n'as pas `git`, telecharge le ZIP du repo depuis GitHub, dezippe-le, et place le
dossier `evalue-ta-niche-ia` dans `~/.claude/skills/`.

### Etape 2 — Lancer l'audit

Dans Claude Code, tape simplement :

```
evalue ma niche
```

Le skill se declenche automatiquement et te pose les 6 questions une par une.

### Etape 3 — Le PDF est genere automatiquement

Le skill convertit le HTML en PDF via Chrome headless et ouvre le PDF directement.
Le HTML source reste a cote si tu veux ajuster une variable et regenerer.

Pre-requis : avoir **Google Chrome** (ou Chromium / Brave / Edge) installe.

---

## Ce que tu vas recevoir

Un rapport PDF de **7 pages brande Aura Academie** :

1. **Couverture** : niche evaluee + date
2. **Note globale + tableau de scoring** des 6 criteres
3-4. **Analyse detaillee** sur chaque critere (raisonnement, signaux, risques)
5. **Points forts + points faibles** (3 chacun)
6. **Plan d'action** : 6 leviers a activer cette semaine
7. **Verdict + prochaines etapes** + page CTA Aura Academie

---

## Les 6 criteres

| Critere | Question posee |
|---|---|
| Potentiel marche | Les entreprises de cette niche ont-elles du budget IA ? |
| Accessibilite clients | Peux-tu les atteindre facilement ? |
| Douleur automatisable | Leurs problemes se pretent-ils a l'IA ? |
| Concurrence agences IA | La niche est-elle deja saturee ? |
| Clarte du positionnement | Ton angle est-il limpide ? |
| Quick wins possibles | Peux-tu signer rapidement ? |

---

## Comment fonctionne l'analyse

Le skill ne fait pas de recherche web — il analyse :
1. Les **6 reponses** que tu donnes en interview
2. La **grille bareme** integree (seuils 8-10 / 5-7 / 0-4)
3. La **connaissance generale** de Claude sur le marche IA B2B France/Europe

C'est de l'analyse experte basee sur la grille + le savoir de Claude. Le rapport est
honnete : si ta niche est faible, c'est dit clairement.

---

## Pour aller plus loin

- **Apprendre a installer et utiliser Claude Code** (et des skills comme celui-ci) → [Aura OS](https://os.aura-academie.com)
- **Apprendre a vendre des systemes IA en B2B** → [Aura Academie](https://aura-academie.com)
- **Tu as une boite et tu veux qu'on installe ton systeme IA pour toi** → [Velios AI](https://velios.ai)

---

## Licence

MIT. Fork, fais evoluer, partage.

---

*Cree par [Baptiste Simard](https://www.instagram.com/bapt.autoai/) — fondateur Aura Academie + Velios AI.*
