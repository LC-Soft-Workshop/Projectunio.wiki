[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Installation portable et mise à jour

## Télécharger la bonne archive

Utiliser le **ZIP portable Windows x64** dans les [versions GitHub](https://github.com/LC-Soft-Workshop/Projectunio/releases/latest). La version 0.1.0 est livrée avec Python/Tkinter, FFmpeg et FFprobe.

Il n’y a **pas d’installeur**. `Projectunio.exe` est un lanceur à ouvrir depuis le dossier extrait.

Les liens « Source code (zip) » et « Source code (tar.gz) » de GitHub s’adressent au développement : ils ne comprennent pas le runtime portable.

## Premier lancement

1. Télécharger le ZIP.
2. L’extraire entièrement, par exemple dans un dossier de travail sur le disque du portable.
3. Ouvrir **Projectunio.exe** ; utiliser **Lancer.cmd** si nécessaire.

Conserver ensemble le lanceur, les fichiers Python, les dossiers `assets` et `runtime`, et les licences. Aucun Python ni FFmpeg système n’est nécessaire pour la version portable.

Le logiciel vise **Windows 11 x64**. Son dossier doit être accessible en écriture pour les sauvegardes de récupération, journaux et caches. Les rendus utilisent aussi de l’espace temporaire Windows.

## Utiliser une clé USB

Copier le dossier extrait complet. Pour travailler plus confortablement, copier l’application et les médias sur le disque du portable. Quitter le logiciel avant d’éjecter une clé.

Le transfert de l’application ne transfère pas automatiquement les projets ni leurs médias : voir [Médias et transfert](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Medias-et-transfert).

## Mettre à jour

1. Enregistrer les projets et fermer Projectunio.
2. Conserver une copie des projets, de leurs médias et du dossier `recovery` si une récupération est nécessaire.
3. Extraire le nouveau ZIP dans un nouveau dossier.
4. Lancer la nouvelle copie et ouvrir les projets.

Cette méthode permet de conserver l’ancienne version pendant la vérification. Les fichiers de projet et les médias peuvent être rangés en dehors du dossier de l’application.

## Vérifier le téléchargement

Le fichier `.zip.sha256` accompagne le ZIP dans les versions GitHub. Il contient l’empreinte attendue du téléchargement. Sur Windows, `Get-FileHash` permet de calculer le SHA-256 du ZIP et de comparer les deux valeurs.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
