### Le système RTK (Real Time Kinematic)

Le RTK utilise 2 récepteurs GNSS pour améliorer la position de l'utilisateur, un récepteur nommé "Base" dont on connais la position avec le plus de précision possible, et le récepteur de l'utilisateur nommé "Rover". la Base dont on connait la position va recevoir par son antenne la position actuelle avec les erreurs causées par les pertubations ionosphériques et nuageuses, comme elle connait sa position réelle elle va en déduire les erreurs de position a cet endroit et pouvoir les transmettre via un flux de données au format RTCM au Rover. Plus le Rover est proche de sa Base plus il recevra des corrections justes, en pratique une distance inférieure a 30/40Km est recommandée pour une précision au centimètre, on peut aller jusqu'a 70Km pour un précision inférieure au mètre. On peut utiliser une Base personnelle ou passer par un réseau de bases connectées sur internet par un serveur NTRIP 

![](https://cdn.shopify.com/s/files/1/0552/3744/3745/files/how_does_NTRIP_work_1024x1024.jpg?v=1685614966)


### Le réseau NTRIP Centipede

![](https://docs.centipede.fr/assets/images/index/centipede_petit2.png)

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