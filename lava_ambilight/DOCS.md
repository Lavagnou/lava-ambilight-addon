# Lava Ambilight

Synchro écran → lampes WLED. L'image vient d'un émetteur Hyperion (PicCap sur TV LG, grabber
Android TV…) ; Lava Ambilight calcule la couleur de chaque LED et l'envoie aux lampes WLED allumées
dont la synchro est armée. **Il n'allume jamais une lampe** : c'est vous qui décidez si elle est
allumée, la synchro ne fait que choisir sa couleur.

## Installation

1. Dans Home Assistant : **Paramètres > Modules complémentaires > Boutique**, menu ⋮ > **Dépôts**,
   ajoutez `https://github.com/Lavagnou/lava-ambilight-addon`.
2. Installez **Lava Ambilight** : Home Assistant télécharge l'image précompilée pour sa machine
   (aarch64 ou amd64), en quelques secondes.
3. Réglez les options (voir plus bas), puis démarrez l'add-on. L'interface s'ouvre depuis la barre
   latérale.

Les nouvelles versions apparaissent ensuite dans Home Assistant comme pour les autres add-ons.

**Sans passer par le dépôt** : `sh scripts/package-addon.sh` (dans le code source) prépare un
dossier à copier dans le partage `addons` de Home Assistant ; avec `--local-build`, Home Assistant
compile l'add-on sur place (6 à 7 minutes sur un Raspberry Pi 5, sans barre de progression : ne
relancez pas l'installation pendant ce temps).

## Options

| Option | Rôle |
|---|---|
| Port des émetteurs Hyperion | Port TCP où l'émetteur envoie l'image. **19401 par défaut**, car 19400 est celui de l'add-on Hyperion ; une fois Hyperion arrêté, vous pouvez repasser sur 19400. |
| Port du signal HDR | Port où PicCap signale que la TV passe en HDR, comme à HyperHDR. **8090**, le port de l'add-on Hyperion : arrêtez celui-ci. 0 pour ne pas écouter. |
| Découverte des WLED | Cherche les WLED du réseau pour les ajouter en un clic. |
| Interface ouverte au réseau | Par défaut, l'interface n'est accessible que depuis la barre latérale de Home Assistant. Activé, elle l'est aussi sur `http://<adresse du Home Assistant>:8420`, sans mot de passe. |
| Broker MQTT | Vide : celui de Home Assistant (add-on Mosquitto) est utilisé automatiquement. |

## Premiers pas

1. **Ajouter les lampes** : dans « Sur le réseau », cliquez « Ajouter ». Ou importez votre
   configuration Hyperion (section « Sauvegarde et migration ») : chaque instance devient une lampe
   avec ses positions de LED et ses réglages.
2. **Régler chaque lampe** : disposition, zone de l'écran (cadre à déplacer sur l'image), couleurs,
   préréglage. L'aperçu sur l'écran montre ce que regarde chaque LED ; la première est en rouge.
3. **Pointer l'émetteur** vers l'adresse de Home Assistant, sur le port choisi.
4. **Corriger l'image si besoin** : la TV applique ses propres réglages (mode image, température…)
   et l'émetteur capture l'image ainsi modifiée. La section « Correction de l'image » (luminosité,
   contraste, saturation, température, gains rouge, vert, bleu) les compense pour toutes les lampes
   d'un coup ; chaque lampe garde ses propres réglages, dont sa température, appliqués ensuite.
5. **Armer la synchro** de la lampe (interrupteur « Synchro », ou l'entité Home Assistant
   « Synchro … »).

## Dans Home Assistant

Avec le broker MQTT de Home Assistant, ces entités apparaissent d'elles-mêmes (appareil
« Lava Ambilight ») et disparaissent quand une lampe est retirée :

- `switch` **Synchro générale**, et **Synchro …** par lampe et par groupe ;
- `select` **Préréglage …** (Doux, Réactif, Cinéma) et `number` **Lissage …** par lampe et par groupe ;
- `binary_sensor` **Source active**, `sensor` **Images par seconde**.

Une lampe rangée dans un groupe est commandée par les entités du groupe.

## Films en HDR

Une TV LG capture les contenus HDR avant de les adapter à son écran : reçue telle quelle, l'image
paraît sombre et terne. Lava Ambilight la convertit (PQ, tone mapping BT.2390, BT.2020 → BT.709).

- **Détection** : PicCap signale le mode de la TV si son option « nohdr » est désactivée (réglage par
  défaut), sur le port 8090. Si PicCap a déjà parlé à Hyperion sur ce port, redémarrez-le une fois
  après l'avoir pointé vers Lava Ambilight. Le réglage « Détection » permet aussi de forcer SDR ou HDR.
- **Blanc de l'image HDR** : plus bas, l'image convertie est plus claire.
- **Conversion HDR** de chaque lampe : 100 % = comme l'écran, 0 % = l'image telle que reçue (plus
  sombre), ou entre les deux.
- Dans Home Assistant : `binary_sensor` **Source en HDR** et `select` **Mode HDR**.

## Fondus

- À l'allumage et à l'extinction, la lampe fait son propre fondu, avec les couleurs de l'écran.
- Une lampe éteinte pendant la synchro (synchro armée, image de l'écran) continue de recevoir un flux de
  veille, 10 fois par seconde : elle reste éteinte, et quand on la rallume, elle s'allume directement
  sur les couleurs de l'écran. Ce flux s'arrête avec la synchro, l'image, ou si la lampe ne répond plus.
- Quand la synchro est armée ou coupée (et quand l'image disparaît), la lampe passe en douceur de ses
  couleurs à celles de l'écran, et inversement. Réglage « Fondu » de chaque lampe : comme la lampe (sa
  transition), aucun, ou une durée jusqu'à 1,5 s.
- Les couleurs de la lampe sont celles qu'elle affiche vraiment : Lava Ambilight lit sa correction
  gamma (`/json/cfg`), que WLED applique à ses effets mais pas au temps réel.
- Une lampe éteinte dont la synchro attend de pouvoir envoyer (synchro armée, image de l'écran) est
  relue toutes les 150 ms, pour voir son allumage à temps ; pendant la synchro, toutes les 500 ms.
- Le journal de l'add-on note, par lampe et à la milliseconde (UTC), chaque allumage, extinction,
  fondu, changement de synchro (avec les commandes reçues par MQTT) et le rendu WLED lu.

L'état des lampes dont la synchro est armée est suivi par leur WebSocket. Une petite WLED (ESP8266)
n'accepte que 3 clients WebSocket, dont souvent déjà l'intégration WLED de Home Assistant : évitez de
garder plusieurs pages WLED ouvertes en même temps. Si une lampe refuse le WebSocket, Lava Ambilight
le signale et la lit par HTTP.

## Pour une vue 3D ou un tableau de bord

Lecture seule, par l'ingress comme l'interface (`/api/hassio_ingress/<jeton>/…`) :

- `GET api/geometry` : pour chaque lampe, la position de chaque LED dans l'image (`leds`, de 0 à 1, x
  de gauche à droite, y de haut en bas, dans l'ordre d'envoi), la zone qu'elle regarde (`areas`), le
  côté de l'écran pour une bande autour de l'écran (`edges`), la matrice, le gamma, et `revision`.
- WebSocket `api/leds` : trames binaires, petit-boutistes, au plus 30 par seconde (une par seconde
  sans changement) : `u8 version = 1, u8 nombre de lampes, u32 révision`, puis par lampe
  `u8 longueur de l'id, id, u8 envoi (0/1), u8 luminosité WLED, u16 nombre de LED, RGB × LED`.
  Les couleurs sont celles envoyées à la lampe (niveaux de LED, gamma compris) ; aucune quand rien
  n'est envoyé. Quand `révision` change, relire `api/geometry`.

## Réglages côté WLED

- **Receive UDP realtime** doit être activé (réglage par défaut, page Sync).
- **Remplacement en direct** (« live override », `lor`) : à 1 ou 2, la lampe ignore le temps réel, et
  Lava Ambilight la laisse tranquille. Laissez-le à 0 sur les lampes synchronisées.
- **Force max brightness** (page Sync) : à activer si la synchro doit toujours tourner à pleine
  luminosité ; sinon, la luminosité réglée sur la lampe s'applique. Activé, il empêche aussi le fondu
  d'extinction de la lampe pendant la synchro : elle s'éteint d'un coup à la fin du temps réel.

## En cas de souci

- **« Le port … est déjà utilisé »** (journal et interface) : un autre programme, souvent l'add-on
  Hyperion, occupe ce port. Changez le port dans les options, ou arrêtez Hyperion ; l'add-on
  réessaie toutes les 10 s.
- **Une lampe reste « En attente d'une image »** : l'émetteur ne se connecte pas. Vérifiez l'adresse
  et le port saisis dans l'émetteur.
- **« La lampe reçoit déjà un flux… »** : un autre programme (Hyperion) envoie aussi des couleurs à
  cette lampe. Coupez-le pour cette lampe.
