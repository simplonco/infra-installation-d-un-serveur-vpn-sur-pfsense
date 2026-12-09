---
title: "Installation d'un serveur VPN sur pfSense"
description: "Mettre en place un serveur VPN pour accéder à un réseau contenant des ressources non hébergées sur internet, en toute sécurité."
show_toc: true
---

## Introduction

Ici nous allons voir avec **pfSense** comment monter rapidement et efficacement un serveur VPN utilisant **OpenVPN**.

![](images/vpn.jpg)

## 🤓 Objectifs

- ✅ Comprendre le rôle du VPN
- ✅ Savoir installer et configurer un VPN sur pfSense

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Installation du firewall pfSense"](https://simplonco.github.io/infra-installation-du-firewall-pfsense/)

---

## 👉 Qu'est-ce qu'un VPN ?

VPN est l'abréviation de *Virtual Private Network* (réseau privé virtuel) et désigne un service qui fournit une connectivité sécurisée entre 2 nœuds à travers un réseau non sûr quelconque, par exemple Internet.

C'est un canal de communication, on parle généralement de tunnel, entre d'un côté un hôte ou un réseau et de l'autre un hôte ou un réseau.

On distingue donc les VPN site à site servant à relier 2 réseaux. Par exemple pour interconnecter (tout ou partie des machines de) 2 sites distants.

Des VPN d'accès à distance permettant à un unique hôte d'accéder à un réseau à distance.

Cet accès à distance peut alors, à son tour permettre d'accéder à d'autres ressources, typiquement Internet, via un routeur réalisant un masquage d'adresse (NAT) et offrant ainsi une forme d'anonymat en ligne.

**Qu'est-ce qu'un VPN**

IT-connect propose un court article de définition de la notion de VPN.

[https://www.it-connect.fr/quest-ce-qu-un-vpn/](https://www.it-connect.fr/quest-ce-qu-un-vpn/)
{:.alert-info}

---

## 👉 Comment fonctionne un VPN ?

Un VPN est une connexion entre un serveur et un client VPN.  
Cette connexion est appelée tunnel et consiste dans l'ensemble à encapsuler les informations reçues d'un côté du tunnel dans des PDU (*Protocol Data Unit* - élément unitaire de transmission de donnée dans un réseau. Par exemple, le PDU du protocole **IP** est appelé un **paquet**, mais le PDU **Ethernet** est appelé une **trame**) en général chiffrés que l'autre côté du tunnel récupère et transmet.

Le trafic circulant est ainsi rendu *invisible* pour le réseau se situant entre les 2 extrémités du tunnel.

---

## 👉 L'utilité d'un VPN en entreprise

Si vos données et applications métiers sont hébergées sur des serveurs situés dans les locaux de votre entreprise et que certains utilisateurs ne travaillent pas sur site (télétravail, locaux annexes, etc.), un accès à distance à ces ressources est nécessaire.

Plusieurs solutions sont possibles, mais bien souvent les entreprises mettent à disposition des salariés un accès VPN. Cet accès VPN va permettre d'établir une connexion sécurisée entre votre ordinateur et le réseau de votre entreprise, permettant ainsi l'accès à vos fichiers et applications professionnelles.

C'est donc à cela que sert un accès VPN pour une entreprise, vous comprenez alors tout l'intérêt d'un tel outil lorsque l'on se retrouve en télétravail.

Le VPN crée une sorte d'extension du réseau de votre entreprise jusqu'à votre PC afin de simuler les accès comme si vous étiez sur place, physiquement.

![](images/vpn-teletravail-entreprise.png)

Néanmoins, en fonction des usages la réactivité ne sera probablement pas la même : vous êtes dépendant de la qualité de la connexion Internet de votre domicile mais aussi de celle de votre entreprise.

---

## 🔬 Mise en application avec pfSense

pfSense permet la mise en place de serveurs VPN avec un choix de protocoles variés : IPsec, L2TP, WireGuard et OpenVPN.  
C'est avec ce dernier que cette mise en application s'effectue.

Tu peux commencer par suivre le tutoriel suivant.

**pfSense : configurer un VPN-SSL client-to-site avec OpenVPN**

Tutoriel pas à pas pour la configuration d'un VPN type accès distant avec OpenVPN sur pfSense

[https://www.it-connect.fr/pfsense-configurer-un-vpn-ssl-client-to-site-avec-openvpn/](https://www.it-connect.fr/pfsense-configurer-un-vpn-ssl-client-to-site-avec-openvpn/)
{:.alert-info}

---

## 💪 Challenge

Configurer un serveur VPN avec pfSense permettant l'accès distant à des utilisateurs aux ressources du réseau interne.

La machine cliente de test peut être une machine Windows ou GNU/Linux.

### 🧐 Critères d'acceptation

* Un serveur OpenVPN sur pfSense est installé et configuré
* La connexion au VPN est fonctionnelle.
* Au moins un serveur présent sur le réseau interne `LAN` est accessible après avoir rejoint le réseau VPN. Ce même serveur n'est pas accessible depuis l'extérieur sinon.
