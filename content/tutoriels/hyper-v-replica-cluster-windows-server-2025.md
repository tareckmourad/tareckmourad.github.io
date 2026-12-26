---
title: "Hyper-V Replica sous Windows Server 2025 : répliquer les VM d’un cluster vers un serveur de secours"
description: "Mettre en place Hyper-V Replica entre un cluster Hyper-V et un hôte de secours : Broker de réplica, pare-feu, réplication, test de basculement et limites."
date: 2026-06-04
lastmod: 2026-12-26
categories: ["Systèmes", "Sauvegarde"]
image: images/illustrations/cloud-serveur.jpg
reponse: "**Hyper-V Replica** maintient sur un autre hôte une copie **asynchrone** de mes machines virtuelles, mise à jour toutes les 30 secondes, 5 minutes ou 15 minutes. Quand la source est un **cluster**, j’ajoute d’abord le rôle **Broker de réplica Hyper-V**. Je teste ensuite le basculement sans toucher à la production. La réplication réduit le temps de reprise, mais **elle ne remplace pas une sauvegarde**."
toc: true
---

## Le scénario
Dans ce tutoriel, j’utilise trois serveurs aux noms génériques :
- **HV1** et **HV2** : les deux nœuds du cluster Hyper-V de production ;
- **HV-REPLICA** : un hôte Hyper-V autonome, hors du cluster, qui reçoit les copies.

Le cluster protège contre la panne d’un nœud. Il ne protège pas contre une panne du stockage partagé, un sinistre électrique ou une erreur qui touche tout le cluster. C’est ce trou que la réplication vient boucher.

## Deux notions à fixer avant de commencer
- **RPO** (*Recovery Point Objective*) : la quantité de données que j’accepte de perdre. Avec une réplication asynchrone, il y a toujours un décalage entre la VM source et sa copie.
- **RTO** (*Recovery Time Objective*) : le temps que j’accepte pour remettre le service en route. La VM étant déjà présente sur HV-REPLICA, Hyper-V Replica réduit surtout ce délai.

## Prérequis
- Le rôle Hyper-V sur les trois serveurs, et la résolution DNS de chacun, ainsi que du futur nom du Broker.
- Un mode d’authentification :
  - **Kerberos**, en HTTP sur le port **80**, dans un même domaine Active Directory ;
  - **certificat**, en HTTPS sur le port **443**, qui chiffre le transport et ne dépend pas d’Active Directory.
- De l’espace disque sur HV-REPLICA, avec un emplacement dédié aux réplicas.

## 1. Ouvrir le pare-feu sur l’hôte qui reçoit
L’installation d’Hyper-V crée les règles de pare-feu, mais **ne les active pas**. Sur HV-REPLICA, en Kerberos :

```powershell
Enable-NetFirewallRule -DisplayName "Hyper-V Replica HTTP Listener (TCP-In)"
```

En authentification par certificat, j’active plutôt la règle `Hyper-V Replica HTTPS Listener (TCP-In)`.

## 2. Déclarer HV-REPLICA comme serveur de réplica
J’autorise uniquement les serveurs attendus, plutôt que « n’importe quel serveur » :

```powershell
Set-VMReplicationServer -ReplicationEnabled $true `
  -AllowedAuthenticationType Kerberos `
  -ReplicationAllowedFromAnyServer $false

New-VMReplicationAuthorizationEntry -AllowedPrimaryServer "broker-replica.lab.local" `
  -ReplicaStorageLocation "D:\Hyper-V\Replica" -TrustGroup "LAB"
```

## 3. Ajouter le Broker de réplica Hyper-V au cluster
Une VM en cluster peut passer de HV1 à HV2 à tout moment : la réplication ne doit pas dépendre d’un nœud. Le rôle **Broker de réplica Hyper-V** fournit un nom réseau et une adresse IP stables pour tout le cluster.

Je l’ajoute depuis le **Gestionnaire du cluster de basculement** (ou Windows Admin Center), puis je vérifie que le rôle est en ligne et que son nom se résout dans le DNS. Microsoft fournit aussi un script PowerShell complet dans sa documentation.

## 4. Tester la connexion
Avant de répliquer quoi que ce soit :

```powershell
Test-VMReplicationConnection -ReplicaServerName "HV-REPLICA.lab.local" `
  -ReplicaServerPort 80 -AuthenticationType Kerberos
```

## 5. Activer la réplication d’une VM pilote
Je commence toujours par une seule VM, pour mesurer l’impact réel sur le réseau et le stockage :

```powershell
Enable-VMReplication -VMName "VM-PILOTE" `
  -ReplicaServerName "HV-REPLICA.lab.local" -ReplicaServerPort 80 `
  -AuthenticationType Kerberos -CompressionEnabled $true `
  -ReplicationFrequencySec 300 -RecoveryHistory 4

Start-VMInitialReplication -VMName "VM-PILOTE"
```

La copie initiale peut passer par le réseau, être planifiée hors des heures de production, ou passer par un support externe pour les gros volumes.

J’étends ensuite aux autres VM **par ordre de criticité** : contrôleurs de domaine, serveurs de fichiers, applications métier. Pour les bases de données qui ont leur propre réplication, je compare d’abord avec le mécanisme applicatif.

## 6. Tester le basculement sans arrêter la production
C’est l’étape qui donne confiance au plan. Sur HV-REPLICA :

```powershell
Start-VMFailover -VMName "VM-PILOTE" -AsTest
```

Une copie isolée de la VM démarre. Je vérifie qu’elle démarre et que ses services se lancent, puis je supprime la copie de test :

```powershell
Stop-VMFailover -VMName "VM-PILOTE"
```

Je note la date, le résultat et la durée réelle : c’est cette durée qui me donne mon RTO.

## 7. Connaître les deux scénarios de basculement
- **Planifié** (maintenance, migration) : j’arrête la VM source, je lance `Start-VMFailover -Prepare` côté source pour envoyer les dernières modifications, puis `Start-VMFailover` sur HV-REPLICA. Ensuite, `Set-VMReplication -Reverse` inverse le sens de la réplication. Aucune donnée n’est perdue.
- **Non planifié** (incident) : je démarre la copie depuis le dernier point de récupération, et je perds les écritures qui n’avaient pas encore été répliquées.

## 8. Surveiller
```powershell
Measure-VMReplication | Format-Table Name, State, Health, LastReplicationTime
```

Je surveille aussi l’espace disque de HV-REPLICA : sans espace, la réplication s’arrête.

## Limites
- **Ce n’est pas une sauvegarde** : une suppression, une corruption ou un chiffrement par rançongiciel sont répliqués eux aussi. Je garde des sauvegardes indépendantes, dont une copie hors ligne.
- Une VM qui écrit beaucoup génère beaucoup de trafic : le réseau doit être dimensionné en fonction du taux de changement.
- Un plan de reprise qui n’a jamais été testé n’est qu’une hypothèse.

## Sources officielles consultées
- [Vue d’ensemble du réplica Hyper-V – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/virtualization/hyper-v/replication-overview)
- [Activer le réplica Hyper-V sur un cluster de basculement – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/virtualization/hyper-v/configure-replication-failover-cluster)
- [Répliquer une machine virtuelle avec Hyper-V Replica – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/virtualization/hyper-v/replication-virtual-machines)
- [Set-VMReplicationServer](https://learn.microsoft.com/fr-fr/powershell/module/hyper-v/set-vmreplicationserver), [New-VMReplicationAuthorizationEntry](https://learn.microsoft.com/fr-fr/powershell/module/hyper-v/new-vmreplicationauthorizationentry), [Enable-VMReplication](https://learn.microsoft.com/fr-fr/powershell/module/hyper-v/enable-vmreplication), [Start-VMFailover](https://learn.microsoft.com/fr-fr/powershell/module/hyper-v/start-vmfailover), [Set-VMReplication](https://learn.microsoft.com/fr-fr/powershell/module/hyper-v/set-vmreplication), [Measure-VMReplication](https://learn.microsoft.com/fr-fr/powershell/module/hyper-v/measure-vmreplication) – Microsoft Learn

## Pour aller plus loin
- [Cluster à basculement sous Windows Server 2025]({{< relref "tutoriels/cluster-basculement-windows-server-2025.md" >}})
- [Sauvegarder ses VM avec Veeam : NAS et disque USB hors ligne]({{< relref "tutoriels/veeam-nas-disque-usb-hors-ligne.md" >}})
