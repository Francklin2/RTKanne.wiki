# Bluetooth GNSS

Sur Android vous pouvez utiliser l'application Bluetooth GNSS pour faire du mock location,c'est a dire que les données de position d'Android seront remplacées par celles du récepteur bluetooth et seront utilisées par le système et toutes les applications. La seule contrainte est qu'il faut passer Android en mode développeur.
Cette application ne fonctionne pour l'instant qu'avec le module bluetooth Ardusimple le BLE de l'ESP32C3 est en coirs de développement.

Pour passer Android en mode développeur, allez dans les paramètres puis dans A propos du téléphone, il faut ensuite cliquer 7 fois sur le numéro de build (ou numéro de version), un message vous dira que vous êtes en mode développeur. Vous trouverez le menu développeur en bas des paramètres. Vous pouvez trouver plus de détails sur le passage en mode développeur selon les marques de téléphone ou versions d'Android sur [developer.android.com](https://developer.android.com/studio/debug/dev-options?hl=fr)

Pour installer BluetoothGNSS vous pouvez passer par le Play store [Bluetooth GNSS](https://play.google.com/store/apps/details?id=com.clearevo.bluetooth_gnss&hl=fr)
Une fois l'appli installée, au premier démarrage elle vous demandera d'aller dans le menu développeur pour sélectionner l'application de location fictive et choisir Bluetooth GNSS, c'est en bas de page. On peut aussi activer l'option pour le forçage de toutes les mesures du GNSS.


![](https://github.com/Francklin2/RTKanne/blob/main/Images/MockLocation.jpg)

Ensuite retourner dans Bluetooth GNSS, allez dans les paramètres (le pignon en haut a droite) vous pouvez alors scanner les périphériques bluetooth dans le menu Sélect Bluetooth Device et choisir BT+BLE Bridge Axxx


![](https://github.com/Francklin2/RTKanne/blob/main/Images/BluetoothGNSSBLE.jpg)

Pour Finir vous devrez entrer les paramètres Ntrip du serveur Centipede, il y a aussi des coordonnées de position de référence a entrer dans Ref Lat Non for sorting pour que les mountpoint soient classés par la position la plus proche de cette position si l'option Sort by nearest to Ref Lat Lon est activée (il est plus simple d'utiliser cette fonction). 
Ensuite cliquer sur List streams from above server pour chaser la liste des mount point (stations de référence), allez dans la case Streams(mount-point) et choisissez la plus proche de vous (moins de 40Km est idéal) 


![](https://github.com/Francklin2/RTKanne/blob/main/Images/BluetoothGNSSNtrip.jpg)

L'application est maintenant configurée, sauvegardez et retournez a l'écran d'accueil, allumez le récepteur et cliquez sur le bouton de connexion en bas a droite, si tout est Ok dans la check-list, vous allez voir une position et l'état du récepteur, attendez d'avoir le fix RTK, laissez l'application ouverte en fond de tache et toutes les applications utiliseront la position de bluetooth GNSS, par exemple vous pouvez utiliser l'application Visualiseur GNSS pour afficher la position sur une carte et faire des enregistrements de tracés GPX. 

![](https://github.com/Francklin2/RTKanne/blob/main/Images/RTKstat.jpg)


### Bluetooth GNSS app on Android

On Android, you can use the Bluetooth GNSS application for mock location, which means that Android's position data will be replaced by that of the Bluetooth receiver and will be used by the system and all applications. The only constraint is that you need to put Android in developer mode.
To put Android in developer mode, go to Settings then About phone, then click 7 times on the build number (or version number). A message will tell you that you are in developer mode. You will find the developer menu at the bottom of the settings. You can find more details on how to enter developer mode for different phone brands or Android versions on [developer.android.com](https://developer.android.com/studio/debug/dev-options?hl=fr)

To install BluetoothGNSS, you can go through the Play Store [Bluetooth GNSS](https://play.google.com/store/apps/details?id=com.clearevo.bluetooth_gnss&hl=fr)
Once the app is installed, at first launch it will ask you to go to the developer menu to select the mock location app and choose Bluetooth GNSS, which is at the bottom of the page. You can also activate the option to force all GNSS measurements.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/MockLocation.jpg)

Then return to Bluetooth GNSS, go to the settings (the gear icon at the top right), you can then scan for Bluetooth devices in the Select Bluetooth Device menu and choose BT+BLE Bridge Axxx

![](https://github.com/Francklin2/RTKanne/blob/main/Images/BluetoothGNSSBLE.jpg)

Finally, you will need to enter the Ntrip parameters of the Centipede server. There are also reference position coordinates to enter in Ref Lat Lon for sorting so that the mountpoints are sorted by the position closest to this position if the Sort by nearest to Ref Lat Lon option is activated (it is simpler to use this function).
Then click on List streams from above server to load the list of mount points (reference stations), go to the Streams(mount-point) box and choose the one closest to you (less than 40Km is ideal)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/BluetoothGNSSNtrip.jpg)

The application is now configured, save and return to the home screen, turn on the receiver and click on the connection button at the bottom right. If everything is OK in the checklist, you will see a position and the receiver status. Wait for the RTK fix, leave the application open in the background, and all applications will use the position from Bluetooth GNSS. For example, you can use the GNSS Viewer application to display the position on a map and record GPX tracks.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/RTKstat.jpg)


# SWmaps

L'applicationn SWmaps est disponible sur Android et fonctionne avec les modules Bluetooth Ardusimple et ESP32C3 en BLE, ce n'est pas une application de guidage mais elle vous permettra de tester le bon fonctionnement et la précision du récepteur RTK   