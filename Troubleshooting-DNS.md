Léon de Ryckel 13/12/2023 2TL2
# Scénario 1
Problème:  L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.  
### Collecte des symptômes/Outils utilisé
- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa)
- **ip a/Ifconfig**: Normalement le dhcp devrait assigner une adresse ip au client et on va pouvoir verifier cela avec un ip a ou un Ifconfig sur le poste client que c'est bien le cas. Ces commandes peuvent être utilisée pour afficher l'état actuel et les caractéristiques des interfaces réseau de notre appareil. Dans notre cas on veut voir si notre poste client a bien recu et une adresse ip du dhcp et si oui laquelle (Dans le cas d'un ip a nous nous intéresserons à l'interface eth0 car c'est celle-ci qui est utilisé pour les communications avec d'autres appareils). 
<br><img width="723" alt="Capture d’écran 2023-12-13 à 14 42 10" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/fb1b2f3e-ffa8-4a83-af2f-3f44c1931c9f">
<br><img width="726" alt="Capture d’écran 2023-12-13 à 14 47 13" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/573ae471-62cb-4e6a-ba38-60156249d1cf">
<br>On peut voir que lorsque on utilise les 2 commandes, elles nous retournent ce qui nous intéresse ici, l'adresse ip de notre poste client qui est donc 192.168.0.13 <br>
<br>

- **ping**: La commande ping sert à vérifier la connectivité réseau entre deux hôtes du meme réseau ou non. Etant donné que l'employe se plaint de ne plus pouvoir naviguer sur internet on va essayer de voir cela en faisant un ping depuis la machine client sur l'url www.google.com, ensuite sur l'adresse ip de google donc 8.8.8.8 et enfin sur l'adresse ip du résolveur.<br>
<img width="613" alt="Capture d’écran 2023-12-13 à 15 11 56" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/58c0b23c-9c74-48af-8597-2e77dc498f5a"> <br>
On peut constater que le ping ne veut meme pas se lancer sur www.google.com car il y a un problème dans la résolution du nom. Ce qui est un très bon indicateur du problème!! Ensuite on peut voir que le ping sur google mais via l'adresse ip fonctionne ainsi que le ping sur une machine du meme reseau. --> on peut donc en déduire que le problème viens surement du dns car le ping vers une adresse ip marche mais pas le ping vers un url.

- **dig**: Cette commande permet d'interroger les serveurs de noms de domaine (DNS) pour divers types d'informations liées au DNS. On va en quelque sorte forcer la requête à passer par le dns en précisant son adresse ip. On va l'utiliser depuis la machine client avec un **dig @192.168.0.1 www.google.com.** donc l'adresse ip du résolveur et l'url www.google.com qui ne fonctionnait pas lors d'un simple ping.<br>
<br><img width="644" alt="Capture d’écran 2023-12-13 à 16 44 16" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/dcbdf955-0130-41cb-ab1b-de134c94bf0b"> <br>
On peut constater que cette fois ci ca marche, qu'on ne reçoit pas d'erreur et qu'on a bien reçu une réponse. <br>
--> On peut donc déduire que le DNS fonctionne mais que le poste client-1 n'a pas connaissance de celui ci sans qu'on lui précise.

- **dhclient -r/dhclient/Wireshark** : Pour voir si le poste client-1 reçoit ou non les informations concernant l'adresse ip du resolveur dns de la part du dhcp, nous allons utiliser la commande dhclient -r pour libérer ce que le dhcp lui a assigné donc son ip et ensuite on va refaire une demande avec dhclient et on va analyser ce qui se passe dans wireshark. Wireshark permet d'analyser les différents paquets envoyer sur une interface réseau. On va utiliser wireshark au niveau du dhcp pour voir le fonctionnement de celui-ci et plus particulièrement si il donne des informations sur le dns.
<br><img width="317" alt="Capture d’écran 2023-12-14 à 12 11 35" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/12197bba-3a54-436b-bf82-d652f963a03c">
<br><img width="1362" alt="Capture d’écran 2023-12-14 à 12 13 50" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/729ba23b-a4ce-4be9-853c-c186b9fbcedf">
<br><img width="964" alt="Capture d’écran 2023-12-14 à 14 24 40" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/c39ae0b4-7303-4ffd-951c-e107eaa88bb4">

- En analysant les différentes traces wireshark (DORA) on voit que le dhcp fonctionne correctement, il y a bien un release ,un discover, une offer, une request et un ack. Néanmoins, on voit qu'il n'y pas eu d'informations donné par le dhcp concernant le dns. Le poste client ne peut donc pas connaitre l'existence de celui-ci.

### Description du problème 
- Avec tous les symptômes collecté nous pouvons déduire que le problème vient du fait que client-1 n'a pas connaissance du dns si on ne le lui précise pas comme on pourrait le faire avec un dig. Cela dit le dns fonctionne correctement. Le problème vient donc du dhcp qui ne donne pas d'informations au poste client-1 concernant le résolveur dns. Le poste client ne peut donc pas naviguer sur internet car la conversion d'url en adresse ip ne peut pas marcher vu qu'il ne passe par le dns qu'il ne connait pas.

### Proposition de solution
- ***Modification du fichier dhcpd.conf:*** Suite à tous ce qu'on a pu constater avant on va donc aller dans le fichier /etc/dhcp/dhcpd.conf du dhcp et on va ajouter la ligne option domain-name-servers 192.168.0.1; qui va spécifier le serveur dns avec son addresse ip. Cela va permettre au dhcp de donner ces informations au poste client1.
<br><img width="523" alt="Capture d’écran 2023-12-14 à 14 01 13" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/34abe6a5-57ba-4ab8-be09-661e80a50918">

- ***test du ping www.google.com:*** Après avoir relancer le dhcp. On va tester de faire le ping www.google.com qui ne fonctionnait pas avant cette modification et on peut voir que ca marche. Le poste client a donc bien accès au dns désormais.
<br><img width="669" alt="Capture d’écran 2023-12-14 à 13 59 55" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/818119fc-8cce-4c2f-8bbb-8bc12eb1413c">
- ***test du links www.google.com:*** Pour être sur que tout fonctionne bien on va faire un links sur www.google.com. Links permet d'ouvrir la page web depuis son url en ligne de commande. On voit bien que tout marche correctement et que les problèmes lié au poste client 1 de ne plus pouvroir naviguer sur internet ont été réglé!
<br><img width="721" alt="Capture d’écran 2023-12-14 à 14 00 30" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/79b5ea51-c35a-4620-9ade-d344585088ff">

- ***Wireshark:*** Petite confirmation avec wireshark qui cette fois ci transmet bien les informations concernant le dns (Domain Name Server) ce qui confirme que le problème venait bien de là 
<br><img width="1030" alt="Capture d’écran 2023-12-14 à 14 21 40" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/a1bc2ae5-01e6-4326-b7c7-8640d961555e">

# Scénario 2
Problème: L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

### Collecte des symptômes/Outils utilisé
- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa)

- On va réutiliser les commandes du scénario 1 et on voit que celle-ci fonctionne dans tous les cas précédents.
- Nous allons maintenant faire un ping sur www.formation.lab et on voit que cela ne fonctionne pas mais le problème ne peut pas être le meme que celui qu'on avait dans le cas1 car le ping sur www.google.com marche donc client-1 a bien recu les informations du dns. Le problème vient donc bien seulement de l'url www.formation.lab.
<br><img width="470" alt="Capture d’écran 2023-12-14 à 16 24 56" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/4d9d8e03-f9d9-485b-aa3b-f7d834c67fd3">
- ***nslookup:*** On va essayer un nslookup www.formation.lab pour voir si on peut recevoir l'adresse ip du site. Nslookup permet d'interroger le serveur dns et de récupérer l'adresse ip d'un site à partir d'un url et inversement avec une requete Dns inverse ou on va donner l'addresse ip et recevoir en retour le nom du site. 
<br><img width="451" alt="Capture d’écran 2023-12-14 à 16 33 20" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/b77fabbf-97d2-41dc-bfd7-142fef7dcc8e">
<br> On peut voir que ca ne fonctionne pas car la requête passe bien par le dns mais nous retourne qu'il ne trouve pas le site.
- ***Wireshark:*** Pour voir plus précisément ce qu'il se passe on va analyser la trace wireshark sur le résolveur lors du nslookup.
<br><img width="1344" alt="Capture d’écran 2023-12-14 à 18 29 49" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/fce790b4-1a85-4181-a63d-f3676e0dba46">
<br> On peut voir dans wireshark que le serveur dns ne trouve pas de nom www.formation.lab dans son fichier de configuration. Il y donc un problème car on voit seulement deux paquets: un du poste client au resolveur et un du resolveur au client. Cela veut dire que le dns ne fais aucune requête supplémentaire pour essayer de trouver ce qu'on recherche et renvoie donc qu'il ne connait pas ce nom.

- ***fichier soa:*** On va aller voir dans les fichiers du soa si le fichier de zone forward pour le site www.formation.lab existe et si il est bien configuré ainsi que dans le fichier named.conf pour voir si la zone a été bien configuré.
<br><img width="377" alt="Capture d’écran 2023-12-14 à 16 58 49" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/0a4265f1-f9e5-45a8-a8f1-cf656835a5e3">
<br><img width="651" alt="Capture d’écran 2023-12-14 à 17 01 00" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/9a04d0a2-7e63-4bf0-b913-becfd2573821">
<br>On peut voir que les fichiers sont bien configurer. La zone formation.lab existe donc bien et que le serveur la gère bien en tant que "Master"

- ***dig:*** On va donc essayer un dig mais en passant par l'adresse ip du soa. Pour rappel Cette commande permet d'interroger les serveurs de noms de domaine (DNS) pour divers types d'informations liées au DNS. On va donc faire un dig @192.168.0.2 www.formation.lab 
<br><img width="643" alt="Capture d’écran 2023-12-14 à 17 14 38" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/f5eb20b7-1e30-4bda-8dfe-519986e1efc4">
<br>On peut voir que ca fonctionne et qu'on a bien une réponse quand on passe par le soa. 

### Description du problème 
- On peut remarquer que le problème survient seulement lors des requetes vers le site www.formation.lab. Le dns n'arrive pas à trouver le nom de ce site. Pourtant, la zone formation.lab existe bien et est bien référencé dans le soa. En effet lorsque l'on fait un dig avec l'adresse ip du soa sur www.formation.lab on reçoit bien une réponse.
Suite au diagnostic ci-dessus, je peux en déduire que le problème vient donc du resolveur qui ne référence pas la zone formation.lab et qui ne va donc pas forwarder les requêtes vers le soa.

### Proposition de solution
- ***Modification du fichier résolveur:*** On va modifier le fichier named.conf du résolveur pour qu'il forwarde les requetes de formation.lab vers le soa. On va donc y ajouter ceci. On va ensuite redémarrer le resolver.
<br><img width="352" alt="Capture d’écran 2023-12-14 à 18 45 23" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/24dc58a6-2dba-4172-8305-e649d7a0b0d2">
- ***Ping:*** Pour vérifier si ca marche on va tout simplement faire un ping vers www.formation.lab et on peut voir que ca fonctionne désormais!
<br><img width="683" alt="Capture d’écran 2023-12-14 à 18 48 07" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/65bc87c3-0a73-4a62-bd1f-b4fe548aed53">
- ***nslookup:*** Pour confirmer cela on va faire un nslookup vers www.formation.lab et on peut voir que ca nous renvoie bien l'addresse ip cette fois ci ou est localisé le site
<br><img width="418" alt="Capture d’écran 2023-12-14 à 18 57 04" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/88f81f10-afdf-439f-b0ac-3cf0a80c9e45">
- ***Wireshark:*** Pour dernière vérification on va voir ce que nous dit wireshark maintenant quand on fait un nslookup depuis le poste client vers le site. On peut voir maintenant qu'il a bien 4 paquets et donc qu'en plus de celui entre le poste client et le resolveur, le, resolveur forwarde bien la requête vers le soa: source 192.168.01 (résolveur) vers 192.168.0.2 (soa) et inversement.
<br><img width="1305" alt="Capture d’écran 2023-12-14 à 18 59 32" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/09145d2b-dc2a-4755-a9ac-d2a4e3d942e6">
<br><img width="547" alt="Capture d’écran 2023-12-14 à 19 02 29" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/c1bcf933-5858-4d13-8398-0296c2074e15">
<br> On peut voir que cette fois-ci le dns trouve bien l'url et nous renvoie bien l'ip du site.

# Scénario 3
Problème: L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

### Collecte des symptômes/Outils utilisé
- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa)
-les commandes utilisé précédemment: on voit que tout marche sauf quand on fait une requete vers formation.lab
-***Wireshark/Nslookup:*** on va faire un nslookup www.formation.lab et voir ce qu'il se passe dans ce cas-ci (dans le scénario 2 wireshark disait qu'il ne trouvait pas www.formation.lab).
<br><img width="1260" alt="Capture d’écran 2023-12-15 à 14 50 58" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/3d31d536-f560-4016-b77d-4eb78a1158a1">
<br> Ici on voit que le dns connais l'url www.formation.lab et forwarde bien la requête vers le soa. On peut voir qu'il y a bien 4 paquets : client-1 vers le résolveur, résolveur(192.168.01)  vers soa (192.168.0.2) et inversement. Le problème est que le soa (192.168.0.2) dit au resolveur (192.168.0.1) qu'il y a un problème dans le serveur www.formation.lab. On peut donc en déduire que le problème vient du soa.
-***Soa:*** quand on démarre le soa avec la commande named-g on peut voir qu'il y a un problème
<br><img width="711" alt="Capture d’écran 2023-12-15 à 16 36 16" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/2ba6c81c-624d-4a24-baa8-f200e39f0c6a">
<br> On peut voir que la zone formation.lab ne se charge pas à cause d'erreurs. Il y a un problème d'enregistrement d'adresse, le nom d'hote du serveur ne peut donc pas être résolu comme une adresse. Cela confirme ce que Wireshark nous disait ci-dessus.
<br> Suite à cette erreur on va aller voir dans les fichiers du soa et on voit que le fichier de zone forward existe bel et bien on va donc aller regarder dans le named.conf du soa pour voir si celui-ci est bien référence et on voit que c'est le cas. Le problème ne peut donc pas venir de là.
<br><img width="482" alt="Capture d’écran 2023-12-15 à 16 46 15" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/1ee996af-6ca9-43eb-aa25-8de3e2393947">

### Description du problème 
- Suite au diagnostic ci-dessus, on comprend que le problème vient clairement du soa et en particulier du fichier de zone forward qui est mal configuré. Les requêtes ne peuvent donc pas marcher et le client ne peut donc pas accéder à l'intranet car le fichier qui gère cela dans le soa est mal configuré.
<br><img width="610" alt="Capture d’écran 2023-12-15 à 16 42 42" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/79e6fd8a-37b4-46e2-a0af-4126f4eb11f9">

### Proposition de solution
- ***Modification du fichier:*** On va donc corriger le fichier formation.lab afin qu'il puisse fonctionner. On va rajouter un point après le soa.formation.lab. car celui ci indique que le domaine est un nom de domaine absolu et que le dns ne doit pas le modifier.
<br><img width="622" alt="Capture d’écran 2023-12-15 à 17 15 38" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/549fe963-2764-4908-91e7-317e9cad28b8">
<br>Ensuite, on va relancer le soa et on voit que cette fois-ci il se charge sans erreur.<br>
- ***Ping:*** Pour confirmer que tout marche, on va faire un ping depuis le poste client vers www.formation.lab et on peut voir que ca marche!
<br><img width="720" alt="Capture d’écran 2023-12-15 à 17 25 24" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/68c8566c-25d4-4457-b2c4-abe8abf832df"><br>
- ***Nslookup:*** On va faire la meme chose avec nslookup www.formation.lab pour voir si on nous retourne bien l'adresse ip d'ou est localisé le site. Et on peut voir que tout est ok
<br><img width="450" alt="Capture d’écran 2023-12-15 à 17 26 59" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/a824ed39-fa9d-4733-b4da-ca2300939c3c"><br>
- ***Wireshark:*** On va analyser ce qu'il se passe sur le résolveur quand on fait la commande ci-dessus. Et on peut voir que contrairement à ce qu'il se passe ci-dessus, le soa n'indique pas de problème dans le serveur.
<br><img width="1297" alt="Capture d’écran 2023-12-15 à 17 29 51" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/9d725442-7dbc-4d4e-9f9a-bcc7497a5cf5">



