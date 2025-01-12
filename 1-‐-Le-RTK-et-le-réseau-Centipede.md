### Le système RTK (Real Time Kinematic)

Le RTK utilise 2 récepteurs GNSS pour améliorer la position de l'utilisateur, un récepteur nommé "Base" dont on connais la position avec le plus de précision possible, et le récepteur de l'utilisateur nommé "Rover". la Base dont on connait la position va recevoir par son antenne la position actuelle avec les erreurs causées par les pertubations ionosphériques et nuageuses, comme elle connait sa position réelle elle va en déduire les erreurs de position a cet endroit et pouvoir les transmettre via un flux de données au format RTCM au Rover. Plus le Rover est proche de sa Base plus il recevra des corrections justes, en pratique une distance inférieure a 30/40Km est recommandée pour une précision au centimètre, on peut aller jusqu'a 70Km pour un précision inférieure au mètre. On peut utiliser une Base personnelle ou passer par un réseau de bases connectées sur internet par un serveur NTRIP 

![](https://cdn.shopify.com/s/files/1/0552/3744/3745/files/how_does_NTRIP_work_1024x1024.jpg?v=1685614966)


### Le réseau NTRIP Centipede

Le réseau [Centipede](https://docs.centipede.fr) est un réseau Ntrip open source et collaboratif, on peut l'utiliser gratuitement et collaborer en créant et partageant une nouvelle Base sur leur réseau si il n'y en a pas dans la région ( voir la [doc ici](https://docs.centipede.fr/docs/base/) ), Centipede a déjà une bonne couverture en France et certains pays d'Europe ( voir la carte sur leur [site](https://docs.centipede.fr) ). Comme il y a un grand nombre de bases appelées Mountpoint dans les paramètres Ntrip, Les applications proposent une option pour choisir automatiquement la plus proche et affichent la distance par rapport à la base, il est préférable d'activer cette option pour simplifier la configuration.

Voici les paramètres a utiliser pour la configuration Ntrip de Centipede dans les applications

- Adresse caster: caster.centipede.fr

- Port: 2101

- Point de montage (Mountpoint) à choisir en fonction de votre situation, regarder sur https://centipede.fr/

- Fonctionne sans login mot de passe, ou avec 

- Login: centipede

- Mdp: centipede
- Format: RTCM3      

Pour plus d'informations, apprendre comment construire sa base ou un rover,  vous pouvez explorer le site de [Centipede](https://docs.centipede.fr) et leur [forum](https://forum.geocommuns.fr/c/rtk-centipede/18) 


### The RTK (Real Time Kinematic) System

RTK uses two GNSS receivers to improve the user's position: a receiver called "Base" whose position is known with the highest possible accuracy, and the user's receiver called "Rover". The Base, whose position is known, will receive the current position through its antenna with errors caused by ionospheric and cloud disturbances. Since it knows its actual position, it will deduce the position errors at that location and transmit them via a data stream in RTCM format to the Rover. The closer the Rover is to its Base, the more accurate corrections it will receive. In practice, a distance of less than 30/40km is recommended for centimeter accuracy, and up to 70km for sub-meter accuracy. One can use a personal Base or go through a network of bases connected to the internet via an NTRIP server.

### The NTRIP Centipede Network

The [Centipede](https://docs.centipede.fr/) network is an open-source and collaborative Ntrip network. It can be used for free, and you can collaborate by creating and sharing a new Base on their network if there isn't one in the region (see the [doc here](https://docs.centipede.fr/docs/base/)). Centipede already has good coverage in France and some European countries (see the map on their [site](https://docs.centipede.fr/)). As there are a large number of bases called Mountpoints in the Ntrip parameters, applications offer an option to automatically choose the closest one and display the distance from the base. It's preferable to activate this option to simplify the configuration.
Here are the parameters to use for Centipede's Ntrip configuration in applications:
Caster address: caster.centipede.fr
Port: 2101
Mountpoint to be chosen according to your situation, check on https://centipede.fr/
Works without login password, or with:
Login: centipede
Password: centipede
Format: RTCM3
For more information, to learn how to build your base or rover, you can explore the [Centipede](https://docs.centipede.fr/) site and their [forum](https://forum.geocommuns.fr/c/rtk-centipede/18).