---
image: images/illustrations/infra-serveurs-cloud.jpg
title: "Droits NTFS et groupes Active Directory : gérer l’héritage des sous-dossiers"
description: "Méthode pour gérer les accès d’un serveur de fichiers Windows : groupes Active Directory, partage SMB simple, droits NTFS, héritage et audit avec icacls et Get-Acl."
date: 2026-06-17
lastmod: 2026-12-26
categories: ["Systèmes", "Sécurité"]
reponse: "Sur un serveur de fichiers Windows, j’applique les droits NTFS à des **groupes Active Directory**, jamais à des utilisateurs. Je garde des droits de partage SMB simples, je laisse l’**héritage** actif et je ne le coupe que sur les dossiers vraiment sensibles. Je contrôle ensuite régulièrement les ACL avec `icacls` et `Get-Acl`."
toc: true
---

## Prérequis
- Un serveur de fichiers Windows Server avec un volume NTFS.
- Un domaine Active Directory et les droits pour créer des groupes.
- Un compte utilisateur standard pour tester les accès.

## 1. Comprendre les deux couches de droits
Les droits effectifs combinent deux niveaux :

| Couche | Rôle |
|---|---|
| Partage SMB | Contrôle l’accès **par le réseau** au partage (lecture, modification, contrôle total). |
| NTFS | Contrôle les droits **réels** sur chaque dossier et fichier, y compris l’héritage. |

C’est la couche la plus restrictive qui l’emporte. Pour éviter d’avoir à diagnostiquer deux couches complexes, je garde le partage simple (un groupe général en modification) et j’affine avec NTFS.

## 2. Définir l’arborescence avant les droits
Je pose d’abord une structure lisible, par exemple :

```text
Partage
└── Finance
    └── Comptabilite
        └── Factures
            └── 2026
                └── Controle
```

L’objectif n’est pas de mettre des droits différents à chaque niveau, mais de limiter les exceptions aux endroits où elles sont utiles.

## 3. Créer des groupes nommés selon le périmètre et le niveau d’accès
Le nom du groupe indique le périmètre et le niveau d’accès :

```text
GG_FINANCE_LECTURE
GG_FINANCE_MODIFICATION
GG_DIRECTION_CONTROLE_LECTURE
```

Dans un domaine plus structuré, je sépare les rôles des ressources : les utilisateurs vont dans des **groupes globaux** (métier), qui sont membres de **groupes de domaine local** (ressource), et c’est ce dernier groupe qui reçoit la permission NTFS. Les mouvements de personnel se gèrent alors dans Active Directory, sans toucher aux ACL.

## 4. Laisser l’héritage actif, le couper seulement si nécessaire
L’héritage transmet automatiquement les permissions d’un dossier à ses sous-dossiers. Mes règles :

- héritage actif par défaut ;
- rupture d’héritage uniquement sur un dossier sensible (ici `Controle`), et documentée ;
- pas de droits nominatifs ;
- pas de permission **Refuser**, sauf cas exceptionnel testé : un refus explicite l’emporte et devient vite difficile à comprendre quand un utilisateur appartient à plusieurs groupes. Je préfère retirer la personne du groupe autorisé.

Pour couper l’héritage : propriétés du dossier, onglet **Sécurité**, **Avancé**, **Désactiver l’héritage**, puis conserver les permissions héritées comme permissions explicites avant de les ajuster.

## 5. Auditer régulièrement
Sauvegarder les ACL d’une arborescence dans un fichier (utile avant une modification) :

```powershell
icacls "D:\Partage\Finance" /save "C:\Audit\acl-finance.txt" /t
```

Retrouver les fichiers qui donnent des droits à un compte ou un groupe précis (SID) :

```powershell
icacls "D:\Partage" /findsid S-1-5-21-XXXXXXXX-XXXX /t
```

Lire les ACL d’un dossier avec PowerShell :

```powershell
Get-Acl "D:\Partage\Finance\Comptabilite" | Format-List Path, Owner, AccessToString
```

Points à vérifier : comptes nominatifs dans les ACL, groupes vides, droits trop larges, héritages coupés sans justification. Je termine toujours par un test avec un compte standard.

## 6. Masquer ce que l’utilisateur ne peut pas ouvrir
L’**énumération basée sur l’accès** (Access-Based Enumeration) masque les dossiers auxquels l’utilisateur n’a pas accès. Elle ne remplace pas les permissions NTFS, mais rend le partage plus lisible.

## Limites
- Les droits effectifs dépendent aussi de l’appartenance imbriquée aux groupes : je teste toujours avec un compte réel après une modification.
- `icacls /restore` réapplique des ACL sauvegardées : à tester sur une copie avant de l’utiliser en production.

## Sources officielles consultées
- [icacls – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/icacls)
- [Get-Acl – Microsoft Learn](https://learn.microsoft.com/fr-fr/powershell/module/microsoft.powershell.security/get-acl)
- [Groupes de sécurité Active Directory – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Activer l’énumération basée sur l’accès – Microsoft Learn](https://learn.microsoft.com/fr-fr/windows-server/storage/dfs-namespaces/enable-access-based-enumeration-on-a-namespace)

## Pour aller plus loin
- [Mes compétences en systèmes Windows]({{< relref "competences.md" >}})
- [Projet : mise à jour majeure d’une instance n8n]({{< relref "projets/n8n-mise-a-jour-majeure.md" >}})
