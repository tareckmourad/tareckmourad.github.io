---
title: "Remplacer une puce BGA sur une carte mère de MacBook"
description: "Diagnostic d’un MacBook qui ne démarre plus ni ne charge : mesures sur les rails d’alimentation, puis remplacement du contrôleur de charge par microsoudure BGA."
date: 2026-04-01
weight: 11
image: images/terrain/microsoudure-puce-bga-carte-mere-apple.jpg
categories: ["Matériel"]
---
## Problème
Un MacBook ne démarrait plus et ne se chargeait plus. Sur ces machines, les composants sont soudés sur la carte mère : la réparation officielle consiste souvent à remplacer la carte entière.

## Diagnostic
Mesure des tensions sur les rails d’alimentation et test des fusibles. La panne venait du contrôleur de charge.

## Ce que j’ai fait
1. **Dépose** de la puce défaillante à la station air chaud, sans arracher les pastilles.
2. **Nettoyage des pastilles** à la tresse, puis au flux et à l’alcool isopropylique.
3. **Positionnement** de la nouvelle puce sous le microscope.
4. **Refusion** des billes de soudure à l’air chaud contrôlé.
5. **Tests** : tensions, démarrage, charge, puis test de stabilité prolongé.

## Résultat
Le MacBook démarre et se charge normalement.

## Ce que j’en retiens
Le diagnostic électrique avant toute soudure est essentiel : il permet de ne remplacer que le bon composant.
