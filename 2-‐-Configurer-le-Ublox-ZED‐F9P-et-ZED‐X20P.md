(English version is below)
Pour communiquer avec le module bluetooth et les applications IOS et Android, le récepteur [Ublox ZED-F9R](https://gnss.store/zed-f9r-dead-reckoning-gnss-modules/274-elt0417.html) doit être configuré a l'aide du logiciel [Ublox U-Center](https://www.u-blox.com/en/product/u-center) pour le ZED-F9P et U-Center 2 pour le ZED-X20P, les menus de configurations sont similaires entre les 2 versions de U-center il est plus simple de le configurer avant de souder les câbles et le monter dans le boitier.

Le ZED-F9 se connecte a l'ordinateur via un cable USB-C et doit créer automatiquement un port com, un fois dans U-center il faut utiliser le bouton de connexion en haut a gauche et choisir le port com du ZED-F9P/X20P, a droite du bouton de connexion se trouve le bouton pour choisir la vitesse du port, par défaut la vitesse peut être de 38400 bauds ou 57600 bauds au lieu de 115200 bauds, il faut essayer différentes vitesses jusqu'a ce que la communication soit établie et que l'on voie des satellites s'afficher a droite de l'interface.

Boutons de connexion et vitesse de port (en bas, cliquer sur les petites flèches pour afficher le choix des ports com et vitesses)
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connect.JPG)

Une fois la connexion établie vous devez voir des satellites apparaitre a droite
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)

### Configuration avec un fichier

Vous pouvez utiliser un fichier pour configurer automatiquement le ZED-F9 en allant sur Tools>Configure receiver, il faut selectionner le fichier de configuration et ensuite cliquer sur Transférassiez file>>GNSS.
Attention, les fichiers de configuration correspondent a un firmware et peuvent être incompatible entre versions, il est souvent préférable de modifier manuellement la configuration du ZED-F9R (voir plus loin)
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)

### Configuration manuelle du ZED-F9

Pour accéder au paramètres du récepteur il faut passer par le menu View>Génération 9 configuration (pas configuration au dessus) après avoir connecté le récepteur au bon port com et a la bonne vitesse, en premier nous allons dans GNSS configuration et vérifier que toutes les constellations, le SBAS et toutes les fréquences sont activées. Pour enregistrer une modification cocher les cases RAM BBR FLASH et ensuite cliquer sur SEND CONFIGURATION. 
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Gen9-Sat.JPG) 

Lorsque l'on valide des paramètres avec SEND, cette configuration n'est pas sauvegardée si l'on éteins le récepteur, pour enregistrer les nouveaux réglages dans la mémoire du récepteur il faut aller dans le manu CFG, vérifier que Save current configuration est bien sélectionné et cliquer a nouveau sur SEND pour que la configuration soit chargée même si le récepteur a été mis hors tension. A chaque page de paramètres vous devez cliquer sur SEND pour valider, vous pouvez en changer plusieurs a la suite mais pour les garder en mémoire il faudra les sauvegarder avec le menu CFG avant de débrancher le récepteur
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Save.JPG)

Vous devez aussi vérifier que toutes les constellations de satellites sont activées, allez dans le menu GNSS et vérifiez que les constellations GPS, Galileo, Glonass, SBAS et Beidou sont bien cochées (il peut y en avoir d'autres en plus), cliquer sur SEND pour valider
![](https://github.com/Francklin2/RTKanne/blob/main/Images/GNSS.JPG)  

Le mode de navigation est l'algorythme correspondant au type de véhicule et sa plage de vitesse afin de mieux calculer sa position, par défaut il peut être sur avion ou voiture, pour notre usage nous allons choisir dans le menu NAV, le paramètre Dynamic model et le passer en mode piéton(pedestrian), cliquer sur SEND pour valider
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Nav.JPG)

Pour finir nous allons ajouter les messages NMEA qui seront nécessaires pour certaines applications, comme la précision de la position, le nombre de satellites en vue et actifs. Il faut aller dans le menu MSG et rechercher NMEA GxGSV et NMEA GxGST, une fois sur ces paramètres il faudra cocher les cases des ports UART1 et UART2 (on peut cocher tous les ports), il faut cliquer sur SEND avant de passer de NMEA GxGST a NMEA GxGSV
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Nav.JPG)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Nav.JPG)

Schéma des connecteurs du ZED-F9 pour le câblage

![](https://github.com/Francklin2/RTKanne/blob/main/Images/schema-ZED-F9R.JPG)


### How to configure the  Ublox ZED‐F9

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


