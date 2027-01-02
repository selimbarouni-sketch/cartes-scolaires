# Cartes scolaires

Application web pour créer des cartes d'élèves (format CR80) : éditeur de design, publipostage depuis un CSV, aperçu, puis impression du recto et du verso séparément (imprimante simple face, par exemple Zebra ZC100).

## Utilisation
1. Ouvrir `index.html` dans Edge ou Chrome.
2. Importer le CSV (essai : `exemple.csv`), puis le dossier photos.
3. Ajuster le design, vérifier avec « Aperçu du publipostage ».
4. Imprimer RECTO, recharger les cartes, imprimer VERSO.

## Menus
Élèves, Publipostage (champs, valeurs, liaison avec le CSV sous Edge ou Chrome), Design (7 modèles recto verso, couleurs), Imprimer, Projet.

## Personnel et visiteurs
Menu « Personnel » : professeurs, AED, direction, administration, visiteurs. Cinq modèles « Signature » horizontaux pour le personnel et l’administration, plus douze modèles horizontaux sans QR code (dix avec le logo complet et les deux anciens). Douze modèles élèves.

## Organisation
Deux espaces (Élèves ; Personnel et visiteurs), chacun : Liste, Design, Imprimer le recto puis le verso. Format horizontal ou vertical dans Design.

## Designs
Élèves : 8 cartes verticales aux couleurs du logo, en plus des modèles horizontaux. Designs élèves et personnel séparés.
Collection Pro : 20 modèles horizontaux pour le personnel.
Le personnel a un design par catégorie (Direction, Administration, Professeur, AED, Visiteur, Invité), distinct des cartes élèves.

Toute modification s’enregistre comme un nouveau design (★), conservé dans le projet et ses sauvegardes.

## Guide ZC100
Menu « Guide » dans l’application.

## Changer de PC
Projet, « Sauvegarde complète (avec photos) », puis sur l’autre PC « Restaurer une sauvegarde ». Le fichier contient des données d’élèves : ne pas le publier.

## Travailler à plusieurs
1. Une personne prépare le projet et fait « Sauvegarde complète ».
2. Chaque collègue fait « Restaurer », et traite ses classes.
3. Il renvoie sa sauvegarde ; la première personne utilise « Fusionner le travail d’un collègue ».

« Enregistrer le design » crée un fichier sans données d’élèves.
Échanger les sauvegardes par un support de l’établissement, jamais par ce dépôt.

## Badges
Le dossier `badges/` contient cantine, bus, externe, interne, sortieoui et sortienon. Pour les remplacer, garder les mêmes noms puis utiliser « Dossier badges ».

## Installer sur le téléphone
Ouvrir le site (GitHub Pages), puis Android : menu de Chrome, « Installer l’application » ; iPhone : Safari, Partager, « Sur l’écran d’accueil ».

## Confidentialité
Les données restent dans le navigateur ; l'application ne les envoie nulle part.
Ne jamais ajouter de fichiers d'élèves (CSV, PDF, photos, sauvegardes) à ce dépôt.
