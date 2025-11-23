<img title="42_BADASS" alt="42_BADASS" src="./utils/banner.png" width="100%">

<br>

# `BADASS` (BGP At Doors Of Autonomous Systems is Simple) — 42

Simulation complète d’un datacenter virtuel sous GNS3 en utilisant Docker, VXLAN et BGP EVPN pour apprendre le routage moderne des architectures multi-sites. Le projet consiste à construire progressivement une topologie réseau capable d’annoncer dynamiquement l’accessibilité MAC/IP et d’assurer la communication inter-hôtes comme dans une infrastructure cloud réelle.

<br>

## Description

Projet d’administration réseau avancée visant à reproduire les mécanismes d’un réseau de datacenter moderne : création d’images Docker de routage (BGPD/OSPF/IS-IS), intégration dans GNS3, déploiement d’un overlay VXLAN statique puis multicast, et mise en place d’un plan de contrôle BGP EVPN avec route-reflection pour la découverte automatique des hôtes. Le réseau apprend seul les MAC des VTEP, propage les routes type-2/3, encapsule le trafic dans VXLAN ID 10 et permet la communication transparente entre machines sans configuration IP préalable. L’ensemble forme un laboratoire complet pour comprendre MP-BGP, EVPN et les overlays utilisés dans les datacenters cloud actuels.

<br>

## Liens utiles

- [Sujet officiel](./utils/en.subject.pdf)

<br>

## Grade

> En cours de construction
<!-- <img src="./utils/100.png" alt="Grade" width="150"> -->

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