La version du récepteur avec PCB est recommandée pour obtenir un montage plus simple et plus fiable, notamment au niveau du port de charge USB.

### Résumé des étapes de montage

- 1 Imprimer le boitier et le capot (c'est long donc on peut en profiter pour avancer sur les autres étapes)

- 2 Programmer le récepteur ZED-X20P et l'ESP32C3, voir les détails dans les chapitres dédiés (Le port USB-C ne sera accessible qu'avec un câble USB-C coudé un fois soudé sur le PCB, il est donc plus simple de le programmer et le mettre à jour avant, idem pour l'ESP32C3, il faudra enlever le PCB du boitier pour accéder à son port USB-C)
_**Si vous devez programmer le ZED-X20P une fois le montage fini, ne pas allumer la batterie et retirer le jumper près de l'ESP32C3 (Risque d'endommager les cartes) **_
- 3 souder les pins 2,54mm sur le PCB, enlever la cale en plastique des pins, poser une feuille de plastique sur le PCB (type couverture de reliure), puis souder les cartes sur les pins
- 4 Souder les câbles avec connecteurs JST XH sur la batterie et l'interrupteur 
- 5 Monter le PCB dans le boitier
- 6 Branchez la batterie et l'interrupteur sur le PCB (bien respecter les polarités) et l'antenne sur l'ESP32C3
- 7 Allumez et vérifier que le récepteur est bien détecté par Sonarvision ou SWmaps)
- 8 Vous avez fini vous pouvez refermer le boitier et monter l'antenne

### Détails de l'assemblage du PCB


 