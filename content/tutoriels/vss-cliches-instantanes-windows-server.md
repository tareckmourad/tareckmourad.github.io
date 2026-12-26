---
title: "Clichés instantanés VSS sur Windows Server : restaurer les versions précédentes d’un partage"
description: "Activer et dimensionner les clichés instantanés VSS d’un serveur de fichiers Windows, restaurer une version précédente et diagnostiquer avec vssadmin."
date: 2026-06-21
lastmod: 2026-12-26
categories: ["Systèmes", "Sauvegarde"]
image: images/illustrations/infra-supervision.jpg
reponse: "Sur un serveur de fichiers, j’active les **clichés instantanés** sur le volume des partages et je réserve une taille d’espace adaptée. Les utilisateurs récupèrent alors eux-mêmes un fichier écrasé ou supprimé avec l’onglet **Versions précédentes**. Je contrôle l’ensemble avec `vssadmin`. Les clichés restent sur le même serveur : ils complètent la sauvegarde, ils ne la remplacent pas."
toc: true
---

## À quoi servent les clichés instantanés
Le service VSS (*Volume Shadow Copy Service*) prend des images cohérentes d’un volume à intervalles définis. Sur un partage, il règle les incidents les plus fréquents en quelques secondes : un fichier écrasé par une mauvaise version, un dossier supprimé ou déplacé par erreur, l’envie de retrouver l’état de la veille.

## Prérequis
- Le volume qui contient les partages (par exemple `D:`), formaté en NTFS.
- De l’espace libre pour stocker les clichés : quand l’espace réservé est plein, Windows supprime les plus anciens.
- Une vraie sauvegarde en parallèle, sur un autre support.

## 1. Activer les clichés sur le volume
1. Dans l’Explorateur du serveur, clic droit sur le volume, puis **Configurer les clichés instantanés**.
2. Sélectionner le volume, puis **Activer**.
3. Dans **Paramètres**, régler la taille maximale et la planification.

Je cale la planification sur l’activité réelle : par exemple un cliché en fin de matinée et un en fin d’après-midi pour des fichiers bureautiques. J’ajuste ensuite en observant l’espace consommé et les demandes de restauration.

## 2. Dimensionner l’espace réservé
L’espace réservé détermine combien de jours d’historique je garde réellement. Pour le fixer en ligne de commande :

```powershell
vssadmin resize shadowstorage /For=D: /On=D: /MaxSize=50GB
```

La valeur 50 Go est un exemple : je la fixe en fonction du volume de modifications quotidiennes. Si possible, je stocke les clichés sur un autre volume que les données (`/On=E:`).

## 3. Restaurer une version précédente
Depuis un poste connecté au partage :
1. Clic droit sur le fichier ou le dossier, puis **Propriétés**, puis **Versions précédentes**.
2. Choisir la version.
3. Choisir **Copier** plutôt que **Restaurer** : je récupère l’ancienne version à côté, je compare, puis je remplace si besoin.

Les droits NTFS s’appliquent aussi aux versions précédentes : un utilisateur ne récupère pas ce qu’il n’a pas le droit d’ouvrir.

## 4. Diagnostiquer avec vssadmin
```powershell
vssadmin list shadows          # clichés existants
vssadmin list shadowstorage    # espace utilisé et réservé
vssadmin list writers          # état des enregistreurs VSS
```

Un enregistreur (*writer*) en erreur explique souvent l’échec d’une sauvegarde : je le vérifie avant d’ouvrir les journaux d’événements.

## Bonnes pratiques
- Protéger seulement les volumes utiles.
- Surveiller l’espace disque du volume qui stocke les clichés.
- Documenter les volumes protégés, la planification et la taille réservée.
- Tester une restauration avec un fichier d’exemple après chaque changement.

## Limites
- Si le disque tombe en panne, les clichés stockés dessus disparaissent avec lui.
- Un rançongiciel peut tenter de supprimer les clichés avant de chiffrer les fichiers.
- Pour retrouver un fichier vieux de plusieurs semaines ou plusieurs mois, c’est le rôle de la sauvegarde.

## Sources officielles consultées
- [Service VSS – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/storage/file-server/volume-shadow-copy-service)
- [vssadmin – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/vssadmin)
- [vssadmin resize shadowstorage](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/vssadmin-resize-shadowstorage), [vssadmin list shadows](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/vssadmin-list-shadows), [vssadmin list shadowstorage](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/vssadmin-list-shadowstorage), [vssadmin list writers](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/vssadmin-list-writers) – Microsoft Learn

## Pour aller plus loin
- [Droits NTFS et groupes Active Directory]({{< relref "tutoriels/ntfs-groupes-active-directory-heritage.md" >}})
- [Sauvegarder ses VM avec Veeam : NAS et disque USB hors ligne]({{< relref "tutoriels/veeam-nas-disque-usb-hors-ligne.md" >}})
