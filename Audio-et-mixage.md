[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Audio, volumes et analyse

Le mixage réunit les sons des vidéos et les clips des pistes audio indépendantes. Les images fixes sont muettes.

## Régler les volumes

Double-cliquer sur un clip pour ouvrir ses propriétés.

| Valeur | Effet |
| --- | --- |
| **0 %** | Couper le son du clip |
| **100 %** | Conserver le niveau d’origine |
| Au-dessus de 100 % | Amplifier ; contrôler le niveau final pour éviter la saturation |

Les fondus d’apparition et de disparition s’appliquent au son et à l’image d’un clip vidéo. L’onde audio représente la source avant le volume : elle aide à repérer le début et la fin du son.

Glisser les bords d’un clip permet de couper son début ou sa fin tout en gardant l’onde visible. Voir [Timeline et médias](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Timeline-et-medias).

## Muet et Solo

Ouvrir **Audio → Muet et Solo par piste**.

- **Muet** retire la piste du mixage.
- **Solo** isole les pistes choisies ; plusieurs solos peuvent être actifs.
- Pour un panoramique, le son est joué une seule fois et les réglages de piste suivent sa première zone.

## Analyser le niveau sonore

1. Choisir **Audio → Analyser le niveau sonore…**.
2. Lire la crête mesurée et les passages proches de la saturation.
3. Si nécessaire, choisir **Appliquer la réduction au projet**.

La proposition vise une crête de **−1 dBFS** et conserve les rapports entre les volumes. La réduction appliquée au projet est annulable. Elle ne répare pas un fichier déjà saturé.

## Avant l’export

L’export MP4 analyse aussi le mixage. Si le niveau est trop élevé, trois choix sont proposés :

| Choix | Conséquence |
| --- | --- |
| Réduire pour cet export | Corriger le niveau du MP4 sans modifier les volumes du projet |
| Garder les niveaux | Exporter le mixage actuel |
| Annuler | Arrêter pour corriger le projet dans le menu Audio |

L’aperçu calculé et la mire n’ouvrent pas cette demande. Vérifier aussi le volume et le périphérique de sortie dans Windows.

Les commandes **Noir** et **Figer** de la projection agissent sur l’image : **le son continue**. Elles ne remplacent pas une mise en pause.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
