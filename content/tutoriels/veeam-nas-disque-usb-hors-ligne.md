---
title: "Sauvegarder PC et VM avec Veeam : un NAS en dépôt principal et un disque USB hors ligne"
description: "Méthode de sauvegarde avec Veeam : dépôt principal sur NAS, copie sur disque USB débranché, règle 3-2-1, chiffrement, rétention et tests de restauration."
date: 2026-06-27
lastmod: 2026-12-26
categories: ["Sauvegarde", "Sécurité"]
image: images/illustrations/cybersecurite-pro.jpg
reponse: "Je sauvegarde les VM et les postes critiques avec Veeam vers un **NAS**, sur un partage dédié et avec un compte dédié. Un **job de copie** reporte ensuite ces sauvegardes sur un **disque USB** que je **débranche** après chaque copie. J’applique ainsi la règle **3-2-1**, avec une copie hors ligne. Je chiffre les sauvegardes, je range la clé dans un coffre, et je **teste les restaurations**."
toc: true
---

## Le principe
La question n’est pas « ai-je une sauvegarde ? », mais « puis-je restaurer, en combien de temps, et à quelle date ? ». Une simple copie sur un disque toujours branché ne suffit pas : elle n’est pas toujours automatisée, personne ne lit les erreurs, et un rançongiciel chiffre tout ce qu’il voit sur le réseau.

## La règle 3-2-1 appliquée
- **3 copies** des données : la production, la sauvegarde sur le NAS et la copie sur USB.
- **2 supports** différents : le NAS et le disque externe.
- **1 copie hors site ou hors ligne** : le disque USB débranché.

Veeam l’étend en **3-2-1-1-0** : une copie **immuable** en plus, et **zéro erreur** constatée lors des vérifications de restauration.

## 1. Préparer le NAS
- Un **partage dédié** aux sauvegardes, déclaré dans Veeam comme dépôt de type **partage SMB**.
- Un **compte de service dédié** à Veeam, différent du compte administrateur du NAS, avec des droits limités à ce partage.
- Les **instantanés** du NAS activés s’il les propose, et une alerte sur l’espace libre.

## 2. Créer les jobs de sauvegarde
- **Machines virtuelles** : sauvegarde au niveau de l’hyperviseur. Je peux restaurer une VM entière, un disque virtuel ou quelques fichiers.
- **Postes physiques critiques** : avec Veeam Agent for Microsoft Windows, une sauvegarde de la machine entière plutôt que des seuls documents, pour pouvoir la reconstruire.

## 3. Copier vers le disque USB, puis le débrancher
1. Déclarer le disque comme dépôt, avec l’option des **disques en rotation** (*rotated drives*) si j’en utilise plusieurs.
2. Créer un **job de copie de sauvegarde** (*backup copy job*) du NAS vers ce dépôt.
3. Brancher le disque pour la fenêtre de copie, vérifier que le job s’est terminé sans erreur, éjecter, **débrancher** et ranger le disque en lieu sûr.

Un disque qui reste branché en permanence n’est **pas** une copie hors ligne. L’idéal est d’avoir deux disques en rotation, l’un sur site et l’autre ailleurs.

## 4. Fixer une rétention réaliste
La capacité utile dépend du volume des machines, du taux de changement quotidien, de la compression et du nombre de points conservés. Par exemple : des points quotidiens sur deux à quatre semaines, des points hebdomadaires sur quelques mois, et une copie USB hebdomadaire. Je vérifie ensuite la consommation réelle et j’ajuste.

## 5. Chiffrer, et ne pas perdre la clé
J’active le chiffrement sur les jobs sensibles et sur la copie USB, puisque le disque sort de la salle serveur. Le mot de passe va dans un **coffre de mots de passe**, jamais seulement sur le serveur sauvegardé. Une sauvegarde chiffrée dont personne ne retrouve la clé est perdue.

## 6. Tester les restaurations
Je teste régulièrement et je note la date, la machine, le type de restauration, la durée et le résultat :
- un fichier, puis un dossier complet ;
- une VM, jusqu’au démarrage et à l’ouverture de l’application ;
- un poste critique ;
- l’utilisation du mot de passe de chiffrement.

Veeam propose **SureBackup** pour automatiser une partie de ces vérifications.

## Sauvegarde, réplication et clichés : trois rôles
- La **sauvegarde** permet de revenir à un point passé.
- La **réplication** permet de redémarrer vite ailleurs, mais elle copie aussi une corruption.
- Les **clichés VSS** donnent des restaurations rapides au quotidien, sur le même serveur.

## Erreurs fréquentes
- Laisser le disque USB branché en permanence.
- Donner au compte Veeam des droits d’administrateur sur le NAS.
- Ne jamais lire les alertes de sauvegarde.
- Perdre le mot de passe de chiffrement.
- Ne jamais tester de restauration complète.

## Sources officielles consultées
- [Partage SMB (CIFS) comme dépôt – Veeam Help Center](https://helpcenter.veeam.com/docs/vbr/userguide/smb_share.html)
- [Dépôts avec disques en rotation – Veeam Help Center](https://helpcenter.veeam.com/docs/vbr/userguide/backup_repository_rotated.html)
- [Créer un job de copie de sauvegarde – Veeam Help Center](https://helpcenter.veeam.com/docs/vbr/userguide/backup_copy_create.html)
- [Protection contre la perte du mot de passe – Veeam Help Center](https://helpcenter.veeam.com/docs/vbr/userguide/encryption_password_loss_protection.html)
- [Fonctionnement de SureBackup – Veeam Help Center](https://helpcenter.veeam.com/docs/vbr/userguide/surebackup_hiw.html)
- [Job de sauvegarde – Veeam Agent for Microsoft Windows](https://helpcenter.veeam.com/docs/agentforwindows/userguide/scheduled_backup_job.html)
- [La règle de sauvegarde 3-2-1 – Veeam](https://www.veeam.com/blog/321-backup-rule.html)

## Pour aller plus loin
- [Clichés instantanés VSS sur Windows Server]({{< relref "tutoriels/vss-cliches-instantanes-windows-server.md" >}})
- [Hyper-V Replica : répliquer les VM d’un cluster]({{< relref "tutoriels/hyper-v-replica-cluster-windows-server-2025.md" >}})
