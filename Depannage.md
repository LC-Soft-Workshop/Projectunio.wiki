[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Dépannage et questions fréquentes

## Le logiciel ne démarre pas

Vérifier que le **ZIP portable** a été entièrement extrait et que `Projectunio.exe`, `app.py`, `assets` et `runtime` sont toujours ensemble. Essayer **Lancer.cmd** depuis ce dossier. Le ZIP « Source code » ne contient pas le runtime nécessaire à un usage portable.

## Je ne peux pas modifier le mapping ou les clips

Survoler les trois cadenas de la barre d’outils et vérifier **Verrou mapping**, **Verrou timeline** et **Verrou projet**. Déverrouiller d’abord le projet avant de changer ses verrous secondaires.

Vérifier aussi le mode : **Mapping** pour les contours, **Position vidéo** pour le contenu.

## Le quatrième coin ne crée pas la zone

Les quatre points doivent former un quadrilatère convexe, à l’intérieur du canevas. Un point intérieur ou une forme trop aplatie est refusé. Les trois premiers restent visibles : choisir un autre quatrième point, retirer le dernier avec Retour arrière, ou annuler tout le dessin avec clic droit / Échap.

## Un coin reste attaché à la souris

Un clic bref sur un coin ou une arête active le suivi. Cliquer une deuxième fois pour déposer, ou utiliser Échap. Pour un glisser classique, maintenir le bouton puis le relâcher après déplacement.

## L’image est noire

1. Placer le curseur dans un clip visuel, pas dans un espace vide ni exactement après sa fin.
2. Vérifier les médias manquants et le cadrage.
3. Sur une projection animée, vérifier que **Noir / F8** n’est pas activé.
4. Vérifier la zone et l’écran choisis.

Une piste audio peut prolonger le montage après la dernière vidéo ou image : cette fin est alors noire avec le son restant.

## La troisième zone panoramique se trouve au-dessus d’une autre

Activer **Respecter la disposition du mapping (écarts automatiques)**. Ce mode conserve la disposition en deux dimensions ; le mode manuel crée volontairement une bande horizontale. Voir [Panoramique](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Panoramique).

## Les médias sont introuvables après déplacement

Utiliser **Lecture et export → Retrouver les médias dans un dossier…**. Pour un prochain transfert, préférer **Projets → Rassembler le projet et ses médias…**. Le fichier de projet seul ne contient pas les sources.

## Le projecteur n’apparaît pas ou la mauvaise image est envoyée

Vérifier le branchement, **Windows + P → Étendre**, puis **Actualiser écrans** et la sélection de l’écran. La résolution du MP4 ne choisit pas l’écran HDMI.

Un second clic sur **Mire HDMI** ou **Image HDMI** ferme le mode déjà ouvert ; cliquer sur l’autre change son contenu.

## La lecture est saccadée

Réduire la qualité de lecture directe, préparer les copies de travail et utiliser les médias sur le disque local. Le MP4 exporté se vérifie séparément de la lecture de travail. Voir [Performances et cache](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Performances-et-cache).

## Le rendu est lent ou échoue

Le rendu fonctionne sur CPU et peut être long en 4K. Vérifier les fichiers sources et l’espace libre dans le dossier de destination **et** le temporaire Windows. Le bouton **Arrêter le rendu** reste disponible. Un fichier incomplet ne remplace pas le résultat final.

## Le son est absent ou saturé

Contrôler le volume du clip, Muet/Solo par piste et la sortie audio Windows. Une vidéo sans piste sonore ne produit pas de son. Pour la saturation, lancer **Audio → Analyser le niveau sonore…** ; réduire le niveau ne répare pas une source déjà saturée.

## Où récupérer mon travail après un plantage ?

Conserver le dossier `recovery` de la copie utilisée. Relancer Projectunio, puis utiliser le bandeau de récupération ou **Projets → Sauvegardes automatiques…**. La dernière copie réussie peut précéder le plantage : les changements plus récents ne sont pas garantis.

## La mire HDMI et la lecture USB ne coïncident pas

Vérifier le mode image, l’échelle, les réglages internes et la résolution du lecteur USB du projecteur. Conserver une version de calibration distincte pour l’essai. Aucune compatibilité USB propre à un modèle de projecteur n’est annoncée sans test réel.

## Signaler un problème

Les journaux se trouvent généralement dans `logs/projectunio.log`, `logs/crash.log` et `logs/render-….log`. Si le dossier application est protégé, certains journaux peuvent être placés dans le temporaire Windows `Projectunio-logs`.

Ouvrir un [signalement GitHub](https://github.com/LC-Soft-Workshop/Projectunio/issues/new/choose) avec la version, les étapes, le résultat attendu et le résultat observé. Masquer les chemins, noms et données personnelles avant de partager une capture ou un journal ; ne joindre aucun média privé.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
