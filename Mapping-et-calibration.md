[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Dessiner et calibrer le mapping

Une zone correspond à une surface de projection. Le canevas du projet est en **16:9** ; les zones sont des **quadrilatères convexes**, limités au canevas. Le projet peut contenir jusqu’à **64 zones**.

## Dessiner une zone

1. Choisir **Dessiner une zone** dans la barre d’outils ou le menu Mapping.
2. Le curseur devient une croix. Cliquer les quatre coins de la surface.
3. La zone est créée si les quatre points forment une forme valide.

Les coins sont remis en ordre convexe à la validation. Si le quatrième point est invalide, les trois premiers restent affichés pour réessayer.

| Pendant le dessin | Action |
| --- | --- |
| **Clic droit** ou **Échap** | Annuler tout le dessin, sans créer de zone |
| **Retour arrière** | Retirer seulement le dernier point |

Les formes dégénérées, les points intérieurs et les coins hors du canevas sont refusés.

## Ajuster une zone

Sélectionner le mode **Mapping**.

- Maintenir le clic sur un **coin** le déplace.
- Maintenir le clic sur une **arête** déplace ses deux extrémités.
- Glisser **à l’intérieur** déplace la zone entière.
- Un **clic bref sur un coin ou une arête** l’attache à la souris ; le clic suivant le dépose.
- **Échap** arrête le suivi à la position courante.

Pendant un glisser maintenu, la souris peut sortir du canevas : la géométrie reste au bord, sans magnétisme, et repart lorsque la souris revient. La forme demeure convexe. Annuler permet de revenir avant l’opération.

## Réglages précis

- Flèches : **1 pixel** dans la résolution d’export choisie.
- Maj + flèches : **10 pixels**.
- Double-clic sur un coin : saisie de ses coordonnées X/Y en pourcentage.
- **Grille** : afficher ou masquer les lignes internes en gardant les contours.
- **Mapping → Loupe du mapping** : outil facultatif de précision à ×4, ×8 ou ×16.

Double-cliquer sur le nom d’une zone dans la timeline permet de le modifier. Entrée ou clic ailleurs valide ; Échap annule.

## Versions de calibration

Dans **Mapping → Versions de calibration…** :

1. Choisir **Enregistrer l’actuelle…** et donner un nom, par exemple « HDMI validé ».
2. Sélectionner une version pour comparer ses contours jaunes pointillés au mapping actuel.
3. Utiliser **Restaurer la sélection** pour retrouver les coins et les noms en conservant le montage.

La restauration exige le même nombre de zones et reste annulable. Jusqu’à **200 versions** peuvent être conservées par projet ; les dates de cette fenêtre sont affichées en UTC.

Les préréglages de mapping permettent aussi d’échanger une géométrie et ses noms. Ils ne remplacent pas le projet complet ni ses médias.

## Précautions de travail

Pour déplacer le contenu d’une image sans toucher à la calibration, choisir **Position vidéo**. Activer **Verrou mapping** quand la géométrie est validée. Supprimer une zone occupée retire ses clips concernés ; si un panoramique l’utilise, le clip entier est retiré de ses zones après confirmation.

Avant une projection réelle, suivre [le réglage HDMI](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Lecture-et-projection-HDMI) puis vérifier les contours sur le support.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
