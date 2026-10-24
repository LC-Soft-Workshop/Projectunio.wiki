[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Timeline : vidéos, images et sons

Chaque zone possède une piste visuelle. Les pistes audio sont indépendantes. Les sources ne sont jamais raccourcies ou déplacées sur disque par le montage.

## Importer

Déposer les fichiers depuis l’Explorateur sur la piste et à l’instant voulus. Un clic droit dans la piste permet aussi d’importer à cet emplacement.

| Média | Destination | Durée initiale |
| --- | --- | --- |
| Vidéo compatible avec FFmpeg | Piste de zone | Durée connue du fichier |
| JPEG ou PNG | Piste de zone | **5 secondes**, réglables |
| Fichier contenant du son | Piste audio | Durée connue du fichier |

**+ Piste audio** ajoute une ligne. Les formats courants comprennent MP3, WAV, M4A/AAC, FLAC et OGG, selon les codecs disponibles. Plusieurs fichiers déposés ensemble sont ajoutés à la suite dans les espaces disponibles ; les incompatibilités sont signalées.

## Déplacer et redimensionner

- Glisser le **centre** déplace le clip.
- Survoler un **bord** fait apparaître les poignées et le curseur horizontal.
- Glisser le **bord gauche** retire ou révèle le début, en gardant la fin en place.
- Glisser le **bord droit** règle la fin.
- L’onde audio reste visible pendant les coupes.

Pour une vidéo ou un son, l’extension reste limitée par la durée du fichier et les clips voisins. Une image fixe n’a pas de durée source maximale : les bords et les propriétés peuvent prolonger son affichage.

Les chevauchements sur une même piste sont refusés. Un panoramique occupe toutes ses pistes ; le conflit est donc vérifié sur chaque zone utilisée.

## Propriétés

Double-cliquer sur un clip ou utiliser **Clic droit → Propriétés**.

| Réglage | Signification |
| --- | --- |
| Position dans le montage | Instant auquel le clip apparaît |
| Début source, pour vidéo/son | Première seconde utilisée dans le fichier |
| Durée | Longueur conservée dans le montage |
| Volume et fondus | Niveau sonore et apparition/disparition |
| Remplir / Contenir, zoom, décalages | Cadrage du média visuel |

**Exemple :** position 5 s, début source 2 s et durée 4 s utilisent les secondes 2 à 6 du fichier entre les secondes 5 et 9 du montage.

Pour une sélection multiple, un champ vide représente des valeurs différentes : le laisser vide conserve ces valeurs. Seuls les champs modifiés sont appliqués. Une modification invalide est refusée pour tout le groupe.

## Sélection, coupes et repères

Ctrl+clic ajoute ou retire un élément de la sélection ; Ctrl+A sélectionne les clips lorsque la timeline a le focus. Copier, coller, dupliquer, couper au curseur et supprimer sont disponibles par clic droit. Un groupe se déplace par son centre en conservant ses pistes et ses intervalles.

**Magnétisme** aligne les bords sur les autres clips, les repères et zéro. **+ Repère** ajoute une marque nommée au curseur. Le zoom **Auto** montre tout le montage ; un zoom numérique facilite les coupes fines.

## Voir le contenu

**Miniatures** affiche des images dans les clips assez larges. **Onde audio** affiche le signal sonore. Les deux sont calculés en arrière-plan.

Cliquer dans la règle ou utiliser les commandes d’image arrêtée affiche un instant sans démarrer le son. Le mode **Position vidéo** déplace le contenu dans une zone ; la molette règle son zoom. Les propriétés acceptent un zoom de **25 à 400 %**.

Les espaces sans média restent noirs. Si l’audio dépasse la dernière image ou vidéo, la fin du montage est noire avec le son restant.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
