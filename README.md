# FCSC 2026 Tunnel Routier 1/2

Le tunnel de Grenelle d’une longueur de 5km doit être inauguré ce jour, pour cela des responsables locaux ont fait le déplacement pour assister à sa première mise en service. Le système de contrôle-commande de ce tunnel est assuré par un automate programmable industriel (PLC) communiquant avec le SCADA au travers d’un protocole industriel sur le port TCP/4502. Ce système permet de réguler des valeurs de process offrant une traversée du tunnel en toute sécurité pour les usagers. Les valeurs de process régulés cet automate sont les suivantes :

- Le taux de CO₂ (PPM)
- La luminance (cd/m²)
- La température (°C)

Pour que le tunnel puisse être mis en service, il doit respecter les normes de sureté en vigueur, soit un taux de C02 inférieur ou égal à 800 PPM, une luminance supérieure ou égale à 300 cd/m2 et une température inférieure ou égale à 25°C, et ce, dans les sections NORD et SUD du tunnel.

Alors que tout semblait normal la veille lors des vérifications, les équipes de conduite du tunnel découvrent avec stupéfaction, le matin même l’inauguration, que les ventillateurs et les spots sont éteints et que le poste Enedis de Grenelle alimentant le tunnel est hors service. Ils se sont alors empressés d’allumer de groupe électrogène de secours puis de redémarrer le process de régulation du tunnel via l’interface SCADA. Cepedant, au moment de se connecter sur l’interface via le compte ayant les privilèges pour envoyer des consignes, ils se sont aperçus que le compte avait été supprimé pendant la nuit et qu’ils n’ont à présent accès qu’au compte en lecture seule.

Sans solutions, les épuipent de conduitent font appel à vos compétences pour remettre le tunnel en service avant l’arrivée des VIP. A votre arrivée tardive, il ne vous reste qu’une minute pour remédier à la situation. Ce n’est pas une minute à perdre…

Ces serveurs sont accessibles à ces adresses :

- automate : `nc tunnel-routier.fcsc.fr 4502`
- interface web SCADA du tunnel : http://localhost:8000/.

![presentation/assets/images/tunnel.png](presentation/assets/images/tunnel.png)

**Important.** Chaque nouvelle connexion TCP à l’automate implique la réinitialisation de l’automate, ainsi, un nouveau token est généré à chaque nouvelle connexion. Pour compléter les deux étapes de ce challenge dans le temps imparti, vous ne devrez donc pas couper votre connexion TCP et effectuer toutes vos requêtes dans *la même* connexion TCP.

Dans cette première partie de l’épreuve, vous devez retrouver un token caché dans les données d’identification de l’automate pour vous permettre d’accéder à la deuxième partie de l’épreuve.

**Note**: La description du système est disponible dans `README.md`

Auteur : Ludo

Origine : [Tunnel Routier 1/2](https://hackropole.fr/fr/challenges/misc/fcsc2026-misc-tunnel-routier-1/)


## Challenge
Aucun fichier à étudier.

-----------

## Installation manuel
Vous n'utilisez pas l'application **les CTFs de Cyrhades** ? C'est dommage !
Mais voici comment installer ce CTF manuellement :

> git clone https://github.com/Hack-Oeil/fcsc2026-misc-tunnel-routier-1.git

> cd fcsc2026-misc-tunnel-routier-1

> docker compose -f docker-compose-default.yml up

-----------

## Sur le site officiel hackropole.fr
> https://hackropole.fr/fr/challenges/misc/fcsc2026-misc-tunnel-routier-1/
