---
title: "Maintenance d’un serveur rack : mémoire ECC, RAID et firmware"
description: "Diagnostic d’un serveur de virtualisation lent : test mémoire, disque en pré-panne, remplacement à chaud, reconstruction RAID 5 et mises à jour firmware."
date: 2026-04-01
weight: 5
image: images/terrain/infra-serveur-rack-dual-xeon.jpg
categories: ["Systèmes"]
---
## Contexte
Un serveur rack de virtualisation hébergeait plusieurs applications, dont un serveur de fichiers et des machines virtuelles Hyper-V. Les performances chutaient dès que plusieurs utilisateurs travaillaient en même temps.

## Diagnostic
1. **Ressources** : la carte de gestion à distance montrait une mémoire presque saturée aux heures de pointe.
2. **Mémoire** : un test Memtest86+ barrette par barrette a révélé des barrettes DDR4 ECC défaillantes.
3. **Disques** : le contrôleur RAID signalait un disque en état de pré-panne (« Predictive Failure »).
4. **Refroidissement** : températures correctes, mais filtres à poussière colmatés.

## Ce que j’ai fait
- Remplacement des barrettes défaillantes et ajout de mémoire.
- Remplacement à chaud du disque en pré-panne, sans arrêt du service.
- Suivi de la reconstruction du RAID 5 jusqu’à son terme.
- Nettoyage des filtres et des ailettes.
- Mise à jour du firmware de la carte de gestion, du BIOS et du contrôleur RAID.

## Résultat
La mémoire est saine, les machines virtuelles disposent de plus de ressources et les données sont de nouveau protégées par un RAID complet.

## Ce que j’en retiens
Un disque en pré-panne se remplace tout de suite : pendant la reconstruction d’un RAID 5, une seconde panne ferait perdre les données. La sauvegarde doit donc être vérifiée avant l’intervention.
