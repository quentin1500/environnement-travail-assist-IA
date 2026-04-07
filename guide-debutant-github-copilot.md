# Guide du débutant : GitHub Copilot de A à Z

> **À qui s'adresse ce guide ?**
> À toute personne qui n'a jamais utilisé GitHub, Visual Studio Code ou un assistant de code IA. Chaque étape est expliquée simplement, sans supposer de connaissances préalables.

---

## Sommaire

1. [Comprendre les outils avant de commencer](#1-comprendre-les-outils-avant-de-commencer)
2. [Créer un compte GitHub](#2-créer-un-compte-github)
3. [Télécharger et installer Visual Studio Code](#3-télécharger-et-installer-visual-studio-code)
4. [Installer l'extension GitHub Copilot](#4-installer-lextension-github-copilot)
5. [Ouvrir un projet et utiliser Copilot](#5-ouvrir-un-projet-et-utiliser-copilot)
6. [BONUS — Sauvegarder son projet sur GitHub](#6-bonus--sauvegarder-son-projet-sur-github)

---

## 1. Comprendre les outils avant de commencer

Avant de se lancer, voici quelques définitions rapides pour ne pas être perdu.

| Terme | Ce que c'est en simple |
|---|---|
| **GitHub** | Un site web qui permet de stocker du code en ligne et de le partager. Pensez-y comme un « Google Drive pour développeurs ». |
| **Visual Studio Code (VS Code)** | Un logiciel gratuit pour écrire du code sur votre ordinateur. C'est votre espace de travail principal. |
| **Extension** | Un petit module supplémentaire qu'on ajoute dans VS Code pour lui donner de nouvelles fonctionnalités. |
| **GitHub Copilot** | Un assistant IA intégré dans VS Code qui vous aide à écrire du code en vous suggérant des lignes ou des fonctions entières. |
| **Dépôt (repository)** | Un dossier de projet hébergé sur GitHub, contenant tous vos fichiers et leur historique de modifications. |
| **Git** | Un outil qui suit l'historique des modifications de vos fichiers (comme un journal de bord de votre code). GitHub est basé sur Git. |

---

## 2. Créer un compte GitHub

### Pourquoi un compte GitHub ?
GitHub Copilot est un service de GitHub. Pour y accéder, vous avez besoin d'un compte. La création est gratuite.

### Étapes

**Étape 1 — Aller sur le site**

Ouvrez votre navigateur (Chrome, Firefox, Edge…) et allez sur :
👉 **[https://github.com](https://github.com)**

**Étape 2 — Lancer l'inscription**

Cliquez sur le bouton **« Sign up »** (en haut à droite de la page).

**Étape 3 — Remplir le formulaire**

Vous allez devoir renseigner :
- **Votre adresse e-mail** : utilisez une adresse que vous consultez régulièrement.
- **Un mot de passe** : choisissez-en un solide (mélange de lettres, chiffres et symboles).
- **Un nom d'utilisateur** : c'est votre identité publique sur GitHub (ex : `prenom-nom`). Il apparaîtra dans l'adresse de vos projets.

Cliquez sur **« Continue »** après chaque champ.

**Étape 4 — Vérification anti-robot**

GitHub vous demandera de résoudre un petit puzzle visuel pour prouver que vous n'êtes pas un robot. Suivez les instructions à l'écran.

**Étape 5 — Vérifier votre e-mail**

GitHub vous envoie un code de vérification par e-mail. Ouvrez votre boîte mail, copiez le code reçu et collez-le sur la page GitHub.

> ✅ Votre compte est créé ! Vous pouvez vous connecter sur [https://github.com](https://github.com) avec votre e-mail et mot de passe.

### Activer GitHub Copilot (abonnement)

GitHub Copilot est payant pour un usage standard, mais **gratuit pour les étudiants et les projets open-source**.

- **Version gratuite limitée (Copilot Free)** : disponible directement depuis votre compte, avec un quota mensuel de suggestions.
- **Version payante** : allez dans **Settings → Copilot** sur GitHub pour souscrire.

Pour activer la version gratuite :
1. Connectez-vous sur [https://github.com](https://github.com)
2. Cliquez sur votre photo de profil (en haut à droite)
3. Allez dans **Settings**
4. Dans le menu de gauche, cliquez sur **Copilot**
5. Suivez les instructions pour activer **Copilot Free**

---

## 3. Télécharger et installer Visual Studio Code

### Pourquoi VS Code ?
VS Code est l'éditeur de code le plus populaire au monde. Il est gratuit, léger, et fonctionne sur Windows, Mac et Linux.

### Étapes

**Étape 1 — Télécharger VS Code**

Allez sur :
👉 **[https://code.visualstudio.com](https://code.visualstudio.com)**

Cliquez sur le grand bouton de téléchargement. Le site détecte automatiquement votre système d'exploitation (Windows, Mac, Linux).

**Étape 2 — Installer le logiciel**

Une fois le fichier téléchargé :
- Sur **Windows** : double-cliquez sur le fichier `.exe` téléchargé et suivez les étapes de l'assistant d'installation. Laissez toutes les options par défaut et cliquez sur « Suivant » puis « Installer ».
- Sur **Mac** : ouvrez le fichier `.dmg`, faites glisser VS Code dans votre dossier Applications.

**Étape 3 — Ouvrir VS Code**

Une fois installé, ouvrez VS Code. Vous verrez une fenêtre avec :
- Un **panneau latéral gauche** (barre d'icônes pour naviguer)
- Un **espace central** (là où vous écrirez votre code)
- Un **terminal intégré** (une console en bas, accessible via le menu `Terminal → New Terminal`)

> 💡 Vous pouvez passer VS Code en français via l'extension **French Language Pack** (voir section suivante pour apprendre à installer une extension).

---

## 4. Installer l'extension GitHub Copilot

### Qu'est-ce qu'une extension ?
Dans VS Code, une extension est un ajout que vous installez pour enrichir le logiciel. Comme on installe une application sur son téléphone.

### Étapes

**Étape 1 — Ouvrir le panneau des extensions**

Dans VS Code, regardez la barre d'icônes sur le côté gauche. Cliquez sur l'icône qui ressemble à **quatre petits carrés** (ou utilisez le raccourci clavier `Ctrl+Maj+X` sur Windows / `Cmd+Maj+X` sur Mac).

**Étape 2 — Rechercher GitHub Copilot**

Dans la barre de recherche qui apparaît, tapez :
```
GitHub Copilot
```

**Étape 3 — Installer l'extension**

Vous verrez apparaître l'extension **« GitHub Copilot »** (avec le logo GitHub). Cliquez sur le bouton bleu **« Install »**.

> ⚠️ Il existe aussi une extension **« GitHub Copilot Chat »** qui ajoute une fenêtre de conversation IA. Installez les deux pour profiter de toutes les fonctionnalités.

**Étape 4 — Connecter votre compte GitHub**

Après l'installation, VS Code vous demandera de vous connecter à GitHub :
1. Une notification apparaît en bas à droite : cliquez sur **« Sign in to GitHub »**
2. Votre navigateur s'ouvre automatiquement sur une page GitHub
3. Cliquez sur **« Authorize Visual-Studio-Code »**
4. Revenez dans VS Code : vous êtes connecté !

> ✅ Si vous voyez l'icône Copilot (le logo GitHub) en bas à droite de VS Code, tout est bien configuré.

---

## 5. Ouvrir un projet et utiliser Copilot

### Qu'est-ce qu'un « projet » dans VS Code ?
Un projet, c'est simplement un **dossier sur votre ordinateur** qui contient vos fichiers. VS Code travaille toujours dans le contexte d'un dossier ouvert.

### Ouvrir un dossier de projet

**Étape 1 — Créer un dossier**

Créez un dossier n'importe où sur votre ordinateur, par exemple :
```
Documents/mon-premier-projet/
```

**Étape 2 — Ouvrir ce dossier dans VS Code**

Dans VS Code :
- Cliquez sur **Fichier → Ouvrir le dossier...** (ou **File → Open Folder...** si en anglais)
- Naviguez jusqu'à votre dossier et cliquez sur **Sélectionner le dossier**

Votre dossier apparaît maintenant dans le panneau gauche de VS Code. C'est votre espace de travail.

**Étape 3 — Créer un premier fichier**

Dans le panneau gauche, cliquez sur l'icône **« Nouveau fichier »** (petit symbole `+` à côté du nom du dossier) et donnez-lui un nom, par exemple `mon-script.py` pour Python ou `index.html` pour une page web.

### Utiliser GitHub Copilot

Une fois votre fichier créé et ouvert, Copilot se met au travail automatiquement.

#### Suggestion automatique de code

Commencez à taper n'importe quoi. Par exemple, si vous écrivez :
```python
# Fonction qui calcule la moyenne d'une liste de nombres
```

Copilot va **proposer une suite en gris clair** directement dans l'éditeur. C'est une suggestion.

- **Appuyez sur `Tab`** pour accepter la suggestion.
- **Appuyez sur `Échap`** pour la refuser.
- **Appuyez sur `Alt+]`** (Windows) ou `Option+]` (Mac) pour voir la suggestion suivante.

#### Utiliser le Chat Copilot (fenêtre de conversation)

Si vous avez installé l'extension **GitHub Copilot Chat**, vous pouvez lui poser des questions en langage naturel.

1. Cliquez sur l'icône **Copilot Chat** dans la barre latérale gauche (logo GitHub avec une bulle)
2. Une fenêtre de chat s'ouvre
3. Posez votre question, par exemple :
   - *« Écris-moi une fonction Python qui trie une liste »*
   - *« Explique-moi ce que fait ce code »*
   - *« Comment créer une page HTML simple ? »*

Copilot vous répond et peut même insérer le code directement dans votre fichier.

#### Demander de l'aide sur une sélection de code

1. Sélectionnez un morceau de code avec votre souris
2. Faites un **clic droit**
3. Choisissez **« Copilot → Expliquer ce code »** ou **« Corriger »**

> 💡 **Conseil pour bien utiliser Copilot** : plus vous décrivez ce que vous voulez (en commentaires ou dans le chat), plus les suggestions seront pertinentes. Copilot lit le contexte de tout votre fichier pour vous aider.

---

## 6. BONUS — Sauvegarder son projet sur GitHub

### Pourquoi sauvegarder sur GitHub ?
Sauvegarder sur GitHub, c'est comme mettre votre travail dans un coffre-fort en ligne. Vous pourrez :
- Accéder à votre code depuis n'importe quel ordinateur
- Retrouver des versions précédentes de vos fichiers
- Partager votre travail avec d'autres personnes

Ce processus s'appelle **versionner son code avec Git** et l'envoyer sur GitHub.

### Étape 1 — Installer Git sur votre ordinateur

Git est le logiciel qui gère l'historique de vos fichiers. VS Code en a besoin pour communiquer avec GitHub.

- Allez sur 👉 **[https://git-scm.com/downloads](https://git-scm.com/downloads)**
- Téléchargez la version pour votre système d'exploitation
- Installez-le en laissant toutes les options par défaut

Pour vérifier que Git est bien installé :
1. Dans VS Code, ouvrez le terminal (`Terminal → New Terminal`)
2. Tapez la commande suivante et appuyez sur `Entrée` :
   ```
   git --version
   ```
3. Vous devriez voir quelque chose comme `git version 2.44.0`. ✅

### Étape 2 — Configurer Git avec votre identité

Git a besoin de savoir qui vous êtes pour signer vos sauvegardes. Dans le terminal de VS Code, tapez ces deux commandes (remplacez par vos vraies informations) :

```bash
git config --global user.name "Votre Prénom Nom"
git config --global user.email "votre@email.com"
```

> ⚠️ Utilisez le même e-mail que celui de votre compte GitHub.

### Étape 3 — Créer un dépôt sur GitHub

1. Allez sur [https://github.com](https://github.com) et connectez-vous
2. Cliquez sur le bouton vert **« New »** (ou le `+` en haut à droite → **New repository**)
3. Donnez un nom à votre dépôt (ex : `mon-premier-projet`)
4. Choisissez **« Public »** (visible par tous) ou **« Private »** (visible seulement par vous)
5. **Ne cochez rien d'autre** pour l'instant
6. Cliquez sur **« Create repository »**

Vous arrivez sur une page avec des instructions. Laissez-la ouverte, vous en aurez besoin.

### Étape 4 — Lier votre dossier local à GitHub

De retour dans VS Code, ouvrez le terminal (`Terminal → New Terminal`) et tapez les commandes suivantes **une par une**, en appuyant sur `Entrée` après chacune.

**Initialiser Git dans votre dossier :**
```bash
git init
```
> Cela crée un suivi de version invisible dans votre dossier.

**Ajouter tous vos fichiers à la prochaine sauvegarde :**
```bash
git add .
```
> Le `.` signifie « tous les fichiers ».

**Créer votre première sauvegarde (appelée un "commit") :**
```bash
git commit -m "Premier commit : ajout des fichiers initiaux"
```
> Le texte entre guillemets est votre message de sauvegarde. Décrivez brièvement ce que vous avez fait.

**Lier votre dossier à votre dépôt GitHub :**
```bash
git remote add origin https://github.com/VOTRE-NOM-UTILISATEUR/mon-premier-projet.git
```
> Remplacez `VOTRE-NOM-UTILISATEUR` et `mon-premier-projet` par vos vraies valeurs. Vous trouvez l'URL exacte sur la page de votre dépôt GitHub.

**Envoyer vos fichiers sur GitHub :**
```bash
git push -u origin main
```

GitHub vous demandera peut-être de vous authentifier. Suivez les instructions à l'écran (vous pouvez utiliser votre navigateur pour vous connecter).

> ✅ Rechargez la page de votre dépôt sur GitHub : vos fichiers apparaissent !

### Étape 5 — Sauvegarder les prochaines modifications (workflow quotidien)

À chaque fois que vous voulez sauvegarder votre travail sur GitHub, répétez ces 3 commandes dans le terminal :

```bash
git add .
git commit -m "Description de ce que j'ai fait"
git push
```

C'est tout ! C'est le cœur du workflow Git quotidien.

> 💡 **Astuce** : VS Code dispose aussi d'une interface graphique pour Git. Cliquez sur l'icône **Contrôle de code source** (la troisième icône de la barre latérale gauche, qui ressemble à un branchement). Vous pouvez y faire vos commits sans taper de commandes.

---

## Récapitulatif

| Étape | Ce que vous avez fait |
|---|---|
| Compte GitHub | Créé votre identité en ligne pour coder et stocker vos projets |
| VS Code | Installé votre espace de travail pour écrire du code |
| GitHub Copilot | Configuré votre assistant IA pour vous aider à coder |
| Projet ouvert | Appris à organiser votre travail dans un dossier |
| Sauvegarde GitHub | Appris à versionner et mettre en ligne votre code |

---

## En cas de problème

- **Copilot ne fait pas de suggestions** : vérifiez que vous êtes bien connecté à GitHub dans VS Code (cliquez sur l'icône de compte en bas à gauche).
- **Erreur lors du `git push`** : vérifiez l'URL de votre dépôt et assurez-vous d'être connecté à GitHub.
- **Le terminal affiche une erreur `git: command not found`** : Git n'est pas installé ou le terminal doit être redémarré après l'installation.

Pour toute question, la documentation officielle est disponible en français sur :
- VS Code : [https://code.visualstudio.com/docs](https://code.visualstudio.com/docs)
- GitHub : [https://docs.github.com/fr](https://docs.github.com/fr)
- GitHub Copilot : [https://docs.github.com/fr/copilot](https://docs.github.com/fr/copilot)
