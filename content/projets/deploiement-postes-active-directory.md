---
title: "Déployer un parc de postes Windows intégrés à Active Directory"
description: "Déploiement simultané de postes Windows par le réseau (PXE) : image maître, capture, jonction au domaine Active Directory, BitLocker et post-configuration."
date: 2026-04-01
weight: 6
image: images/terrain/infra-deploiement-masse-postes-travail.jpg
categories: ["Systèmes"]
---
## Contexte
Une dizaine de postes de travail devaient être opérationnels en une journée, à l’ouverture de nouveaux locaux, avec une configuration identique sur chaque machine.

## Exigences
- Image Windows Pro avec les logiciels métier préinstallés.
- Intégration au domaine Active Directory.
- Même configuration partout : nom de machine, droits des utilisateurs, imprimantes réseau.
- Chiffrement BitLocker sur tous les disques.

## Ce que j’ai fait
1. **Poste de référence** : Windows, pilotes, logiciels métier, paramètres de sécurité.
2. **Capture** de l’image système de ce poste.
3. **Serveur de déploiement** : démarrage réseau PXE des postes cibles.
4. **Déploiement en parallèle** de l’image sur tous les postes, reliés à un switch dédié.
5. **Post-configuration** : renommage, jonction au domaine, droits, imprimantes réseau, activation de BitLocker.

## Résultat
Les postes étaient prêts le lendemain matin, tous identiques, avec un journal de déploiement.

## Ce que j’en retiens
L’image se redéploie à tout moment, pour réparer un poste ou accueillir un nouvel utilisateur. Le temps passé à soigner le poste de référence est vite rentabilisé.
