# NovaSongCube (NSC)

Jeu de rythme à la visée, jouable au doigt ou à la souris, en portrait et en paysage.

## Commandes
- Téléphone : glisser le doigt (contrôle relatif).
- Ordinateur : bouger la souris. Échap ou Espace : pause.

## Mettre en ligne avec GitHub Pages
1. Créer un dépôt public sur github.com.
2. Add file > Upload files : déposer `index.html` et `README.md` (pas le ZIP), puis Commit.
3. Settings > Pages > Source : Deploy from a branch, branche `main`, dossier `/ (root)`, puis Save.
4. Après une à deux minutes, l'adresse du jeu s'affiche sur cette même page.

## Musiques
Les fichiers importés restent dans le navigateur de chaque joueur. Ne pas ajouter au dépôt
de musique dont vous n'avez pas les droits.


## Beatmaps Rhythia
- Importer un fichier `.rhm` depuis le bouton « Importer une musique ».
- NovaSongCube lit les notes, leurs positions X/Y, leurs temps en millisecondes et les métadonnées de difficulté de la map.
- Les notes importées ne sont pas régénérées : leurs timings et positions sont conservés. Les positions sont converties vers le repère de la grille NovaSongCube.
- Le fichier `.rhm` doit contenir l'audio. Si l'audio est absent, importer d'abord le morceau correspondant dans la bibliothèque.
- Les fichiers `.rhm` utilisent une archive ZIP ; le navigateur doit prendre en charge `DecompressionStream` pour les entrées compressées.
