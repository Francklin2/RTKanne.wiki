(English version is below)
Pour communiquer avec le module bluetooth et les applications IOS et Android, les récepteurs ZED-X20P ou ZED-F9P doivent être configuré a l'aide du logiciel [Ublox U-Center](https://www.u-blox.com/en/product/u-center) pour le ZED-F9P et U-Center 2 pour le ZED-X20P, les menus de configurations sont similaires entre les 2 versions de U-center il est plus simple de le configurer avant de souder les câbles et le monter dans le boitier.

**ATTENTION** _Si le ZED-X20P est déjà monté sur le PCB, il ne faut pas allumer la batterie et il faut enlever le jumper près de l'ESP32C3_

### Configuration du ZED-X20P

Le ZED-X20P se configure avec Ucenter 2, après avoir téléchargé la dernière version et lancé Center 2, il faut connecter le récepteur à Center 2 en cliquant sur le processeur en haut à gauche de la barre latérale pour faire apparaitre le menu de connexion, puis en cliquant sur le bouton + pour faire apparaître la fenêtre des "data source". Choisir le port COM de votre récepteur puis cliquer sur "ADD DEVICE"

![](https://github.com/Francklin2/RTKanne/blob/main/Images/X20P-Connecter.JPG)

Une fois le récepteur connecté, vérifiez le version du firmware affichées avec les infos de connexion, la dernière version est 2.11 (septembre 2026), le firmware 2.10 ou ultérieur donne accès à la constellation Glonass et au Galileo HAS (High Accuracy System). Pour mettre à jour le firmware cliquez sur le cercle entre le bouton + et le pignon, Dans la fenêtre Firmware Update, ouvrez le fichier .bin de firmware que vous pouvez télécharger dans la partie ![ressources de la page ZED-X20P](https://www.u-blox.com/en/product/zed-x20p-module?legacy=Current#Documentation-&-resources) chez Ublox, cliquez ensuite sur UPDATE en bas a droite de la fenêtre. Une fois mis a jour vous devriez voir la nouvelle version s'afficher en haut a droite. La mise à jour reinitialise les réglages du récepteur.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/X20P-Update-Firmware.JPG)
 
Une fois à jour il faut configurer le ZED-X20P, cliquer sur le pignon en haut a gauche pour ouvrir la fenêtre de configuration, vérifiez que toutes les constellations et leurs fréquences sont actives (normalement le réglage par défaut est correct) puis cliquez sur Advanced Configuration dans la barre latérale.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/X20P-Connected.JPG)

Vous pouvez importer le fichier de configuration onfig-ZED-X20P-FW2-10.ucf présent sur le dossier Config-ZED-X20P du Github en cliquant sur Importer dans les saved configuration de la barre latérale.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/X20P-Import-config.JPG)

La fenêtre des paramètres doit se charger, cliquer ensuite sur SEND en bas a droite, des feux verts de confirmation doivent s'afficher ensuite à gauche de chaque paramètres.   

![](https://github.com/Francklin2/RTKanne/blob/main/Images/X20P-Config.JPG)

Vous pouvez vérifier que les paramètres on bien étés modifiés dans l'arborescence des paramètres.

Une fois cette configuration chargée, vous devez en charger une seconde pour completer la configuration (je l'ai ajoutée pour éviter les déconnexions si on utilise au un casque audio), cliquez nouveau sur importer une configuration et choisissez le fichier UART1-OUT-NO-UBX.ucf présent sur le dossier Config-ZED-X20P du Github, cliquez sur SEND pour envoyer la configuration. 
PS: J'ai du désactiver en plus les trames GLL et VTG, vérifier manuellement si elle sont bien désactivées 


### Configuration manuelle du ZED-X20P

Pour configurer manuellement les paramètres du ZED-X20P, sélectionnez les paramètre dans l'arborescence, modifiez le dans la partie droite de la fenêtre, cochez bien RAM,BBR,FLASH pour que la modification reste en mémoire après avoir débranché le récepteur, cliquez sur SET pour l'ajouter à la liste des réglages à envoyer, vous pouvez ajouter plusieurs réglages a la liste. pour les envoyer au récepteur cliquer sur SEND en bas a droite, des faux verts doivent s'afficher à gauche des réglages pour confirmer la mise à jour des paramètres.
Les paramètres à modifier pour que le récepteur envoie bien ses donnée au Bluetooth sont:  

 - CFG-MSGOUT-NMEA-ID-GGA-UART1  Valeur 1  (Données NMEA, nombre de satellites et Fix)

- CFG-MSGOUT-NMEA-ID-GLL-UART1  Valeur 0. (supprimé pour limiter le débit sur le Bluetooth)

 
- CFG-MSGOUT-NMEA-ID-GSA-UART1  Valeur 1. (Données du nombre et état des satellites)

 - CFG-MSGOUT-NMEA-ID-GST-UART1  Valeur 1. (Donne les infos de précision de position)

 - CFG-MSGOUT-NMEA-ID-RMC-UART1  Valeur 0. (supprimé pour limiter le débit sur le Bluetooth)

 - CFG-MSGOUT-NMEA-ID-VTG-UART1  Valeur 1. (Données de cap et vitesse en déplacement)

 - CFG-NAVSPG-DYNMODEL.          Valeur 3 (PED ppur pedestrian)

 - CFG-RATE-MEAS.                Valeur 200 (Pour 200 millisecondes soit unefréquence de 5 HZ du récepteur)

 - CFG-SBAS-USE-DIFFCORR.        Valeur 1. (Pour utiliser les corrections DGPS SBAS)

 - CFG-UART1-BAUDRATE.           Valeur 115200 (Régle le débit du port série à 115200 Bauds pour le Bluetooth)

 - CFG-UART1-ENABLED             Valeur 1 (Active le port série UART1)

 - CFG-UART1OUTPROT-UBX.         Valeur 0 (Désactive les données UBX pour UART1 pour limiter le débit Bluetooth-

Si on a bien coché RAM BBR FLASH ces valeurs doivent se trouver dans les Layers 0 1 et 2 (le layer 7 est le preset usine).
De nombreuses trames ont été supprimées afin de limiter le débit Bluetooth si on utilise un casque audio avec le RTK et d'éviter les pertes de connexion avec le récepteur depuis IOS 26
  
### Le Galileo HAS

Le ZED-X20P permet l'utilisation du Galileo HAS (High Accuracy Systèmes) depuis la mise a jour du firmware 2.10 et permettrait d'obtenir une précision dans les 50 centimètres sans corrections extérieures et connexion internet. Actuellement le firmware ne permet pas de configurer et utiliser en même temps le RTK et le PPP HAS, on doit choisir entre ces 2 modes de correction GNSS. Sans utiliser le PPP la précision du DGPS reste suffisante pour le guidage piéton Si vous désirez faire des test en HAS, voici les réglages à effectuer:

dans le sous menu de CFG-NAVCORR

CFG-NAVCORR-ENABLE-HOST      Valeur 1 (true) Conseillé à 0 mais fonctionne quand même à 1 (0 bloque les corrections RTK)

CFG-NAVCORR-ENABLE-GAL-HAS   Valeur 1 (True) Ne semble pas bloquer le RTK si elle est activée

![](https://github.com/Francklin2/RTKanne/blob/main/Images/X20P-Config-HAS.JPG)



### Configuration du ZED-F9P

Le ZED-F9P se connecte a l'ordinateur via un cable USB-C et doit créer automatiquement un port com, un fois dans U-center il faut utiliser le bouton de connexion en haut a gauche et choisir le port com du ZED-F9P/X20P, a droite du bouton de connexion se trouve le bouton pour choisir la vitesse du port, par défaut la vitesse peut être de 38400 bauds ou 57600 bauds au lieu de 115200 bauds, il faut essayer différentes vitesses jusqu'a ce que la communication soit établie et que l'on voie des satellites s'afficher a droite de l'interface. Sur le X20P il faut ajouter et paramétrer le port de communication en haut a gauche de 'interface, cliquer ensuite sur le pignon pour faire apparaitre la fenêtre de paramètres.


Boutons de connexion et vitesse de port (en bas, cliquer sur les petites flèches pour afficher le choix des ports com et vitesses)
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connect.JPG)

Une fois la connexion établie vous devez voir des satellites apparaitre a droite
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)

### Configuration avec un fichier

Vous pouvez utiliser un fichier pour configurer automatiquement le ZED-F9 en allant sur Tools>Configure receiver, il faut selectionner le fichier de configuration et ensuite cliquer sur Transférassiez file>>GNSS.
Attention, les fichiers de configuration correspondent a un firmware et peuvent être incompatible entre versions, il est souvent préférable de modifier manuellement la configuration du ZED-F9R (voir plus loin)

### Configuration manuelle du ZED-F9

Pour accéder au paramètres du récepteur il faut passer par le menu View>Génération 9 configuration (pas configuration au dessus) après avoir connecté le récepteur au bon port com et a la bonne vitesse, en premier nous allons dans GNSS configuration et vérifier que toutes les constellations, le SBAS et toutes les fréquences sont activées(sur le ZED-X20P on ne peut pas activer le Glonass). Pour enregistrer une modification cocher les cases RAM BBR FLASH et ensuite cliquer sur SEND CONFIGURATION. 
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Gen9-Sat.JPG) 

Il faut ensuite sélectionner en haut a gauche le menu Advanced configuration pour faire apparaitre et configurer les autres paramètres, commençons par le réglage de la fréquence de fonctionnement du GNSS en cliquant sur CFG-RATE pour développer son sous menu puis sélectionner CFG-RATE-MEAS dans la partie droite changer VALUE de 1000 par défaut à 200 pour obtenir un fonctionnement a 5Hz. Cliquer ensuite sur les 3 boutons Set in RAM, Set in BBR, Set in FLASH, vous verrez ces paramètres s'jouter dans la liste de taches en dessous.   
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Gen9-Rate.JPG)

Cliquer ensuite sur le bouton Send config change pour envoyer les changements, vous devriez voir un V vert de validation si la tache a bien été enregistrée dans le récepteur.
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Gen9-Rate-Send.JPG)  

Le mode de navigation est l'algorythme correspondant au type de véhicule et sa plage de vitesse afin de mieux calculer sa position, par défaut il peut être sur auto ou voiture, pour notre usage nous allons choisir dans le menu CFG-NAV-SPG, le paramètre CFG-NAV-DYNMODEL et le passer en mode 3-pedestrian(piéton).
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Gen9-Nav-SPG.JPG)

Nous devons ajouter les messages NMEA qui seront nécessaires pour certaines applications, comme la précision de la position, le nombre de satellites en vue et actifs. Il faut aller dans le menu CFG-MSGOUT et rechercher CFG-NMEA GGA, GSA, GSV, GST, RMC, VTG une fois sur ces paramètres il faudra mettre à 1 la sorties le port UART1

Pour finir allons dans le menu CFG-UART changer la vitesse du port com en réglant le baudrate a 115200 bauds et vérifier que les données échangées sur le port UART 1 dans CFG-UART1IN et CFG-UARTOUT sont sur 1 pour UBX et NMEA en UART1OUT et RTCM3 pour UART1IN

Toujours cliquer sur Set in RAM, Set in BBR, Set in FLASH après chaque réglage et Send config change a la fin. (on peut cumuler plusieurs taches avant d'envoyer Send)

Schéma des connecteurs du ZED-F9P et ZED-X20P pour le câblage

![](https://github.com/Francklin2/RTKanne/blob/main/Images/schema-ZED-F9R.JPG)


### How to configure the  Ublox ZED‐F9P et ZED-X20P

To communicate with the Bluetooth module and iOS and Android applications, the [Ublox ZED-F9R](https://gnss.store/zed-f9r-dead-reckoning-gnss-modules/274-elt0417.html) receiver must be configured using the [Ublox U-Center](https://www.u-blox.com/en/product/u-center) software (not U-Center V2). It's simpler to configure it before soldering the cables and mounting it in the case.

The ZED-F9R connects to the computer via a USB-C cable and should automatically create a COM port. Once in U-center, use the connection button at the bottom left and choose the ZED-F9R's COM port. To the right of the connection button is the button to choose the port speed. By default, the speed may be 38400 baud or 57600 baud instead of 115200 baud. Try different speeds until communication is established and satellites are displayed on the right side of the interface.

Connection and port speed buttons (at the bottom, click on the small arrows to display the choice of COM ports and speeds)
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connect.JPG)


Once the connection is established, you should see satellites appear on the right
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)



### Configuration with a file

You can use a file to automatically configure the ZED-F9R by going to Tools>Configure receiver, selecting the configuration file, and then clicking on Transfer file>>GNSS.
Note that configuration files correspond to a specific firmware and may be incompatible between versions. It's often preferable to manually modify the ZED-F9R configuration (see below)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)


### Manual configuration of the ZED-F9

To access the receiver settings, go to the View>Configuration menu after connecting the receiver to the correct COM port at the correct speed. First, in the PRT menu, change the COM port baudrate to 115200 baud and verify that the data exchanged on UART 1 port is set to Protocol out: 0+1 UBX+NMEA and Protocol in: 0+1+5 UBX+NMEA+RTCM3.
To validate the parameters, click on SEND at the bottom left.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PRT.JPG) 


When you validate parameters with SEND, this configuration is not saved if you turn off the receiver. To save the new settings in the receiver's memory, go to the CFG menu, verify that Save current configuration is selected, and click SEND again so that the configuration is loaded even if the receiver has been powered off. On each parameter page, you must click SEND to validate. You can change several in a row, but to keep them in memory, you'll need to save them with the CFG menu before unplugging the receiver.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Save.JPG)


You should also verify that all satellite constellations are activated. Go to the GNSS menu and check that GPS, Galileo, Glonass, SBAS, and Beidou constellations are checked (there may be others in addition), click SEND to validate.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/GNSS.JPG)  


The navigation mode is the algorithm corresponding to the type of vehicle and its speed range to better calculate its position. By default, it may be set to airplane or car mode. For our use, we'll go to the NAV menu, the Dynamic model parameter, and change it to pedestrian mode, click SEND to validate.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Nav.JPG)


Finally, we'll add the NMEA messages that will be necessary for certain applications, such as position accuracy, the number of satellites in view and active. Go to the MSG menu and search for NMEA GxGSV and NMEA GxGST. Once on these parameters, check the boxes for UART1 and UART2 ports (you can check all ports). Click SEND before moving from NMEA GxGST to NMEA GxGSV.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Nav.JPG)


ZED-F9 connector diagram for wiring

![](https://github.com/Francklin2/RTKanne/blob/main/Images/schema-ZED-F9R.JPG)


