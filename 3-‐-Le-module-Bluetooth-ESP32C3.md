### Module Seeed Studio XIAO ESP32C3

La carte Seeed Studio XIAO ESP32C3 est peu couteuse (environ 7 euros) et une fois programmée peut servir a la fois de module bluetooth BLE et de régulateur 3,3 volts. Comme elle est est en BLE elle est compatible avec les applications IOS et certaines sur Android mais malheureusement pas avec Bluetooth GNSS sur Android mais elle se connecte correctement sur les application IOS Sonarvision et SWmaps.
Elle possède aussi une option de charge de batterie mais vu son faible courant de charge (200mA), je préfère utiliser un BMS externe et un interrupteur classique pour une charge plus rapide en 2 heures à 1 ampère d'une batterie 1800 mAh.

### Programmer l'ESP32C3 avec Arduino IDE

Pour programmer l'ESP32C3 vous devrez installer le logiciel Arduino IDE, vous devez ensuite charger les librairies Seeed Studio pour l'ESP32C3 en allant dans Files >> Preferences >> Additionnal Boards Manager URLs et ajouter ce lien:
[https://jihulab.com/esp-mirror/espressif/arduino-esp32.git](https://jihulab.com/esp-mirror/espressif/arduino-esp32.git)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/add_board.png)

Aller ensuite dans le menu Tools >> Board >> Boards Manager rechercher ESP32 et charger la dernière version de ESP32

![](https://github.com/Francklin2/RTKanne/blob/main/Images/add_esp32c3.png)

Retourner dans Tools >> Board >> Arduino Uno >>  ESP32 >> XIAO ESP32C3 (Tout en bas de la liste)
Choisir ensuite dans Tools >> Port le port com correspondant a l'ESP32C3 branché en USB

En bas a droite de la fenêtre d'Arduino IDE, vous devriez voir que l'ESP32C3 est connecté.
la page [Getting started with ESP32](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/) explique bien ces étapes.

En faisant File >> open, on choisi ouvrir le fichier XIAO-ESP32C3-V2.ino du dossier XIAO-ESP32C3-V2 de mon GitHub, on le compile/télécharge sur l'ESP32C3 en cliquant sur le bouton blanc rond avec une fléche en haut à gauche de l'interface.
On peut tester si il est bien détecté par un iPhone dans Sonarvision ou SWmaps avant de procéder a la soudure sur le PCB ou au câblage.
SI on compte utiliser une récepteur PX1122R, il faut charger ke programme du dossier XIAO-ESP32C3-BLE. Si on a ajouté les résistances pour la lecture du niveau de la batterie (détails dans le chapitre montage du BlueRTK avec PCB), il faudra charger le programme du dossier XIAO_ESP32C3_Vbatt_V2_2


Pour le câblage on branche TX du ESP32C3 sur RXD du récepteur et RX de l'ESP32C3 sur TX du récepteur, pour l'alimentation on peut utiliser les sorties GND et 3,3V de l'ESP32C3 pour alimenter le récepteur. L'ESP32C3 sera alimenté au dos sur les connecteurs BAT + et - aux sorties out+ et out- du BMS via un interrupteur on/off 


![](https://github.com/Francklin2/RTKanne/blob/main/Images/ESP32C3-pin_map.png) 

![](https://github.com/Francklin2/RTKanne/blob/main/Images/ESP32C3-battery_connect.png) 

Le schéma de câblage avec l'ESP32C3 est similaire à celui avec le module Ardusimple mis à part le placement des pins de l'ESP32C3


![](https://github.com/Francklin2/RTKanne/blob/main/Images/Schema_GNSS_ESP32C3.jpg)

Version modifiée du schéma avec pont diviseur pour la lecture du niveau de la batterie

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Schema_X20P_ESP32C3_Vbatt.jpg)

  