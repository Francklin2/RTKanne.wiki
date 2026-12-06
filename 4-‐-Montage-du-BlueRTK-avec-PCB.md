La version du récepteur avec PCB est recommandée pour obtenir un montage plus simple et plus fiable, notamment au niveau du port de charge USB. La dernière évolution est la lecture du niveau de la batterie par l'ajout de 2 résistances câblées sur le PCB (voir en fin de chapitre) 
 
### Résumé des étapes de montage

- 1 Imprimer le boitier et le capot (c'est long donc on peut en profiter pour avancer sur les autres étapes)

- 2 Programmer le récepteur ZED-X20P et l'ESP32C3, voir les détails dans les chapitres 2/3 dédiés (Le port USB-C ne sera accessible qu'avec un câble USB-C coudé un fois soudé sur le PCB, il est donc plus simple de le programmer et le mettre à jour avant, idem pour l'ESP32C3, il faudra enlever le PCB du boitier pour accéder à son port USB-C). Si vous ajoutez les résistances pour la lecture du niveau de la batterie vous devrez charger le code du dossier XIAO_ESP32C3_Vbatt_V2_2 

_** Si vous devez programmer le ZED-X20P ou l'ESP32C3 une fois le montage fini, ne pas allumer la batterie et retirer le jumper près de l'ESP32C3 (Risque d'endommager le régulateur 3,3V) **_
- 3 souder les pins 2,54mm sur le PCB, enlever la cale en plastique des pins, poser une feuille de plastique sur le PCB (type couverture de reliure), puis souder les cartes sur les pins. Vous pouvez aussi ajouter les 2 résistances câblées pour la lecture du niveau de la batterie (voir en fin de chapitre)
- 4 Souder les câbles avec connecteurs JST XH sur la batterie et l'interrupteur 
- 5 Monter le PCB dans le boitier
- 6 Branchez la batterie et l'interrupteur sur le PCB (bien respecter les polarités de la batterie) et l'antenne sur l'ESP32C3
- 7 Allumez et vérifier que le récepteur est bien détecté par Sonarvision ou SWmaps)
- 8 Vous avez fini vous pouvez refermer le boitier et monter l'antenne

### Détails de l'assemblage du PCB

- Le PCB imprimé chez Aisler à 3 perçages au diamètre 3mm standard au lieu de 5 mm requis pour bien s'emboiter sur les supports du boitier, vous devez les réaléser en utilisant en premier un foret de 4mm puis 5mm pour ne pas risquer de casser le PCB (si vous avez du 3,5mm/4mm/4,5mm/533 c'est encore mieux)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Percage.jpg)

- Vous pouvez ensuite souder les pins 2,54mm sur le PCB du coté des marquages d'emplacement de carte, comme tous les connecteurs ne sont pas utilisés, vous pouvez ne souder qu'une partie des pins comme sur les photos ci-dessous

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Soudé-dessous.jpg)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Soudé-dessus.jpg)

- A l'aide d'une petite pince ou d'un tournevis très fin, enlevez les supports plastiques des pins, sauf pour les 2 connecteurs de batterie et d'interrupteur

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Enlever-plastique-pin.jpg)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Pin-fini.jpg)

- Découpez une feuille de plastique type couverture de reliure (un peu rigide et épais) de quoi couvrir le PCB jusqu'au connecteurs batterie et interrupteur. Aidez vous d'une petite pince pour enfoncer le plastique sur les pins, après chaque percage remonter la feuille en haut des pins pour que les trous soient correctement écartés et que la feuille ne gondole pas une fois plaquée au PCB, elle évitera ensuite à la soudure de ne pas couler entre les PCB et écartera les cartes et le PCB de 0,8 mm.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Plastique.jpg)

Plaquer au mieux le plastique pour l'ajuster au PCB

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-avec-Plastique.jpg)

- Vous pouvez commencer à souder les cartes sur le PCB et couper le haut des pins au dessus des soudures NE PAS COUPER LES 2 PINS POUR LE CAVALIER A COTE DE L'ESP32C3 attention au sens du régulateur Pololu (un des connecteur fait un angle qui sert de repère)

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Couper-pins.jpg)

- A ce stade vous pouvez ajouter les 2 résistances pour la lecture du niveau de batterie, les câbles sont à souder sur les points IN et GND du régulateur 3,3V et sur le Pin A2/GPIO4 de l'ESP32C3

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Resistances-3.jpg)

- soudez ensuite les câbles avec connecteurs sur la batterie et l'interrupteur, ajuster les longueurs de câble pour pouvoir poser la batterie à coté du boitier et pour le câble de l'interrupteur juste la longueur pour aller au connecteur du PCB 

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Cablage-batterie-switch.jpg)


Vous pouvez ne souder que le BMS USB et le régulateur, brancher la batterie et l'interrupteur et ajouter le cavalier pour test l'alimentation de l'ESP32C3 et du ZED-X20P avant de les souder (le câble dessiné en blanc sur le PXB est le positif de la batterie) 

_N'hésitez pas à vérifier au testeur les soudure et si il n'y a pas de court circuits avant de mettre sous tension_

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Connexion-batterie.jpg)

Ajouter le Jumper d'alimentation de l'ESP32C3, il doit faire la hauteur de l'ESP32C3, limez le si il est trop haut, couper la longueur de pin qui dépasse. le jumper doit avoir la même auteur que l'ESP32C3 pour ne pas frotter sur la batterie une fois le capot fermé.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Jumper.jpg)

Le montage du PCB est terminé, vous pouvez le tester avant de la monter dans le boitier 

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-Fini.jpg) 

- Ajouter le bouchon du port USB-C au boitier puis monter le PCB dans le boitier et fixez le avec 3 vis M2,5x5 et des rondelles M3x7

![](https://github.com/Francklin2/RTKanne/blob/main/Images/PCB-boitier-avec-vis.jpg)

- Coller l'antenne de l'ESP32C3 dans le bas du capot (elle est autocollante), Mettez un scotch double face sur le haut de la batterie et coller la batterie au capot.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Capot-avec-antenne-batterie.jpg)

- Le récepteur est monté vous pouvez refermer le capot en rangeant bien les câbles de la batterie et fixer le capot avec 4 vis tête fraisée M1,5x8

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Boitier-et-capot-finis.jpg)   


****Ajout de 2 résistances pour la lecture du niveau de la batterie****

La dernière évolution du projet est l'ajout de la lecture du niveau de la batterie dans l'application (Sonarvision et SWmaps) comme elle n'était pas présente lors de la conception du PCB, il faudra ajouter 2 résistances de 100 Ohms 1% câblées sur le PCB en attendant l'évolution de celui-ci. Ces 2 résistances forment un pont diviseur qui divisent la tension de la batterieie par 2 avant de l'envoyer au Pin A2/GPIO4 de l'ESP32C3 qui lira la tension par son ADC et l'enverra à l'application via Battery Service Bluetooth. Le pont sera connecté après l'interrupteur au niveau de l'entrée IN et GND du régulateur 3,3V.

Voici le schéma modifié avec le pont diviseur

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Schema_X20P_ESP32C3_Vbatt.jpg)

- Pour commencencer relier ensemble un cité des 2 résistances, souder un câble dessus, souder ensuite un cable sur les 2 autres coté des résistances et isolez les soudures avec de la gaine thermo.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Resistances-1.jpg)

- Protégez ensuite l'ensemble avec de la gaine Thermos

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Resistances-2.jpg)

- Positionnez les résistances entre les régulateur et l'ESP32C3 et soudez les 2 câbles d'entrée du pont diviseur sur IN et GND du régulateur 3,3V et la sortie du pont diviseur sur le Pin A2/GPIO4 de l'ESP32C3.

![](https://github.com/Francklin2/RTKanne/blob/main/Images/Resistances-3.jpg)

Le code dans le dossier XIAO_ESP32C3_Vbatt_V2_2 devra être chargé dans l'ESP32C3 pour utiliser l'option de lecture du niveau de la batterie 