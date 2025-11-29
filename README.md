<img title="42_BADASS" alt="42_BADASS" src="./utils/banner.png" width="100%">

<br>

# `BADASS` (BGP At Doors Of Autonomous Systems is Simple) — 42

Simulation complète d’un datacenter virtuel sous GNS3 en utilisant Docker, VXLAN et BGP EVPN pour apprendre le routage moderne des architectures multi-sites. Le projet consiste à construire progressivement une topologie réseau capable d’annoncer dynamiquement l’accessibilité MAC/IP et d’assurer la communication inter-hôtes comme dans une infrastructure cloud réelle.

<br>

## Description

Projet d’administration réseau avancée visant à reproduire les mécanismes d’un réseau de datacenter moderne : création d’images Docker de routage (BGPD/OSPF/IS-IS), intégration dans GNS3, déploiement d’un overlay VXLAN statique puis multicast, et mise en place d’un plan de contrôle BGP EVPN avec route-reflection pour la découverte automatique des hôtes. Le réseau apprend seul les MAC des VTEP, propage les routes type-2/3, encapsule le trafic dans VXLAN ID 10 et permet la communication transparente entre machines sans configuration IP préalable. L’ensemble forme un laboratoire complet pour comprendre MP-BGP, EVPN et les overlays utilisés dans les datacenters cloud actuels.

<br>

## P1 - GNS3, Docker et Routage

GNS3 sert à simuler un réseau complet sans matériel physique.  
Les machines sont des conteneurs Docker importés comme “nœuds” réseau dans la topologie.  
L’intérêt est de pouvoir tester du routage de manière réaliste, en conservant un contrôle total sur les services et la capture de paquets.  

Un routeur fonctionne grâce à un moteur de décision de routes.  
Un packet routing software comme Zebra ou Quagga maintient la table de routage.  
BGPD implémente le protocole BGP pour échanger des routes entre routeurs.  
OSPFD implémente le protocole OSPF pour calculer les routes internes via SPF.  
Le moteur de routage centralise les décisions entre les services afin d’alimenter la table FIB du noyau.  
BusyBox fournit un ensemble d’outils Unix essentiels dans une image très légère pour faciliter le diagnostic.  

Le travail consiste à créer deux images Docker :  
• une image de base avec BusyBox.  
• une image “routeur” contenant Zebra/Quagga, BGPD, OSPFD, IS-IS et BusyBox.  
Ces conteneurs ne doivent pas avoir d’adresses IP préconfigurées.  
Ils doivent être importés dans GNS3, mis en marche, accessibles via console, et montrer que les services demandés sont actifs.  
Cette base servira pour tout le reste du projet.  

<br>

## P2 - VXLAN, Switch, Bridge, Broadcast / Multicast

Un VXLAN encapsule la couche 2 dans la couche 3 pour étendre un réseau Ethernet sur un réseau IP.  
La différence VLAN / VXLAN :  
• VLAN segmente un seul réseau local.  
• VXLAN permet d’étendre le même domaine L2 sur plusieurs sites distants.  
Le VLAN reste limité à un switch ; le VXLAN passe par un réseau IP entre équipements.  

Un switch gère le plan de commutation L2.  
Un bridge relie plusieurs interfaces dans le même domaine L2.  
Le broadcast envoie à tout le domaine L2.  
Le multicast envoie uniquement aux membres d’un groupe d’abonnement, ce qui réduit le trafic.  

La première sous-partie est un VXLAN statique.  
Chaque extrémité configure manuellement l’adresse de l’autre, l’ID VXLAN = 10 et un bridge local.  
L’objectif est simple : communiquer via ping, et capturer le trafic pour observer l’encapsulation et l’apprentissage des MAC.  

La deuxième sous-partie ajoute le multicast.  
Les routeurs rejoignent un groupe multicast au lieu de connaître explicitement les pairs.  
Avantage : automatisation de la découverte, moins de configuration manuelle et meilleur passage à l’échelle.  
La capture de paquets doit montrer du multicast et l’apprentissage automatique des MAC via VXLAN.   

<br>

## P3 - EVPN, Route Reflection, VTEP, VNI, Type 2/3

L’EVPN étend BGP pour transporter des informations de niveau 2 (MAC) en plus des routes IP.  
Il permet à la couche 2 d’être distribuée intelligemment dans un datacenter multi-sites.  

Le Route Reflection simplifie la topologie BGP : un contrôleur BGP central (RR) permet aux VTEP de ne pas établir des sessions BGP complètes entre eux.  
Un VTEP est le point de terminaison VXLAN sur lequel les VLAN L2 sont encapsulés dans VNI et envoyés dans IP.  
Le VNI est l’identifiant d’un VXLAN (comme un VLAN mais sur une superposition réseau).  
Les routes de type 3 décrivent la présence du VNI et de la portée L2 ; elles existent même sans hôtes.  
Les routes de type 2 décrivent les MAC découvertes dynamiquement lorsqu’un hôte apparaît.  

Le déroulement attendu :  
• Lancer les VTEP et le RR : seules des routes de type 3 doivent apparaître.  
• Activer un seul host sans adresse IP : une route de type 2 doit apparaître automatiquement via apprentissage EVPN.  
• Activer et adresser tous les hosts : la communication doit fonctionner entre tous les hôtes via ping.  
• La capture doit montrer l’encapsulation VXLAN avec VNI = 10, du ICMP et du trafic OSPF.  
• Aucun dysfonctionnement EVPN ne doit apparaître. 

<br>

## Liens utiles

- [Lien vers le repo du projet](https://github.com/eprei/Bgp_j)
- [Sujet officiel](./utils/en.subject.pdf)

<br>

## Grade

<img src="./utils/100.png" alt="Grade" width="150">

<br>

## Authors

<table>
	<tr>
		<td align="center">
			<a href="https://github.com/0xOnyx" target="_blank">
				<img src="https://img.icons8.com/?size=100&id=tZuAOUGm9AuS&format=png&color=000000" width="40" alt="GitHub Icon"/><br>
				<b>Jérémy</b>
			</a>
		</td>
		<td align="center">
			<a href="https://github.com/eprei" target="_blank">
				<img src="https://img.icons8.com/?size=100&id=tZuAOUGm9AuS&format=png&color=000000" width="40" alt="GitHub Icon"/><br>
				<b>Emiliano</b>
			</a>
		</td>
		<td align="center">
			<a href="https://github.com/aceyzz" target="_blank">
				<img src="https://img.icons8.com/?size=100&id=tZuAOUGm9AuS&format=png&color=000000" width="40" alt="GitHub Icon"/><br>
				<b>Cédric</b>
			</a>
		</td>
	</tr>
</table>
