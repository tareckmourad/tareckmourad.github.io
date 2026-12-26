---
title: "Créer un modèle de VM Windows Server 2025 avec Sysprep sous Hyper-V"
description: "Préparer un modèle de VM Windows Server 2025 : image minimale, nettoyage, généralisation avec Sysprep, clonage et personnalisation de chaque VM."
date: 2026-06-23
lastmod: 2026-12-26
categories: ["Systèmes"]
image: images/terrain/infra-deploiement-masse-postes-travail.jpg
reponse: "Je prépare une VM Windows Server 2025 **minimale et à jour**, puis je la **généralise avec Sysprep** (`/generalize /oobe /shutdown /mode:vm`). Je conserve son disque comme modèle. Chaque nouvelle VM part d’une copie de ce disque et reçoit au premier démarrage sa propre identité. Je lui donne ensuite son nom, son adresse IP, sa jonction au domaine et son rôle."
toc: true
---

## Pourquoi un modèle
Installer chaque serveur à la main prend du temps et produit des écarts de configuration. Un modèle donne la même base à chaque nouvelle VM : moins d’oublis, plus de cohérence et un socle plus simple à maintenir.

## Ce que je mets, et ce que je ne mets pas, dans le modèle
**Dedans** : Windows Server 2025 à jour, les services d’intégration Hyper-V, quelques outils d’administration, les réglages système communs.

**Pas dedans** : les rôles (AD DS, DNS, DHCP, IIS), SQL Server, les applications métier, une adresse IP fixe et la jonction au domaine. Le modèle est un point de départ, pas un serveur spécialisé.

## 1. Préparer la VM de référence
1. Créer une VM de **génération 2** et installer Windows Server 2025.
2. Appliquer toutes les mises à jour, puis redémarrer.
3. Ajouter les outils et réglages communs.
4. Nettoyer le magasin de composants :

```powershell
Dism.exe /Online /Cleanup-Image /StartComponentCleanup
```

## 2. Généraliser avec Sysprep
```powershell
C:\Windows\System32\Sysprep\Sysprep.exe /generalize /oobe /shutdown /mode:vm
```

- `/generalize` retire les informations propres à cette installation, pour que l’image puisse être réutilisée.
- `/oobe` relance l’accueil de Windows au prochain démarrage.
- `/shutdown` éteint la VM à la fin.
- `/mode:vm` généralise un disque virtuel destiné à être redéployé sur le même hyperviseur, avec le même profil matériel. Seuls `/reboot`, `/shutdown` et `/quit` s’y ajoutent.

Une fois la VM éteinte, je ne la redémarre plus : je copie son fichier `.vhdx` dans un dossier de modèles, en lecture seule, avec sa date de création dans le nom.

## 3. Créer une VM à partir du modèle
```powershell
Copy-Item "D:\Modeles\WS2025-2026-06.vhdx" "D:\VM\SRV-APP01\SRV-APP01.vhdx"
New-VM -Name "SRV-APP01" -Generation 2 -MemoryStartupBytes 4GB `
  -VHDPath "D:\VM\SRV-APP01\SRV-APP01.vhdx" -SwitchName "LAN"
Start-VM -Name "SRV-APP01"
```

Au premier démarrage, je définis le mot de passe administrateur. Ensuite : nom du serveur, adresse IP, jonction au domaine, puis installation du rôle prévu.

## Bonnes pratiques
- Ne jamais joindre le modèle au domaine avant la généralisation.
- Dater le modèle et le mettre à jour régulièrement, en repartant de la VM de référence plutôt que d’un clone.
- Tester au moins un clonage complet avant de l’utiliser pour de vrais serveurs.

## Limites
- Sysprep échoue si des applications du Microsoft Store ont été installées ou mises à jour avant la généralisation.
- Le nombre de généralisations d’une même image est limité : je garde donc une VM de référence non généralisée, sauvegardée, pour les mises à jour suivantes.

## Sources officielles consultées
- [Utiliser Sysprep (généralisation) sur une installation Windows – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-hardware/manufacture/desktop/sysprep--generalize--a-windows-installation)
- [Options de ligne de commande Sysprep – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-hardware/manufacture/desktop/sysprep-command-line-options)
- [Nettoyer le dossier WinSxS – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-hardware/manufacture/desktop/clean-up-the-winsxs-folder)

## Pour aller plus loin
- [Projet : déployer un parc de postes Windows intégrés à Active Directory]({{< relref "projets/deploiement-postes-active-directory.md" >}})
- [Cluster à basculement sous Windows Server 2025]({{< relref "tutoriels/cluster-basculement-windows-server-2025.md" >}})
