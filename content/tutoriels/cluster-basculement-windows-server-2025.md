---
title: "Cluster à basculement sous Windows Server 2025 : quorum, validation et équilibrage de charge"
description: "Comprendre et monter un cluster à basculement Windows Server 2025 : nœuds, quorum et témoin, validation, maintenance d’un nœud, et différence avec NLB."
date: 2026-06-14
lastmod: 2026-12-26
categories: ["Systèmes"]
image: images/terrain/infra-serveur-rack-dual-xeon.jpg
reponse: "Un **cluster à basculement** regroupe plusieurs serveurs (des **nœuds**) qui se surveillent : si l’un tombe, ses rôles, par exemple des VM Hyper-V, repartent sur un autre. Je valide toujours la configuration avec `Test-Cluster` avant de créer le cluster, et je configure un **témoin** pour le quorum. L’**équilibrage de charge réseau (NLB)** répond à un autre besoin : répartir les connexions entre des serveurs identiques."
toc: true
---

## Les briques d’un cluster
- **Nœuds** : les serveurs membres, avec une configuration identique (version de Windows Server, mises à jour, pilotes, réseau).
- **Rôles en cluster** : ce que le cluster protège (machines virtuelles, serveur de fichiers, application compatible).
- **Pulsations** (*heartbeats*) : les nœuds vérifient en permanence qu’ils se voient.
- **Quorum** : un système de vote qui décide si le cluster peut continuer. Il évite le *split-brain*, quand deux moitiés du cluster se croient chacune seule active.

## Choisir le témoin du quorum
Le témoin ajoute une voix au vote. Il est indispensable avec deux nœuds. Windows Server propose trois types de témoin :
- un **disque témoin**, sur le stockage partagé ;
- un **partage de fichiers témoin**, sur un serveur extérieur au cluster ;
- un **témoin cloud**, dans un compte de stockage Azure.

## Prérequis
- Au moins deux serveurs Windows Server 2025 dans le même domaine Active Directory.
- Des réseaux séparés si possible : gestion, stockage, migration dynamique, accès des clients.
- Un stockage accessible par tous les nœuds, si les rôles en ont besoin.

## 1. Installer la fonctionnalité sur chaque nœud
```powershell
Install-WindowsFeature -Name Failover-Clustering -IncludeManagementTools
```

## 2. Valider avant de créer
La validation teste le réseau, le stockage et la configuration de chaque nœud. Je ne crée pas de cluster sans un rapport de validation propre :

```powershell
Test-Cluster -Node "HV1", "HV2"
```

Je corrige chaque avertissement avant d’aller plus loin : un cluster qui échoue à la validation sera difficile à dépanner en production.

## 3. Créer le cluster
```powershell
New-Cluster -Name "CL-HV" -Node "HV1", "HV2" -StaticAddress 192.168.10.50
```

L’adresse est un exemple de lab. Le paramètre `-NoStorage` permet de créer le cluster sans y ajouter les disques partagés tout de suite.

## 4. Configurer le témoin
Avec un partage de fichiers sur un serveur extérieur au cluster :

```powershell
Set-ClusterQuorum -FileShareWitness "\\SRV-TEMOIN\Temoin-CL-HV"
```

Ou avec un témoin cloud :

```powershell
Set-ClusterQuorum -CloudWitness -AccountName "<compte de stockage>" -AccessKey "<clé>"
```

## 5. Faire une maintenance sans coupure
Pour mettre à jour un nœud, je le vide d’abord de ses rôles :

```powershell
Suspend-ClusterNode -Name "HV1" -Drain
# mises à jour, redémarrage...
Resume-ClusterNode -Name "HV1" -Failback Immediate
Get-ClusterNode
```

Je peux aussi déplacer une VM à chaud vers un autre nœud :

```powershell
Move-ClusterVirtualMachineRole -Name "VM-APP" -Node "HV2" -MigrationType Live
```

## Cluster à basculement ou NLB ?
| Besoin | Outil |
|---|---|
| Garder disponible un service avec un état : VM, serveur de fichiers, base de données | Cluster à basculement |
| Répartir des connexions entre des serveurs identiques et sans état : IIS, proxy, frontaux | Équilibrage de charge réseau (NLB) |

Avec NLB, plusieurs serveurs partagent une adresse IP virtuelle, et un cluster NLB accepte jusqu’à 32 hôtes. Les deux peuvent se combiner : un cluster Hyper-V héberge plusieurs VM web, réparties derrière NLB.

## Tester régulièrement
Un cluster qui n’a jamais basculé n’est pas une garantie. Je teste l’arrêt contrôlé d’un nœud, la migration d’un rôle et la perte d’un lien réseau. Je surveille les journaux du cluster, les basculements à répétition et la latence réseau.

## Limites
- La haute disponibilité ne protège ni contre une suppression, ni contre un rançongiciel, ni contre une erreur d’administration : les sauvegardes restent indispensables.
- Le stockage partagé reste un point unique de panne s’il n’est pas lui-même redondant. C’est pour cela que j’ajoute une réplication vers un hôte de secours.

## Sources officielles consultées
- [Clustering de basculement – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/failover-clustering/failover-clustering-overview)
- [Déployer un témoin de quorum – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/failover-clustering/deploy-quorum-witness)
- [Test-Cluster](https://learn.microsoft.com/fr-fr/powershell/module/failoverclusters/test-cluster), [New-Cluster](https://learn.microsoft.com/fr-fr/powershell/module/failoverclusters/new-cluster), [Set-ClusterQuorum](https://learn.microsoft.com/fr-fr/powershell/module/failoverclusters/set-clusterquorum), [Suspend-ClusterNode](https://learn.microsoft.com/fr-fr/powershell/module/failoverclusters/suspend-clusternode), [Move-ClusterVirtualMachineRole](https://learn.microsoft.com/fr-fr/powershell/module/failoverclusters/move-clustervirtualmachinerole) – Microsoft Learn
- [Network Load Balancing – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/networking/technologies/network-load-balancing)

## Pour aller plus loin
- [Hyper-V Replica : répliquer les VM d’un cluster vers un serveur de secours]({{< relref "tutoriels/hyper-v-replica-cluster-windows-server-2025.md" >}})
- [Projet : maintenance d’un serveur rack (mémoire ECC, RAID)]({{< relref "projets/serveur-rack-ram-ecc-raid.md" >}})
