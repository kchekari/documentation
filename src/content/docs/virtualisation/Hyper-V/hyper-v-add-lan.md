---
title: "Hyper-V : Ajout d'un LAN virtuel"
tableOfContents: false
sidebar:
  label: "Hyper-V - Ajout d'un LAN virtuel"
date: 2026-12-10
tags:
    - Windows Server
authors:
 - Karim
featured: true
---
Si pour les besoins de votre entreprise, vous avez besoin d'ajouter un LAN virtuel sur votre Hyper-V, voici la procédure à suivre.

Dans la console Hyper-V, cliquez sur `Virtual Switch Manager` dans le menu de droite.

![alt text](images/hyper-v-add-lan-1796888484556.png)

On peut voir qu'actuellement, il y a un seul réseau virtuel, le réseau par défaut qui est connecté à l'interface réseau physique de la machine hôte.

![alt text](images/hyper-v-add-lan-1796888588245.png)

Cliquez sur `New virtual network switch` pour créer un nouveau réseau virtuel.
Vous avez le choix entre trois types de réseaux virtuels :
- **External** : Ce type de réseau virtuel permet aux machines virtuelles de communiquer avec le réseau physique et d'accéder à Internet. Il est connecté à une carte réseau physique de l'hôte.
- **Internal** : Ce type de réseau virtuel permet aux machines virtuelles de communiquer entre elles et avec l'hôte, mais pas avec le réseau physique. Il est utile pour les environnements de test ou de développement.
- **Private** : Ce type de réseau virtuel permet uniquement aux machines virtuelles de communiquer entre elles, sans accès à l'hôte ni au réseau physique. Il est idéal pour les environnements isolés ou les laboratoires de test.

Dans notre cas, nous allons créer un réseau virtuel de type **Internal**. Sélectionnez cette option et cliquez sur `Create Virtual Switch`.

![alt text](images/hyper-v-add-lan-1796889091185.png)

On peut lui donner un nom, dans mon cas, habitué à utiliser VMWare Workstation, je vais l'appeler `Host-Only Network`. Vous pouvez également ajouter une description si vous le souhaitez. Cliquez sur `OK` pour créer le réseau virtuel.

![alt text](images/hyper-v-add-lan-1796889204140.png)