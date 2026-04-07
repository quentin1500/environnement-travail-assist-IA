# Cas d'usage : Création de jeu de rôle assistée par IA

> **Profil** : Maître du jeu, auteur, créateur de contenu — qui veut construire un univers riche, cohérent et évolutif, sans être développeur.

---

## Le contexte

Créer un jeu de rôle, c'est jongler avec des dizaines de documents : lore, personnages, règles, cartes, scénarios. VS Code + Copilot devient un **atelier d'écriture intelligent**, capable de générer, reformuler, compléter et maintenir la cohérence de tout cet univers.

Le projet est simplement un **dossier de fichiers texte** (Markdown, `.txt`, `.json`), versionné sur GitHub.

---

## Structure de dossier recommandée

```
mon-univers-jdr/
├── univers/
│   ├── description-monde.md       ← ambiance, géographie, histoire
│   ├── factions.md                ← groupes, alliances, conflits
│   └── cosmologie.md              ← magie, dieux, règles du monde
├── personnages/
│   ├── _template-personnage.md    ← modèle réutilisable
│   ├── aldric-le-forgeron.md
│   └── syla-magicienne.md
├── scenarios/
│   ├── _template-scenario.md
│   └── session-01-la-crypte.md
├── regles/
│   └── systeme-de-jeu.md
└── visuels/
    └── descriptions-atmospheriques.md  ← descriptions textuelles de lieux/scènes
```

---

## Templates clés

### Template — Fiche de personnage (`_template-personnage.md`)

```markdown
# [Nom du personnage]

**Race / Espèce** :
**Rôle** : (allié / antagoniste / neutre)
**Âge apparent** :
**Lieu d'origine** :

## Apparence
<!-- Description physique en 3-5 phrases, ce qu'on remarque en premier -->

## Personnalité
<!-- 3 traits dominants + 1 faille -->

## Histoire
<!-- Passé synthétique en quelques lignes -->

## Motivations
- Objectif principal :
- Peur secrète :
- Ce qu'il/elle ne ferait jamais :

## Relations
- Avec les joueurs :
- Avec d'autres PNJ :

## Accroches scénaristiques
<!-- 2-3 façons dont ce personnage peut entrer dans un scénario -->
```

### Template — Scénario (`_template-scenario.md`)

```markdown
# [Titre de la session]

**Ton** : (investigation / action / horreur / exploration…)
**Durée estimée** : X heures
**Prérequis** : (quels événements doivent avoir eu lieu avant)

## Accroche
<!-- Ce que les joueurs voient/entendent au début -->

## Objectif des joueurs
<!-- Ce qu'ils doivent accomplir -->

## Structure (3 actes)
### Acte 1 — Mise en place
### Acte 2 — Complication
### Acte 3 — Résolution

## PNJ impliqués
## Lieux clés
## Retournements possibles
## Fins alternatives
```

---

## Usages de Copilot dans ce contexte

### Générer du contenu à la demande
Dans le chat Copilot : *« À partir du template personnage, génère un marchand louche dans un univers steampunk »*. Copilot remplit le template en restant cohérent avec votre univers si les fichiers de contexte sont ouverts.

### Maintenir la cohérence
En gardant `description-monde.md` et `factions.md` ouverts, Copilot lit le contexte et évite les contradictions quand vous lui demandez de créer un nouveau PNJ.

### Écriture de descriptions atmosphériques
*« Décris l'entrée d'une taverne dans une ville portuaire en décrépitude, ambiance dark fantasy, 4 phrases »*. Idéal pour alimenter `descriptions-atmospheriques.md`.

### Reformulation et variation
*« Réécris ce paragraphe de manière plus menaçante »* ou *« Propose 3 versions différentes de cette réplique de PNJ »*.

### Génération de tables aléatoires
*« Génère une table de 10 événements aléatoires pour une traversée de forêt hostile »*. Copilot produit une liste Markdown prête à l'emploi.

---

## Sauvegarde et collaboration sur GitHub

Versionner sur GitHub permet de :
- **Retrouver une ancienne version** d'un scénario qu'on a modifié
- **Collaborer** avec d'autres MJ ou co-auteurs sur le même univers
- **Avoir une archive cloud** accessible depuis n'importe où

Le workflow est identique à celui du développeur :
```
git add .
git commit -m "Ajout du personnage Syla et du scénario session-02"
git push
```

---

## Ce que ça change concrètement

- Un univers **cohérent et organisé**, pas des notes éparpillées dans des fichiers Word
- Du contenu généré **en quelques secondes**, à affiner plutôt qu'à créer de zéro
- Un **historique complet** de l'évolution de l'univers au fil des sessions
