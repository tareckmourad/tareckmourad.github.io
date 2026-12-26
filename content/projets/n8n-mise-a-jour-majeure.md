---
image: images/illustrations/n8n-workflow-automatisation.jpg
title: "Mettre à jour une instance n8n auto-hébergée de la version 2 à la version 3"
description: "Mise à jour majeure d’une instance n8n sous Docker : analyse des avis de sécurité, sauvegarde, migration en deux temps et analyse automatisée des workflows."
date: 2026-12-26
weight: 2
categories: ["Automatisation et IA"]
---

## Contexte
Une instance **n8n** auto-hébergée sous **Docker**, derrière un reverse proxy **Caddy**, sur un serveur **Ubuntu**. Elle exécute environ 180 workflows, dont 13 en production.

## Problème
L’instance était en version 2.37.10, avec 17 versions de retard. Les avis de sécurité publiés sur GitHub signalaient plusieurs failles de niveau élevé corrigées seulement dans les versions plus récentes. Une version 3 venait aussi de sortir, avec des changements incompatibles (appels vers des adresses locales bloqués par défaut, paramètres renommés).

## Solution
1. Lecture des avis de sécurité officiels pour fixer la bonne version cible, plutôt que de se fier au seul indicateur de mise à jour de l’application.
2. Sauvegarde complète avant chaque étape : données, configuration Docker Compose.
3. Passage par la dernière version 2.x (2.50.20), qui corrige les failles connues.
4. Analyse automatisée par script des 177 workflows pour repérer ceux touchés par les changements de la version 3.
5. Passage en version 3.7.6, puis contrôle : workflows actifs, audit intégré, espace disque.
6. Durcissement : vérification de l’authenticité des appels sur un webhook public, en-tête HSTS, retrait d’anciens exports.

## Outils
n8n, Docker, Docker Compose, Caddy, Ubuntu Server, API REST de n8n, Python, avis de sécurité GitHub.

## Résultat
- Instance en version 3.7.6, aucun avis de sécurité publié ne la concernant au moment de la mise à jour.
- Aucun des 13 workflows actifs touché par les changements de la version 3.
- Webhook public : 3 faux appels de test rejetés.

## Ce que j’ai appris
- L’indicateur « à jour » d’une application ne suffit pas : je vérifie toujours les avis de sécurité officiels.
- Une mise à jour majeure se prépare par une analyse automatisée de l’existant, pas au cas par cas.
- Sauvegarder avant chaque étape rend la migration réversible à tout moment.
