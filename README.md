<p align="center"><img src="logo/driver-r-logo.svg" alt="Logo de Driver r" width="160"></p>

# Driver r

Gestionnaire de pilotes pour Windows 10 et Windows 11, entièrement utilisable avec le lecteur d'écran NVDA comme à la souris.

Driver r analyse le matériel de l'ordinateur, cherche les pilotes plus récents chez les fabricants (ordinateurs, cartes graphiques, Wi-Fi, Bluetooth, imprimantes, périphériques…) puis dans le catalogue Microsoft, et les installe en toute sécurité : point de restauration, sauvegarde de l'ancien pilote et retour arrière automatique en cas de problème.

## Téléchargement

La version 1.0, première version stable, est disponible dans la rubrique « Releases » de ce dépôt : prenez `DriverR-1.0.0-x64.exe` pour la plupart des ordinateurs, ou `DriverR-1.0.0-arm64.exe` pour un ordinateur à processeur ARM (par exemple Snapdragon). Ensuite, Driver r propose de lui-même chaque nouvelle version.

**Vous avez installé une version bêta (0.9.x) ?** Driver r vous propose la 1.0 de lui-même. Vous pouvez aussi installer la 1.0 par-dessus la bêta : vos réglages et vos sauvegardes sont conservés.

Ce dépôt ne contient que les fichiers de diffusion : installateurs, annonces de version et index des pilotes, tous signés par l'éditeur. Driver r refuse tout fichier qui ne vient pas d'ici ou dont la signature n'est pas valide.

## Si Windows affiche un avertissement à l'installation

L'installateur de Driver r n'a pas de certificat de signature payant. Tant qu'il a été peu téléchargé, Windows peut afficher un avertissement. C'est normal : le fichier vient bien de ce dépôt.

- **Dans le navigateur**, Microsoft Edge peut indiquer que le fichier « n'est pas couramment téléchargé ». Ouvrez la liste des téléchargements avec Ctrl+J. Sur la ligne du fichier, ouvrez le menu « Plus d'actions », choisissez « Conserver », puis « Afficher plus » et « Conserver quand même ».
- **À l'ouverture de l'installateur**, la fenêtre « Windows a protégé votre ordinateur » peut s'afficher. Activez le lien « Informations complémentaires », puis le bouton « Exécuter quand même ».
- Windows demande ensuite l'autorisation d'apporter des modifications à l'appareil : répondez « Oui ». Driver r en a besoin pour installer les pilotes.

Ne téléchargez Driver r que depuis ce dépôt : un installateur venant d'ailleurs peut avoir été modifié.

## Licence

Driver r est gratuit, réservé aux particuliers pour un usage privé et non commercial. Voir [LICENCE.md](LICENCE.md).
