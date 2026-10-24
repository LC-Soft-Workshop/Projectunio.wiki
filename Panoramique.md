[Accueil du wiki](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home)

# Répartir un média sur plusieurs zones

Le panoramique permet d’utiliser **un seul clip, un cadrage commun et plusieurs zones**. Il fonctionne avec les vidéos et les images fixes.

## Créer un panoramique

1. Importer un média sur une piste visuelle et sélectionner son clip.
2. Choisir l’icône **Panoramique** dans la barre principale, ou **Clic droit → Vidéo panoramique…** sur le clip.
3. Sélectionner au moins deux zones avec **Ctrl+clic**.
4. Conserver **Respecter la disposition du mapping (écarts automatiques)** pour suivre leur disposition réelle dans le canevas.
5. Vérifier le schéma puis cliquer sur **Appliquer**.

Les clips déjà présents sur les pistes ne sont pas effacés : un chevauchement est refusé.

## Mode automatique : une disposition en deux dimensions

Les positions **horizontales et verticales** des zones sont conservées. Le cadre commun englobe les zones choisies ; chaque zone prélève la portion située à son emplacement, puis l’adapte à sa perspective.

**Exemple :** une zone à gauche, une zone en bas à droite et une petite zone au-dessus de celle-ci ne deviennent pas trois bandes côte à côte. La petite zone prélève le haut droit de l’image commune.

Les espaces entre les zones masquent les portions correspondantes de l’image. Ils sont recalculés si le mapping change. L’ordre de la liste ne réorganise pas les zones dans ce mode.

L’estimation utilise les coordonnées du mapping. Elle ne mesure pas les distances physiques sur la scène : vérifier la continuité sur les surfaces projetées.

## Mode manuel : une bande horizontale

Décocher le mode automatique pour retrouver une bande horizontale :

- **Avant / Après** change l’ordre des segments.
- **Espace entre zones (%)** règle un écart commun.
- **0 %** : segments accolés ; **100 %** : espace égal à la largeur moyenne d’une zone.

Ce mode convient à une disposition volontairement linéaire. Les anciens panoramiques manuels conservent leurs réglages.

## Modifier le résultat

Le clip reste unique, mais apparaît sur chacune des pistes concernées avec le signe **↔**. Déplacer, couper, dupliquer ou supprimer une partie agit sur le même clip. Durée, fondus, cadrage et volume sont communs ; le son est joué une seule fois.

Utiliser **Position vidéo** depuis n’importe quelle zone pour déplacer l’image commune. **Source / Répartition**, dans la barre d’outils ou Lecture et export, montre les portions de source et le résultat après perspective. Cette comparaison est muette.

Pour changer les zones, rouvrir Panoramique. **Revenir à une seule zone** conserve le clip sur sa première zone avec ses propriétés ; l’opération est annulable.

---
[Accueil](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Home) · [Démarrage rapide](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Demarrage-rapide) · [Dépannage](https://github.com/LC-Soft-Workshop/Projectunio/wiki/Depannage)
