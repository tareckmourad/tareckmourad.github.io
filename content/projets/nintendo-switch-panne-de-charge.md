---
title: "Nintendo Switch qui ne charge plus : diagnostic et microsoudure"
description: "Switch qui ne charge plus et n’est plus reconnue par le dock : mesures USB-C, inspection au microscope, remplacement du circuit de charge."
date: 2026-04-01
weight: 13
image: images/terrain/microsoudure-diagnostic-approfondi-nintendo-switch.jpg
categories: ["Matériel"]
galerie:
  - {f: microsoudure-nintendo-switch-reparee.jpg, t: "La console remise en service"}
---
## Problème
La console fonctionnait sur batterie, mais refusait toute charge et n’était plus reconnue par son dock.

## Diagnostic
1. **Mesures à l’entrée USB-C** avec un testeur USB : tension, courant, négociation Power Delivery.
2. **Inspection du connecteur USB-C** au microscope, broche par broche.
3. **Contrôle du circuit M92T36**, qui gère la négociation USB-C avec le chargeur et le dock. C’est une panne fréquente sur ce modèle.
4. **Test de la batterie**.

## Ce que j’ai fait
Le diagnostic a désigné le circuit M92T36. Je l’ai remplacé par microsoudure, sous le microscope trinoculaire.

## Résultat
La console accepte de nouveau la charge et fonctionne sur son dock, avec l’image sur le téléviseur.

## Ce que j’en retiens
Mesurer avant de démonter : le testeur USB permet de distinguer en quelques minutes un câble, un connecteur ou un circuit défaillant.
