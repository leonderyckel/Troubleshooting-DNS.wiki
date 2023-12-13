# Scénario 1
Problème:  L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.  
### Outils utilisé

- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa)
- **ip a/Ifconfig**: Normalement le dhcp devrait assigner une adresse ip au client et on va pouvoir verifier avec un ip a ou un Ifconfig sur le poste client que c'est bien le cas. Ces commandes peuvent être utilisée pour afficher l'état actuel et les caractéristiques des interfaces réseau de notre appareil. Dans notre cas on veut voir si notre poste client a bien recu et une adresse ip du dhcp et si oui laquelle (Dans le cas d'un ip a nous nous intéresserons à l'interface eth0 car c'est celle-ci qui est utilisé pour les communications avec d'autres appareils). 
<img width="723" alt="Capture d’écran 2023-12-13 à 14 42 10" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/fb1b2f3e-ffa8-4a83-af2f-3f44c1931c9f">
<img width="726" alt="Capture d’écran 2023-12-13 à 14 47 13" src="https://github.com/leonderyckel/Troubleshooting-DNS/assets/147375760/573ae471-62cb-4e6a-ba38-60156249d1cf">
<br>On peut voir que lorsque on utilise les 2 commandes, elles nous retournent l'adresse ip de notre poste client qui est donc
**192.168.0.13**


