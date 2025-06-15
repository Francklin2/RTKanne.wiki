### Sonarvision

L'application de guidage pour aveugles et malvoyants Sonarvision utilise actuellement le VPS (Visual Positionning System) pour une localisation précise au mètre près associé  un parcours de guidage précis réalisé à la demande par leur équipe. Afin de compléter le guidage VPS qui implique de garder la caméra de l'iPhone apparente, le positionnement GNSS RTK a été ajouté à leur application depuis  mi 2025 et elle est compatible avec le récepteur RTKanne. Pour leurs tests ils ont utilisé le GNSS ZED-F9R de chez Ardusimple avec le module Bluetooth BT+BLE Bridge plus simple a assembler mais qui nécessite une alimentation externe a l'aide d'un powerbank pour l'instant. Sonarviion a ajouté aussi une option permettant d'enregistrer un trajet avec le RTK pour créer un parcours facilement surtout dans les zones mal cartographiées (chemins, villages,etc)   
Vous pouvez télécharger l'application Sonarvision via l'AppStore IOS ou sur leur site [sonarvision.fr](https://www.sonarvision.fr) ou vous pourrez trouver plus d'information et des vidéos de démo.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/SonarvisionMenu.jpeg) ![](https://github.com/Francklin2/RTKanne/blob/main/Images/SonarvisionNav.jpeg) ![](https://github.com/Francklin2/RTKanne/blob/main/Images/SonarvisionParam.jpeg) ![](https://github.com/Francklin2/RTKanne/blob/main/Images/Sonarvisiononnect.jpeg)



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

Vous pouvez ensuite cliquer sur Connect Moutpoint en bas, vous devriez voir le bouton se renommer en Disconnect Mountpoint et un message dans la fenêtre inférieure "Succesfully connected to Ntrip server".

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_Connected.jpeg)

Vous pouvez utiliser le bouton Save paramèters pour enregistrer la configuration du module bluetooth et le mountpoint choisi, a la prochaine utilisation vous aurez juste a cliquer sur Connect Bluetooth et Connect Montpoint. Vous pouvez ensuite cliquer sur l'onglet Position pour afficher la position du récepteur de l'iPhone, celle du récepteur RTK bluetooth avec le nombre de satellites en vue et reçu, la précision de la position, le fix, le dernier message d'erreur et l'état de la connexion au serveur Ntrip.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_RTKfix.jpeg)


### Applications for IOS

**Sonarvision**

The Sonarvision guidance app for blind and visually impaired people currently uses VPS (Visual Positioning System) for precise location within one meter, combined with accurate guidance routes created on demand by their team. To complement the VPS guidance, which requires keeping the iPhone's camera exposed, they are incorporating GNSS RTK positioning into their application. The RTK option will be available in early 2025 and will be compatible with the RTKanne receiver[1](https://www.globalsociety.earth/post/sonar-vision-empowers-visually-impaired-people-to-navigate)[3](https://www.news-cafe.eu/?go=news&n=13041). For their tests, they used the GNSS ZED-F9R from Ardusimple with the BT+BLE Bridge Bluetooth module, which is simpler to assemble but requires external power using a power bank[2](https://content.u-blox.com/sites/default/files/ZED-F9R_ProductSummary_UBX-19048775.pdf).
You can download the Sonarvision application via the iOS App Store or on their website [sonarvision.fr](https://www.sonarvision.fr/), where you can find more information and demo videos[5](https://www.sonarvision.fr/en/).

**SWmaps**

SWmaps is not a guidance application, but a free RTK mapping application compatible with RTKanne and Ardusimple. It allows you to test if your receiver is operational. You can download it from the App Store or from their website [aviyaantech.com/swmaps/](https://aviyaantech.com/swmaps/).
Once the application is installed, you need to create a new project, then click on the SWmaps icon in the top left to access the menu and settings.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWmenu.jpeg)

To choose and connect the GNSS receiver, go to the Bluetooth GNSS menu. At the bottom of the page in Instrument Model, choose Ardusimple BT+BLE Bridge. Then click on Scan in the top right, once the Bluetooth module is detected, check the box to its left, then click on Connect at the bottom right and close the page.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWbluetooth.jpeg)

In the menu, then choose NTRIP Client, enter the centipede server parameters. To the right of Mountpoint, click on GET and select a Mountpoint close to you (they are sorted alphabetically, not by proximity). You can then click on Connect at the bottom right, you should see information about the mountpoint appear at the bottom left, then you can close this page.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWntrip.jpeg)

In the menu, go to GNSS Status to see if the receiver is properly connected in RTK and the position data. You can also see your position on the map once you exit the menu and use this GIS (Geographic Information System) application to make position surveys or tracks.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_SWstatus.jpeg)


**NTRIP Client**

The Swift code on this Github is an Ntrip client that allows testing of the RTKanne receiver or other Bluetooth RTK GNSS receivers. This code can also be used to study the integration of RTK positioning with a Bluetooth GNSS and add it to another Swift application. NTRIP Client displays the position, its accuracy, and the connection status to an Ntrip server. It is not available on the App Store, and to -   - install it on an iPhone or iPad, you will need to compile it with Xcode and put the iPhone in developer mode.
- Install Xcode on a Mac and open a developer account
- Download the code from Github to your Mac or load it directly from Github via Xcode
- On the iPhone, activate developer mode and in Settings>General>VPN and Device Management, go to Development Apps and accept NTRIPClient and your developer account
- Connect the iPhone to the Mac by cable and in Xcode menu Product>Destination choose your iPhone
- Do Product>Run or click on the Play icon to compile and launch the application
- After closing the application in Xcode, it will remain available on the iPhone

In the application, you have 2 menu tabs at the bottom: Position and Settings. Go to Settings to choose and connect the GNSS receiver, click on Scan for devices and select BT+BLE Bridge Axxx, you should see Connected to BT+BLE Bridge Axxx.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_Bluetooth.jpeg)

The Centipede Ntrip server configuration is set by default, but you can use another server if needed. To load and choose a Mountpoint, click on Refresh Mountpoint, click on the mountpoint to display the list and select the closest one (they are sorted by distance displayed to the right of the mountpoint).

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_MountpointSel.jpeg)

You can then click on Connect Mountpoint at the bottom, you should see the button rename to Disconnect Mountpoint and a message in the lower window "Successfully connected to Ntrip server".

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_Connected.jpeg)

You can use the Save parameters button to save the Bluetooth module configuration and the chosen mountpoint. The next time you use it, you will just have to click on Connect Bluetooth and Connect Mountpoint. You can then click on the Position tab to display the position of the iPhone receiver, that of the Bluetooth RTK receiver with the number of satellites in view and received, the position accuracy, the fix, the last error message, and the connection status to the Ntrip server.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/IMG_RTKfix.jpeg)


