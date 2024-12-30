### Sonarvision

L'application de guidage pour aveugles et malvoyants Sonarvision utilise actuellement le VPS (Visual Positionning System) pour une localisation précise au mètre près associé  un parcours de guidage précis réalisé à la demande par leur équipe. Afin de compléter le guidage VPS qui implique de garder la caméra de l'iPhone apparente, ils sont entrain d'inclure le positionnement GNSS RTK a leur application, l'option RTK sera disponible début 2025 et sera compatible avec le récepteur RTKanne. Pour leurs tests ils ont utilisé le GNSS ZED-F9R de chez Ardusimple avec le module Bluetooth BT+BLE Bridge plus simple a assembler mais qui nécessite une alimentation externe a l'aide d'un powerbank.
Vous pouvez télécharger l'application Sonarvision via l'AppStore IOS ou sur leur site [sonarvision.fr](https://www.sonarvision.fr) ou vous pourrez trouver plus d'information et des vidéos de démo.
![](https://www.youtube.com/watch?v=5A4nLmFUtjA)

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