# Mise en Place de l'Environnement de Travail pour Travailler sur les Scripts d'EmptyEpsilon avec Visual Studio Code

## 1. Télécharger Visual Studio Code et Installer l'Extension Lua

### Étape 1: Télécharger Visual Studio Code
- ![Placeholder pour la capture d'écran du site web de Visual Studio Code](URL_de_la_capture_d'écran)
- Accédez au site web de Visual Studio Code. Téléchargez la version appropriée pour votre système d'exploitation (Windows, MacOS, Linux) sur [Visual Studio Code Download Page](https://code.visualstudio.com/Download).
- Suivez les instructions d'installation.

### Étape 2: Installer l'Extension Lua
- ![Placeholder pour la capture d'écran de Visual Studio Code avec l'onglet "Extensions"](URL_de_la_capture_d'écran)
- Lancez Visual Studio Code.
- Allez dans l'onglet "Extensions" (icône des blocs sur le côté gauche).
- Recherchez "Lua" dans la barre de recherche des extensions.
- Sélectionnez l'extension pour Lua (par exemple, "Lua by sumneko") et cliquez sur "Installer".

## 2. Cloner le Repository `tsht/EmptyEpsilon` depuis Visual Studio Code (Interface Graphique)

### Étape 1: Ouvrir l'Onglet Git
- ![Placeholder pour la capture d'écran de l'onglet Git dans Visual Studio Code](URL_de_la_capture_d'écran)
- Dans Visual Studio Code, cliquez sur l'icône de l'onglet Git (le symbole de la fourchette et du couteau) sur la barre latérale gauche.

### Étape 2: Cloner le Repository
- ![Placeholder pour la capture d'écran du bouton 'Clone Repository'](URL_de_la_capture_d'écran)
- Cliquez sur le bouton "Clone Repository".
- Entrez l'URL du repository `https://github.com/tsht/EmptyEpsilon.git` dans la barre de saisie qui apparaît.
- Sélectionnez l'emplacement où vous souhaitez cloner le repository sur votre ordinateur.
- Une fois le clonage terminé, le dossier du projet s'ouvrira dans Visual Studio Code.

## 3. Créer une Nouvelle Branche Issue de la Branche `master` (Interface Graphique)

### Étape 1: Accéder à la Branche Actuelle
- ![Placeholder pour la capture d'écran montrant la branche actuelle dans l'interface Git](URL_de_la_capture_d'écran)
- En bas de la fenêtre de Visual Studio Code, cliquez sur le nom de la branche actuelle (normalement `master`).

### Étape 2: Créer une Nouvelle Branche
- ![Placeholder pour la capture d'écran de la création d'une nouvelle branche](URL_de_la_capture_d'écran)
- Dans le menu qui apparaît, sélectionnez "Créer une nouvelle branche...".
- Entrez le nom de la nouvelle branche et validez.
- Visual Studio Code passera automatiquement à la nouvelle branche créée.

## 5. Télécharger la Dernière Release et Préparer l'Environnement de Jeu

### Étape 1: Télécharger la Dernière Release d'EmptyEpsilon
- ![Placeholder pour la capture d'écran de la page des releases d'EmptyEpsilon](URL_de_la_capture_d'écran)
- Rendez-vous sur la page des releases d'EmptyEpsilon sur GitHub : [Dernière Release d'EmptyEpsilon](https://github.com/tsht/EmptyEpsilon/releases/latest).
- Téléchargez le fichier ZIP de la dernière release.

### Étape 2: Préparer l'Environnement de Jeu
- ![Placeholder pour la capture d'écran du dossier du projet avec les fichiers de la release copiés](URL_de_la_capture_d'écran)
- Décompressez le fichier ZIP téléchargé.
- Copiez tous les fichiers nécessaires (comme les fichiers exécutables `.exe`, les bibliothèques `.dll`, `.html`) à la racine de votre dossier de projet EmptyEpsilon cloné. **N'incluez pas les sous-répertoires du ZIP.**
- Puisque les scripts Lua sont interprétés, il n'est pas nécessaire de recompiler le jeu pour tester vos modifications.
- Veillez à toujours utiliser la dernière version disponible pour assurer la compatibilité avec vos scripts.
