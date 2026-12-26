---
title: "Restructurer une salle de brassage et le câblage d’un bâtiment"
description: "Reprise du câblage cuivre et fibre d’un bâtiment sur plusieurs étages : audit, brassage par zones, étiquetage, VLAN, recette et registre de brassage."
date: 2026-04-01
weight: 4
image: images/terrain/infra-salle-brassage-telecoms.jpg
categories: ["Réseau"]
---
## Contexte
Un bâtiment de plusieurs étages avec un câblage vieillissant. Le brassage devait être centralisé dans une salle technique, avec de meilleurs débits et une maintenance plus simple.

## Ce que j’ai fait
1. **Audit de l’existant** : cartographie des prises par étage, test de continuité et d’atténuation de chaque liaison.
2. **Reprise du câblage** : remplacement des câbles dégradés et pose de nouveaux chemins de câbles.
3. **Panneaux de brassage** : numérotation et étiquetage systématique de chaque port.
4. **Brassage par zones** : un code couleur par usage (bureaux, téléphonie, objets connectés, accès visiteurs).
5. **Équipements actifs** : switches manageables, liens trunk entre baies, un VLAN par zone fonctionnelle.
6. **Recette** : test de toutes les prises et mesure des débits.

## Livrables
Plan de câblage annoté, registre de brassage (prise, port, équipement), guide d’administration des switches et rapport de recette.

## Ce que j’en retiens
Le registre de brassage est le document le plus utile au quotidien : il permet de retrouver en quelques secondes à quel port est reliée une prise.
