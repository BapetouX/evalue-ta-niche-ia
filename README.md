# Evalue ta niche IA

> Le skill open source pour auditer ta niche IA avant de prospecter.
> Meme grille d'evaluation que celle utilisee dans Aura Academy avec les eleves.

Tu hesites sur ta niche ? Tu as un positionnement IA mais tu doutes ? Ce skill te pose
6 questions, croise tes reponses avec une grille a 6 criteres (potentiel marche,
accessibilite, douleur automatisable, concurrence, clarte du positionnement, quick wins),
et te sort un rapport complet avec note globale, analyse, points forts, points faibles
et plan d'action.

**Sortie** : un fichier Markdown local que tu peux relire, partager, imprimer.
**Duree** : 5-10 minutes.
**Cout** : gratuit (faut juste avoir Claude Code installe).

---

## Installation (2 minutes)

### Pre-requis

Avoir **Claude Code** installe sur ton Mac ou Windows.
Si c'est pas le cas → [os.aura-academie.com](https://os.aura-academie.com) pour apprendre
a l'installer pas a pas.

### Etape 1 — Cloner le repo

Ouvre ton terminal et tape :

```bash
git clone https://github.com/baptiste-simard/evalue-ta-niche-ia.git ~/.claude/skills/evalue-ta-niche-ia
```

Si tu n'as pas `git`, telecharge le ZIP du repo depuis GitHub, dezippe-le, et place le
dossier `evalue-ta-niche-ia` dans `~/.claude/skills/`.

### Etape 2 — Verifier

Dans Claude Code, tape :

```
/skills
```

Tu dois voir `evalue-ta-niche-ia` dans la liste.

### Etape 3 — Lancer l'audit

Dans Claude Code, tape simplement :

```
evalue ma niche
```

Le skill se declenche automatiquement et te pose les 6 questions une par une.

---

## Ce que tu vas recevoir

Un fichier `audit-niche-AAAA-MM-JJ.md` dans ton dossier courant, avec :

- **Note globale /10** + sous-scores par critere
- **Analyse detaillee** sur chaque critere (raisonnement, signaux, risques)
- **Ce qui est solide** dans ton positionnement actuel
- **Ce qui doit etre ameliore** (avec des pistes concretes)
- **Plan d'action — 6 leviers a activer** pour passer a la phase commerciale
- **Verdict** honnete et motivant
- **Prochaines etapes** specifiques a ta niche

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

## Pour aller plus loin

- **Apprendre a installer et utiliser Claude Code** (et des skills comme celui-ci) → [Aura OS](https://os.aura-academie.com)
- **Apprendre a vendre des systemes IA en B2B** → [Aura Academy](https://aura-academie.com)
- **Tu as une boite et tu veux qu'on installe ton systeme IA pour toi** → [Velios AI](https://velios.ai)

---

## Licence

MIT. Fork, fais evoluer, partage.

---

*Cree par [Baptiste Simard](https://www.instagram.com/bapt.autoai/) — fondateur Aura Academy + Velios AI.*
