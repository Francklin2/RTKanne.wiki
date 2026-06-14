### Module Seeed Studio XIAO ESP32C3

La carte Seeed Studio XIAO ESP32C3 est peu couteuse (environ 7 euros) et une fois programmée peut servir a la fois de module bluetooth BLE et de régulateur 3,3 volts. Comme elle est est en BLE elle est compatible avec les applications IOS et certaines sur Android mais malheureusement pas avec Bluetooth GNSS sur Android mais elle se connecte correctement sur les application IOS Sonarvision et SWmaps.
Elle possède aussi une option de charge de batterie mais vu son faible courant de charge (200mA), je préfère utiliser un BMS externe et un interrupteur classique pour une charge plus rapide en 2 heures à 1 ampère d'une batterie 1800 mAh.

### Programmer l'ESP32C3 avec Arduino IDE

Pour programmer l'ESP32C3 vous devrez installer le logiciel Arduino IDE, vous devez ensuite charger les librairies Seeed Studio pour l'ESP32C3 en allant dans Files >> Preferences >> Additionnal Boards Manager URLs et ajouter ce lien:
[https://jihulab.com/esp-mirror/espressif/arduino-esp32.git](https://jihulab.com/esp-mirror/espressif/arduino-esp32.git)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/add_board.png)


et bien la selectionner dans les cartes, la page [Getting started with ESP32](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/) explique bien ces étapes.
Il faut ensuite ouvrir le programme du dossier XIAO-ESP32C3-BLE de mon GitHub dans l'arduino IDE et le compiler/télécharger sur l'ESP32C3, on peut tester si il est bien détecté par un iPhone dans Sonarvision/SWmaps ou SWmaps sur Android avant de procéder au câblage sur le PX1122R et la batterie et son BMS

Pour le câblage on branche TX du ESP32C3 sur RXD2 du PX1122R et RX de l'ESP32C3 sur TXD du PX1122R, pour l'alimentation on peut utiliser les sorties GND et 3,3V de l'ESP32C3 pour alimenter le PX1122R. L'ESP32C3 sera alimenté au dos sur les connecteurs BAT + et - aux sorties out+ et out- du BMS via un interrupteur on/off 

On peux aussi adapter ce module au ZED-F9P comme il est plus petit que celui de chez Ardusimple

![](https://github.com/Francklin2/RTKanne/blob/main/Images/ESP32C3-pin_map.png) ![](https://github.com/Francklin2/RTKanne/blob/main/Images/ESP32C3-battery_connect.png) 

Le schéma de câblage avec l'ESP32C3 est similaire à celui avec le module Ardusimple mis à part le placement des pins de l'ESP32C3


![](https://github.com/Francklin2/RTKanne/blob/main/Images/Schema_GNSS_ESP32C3.jpg)
  