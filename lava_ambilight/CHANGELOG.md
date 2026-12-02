# Changelog

## 0.1.9

- Rallumage sans flash de la couleur de la lampe : une lampe éteinte pendant la synchro (armée, image de l'écran) garde un flux de veille (10 paquets/s, délai 10 s). Elle reste éteinte et en temps réel ; rallumée, son fondu d'allumage se fait sur les couleurs de l'écran. Ce flux ne fait que prolonger un flux jamais interrompu ; il cesse si la lampe ne répond plus pendant 3 s, sort du temps réel, ou si la synchro est coupée ou l'image perdue.
- Fondus d'armement et de désarmement à pas réguliers pour l'œil (échelle gamma 2,2) : les deux sens paraissent de même durée.
- Un état reçu par le WebSocket qui contredit une relecture HTTP arrivée juste avant n'est plus pris tel quel : on relit.
- Journal : couleur visée par chaque fondu (1re LED), et pour chaque lampe la puce, le nombre de LED, la version de WLED et l'option « temps réel sur le segment principal seulement ».

## 0.1.8

- Armement : l'image de la lampe est toujours relue avant le fondu d'entrée (0,1 s environ), au lieu de reprendre une image gardée, qui pouvait dater. Sans réponse en 0,8 s, l'image gardée sert, sinon la couleur réglée. Le désarmement revient vers cette image, lue juste avant l'armement.
- Journal : âge de l'image de la lampe utilisée pour chaque fondu.

## 0.1.7

- Fondus : passage par le blanc corrigé. WLED corrige le gamma des couleurs de ses effets mais pas du temps réel : une couleur réglée `[255, 180, 100]` s'affiche ambre, et Lava visait jusqu'ici la valeur réglée, bien plus blanche. Lava lit maintenant les réglages de la lampe (`/json/cfg`, lecture seule, toutes les 10 min) et vise ce qu'elle affiche.
- Fondu de sortie : l'image de la lampe pouvait être lue juste après le début du flux, et montrer l'écran au lieu de la lampe ; le fondu allait alors de l'écran à l'écran, puis la lampe sautait à sa couleur. Cette image est maintenant écartée.
- Allumage : WLED 16 l'annonce par le WebSocket avec 1,2 s de retard. Une lampe éteinte dont la synchro attend (armée, image de l'écran) est relue toutes les 150 ms ; pendant la synchro, toutes les 500 ms.
- Journal : chaque changement de synchro (et la commande MQTT qui l'a demandé), l'état des interrupteurs au démarrage, le rendu WLED de chaque lampe. Une commande MQTT « retenue » par le broker est ignorée et signalée : rejouée à chaque reconnexion, elle couperait la synchro au redémarrage.

## 0.1.6

- Allumage : WLED retient ses envois d'état pendant 1 s après chacun ; Lava relit maintenant l'état par HTTP pendant ce délai et voit l'allumage en 0,2 s au lieu de jusqu'à 1,2 s. Le fondu d'allumage de la lampe se fait avec les couleurs de l'écran.
- Synchro armée moins de 2 s après l'allumage : envoi immédiat, sans fondu depuis la couleur de la lampe.
- Lampe éteinte pendant ou juste après la coupure de la synchro : elle s'assombrit avec ce qu'elle affiche, sans continuer vers sa couleur propre.
- Journal : chaque allumage, extinction, fondu et premier paquet, par lampe, à la milliseconde (UTC).

## 0.1.5

- Pour les affichages (vue 3D…) : `GET api/geometry` donne la position de chaque LED dans l'image, et le WebSocket `api/leds` les couleurs envoyées à chaque LED, en direct (au plus 30 trames par seconde). Lecture seule.

## 0.1.4

- Sources HDR : quand la TV passe en HDR (signal de PicCap, comme pour HyperHDR, sur le port 8090), l'image est convertie en SDR (PQ, tone mapping BT.2390, BT.2020 → BT.709). L'aperçu ressemble à l'écran.
- Réglages : détection automatique, toujours SDR ou toujours HDR ; blanc de l'image HDR ; part de conversion par lampe (0 % = l'image telle que reçue).
- Home Assistant : « Source en HDR » et « Mode HDR ».
- Nouvelle option de l'add-on : « Port du signal HDR » (8090 ; 0 pour ne pas écouter).

## 0.1.3

- Fondus : à l'allumage et à l'extinction, la lampe fait son propre fondu avec les couleurs de l'écran, sans flash de sa couleur à elle. Quand la synchro est armée ou coupée, fondu entre les couleurs de la lampe et celles de l'écran (réglage « Fondu » par lampe).
- État des lampes armées suivi par leur WebSocket : l'allumage est vu tout de suite, et plus de lecture HTTP toutes les 400 ms. Retour à la lecture HTTP si la lampe refuse le WebSocket.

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
