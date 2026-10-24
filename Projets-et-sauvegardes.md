[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Projets, enregistrement et récupération

## Onglets de projet

Le **+** après les onglets, l’icône **Nouveau projet** et **Projets → Nouveau projet** créent un projet indépendant. Modifier le champ **Installation** le renomme.

La croix ferme un onglet. Fermer le dernier crée un nouveau projet vide. Les projets ouverts conservent leurs propres clips, mapping, sélection, verrous et réglages.

## Enregistrer le travail

Utiliser l’icône **Enregistrer**, **Ctrl+S** ou **Projets → Enregistrer**. Le projet contient notamment le mapping, la timeline, les noms, les repères, la résolution et les versions de calibration.

Les médias sont référencés par leur chemin ; ils ne sont pas incorporés au fichier de projet. Un fichier `.bak` conserve l’enregistrement précédent. Pour déplacer l’ensemble, utiliser [Rassembler le projet et ses médias](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Medias-et-transfert).

## À la fermeture

Seuls les projets comportant des modifications non enregistrées déclenchent une demande.

| Choix | Résultat |
| --- | --- |
| **Enregistrer** | Sauvegarder les projets modifiés ; demander un emplacement pour ceux qui n’en ont pas |
| **Fermer sans enregistrer** | Fermer sans mettre à jour leurs fichiers de projet |
| **Annuler** | Garder les projets ouverts |

Annuler le choix d’un emplacement ou rencontrer une erreur d’enregistrement interrompt la fermeture. Les projets déjà enregistrés pendant cette opération le restent.

Un projet vierge inchangé, un document ouvert sans modification ou un projet revenu à son état initial avec Annuler ne provoque pas de demande.

## Sauvegardes automatiques

Ouvrir **Projets → Sauvegardes automatiques…**.

- Protection activée par défaut, toutes les **15 secondes** lorsqu’il y a des changements.
- Fréquences disponibles : **15, 30, 60 ou 120 secondes** ; cliquer sur **Appliquer**.
- **Dix versions par session**, en plus de la copie la plus récente.
- **Créer une copie maintenant** déclenche une copie manuelle de récupération.
- Le tableau permet de sélectionner puis récupérer une version datée.

Ces copies sont séparées des projets originaux. Elles sont rangées dans `recovery`, avec l’historique dans `recovery/history`, à côté de l’application.

## Après un plantage

1. Relancer la même copie de Projectunio, avec son dossier `recovery` conservé.
2. Utiliser **Récupérer** dans le bandeau de session interrompue, ou ouvrir le gestionnaire des sauvegardes.
3. Choisir la version pertinente et la récupérer.
4. Vérifier le résultat, puis **enregistrer les projets récupérés**.

La récupération ouvre de nouveaux onglets sans remplacer ceux déjà ouverts. **Projets → Récupérer une session** permet aussi de sélectionner directement un fichier de récupération.

Une session encore active dans une autre instance n’est pas présentée comme un plantage. Une fermeture normale reste consultable dans les sauvegardes mais ne déclenche pas ce bandeau.

La protection couvre la dernière copie réussie : les changements plus récents peuvent être perdus. Elle ne copie pas les médias et ne remplace pas une sauvegarde externe.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
