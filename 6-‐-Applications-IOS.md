### Sonarvision

L'application de guidage pour aveugles et malvoyants Sonarvision utilise actuellement le VPS (Visual Positionning System) pour une localisation précise au mètre près associé  un parcours de guidage précis réalisé à la demande par leur équipe. Afin de compléter le guidage VPS qui implique de garder la caméra de l'iPhone apparente, ils sont entrain d'inclure le positionnement GNSS RTK a leur application, l'option RTK sera disponible début 2025 et sera compatible avec le récepteur RTKanne. Pour leurs tests ils ont utilisé le GNSS ZED-F9R de chez Ardusimple avec le module Bluetooth BT+BLE Bridge plus simple a assembler mais qui nécessite une alimentation externe a l'aide d'un powerbank.
Vous pouvez télécharger l'application Sonarvision via l'AppStore IOS ou sur leur site [sonarvision.fr](https://www.sonarvision.fr) ou vous pourrez trouver plus d'information et des vidéos de démo.

### SWmaps

L'application SWmaps n'est pas une application de guidage, c'est une application de cartographie RTK gratuite et compatible avec RTKanne et Ardusimple, elle permettra de tester si votre récepteur est opérationnel. vous pouvez la télécharger sur l'AppStore ou sur leur site [aviyaantech.com/swmaps/](https://aviyaantech.com/swmaps/)
Une fois l'application installé vous devez créer un nouveau projet, puis cliquer sur l'icône SWmaps en haut a gauche pour accéder au menu et au paramètres  
![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWmenu.jpeg)

Pour choisir et connecter le récepteur GNSS, allez dans le menu Bluetooth GNSS, en bas de page dans Instrument Model, choisissez Ardusimplae BT+BLE Bridge, ensuite cliquez sur Scan en haut a droite, une fois le module bluetooth détecté chez la case a sa gauche puis cliquez sur Connect en bas a droite et fermez la page.
![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWbluetooth.jpeg)  

Dans le menu choisissez ensuite NTRIP Client, entrez les paramètres du serveur centipede, a droite de Mountpont cliquez sur GET et selectionnez un Mountpoint proche de chez vous (ils sont classés par ordre alphabétique et non par proximité). vous pourrez ensuite cliquer sur Connect en bas a droite, vous devriez voir apparaitre les informations sur le mountpoint en bas a gauche, vous pourrez ensuite fermer cette page.


![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWntrip.jpeg)

Dans le menu allez sur GNSS Status pour voir si le récepteur est bien connecté en RTK et les données de positions, vous pouvez aussi voir votre position sur la carte une fois sorti du menu et utiliser cette application SIG (Système d'Information Géographique) pour faire des relevés de position ou des traces.


![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWstatus.jpeg)  

### Client NTRIP

Le code Swift sur ce Github est un client Ntrip qui permet de tester le récepteur RTKanne ou d'autres récepteurs GNSS RTK bluetooth, on peut aussi utiliser ce code pour étudier l'intégration du positionnement RTK avec un GNSS bluetooth et l'aouter à une autre application Swift. Client Ntrip permet d'afficher la position, sa précision et l'état de la connection a un serveur Ntrip. Il n'est pas disponible sur l'AppStore et pour l'installer sur un iPhone ou iPad, vous devrez le compiler avec Xcode et passer l'iPhone en mode développeur.
- Installez Xcode sur un Mac et ouvrez un compte développeur
- Téléchargez le code du Github sur votre Mac fou chargez le directement du Github via Xcode
- Sur l'iPhone activez le mode développeur et dans Réglages>Géneral>VPN et gestion de l'appareil allez dans APP de développement et accepter NTRIPClient et votre compte de développeur
- Connectez L'Iphone au Mac par câble et dans Xcode menu Product>Destination choisissez votre iPhone
- Faites Product>Run ou cliquez sur l'icône Play pour compiler et lancer l'application
- Après avoir fermé l'application dans Xcode, elle restera disponible sur l'iPhone

Dans l'application vous avez en bas 2 onglets de menu: Position et Settings, allez dans Setting, pour choisir et connecter le récepteur GNSS, cliquez sur Scan for devices et sélectionnez BT+BLE Bridge Axxx, vous devriez voir Connected to BT+BLE Bridge Axxx. 

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_Bluetooth.jpeg)

La configuration du serveur Ntrip Centipede est paramètrée par défaut mais vous pouvez utiliser un autre serveur si besoin. pour charger et choisir un Moutpoint, cliquez sur Refresh Mountpoint, cliquez sur le mountpoint pour faire apparaitre la liste et sélectionnez le plus proche (ils sont classés par distance affichée a droite du mountpoint).

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_MountpointSel.jpeg)

Vous pouvez ensuite cliquer sur Connect Moutpoint en bas, vous devriez voir le bouton se renommer en Disconnect Mountpoint et un message dans la fenêtre inférieure "Succesfully connecter to Ntrip server".

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_Connected.jpeg)

Vous pouvez utiliser le bouton Save paramèters pour enregistrer la configuration du module bluetooth et le mountpoint choisi, a la prochaine utilisation vous aurez juste a cliquer sur Connect Bluetooth et Connect Montpoint. Vous pouvez ensuite cliquer sur l'onglet Position pour afficher la position du récepteur de l'iPhone, celle du récepteur RTK bluetooth avec le nombre de satellites en vue et reçu, la précision de la position, le fix, le dernier message d'erreur et l'état de la connexion au serveur Ntrip.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_RTKfix.jpeg)



