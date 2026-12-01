# Lava Ambilight : dépôt d'add-on Home Assistant

Synchro écran → lampes WLED, compatible avec les émetteurs Hyperion (PicCap sur TV LG, grabbers
Android TV…). L'application n'allume jamais une lampe : c'est vous qui décidez si elle est allumée,
la synchro ne fait que choisir sa couleur.

## Installation

1. Dans Home Assistant : **Paramètres > Modules complémentaires > Boutique**, menu ⋮ > **Dépôts**.
2. Ajoutez : `https://github.com/Lavagnou/lava-ambilight-addon`
3. Installez **Lava Ambilight**, réglez ses options, démarrez-le. L'interface s'ouvre depuis la
   barre latérale.

Les nouvelles versions apparaissent ensuite dans Home Assistant comme pour les autres add-ons.

Ce dépôt ne contient que la description de l'add-on ; l'image (aarch64, amd64) est téléchargée
depuis `ghcr.io/lavagnou/{arch}-lava-ambilight`. Voir [`lava_ambilight/DOCS.md`](lava_ambilight/DOCS.md).

Licence : MIT.
