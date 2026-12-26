---
title: "Configurer une baie réseau : VLAN, fibre et pare-feu"
description: "Mise en service d’une baie réseau : segmentation en VLAN, agrégation de liens, QoS pour la VoIP, liaisons fibre, pare-feu, NAS et onduleur."
date: 2026-04-01
weight: 3
image: images/terrain/infra-reseau-configuration-baie-reseau.jpg
categories: ["Réseau"]
---
## Contexte
Un réseau d’entreprise devait suivre l’arrivée de nouveaux postes et d’un espace de travail supplémentaire. Tous les équipements actifs devaient être regroupés dans une baie dédiée.

## Objectifs
- Centraliser les équipements actifs dans une seule baie.
- Segmenter le réseau en VLAN : bureaux, serveurs, invités, objets connectés.
- Relier les locaux par fibre optique.
- Superviser l’ensemble depuis une interface centrale.

## Ce que j’ai fait
1. **Plan d’adressage** : une plage IP et une étendue DHCP par VLAN.
2. **Switch manageable** : création des VLAN, agrégation de liens (LACP) et QoS pour donner la priorité à la téléphonie IP.
3. **Brassage** : reprise du câblage cuivre Cat6A des postes sur un panneau de brassage RJ45.
4. **Fibre** : raccordement des liaisons multimode entre les locaux, configuration des modules SFP, test de continuité et mesure d’atténuation.
5. **Pare-feu** : règles d’entrée et de sortie, NAT, filtrage entre VLAN, blocage des flux non autorisés.
6. **Stockage et énergie** : NAS pour le stockage centralisé et les sauvegardes planifiées, onduleur pour protéger la baie.
7. **Recette** : génération de trafic, mesure des débits entre VLAN et vérification de la QoS VoIP.

## Outils
Switch manageable, pare-feu, modules SFP, testeur de câblage, NAS, onduleur.

## Livrables
Schéma réseau annoté, plan d’adressage et guide d’administration.

## Ce que j’en retiens
La documentation fait partie de l’installation : sans schéma ni plan d’adressage à jour, la baie la mieux câblée devient vite difficile à maintenir.
