# Changelog

## 0.1.2

- Correction de l'image, commune à toutes les lampes : luminosité, contraste, saturation, température et gains rouge, vert, bleu. Elle sert à défaire les réglages de la TV que l'émetteur capture avec l'image ; l'aperçu montre l'image corrigée.
- Température du blanc réglable sur chaque lampe.

## 0.1.1

- Image précompilée : l'installation télécharge l'add-on au lieu de le compiler sur la machine.
- Port des émetteurs : 19401 par défaut, 19400 étant celui de l'add-on Hyperion.
- Port déjà pris : l'add-on ne s'arrête plus, il affiche un message clair (journal et interface) et réessaie toutes les 10 s.

## 0.1.0

Première version.

- Réception des émetteurs Hyperion (FlatBuffers : RGB, RGBA, NV12), plusieurs émetteurs avec priorité.
- Découverte des WLED (mDNS), ajout en un clic avec lecture des LED, de la matrice et des segments.
- Dispositions : couleur unie, bande droite, matrice, bande autour de l'écran, positions importées.
- Règles de synchro : l'appli n'allume jamais une lampe ; groupes « tout ou rien » ou non.
- RGBW, segments, préréglages « doux / réactif / cinéma ».
- Import d'une configuration Hyperion NG (`hyperion.db` ou export JSON).
- Interface web dans la barre latérale ; entités Home Assistant par MQTT.
