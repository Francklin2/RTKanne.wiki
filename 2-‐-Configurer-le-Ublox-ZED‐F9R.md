Pour communiquer avec le module bluetooth et les applications IOS et Android, le récepteur [Ublox ZED-F9R](https://gnss.store/zed-f9r-dead-reckoning-gnss-modules/274-elt0417.html) doit être configuré a l'aide du logiciel [Ublox U-Center](https://www.u-blox.com/en/product/u-center) (pas le U-Center V2), il est plus simple de le configurer avant de souder les câbles et le monter dans le boitier.

Le ZED-F9R se connecte a l'ordinateur via un cable USB-C et doit créer automatiquement un port com, un fois dans U-center il faut utiliser le bouton de connexion en bas a gauche et choisir le port com du ZED-F9R, a droite du bouton de connexion se trouve le bouton pour choisir la vitesse du port, par défaut la vitesse peut être de 38400 bauds ou 57600 bauds au lieu de 115200 bauds, il faut essayer différentes vitesses jusqu'a ce que la communication soit établie et que l'on voie des satellites s'afficher a droite de l'interface.

Boutons de connexion et vitesse de port (en bas, cliquer sur les petites flèches pour afficher le choix des ports com et vitesses)
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connect.JPG)

Une fois la connexion établie vous devez voir des satellites apparaitre a droite
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Connected.JPG)

### Configuration avec un fichier

Vous pouvez utiliser un fichier pour configurer automatiquement le ZED-F9R en allant sur Tools>Configure receiver, il faut selectionner le fichier de configuration et ensuite cliquer sur Transférassiez file>>GNSS.
Attention, les fichiers de configuration correspondent a un firmware et peuvent être incompatible entre versions, il est souvent préférable de modifier manuellement la configuration du ZED-F9R (voir plus loin)
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Receiver-configuration.JPG)

### Configuration manuelle du ZED-F9R

Pour accéder au paramètres du récepteur il fausser par le menu View>Configuration après avoir connecté le récepteur au bon port com et a la bonne vitesse, en premier nous allons dans le menu PRT changer la vitesse du port com baudrate a 115200 bauds et vérifier que les données échangées sur le port UART 1 sont sur Protocom out: 0+1 UBX+NMEA et Protocol in: 0+1+5 UBX+NMEA+RTCM3
Pour valider les paramètres, il faut cliquer sur SEND en bas a gauche. 
![](https://github.com/Francklin2/RTKanne/blob/main/Images/PRT.JPG) 

Lorsque l'on valide des paramètres avec SEND, cette configuration n'est pas sauvegardée si l'on éteins le récepteur, pour enregistrer les nouveaux réglages dans la mémoire du récepteur il faut aller dans le manu CFG, vérifier que Save current configuration est bien sélectionné et cliquer a nouveau sur SEND pour que la configuration soit chargée même si le récepteur a été mis hors tension. A chaque page de paramètres vous devez cliquer sur SEND pour valider, vous pouvez en changer plusieurs a la suite mais pour les garder en mémoire il faudra les sauvegarder avec le menu CFG avant de débrancher le récepteur
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Save.JPG)

Vous devez aussi vérifier que toutes les constellations de satellites sont activées, allez dans le menu GNSS et vérifiez que les constellations GPS, Galileo, Glonass, SBAS et Beidou sont bien cochées (il peut y en avoir d'autres en plus), cliquer sur SEND pour valider
![](https://github.com/Francklin2/RTKanne/blob/main/Images/GNSS.JPG)  

Le mode de navigation est l'algorythme correspondant au type de véhicule et sa plage de vitesse afin de mieux calculer sa position, par défaut il peut être sur avion ou voiture, pour notre usage nous allons choisir dans le menu NAV, le paramètre Dynamic model et le passer en mode piéton(pedestrian), cliquer sur SEND pour valider
![](https://github.com/Francklin2/RTKanne/blob/main/Images/Nav.JPG)

Pour finir nous allons ajouter les messages NMEA qui seront nécessaires pour certaines applications, comme la précision de la position, le nombre de satellites en vue et actifs. Il faut aller dans le menu MSG et rechercher NMEA GxGSV et NMEA GxGST, une fois sur ces paramètres il faudra cocher les cases des ports UART1 et UART2 (on peut cocher tous les ports), il faut cliquer sur SEND avant de passer de NMEA GxGST a NMEA GxGSV
![](https://github.com/Francklin2/RTKanne/blob/main/Images/MSG.JPG) 

Schéma des connecteurs du ZED-F9R pour le câblage

![](https://github.com/Francklin2/RTKanne/blob/main/Images/schema-ZED-F9R.JPG)

