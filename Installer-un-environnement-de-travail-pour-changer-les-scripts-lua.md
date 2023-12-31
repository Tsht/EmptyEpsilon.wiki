# Mise en place de l'environnement de travail (scripts) avec Visual Studio Code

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

## 3. Télécharger la Dernière Release et Préparer l'Environnement de Jeu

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
- EmptyEpsilon ira chercher les scripts dans le sous répertoire scripts

## 4. Créer une Nouvelle Branche Issue de la Branche `master` (Interface Graphique)

### Étape 1: Accéder à la Branche Actuelle
- ![Placeholder pour la capture d'écran montrant la branche actuelle dans l'interface Git](URL_de_la_capture_d'écran)
- En bas de la fenêtre de Visual Studio Code, cliquez sur le nom de la branche actuelle (normalement `master`).

### Étape 2: Créer une Nouvelle Branche
- ![Placeholder pour la capture d'écran de la création d'une nouvelle branche](URL_de_la_capture_d'écran)
- Dans le menu qui apparaît, sélectionnez "Créer une nouvelle branche...".
- Entrez le nom de la nouvelle branche et validez.
- Visual Studio Code passera automatiquement à la nouvelle branche créée.

Voilà vous êtes prêt.

Voici comment fonctionner ensuite :

# Mettre ses Scripts sur le Serveur GitHub

## Stage, Commit, Push, et Pull Request : Les Étapes Clés

Pour chaque modification, il faut les stager, les commiter puis les envoyer au serveur (push). A part la pull request, tout se fait via Visual Studio Code.

### Stage
- **Objectif** : Sélectionner les fichiers que vous souhaitez inclure dans votre prochain commit.
- ![Placeholder pour la capture d'écran de l'interface Git avec des fichiers en attente de stage](URL_de_la_capture_d'écran)
- Dans Visual Studio Code, ouvrez l'onglet Git.
- Sélectionnez les fichiers que vous souhaitez "stager". Faites un clic droit et choisissez "Stage Changes" ou utilisez l'icône "+" à côté de chaque fichier.

### Commit
- **Objectif** : Enregistrer vos modifications dans l'historique de votre branche.
- ![Placeholder pour la capture d'écran de la zone de saisie de commit](URL_de_la_capture_d'écran)
- Entrez un message de commit dans la zone de texte en haut de l'onglet Git. Ce message doit décrire les modifications que vous avez apportées.
- Cliquez sur le bouton "Commit" (icône de coche) pour enregistrer vos modifications dans l'historique.

### Push
- **Objectif** : Envoyer vos commits locaux sur un serveur distant (GitHub).
- **Explication** : Le push envoie les commits que vous avez faits localement vers le serveur distant, permettant de partager vos modifications avec d'autres collaborateurs.
- ![Placeholder pour la capture d'écran du bouton 'Push'](URL_de_la_capture_d'écran)
- Après avoir commité, cliquez sur les "..." en haut de l'onglet Git et sélectionnez "Push".
- Si c'est la première fois que vous poussez, Visual Studio Code peut vous demander vos informations d'identification GitHub.

Quand on est prêt à intégrer les scripts dans la prochaine release :

### Pull Request
- **Objectif** : Demander l'intégration (merge) de vos modifications dans la branche principale du projet sur GitHub.
- **Explication** : Une Pull Request est une demande envoyée aux mainteneurs du projet pour examiner et potentiellement intégrer vos modifications dans la branche principale.
- ![Placeholder pour la capture d'écran de la création d'une Pull Request sur GitHub](URL_de_la_capture_d'écran)
- A faire quand sa branche est complétée et qu'on veut intégrer les modifications dans la prochaine release.
- Connectez-vous à GitHub et allez sur la page du repository où votre branche est pushée.
- Cliquez sur "New Pull Request".
- Sélectionnez votre branche et la branche vers laquelle vous souhaitez fusionner.
- Entrez un titre et une description pour votre Pull Request, puis cliquez sur "Create Pull Request".
- Attendez que les mainteneurs du projet (en fait moi) examinent et, si tout est conforme, fusionnent votre Pull Request. Il faut sélectionner la branche master du repository tsht/EmptyEpsilon comme destination pour le pull requestion (attention à ne pas choisir tdelc ou larp)


***
# Guide de Débutant pour Git : Cloner, Créer une Branche, Faire des Push et Pull, et Faire une Pull Request

## Pourquoi Cloner un Repository ?

### Cloner
- **Objectif** : Créer une copie locale du repository sur votre ordinateur.
- **Avantages** :
  - **Accès en Local** : Permet de travailler sur les fichiers du projet sans connexion Internet.
  - **Indépendance** : Vous pouvez modifier et tester sans affecter le repository original sur GitHub.
  - **Synchronisation** : Crée un lien entre votre copie locale et le repository distant pour synchroniser les modifications.

## Pourquoi Créer une Branche ?

### Créer une Branche
- **Objectif** : Gérer les modifications de manière isolée et organisée.
- **Avantages** :
  - **Organisation** : Permet de travailler sur différentes fonctionnalités ou corrections séparément de la branche principale.
  - **Sécurité** : Protège le code "stable" de la branche principale des modifications directes.
  - **Développement Parallèle** : Facilite le travail simultané sur différents aspects du projet sans interférence.

## Pourquoi Faire des Push et des Pull ?

### Push
- **Objectif** : Envoyer vos modifications locales au repository distant sur GitHub.
- **Avantages** :
  - **Partage** : Permet de partager vos modifications avec d'autres collaborateurs.
  - **Sauvegarde** : Assure que vos modifications sont sauvegardées sur un serveur distant.
  - **Mise à Jour** : Met à jour le repository distant avec vos dernières modifications.

### Pull
- **Objectif** : Mettre à jour votre copie locale avec les modifications présentes dans le repository distant.
- **Avantages** :
  - **Synchronisation** : Garantit que vous travaillez sur la version la plus récente du projet.
  - **Collaboration** : Permet de voir et d'intégrer les contributions des autres.
  - **Conflits** : Aide à identifier et à résoudre les conflits entre vos modifications et celles d'autres contributeurs.

## Pourquoi Faire une Pull Request ?

### Pull Request
- **Objectif** : Demander l'intégration de vos modifications dans la branche principale du projet sur GitHub.
- **Avantages** :
  - **Révision** : Permet aux autres membres de l'équipe d'examiner, de commenter et d'améliorer les modifications proposées.
  - **Collaboration** : Facilite les discussions et les suggestions autour des changements.
  - **Historique Clair** : Fournit un historique détaillé des modifications et des discussions associées.

En adoptant ces pratiques, vous suivez un flux de travail Git qui favorise la collaboration efficace et la gestion précise des projets de développement logiciel.

Fait avec ChatGPT :p