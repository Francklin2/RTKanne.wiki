### Le GNSS PX1122R

Dans la gamme des récepteurs GNSS RTK Skytraq vendus chez Navspark a Taiwan, j'ai retenu le PX1122R L1/L2 pour une bonne compatibilité avec le réseau antipode composé a 80% de L1/L2, il existe aussi le PX1125R qui est en L1/L5 si on préfère utiliser le L5.

A noter que les frais de port sont extrêmement élevés 65$ + 28€ de taxes, il est donc recommandé de grouper ses achats pour amortir les frais de port entre les acheteurs (si on prends 3 récepteurs cela fait 30€ par personnes soit 80€ le PX1122R chacun au lieu de 150€).

Le récepteur NS-HP-GN2 PX112R de chez Navspark https://navspark.mybigcommerce.com/ns-hp-gn2-px1122r-l1-l2-rtk-breakout-board/ ne coute que 50$, elle est aussi très simplifiée dans sa conception et ne propose pas de port USB pour se configuration ni de pile pour une sauvegarde des éphémérides qui accélère le démarrage a froid. Malgré ces points faibles, ce récepteur reste une bonne base pour un GNSS RTK low cost, associé a un module bluetooth Adafruit Bluefruit ou Seeeduino ESP32C3 on obtient un récepteur RTK Bluetooth performant pour un prix d'environ 150 a 200€.
Vous pouvez trouver le manuel d'utilisateur et de configuration ici https://navspark.mybigcommerce.com/content/NS-HP-GN2-User-Guide.pdf 

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PX1122R-pinout.jpg)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/GNSS-RTK-Navspark.jpg)


### Configurer le PX1122R

Comme le NS-HP-GN2 PX1122R ne posséde pas de port USB, il faudra vous procurer un convertisseur USB UART fonctionnant en 3,3 volts, Celui ci sera connecté au pin TXD et RXD (ben croiser les cables TX/RX), au 2 entrées 3,3 volts pour le + et au 2 pin GND pour le -,
Le convertisseur USB UART doit etre configuré à 115200baud dans le gestionnaire de périphérique de windows, Il faut ensuite télécharger l'utilitaire de configuration [GNSS Viewer](https://navspark.mybigcommerce.com/content/GNSS_Viewer-CustomerRelease.zip) et le manuel [GNSS Viewer user guide](https://navspark.mybigcommerce.com/content/GNSS-Viewer-User-Guide.rev0.2.pdf) 
Une fois la connexion établie à 115200 bauds, voici les points a configurer:
- Passer le débit du port série a 115200 bauds, la config par défaut doit etre a 38400 bauds
- Vérifier que le mode SBAS est bien activé
- Activer les messages GST dans les messages NMEA
- Passer la fréquence de navigation à 2 Hz au lieu de 1 Hz par défaut

Il faut a chaque fois choisir de sauvegarder en RAM + Flash pour que les parametres soient enregistrés une fois que le récepteur a été débranché, débranchez et rebranchez le réce^teur pour être sur que la configuration est sauvegardée.   
Une fois la configuration terminée vous pouvez débrancher l'adaptateur USB UART pour le montage final.

### Cablage final du PX112R

Pour utiliser le PX1122R en RTK il faut envoyer les corrections RTCM sur l'autre port RXD2 de l'autre coté de la carte, nous ajouterons aussi une pile rechargeable sur le pin V_BCKP pour la sauvegarde mémoire avec une diode pour qu'elle se recharge quand le boitier est allumé et qu'elle ne l'alimente pas quand il est éteints 

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PX1122R-Wiring.jpg)
 
 