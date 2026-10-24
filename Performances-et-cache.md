[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Performances, copies de travail et cache

Le rendu de Projectunio fonctionne sur CPU. Pour un montage lourd, commencer avec une qualité de lecture modérée et travailler depuis le disque du portable.

## Copies de travail légères

Dans **Lecture et export → Copies de travail légères…**, choisir **Préparer les vidéos du projet**.

Les copies sont limitées à **640 × 360**, en conservant le rapport d’image et la durée. La préparation se fait en arrière-plan et peut être annulée. Les images fixes ne nécessitent pas cette préparation.

Les copies disponibles peuvent accélérer l’image arrêtée, la comparaison Source / Répartition et la lecture directe. Leur utilisation se désactive dans la même fenêtre.

| Donnée | Utilisation |
| --- | --- |
| Copie légère | Travail et certains aperçus |
| Média original | Mixage audio, aperçu calculé et export final |

Les chemins enregistrés dans le projet restent ceux des originaux. Une copie manquante ou une source modifiée revient à l’original.

Les copies sont conservées dans `work-media`, avec une limite de **4 Go**. Après un redémarrage, Préparer réactive les copies encore valides sans les réencoder. Vider les copies ne supprime pas les originaux.

## Cache des rendus

**Lecture et export → Cache des rendus…** indique son occupation et permet de le vider hors rendu en cours.

Le cache conserve des séquences vidéo déjà calculées, dans `render-cache`, avec une limite de **2 Go**. Les plus anciennes sont retirées lorsque nécessaire. Un média modifié, un cadrage différent ou une entrée corrompue entraîne un nouveau calcul.

Le son est recalculé pour tenir compte des volumes actuels. Un cache indisponible n’empêche pas l’export ; il réduit la possibilité de réutiliser le travail précédent.

## Si la lecture ou le rendu est lent

1. Réduire la qualité de la lecture directe.
2. Préparer les copies de travail des vidéos lourdes.
3. Utiliser un aperçu calculé pour contrôler un montage complet.
4. Fermer les autres applications qui consomment du calcul.
5. Prévoir de l’espace libre pour le temporaire Windows, le cache et le MP4 final.

Passer en 4K alourdit le calcul. Les poids et besoins d’espace annoncés sont des estimations, pas une garantie de taille finale.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
