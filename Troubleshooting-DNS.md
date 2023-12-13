# Scénario 1
Problème:  L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.  
### Outils utilisé
- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa)
- **ip a/Ifconfig**: Normalement le dhcp devrait assigner une adresse ip au client et on va pouvoir verifier avec un ip a ou un Ifconfig sur le poste client que c'est bien le cas. Ces commandes peuvent être utilisée pour afficher l'état actuel et les caractéristiques des interfaces réseau de notre appareil. Dans notre cas on veut voir si notre poste client a bien recu et une adresse ip du dhcp et si oui laquelle (Dans le cas d'un ip a nous nous intéresserons à l'interface eth0 car c'est celle-ci qui est utilisé pour les communications avec d'autres appareils). 
<br><img width="723" alt="Capture d’écran 2023-12-13 à 14 42 10" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/fb1b2f3e-ffa8-4a83-af2f-3f44c1931c9f">
<br><img width="726" alt="Capture d’écran 2023-12-13 à 14 47 13" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/573ae471-62cb-4e6a-ba38-60156249d1cf">
<br>On peut voir que lorsque on utilise les 2 commandes, elles nous retournent ce qui nous interresse ici, l'adresse ip de notre poste client qui est donc 192.168.0.13 <br>
<br>

- **ping**: La commande ping sert à vérifier la connectivité réseau entre deux hôtes du meme réseau ou non. Etant donné que l'employe se plaint de ne plus pouvoir naviguer sur internet on va essayer de voir cela en faisant un ping depuis la machine client sur l'url www.google.com, ensuite sur l'adresse ip de google donc 8.8.8.8 et enfin sur l'adresse ip du résolveur.<br>
<img width="613" alt="Capture d’écran 2023-12-13 à 15 11 56" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/58c0b23c-9c74-48af-8597-2e77dc498f5a"> <br>
On peut constater que le ping ne veut meme pas se lancer sur www.google.com car il y a un problème dans la résolution du nom. Ce qui est un très bon indicateur du problème!! Ensuite on peut voir que le ping sur google mais via l'addresse ip fonctionne ainsi que le ping sur une machine du meme reseau. --> on peut donc en déduire que le problème viens surement du dns car le ping vers une adresse ip marche mais pas le ping vers un url.

- **dig**: Cette commande permet d'interroger les serveurs de noms de domaine (DNS) pour divers types d'informations liées au DNS. On va en quelque sorte forcer la requete à passer par le dns en précisant son adresse ip  en utilisant depuis la machine client dig @192.168.0.1 www.google.com. <br>
<br><img width="644" alt="Capture d’écran 2023-12-13 à 16 44 16" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/dcbdf955-0130-41cb-ab1b-de134c94bf0b"> <br>
On peut constater que cette fois ci ca marche et qu'on a bien recu une réponse.



