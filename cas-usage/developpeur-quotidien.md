# Cas d'usage : Développeur au quotidien

> **Profil** : Développeur (junior ou confirmé) travaillant sur des projets réels — web, scripts, APIs, outils internes.

---

## Le contexte

Un développeur passe sa journée à lire du code, en écrire, corriger des bugs, et documenter. GitHub Copilot dans VS Code devient un **collègue silencieux toujours disponible**, qui accélère chaque étape sans remplacer le raisonnement.

---

## Usages typiques

### 1. Complétion de code répétitif
Écrire des structures similaires (boucles, validations, appels API) est fastidieux. Copilot les génère en une pression de `Tab`.

**Exemple** : taper `# Fonction qui valide un email` suffit pour obtenir une implémentation complète.

### 2. Génération de tests unitaires
Sélectionner une fonction → clic droit → **« Copilot : Générer des tests »**. Copilot produit des cas de test couvrant les scénarios nominaux et les cas limites.

### 3. Explication de code inconnu
Quand on tombe sur du code legacy ou d'un collègue : sélection + **« Expliquer ce code »**. Copilot résume en langage naturel ce que fait le bloc.

### 4. Refactoring rapide
Demander dans le chat : *« Simplifie cette fonction, elle est trop longue »* ou *« Traduis ce code de JavaScript vers Python »*.

### 5. Documentation automatique
*« Ajoute des commentaires docstring à toutes les fonctions de ce fichier »* — Copilot parcourt le fichier et ajoute la documentation.

### 6. Débogage assisté
Coller un message d'erreur dans le chat Copilot suffit souvent pour obtenir une explication et une piste de correction.

---

## Workflow type d'une journée

```
Matin      → Ouvrir VS Code, ouvrir le dossier du projet (git pull pour récupérer les dernières modifications)
Journée    → Coder avec les suggestions Copilot, utiliser le chat pour les questions bloquantes
Fin de journée → git add . / git commit -m "..." / git push pour sauvegarder
```

---

## Ce que ça change concrètement

- **Moins de temps perdu** sur Stack Overflow pour des questions basiques
- **Moins d'erreurs** de syntaxe ou d'oublis (Copilot signale souvent les incohérences)
- **Plus de concentration** sur la logique métier, pas sur le boilerplate
