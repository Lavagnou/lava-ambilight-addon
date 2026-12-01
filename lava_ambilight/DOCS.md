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

## Réglages côté WLED

- **Receive UDP realtime** doit être activé (réglage par défaut, page Sync).
- **Remplacement en direct** (« live override », `lor`) : à 1 ou 2, la lampe ignore le temps réel, et
  Lava Ambilight la laisse tranquille. Laissez-le à 0 sur les lampes synchronisées.
- **Force max brightness** (page Sync) : à activer si la synchro doit toujours tourner à pleine
  luminosité ; sinon, la luminosité réglée sur la lampe s'applique.

## En cas de souci

- **« Le port … est déjà utilisé »** (journal et interface) : un autre programme, souvent l'add-on
  Hyperion, occupe ce port. Changez le port dans les options, ou arrêtez Hyperion ; l'add-on
  réessaie toutes les 10 s.
- **Une lampe reste « En attente d'une image »** : l'émetteur ne se connecte pas. Vérifiez l'adresse
  et le port saisis dans l'émetteur.
- **« La lampe reçoit déjà un flux… »** : un autre programme (Hyperion) envoie aussi des couleurs à
  cette lampe. Coupez-le pour cette lampe.
