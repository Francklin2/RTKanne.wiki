Sur Android vous pouvez utiliser l'application Bluetooth GNSS pour faire du mocktail location, c'est a dire que les données de position d'Android seront remplacées par celles du récepteur bluetooth et seront utilisées par le système et toutes les applications. La seule contrainte est qu'il faut passer Android en mode développeur.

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
   