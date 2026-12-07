# Sprint 3

Dates : du 20 octobre 2026 au 9 novembre 2026

## A. Sprint Planning Meeting

*Étudiant responsable :* Sofiane Amqrane

Date : mardi 20 octobre 2026. Présents : toute l'équipe.

- Liste des US choisies :

| US | Titre | Points | Heures estimées | Responsables | Statut |
|---|---|---|---|---|---|
| [US2.3](https://github.com/Zdf667/Projet-Integration/issues/15) | Voir la composition avant de lancer | 1 | 3 | SofianeAmqrane | terminée |
| [US2.4](https://github.com/Zdf667/Projet-Integration/issues/16) | Recevoir un conseil de service | 1 | 2 | Zdf667 | terminée |
| [US3.1](https://github.com/Zdf667/Projet-Integration/issues/17) | Piloter les 4 pompes | 5 | 15 | Zdf667 | terminée |
| [US3.3](https://github.com/Zdf667/Projet-Integration/issues/19) | Séquenceur de recette | 8 | 16 | thomas40404 | terminée |
| [US3.5](https://github.com/Zdf667/Projet-Integration/issues/100) | Construire l'ébauche de la machine : châssis, boîtier et assemblage | 13 | 20 | Cyrilsch3 | terminée (test complet US3.5F encore « Ready » dans le Project) |
| [US4.1](https://github.com/Zdf667/Projet-Integration/issues/21) | Servir un cocktail depuis la page web (mode user) | 5 | 12 | SofianeAmqrane | terminée |
| [US4.2](https://github.com/Zdf667/Projet-Integration/issues/22) | Suivre la préparation : page web et LED d'état | 3 | 11 | NiZuuuu | terminée |
| [US4.3](https://github.com/Zdf667/Projet-Integration/issues/23) | Mode admin protégé | 2 | 6 | thomas40404 | terminée |
| [US4.6](https://github.com/Zdf667/Projet-Integration/issues/81) | Modes réseau : client Wi-Fi ou point d'accès | 13 | 6 (US) / 22 (tâches) | Cyrilsch3 | terminée |
| [US5.1](https://github.com/Zdf667/Projet-Integration/issues/25) | Nettoyage guidé (mode admin) | 3 | 10 | NiZuuuu | terminée |

- Total prévu au planning : 54 points (101 heures estimées pour les US).
- Ajoutée en cours de sprint : l'US personnelle de Thomas ([#112](https://github.com/Zdf667/Projet-Integration/issues/112), 8 points, 4 h estimées), soit 62 points au total.
- Aspects intéressants du déroulement : sprint chargé (10 US) mais bien réparti entre les membres, avec le matériel enfin utilisable.
- Points de désaccord : aucun désaccord important.

## B. Daily Scrum Meeting

*Étudiant responsable :* NA

- Communication pendant le sprint : Discord. Les tâches sont suivies dans le GitHub Project et la documentation dans le wiki.
- Daily Scrum organisés ? Pas de daily scrum quotidien : un point rapide à chaque rencontre en cours, le reste par Discord.
- Le travail a été réparti par fichier : chacun pousse les fichiers de ses user stories, ce qui a limité les conflits dans le dépôt.

## C. Sprint Review

*Étudiant responsable :* Thomas Charlier

Date : samedi 7 novembre 2026, de 14 h à 16 h (2 h). Présents : toute l'équipe et le client.

- Déroulement de la démo : Démonstration et dégustation d'un moocktail (évidement 😉)
- Avis du client : le client est content du résultat.

Ce qui a été réalisé et peut être montré :

| US | Résultat |
|---|---|
| US3.1 | pilotage des 4 pompes par les relais (GP2 à GP5, relais actifs à l'état bas), test de chaque pompe, jamais plus de 240 s d'affilée |
| US3.3 | séquenceur de recettes : durée de chaque pompe = volume ÷ débit calibré, une seule préparation à la fois, pompes toujours coupées en fin ou en erreur ; états attente, en cours, terminé, erreur |
| US4.1, US2.3 | page web en mode user : choix d'un cocktail, composition affichée, confirmation et lancement |
| US4.2 | suivi de la préparation sur la page web (`/suivi`, `/status`) et ruban de 26 LED d'état (prête, barre de progression, verre prêt, erreur, nettoyage) |
| US2.4 | conseil de service affiché en fin de préparation |
| US4.3 | mode admin protégé par un code PIN (hash avec sel, session de 5 minutes, blocage après 5 erreurs) |
| US4.6 | client Wi-Fi sur les réseaux enregistrés, sinon point d'accès `Cocktail-Machine` ; ajout et oubli de réseaux depuis le mode admin |
| US5.1 | nettoyage guidé : rinçage des 4 lignes pas à pas |
| US3.5 | ébauche de la machine : châssis, boîtier, circuit hydraulique, séparation de l'eau et de l'électronique |
| #112 | `cocktail.local` : nom d'adresse de la machine (mDNS en mode client, mini serveur DNS en point d'accès) |

Tests : 94 vérifications automatiques sur PC (`tests/test_sur_pc.py`) et un workflow GitHub Actions qui les lance à chaque push (voir la section 12 de l'accueil).


## D. Sprint Rétrospective

*Étudiant responsable :* Daniel Gokalp

Date : mardi 10 novembre 2026.

- Déroulement du sprint : les 10 US prévues sont terminées, plus l'US personnelle de Thomas. Une tâche reste ouverte : US3.5F, le test complet de la machine assemblée (cocktail réel, absence de fuite).
- Vélocité prévue : 54 points et 101 heures estimées ; terminé : 54 points, plus 8 points pour l'US personnelle (62 au total). Les heures réelles ne sont saisies que pour 3 US (US3.3 : 7 h, US4.3 : 5 h, #112 : 4 h), soit 16 h : le reste est à compléter dans le GitHub Project pour comparer avec l'estimation.
- Écarts relevés dans le Project : l'US4.6 est estimée à 6 h alors que ses 6 tâches totalisent 22 h, et la tâche US2.4A n'a pas d'estimation.
- Ce qui s'est bien passé : les 10 US prévues et l'US personnelle sont terminées dans le Project ; pompes, séquenceur, page web et boîtier fonctionnent ensemble.
- Ce qui devrait être changé et comment : saisir les heures réelles au fil de l'eau, clôturer les tâches avec leur US, et tester sur la vraie machine avant de clore les US matérielles. Autres points : aucun.
- Avis de l'équipe sur les résultats, l'efficacité et les relations dans l'équipe, les méthodes et outils, la productivité : résultats satisfaisants, bonne entente, Discord, GitHub et le wiki conviennent au projet ; la productivité s'améliore en saisissant les heures au fil de l'eau.
- Pistes pour le sprint 4 : traiter d'abord la sécurité (US3.4, US5.2) et les messages d'erreur (US4.4), puis l'écran et les boutons (US4.5).

[Retour à l'accueil](Home)
