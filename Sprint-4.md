# Sprint 4

Dates : du 10 novembre 2026 au 24 novembre 2026

## A. Sprint Planning Meeting

*Étudiant responsable :* Sofiane Amqrane

Date : mardi 10 novembre 2026. Présents : toute l'équipe.

- Liste des US choisies :

| US | Titre | Points | Heures estimées (US / tâches) | Responsable | Statut dans le Project |
|---|---|---|---|---|---|
| [US2.6](https://github.com/Zdf667/Projet-Integration/issues/109) | Voir toutes les recettes, réalisables ou non | 2 | – / 6 | Daniel | terminée |
| [US2.7](https://github.com/Zdf667/Projet-Integration/issues/110) | Filtrer les recettes par ingrédient | 2 | – / 3,5 | Nicolas | terminée |
| [US3.6](https://github.com/Zdf667/Projet-Integration/issues/119) | Servir plus vite : pompes en parallèle | 5 | 3 / 13 | Thomas | terminée |
| [US4.4](https://github.com/Zdf667/Projet-Integration/issues/24) | Messages d'erreur clairs | 5 | 4 / 3 | Daniel | terminée |
| [US4.5](https://github.com/Zdf667/Projet-Integration/issues/75) | Servir un cocktail depuis l'écran et les boutons de la machine | 8 | – / 19 | Sofiane | terminée (ses 5 tâches sont encore « In Progress ») |
| [US6.2](https://github.com/Zdf667/Projet-Integration/issues/29) | Détecter la présence du verre | 3 | 7 / 9 | Nicolas | terminée |
| [US6.3](https://github.com/Zdf667/Projet-Integration/issues/94) | Bonus : mettre à jour recettes et ingrédients depuis le serveur | 8 | 3 / – | Cyril | terminée |
| [US6.4](https://github.com/Zdf667/Projet-Integration/issues/108) | Statistiques de service (historique) | 3 | – / 9 | Daniel | terminée |

- Total prévu : 36 points (8 US). Le Project contient 39 tâches pour ce sprint : 34 terminées, 5 « In Progress » (toutes de l'US4.5).
- Aspects intéressants du déroulement : sprint centré sur les finitions logicielles (erreurs, statistiques, filtre), le service en parallèle et l'écran avec boutons.
- Points de désaccord : aucun désaccord important.

## B. Daily Scrum Meeting

*Étudiant responsable :* NA

- Communication pendant le sprint (quand, qui, quels outils) : Discord, GitHub Project et wiki.
- Daily Scrum organisés ? Pas de daily scrum quotidien : un point rapide à chaque rencontre en cours.
- Le travail a été réparti par fichier, comme au sprint 3 : chacun pousse les fichiers de ses user stories. Les fichiers touchés par plusieurs US (séquenceur, configuration, pages) ont été regroupés chez une seule personne pour éviter les conflits.

## C. Sprint Review

*Étudiant responsable :* Thomas Charlier

Date : mardi 24 novembre 2026.

- Déroulement de la démo, commentaires et avis du client : démonstration des nouvelles fonctions ; le client est content du résultat.
- Impact sur la suite du projet : le sprint 5 se concentre sur l'arrêt d'urgence, la protection contre les fuites, l'alerte « presque vide » et la finition de la machine.

Ce qui a été réalisé et peut être montré :

| US | Résultat |
|---|---|
| US2.6 | les recettes non réalisables restent visibles, grisées, avec l'ingrédient manquant (« Manque : … ») ; leur lancement est refusé côté serveur |
| US2.7 | filtre par ingrédient sur la page d'accueil (liste déroulante, paramètre `?ingredient=`) |
| US3.6 | les pompes versent en même temps (départs décalés de 0,15 s pour limiter l'appel de courant) ; la durée totale est celle de la pompe la plus longue ; avancement et LED calculés sur le temps écoulé |
| US4.4 | catalogue de messages d'erreur (`erreurs.py`) : aucun cocktail, pompe, verre absent ou illisible, recettes, Wi-Fi introuvable, mot de passe refusé, box sans réponse, mise à jour |
| US4.5 | écran ST7789 et 6 boutons (liste, détail, lancement, STOP, info réseau) |
| US6.2 | détection du verre par cellule de charge et module HX711 : tare et calibration dans `/admin/verre`, la préparation ne démarre pas sans verre |
| US6.3 | recettes et ingrédients mis à jour depuis le serveur à la connexion (fichier JSON versionné, validation avant remplacement) |
| US6.4 | statistiques : nombre de cocktails servis, favori, consommation estimée, page `/admin/stats` avec remise à zéro |

Tests : 151 vérifications automatiques sur PC (`tests/test_sur_pc.py`), lancées à chaque push par GitHub Actions.

## D. Sprint Rétrospective

*Étudiant responsable :* Daniel Gokalp

- Déroulement du sprint : 8 US au planning. Dans le Project, 7 sont terminées et l'US4.5 est marquée terminée alors que ses 5 tâches (câblage, affichage, navigation, priorité machine/téléphone, test) sont encore « In Progress ».
- Vélocité prévue, atteinte ou non, et pourquoi : 36 points prévus ; 36 points marqués terminés dans le Project, dont 8 pour l'US4.5 dont les tâches ne sont pas toutes terminées. Heures réelles saisies : 3 h seulement (US3.6), contre plus de 60 h estimées sur les tâches : impossible de comparer l'estimation et le réel.
- Écarts relevés dans le Project : les US2.6, 2.7, 4.5 et 6.4 n'ont pas d'estimation au niveau de l'US (seulement sur les tâches) ; l'US6.3 n'a pas d'estimation sur ses tâches ; l'US4.4 est estimée à 4 h pour 3 h de tâches.
- Ce qui a bien fonctionné : 34 tâches sur 39 terminées ; 7 US sur 8 entièrement terminées ; travail réparti par fichier, peu de conflits.
- Ce qu'il faut changer et comment : terminer les 5 tâches de l'US4.5, saisir les heures réelles et corriger les statuts du Project.
- Avis sur les résultats obtenus : satisfaisants ; seul l'écran avec boutons reste à finaliser.
- Avis sur l'efficacité de l'équipe et les relations : bonne entente, tâches bien réparties.
- Avis sur les méthodes et les outils : le Project, le wiki et GitHub Actions sont utiles ; plusieurs push de ce sprint ont fait échouer les tests (noms de fichiers, imports) avant d'être corrigés.
- Pistes pour améliorer la productivité : lancer les tests sur PC avant chaque push et saisir les heures au fil de l'eau.

[Retour à l'accueil](Home)
