
Il existe au moins 5 façons de lancer une partie d'EmptyEpsilon
Pour la terminologie, 
* Un serveur EmptyEpsilon est une instance d'EmptyEpsilon fonctionnant en tant que serveur.
Il faut lancer l'executable (disponible sur de multiples plate formes comme Windows, Linux, Android, etc.) et choisir de créer un serveur.
Le serveur EmptyEpsilon est le seul poste permettant de faire des tweaks et permettant d'avoir des boutons "GM" utilisables
* Un proxy est une instance d'EmptyEpsilon lancée en mode proxy. Son fonctionnement est de se connecter au serveur Empty Epsilon puis de prendre en charge la réplication des commandes et des données entre le serveur et les clients. Il doit être possible d'avoir plusieurs proxies qui se répartissent la charge réseau.
Le proxy nécessite que le port 36555 soit disponible en écoute sur le serveur.
* Un reverse proxy est une instance d'EmptyEpsilon lancée en mode reverse proxy. Son fonctionnement est identique à celui d'un proxy à l'exception qu'il attend la connexion d'un serveur EmptyEpsilon en mode reverse proxy. Le serveur EmptyEpsilon se connecte au reverse proxy (sur le port 35666), alors que pour un proxy c'est le proxy qui se connecte au serveur (sur le port 35666). 
* Un serveur "headless" est un mode de fonctionnement du serveur EmptyEpsilon sans interface graphique. Dans ce cas, on peut envoyer des commandes via http sur le serveur headless, mais il n'existe aucune interface "user friendly" en html.

1) Utilisation d'un serveur chez soi, et utilisation d'un VPN privé comme Hamachi ou ZeroTier
L'avantage est que c'est simple à mettre en oeuvre
Les désavantages : la personne hébergeant le serveur doit avoir une bonne connexion.
Hamachi est limité à 32 participants.
Les clients doivent installer le client VPN. 
2) server instance in AWS, gui given via a remote desktop program (this is how xansta runs saturday games), cost higher, gm screen slightly slower to respond
2) server instance headless in AWS, script written such that the http interface is used (requires script to be written with this in mind, I think this may be what some of the non USN games use, no GM option)
3) server on desktop, proxy in AWS, AWS provides more bandwidth than a home machine (this is what I use for saturday games)
4) server on desktop, reverse proxy on AWS, AWS provides the bandwidth, a couple of extra steps vs 3, doesnt need port forwarding like 3 does (I have set this up for another gm for saturday games)