# NovaSongCube

Le jeu web original est conservé dans `index.html` et `web/index.html`. Les deux workflows GitHub Actions compilent les applications natives depuis le même dépôt.

## Ajouter au dépôt GitHub
Téléversez le contenu de cette archive à la racine du dépôt existant (en conservant les dossiers `.github`, `electron` et `web`). Le fichier `index.html` à la racine reste disponible pour GitHub Pages.

## Obtenir les applications
1. Ouvrez l'onglet **Actions** du dépôt GitHub.
2. Sélectionnez **Build Android APK** puis **Run workflow**. Téléchargez l'artefact `NovaSongCube-Android-APK` à la fin.
3. Sélectionnez **Build Windows EXE** puis **Run workflow**. Téléchargez l'artefact `NovaSongCube-Windows-Installer` à la fin.

Les workflows se lancent aussi automatiquement à chaque push sur `main`. Les fichiers sont disponibles dans les artefacts de l'exécution correspondante.

## Notes
- L'APK produite est une APK de débogage, adaptée aux tests et à l'installation manuelle. Une APK de publication signée nécessitera une clé de signature.
- L'installateur Windows est généré par Electron Builder.
- Les fichiers audio importés par les joueurs restent stockés localement dans leur navigateur/application.
