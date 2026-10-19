# Sprint 2

Dates : du 6 octobre 2026 au 15 octobre 2026

## A. Sprint Planning Meeting

*Étudiant responsable :* Sofiane Amqrane

- Liste des US choisies (toutes terminées) :

| US | Titre | Points | Responsables |
|---|---|---|---|
| US0.1 | Choisir l'architecture et le matériel | 3 | toute l'équipe |
| US0.2 | Produire les schémas | 3 | Cyrilsch3, SofianeAmqrane |
| US0.3 | Mettre en place le dépôt et le banc de test | 2 | Zdf667, Cyrilsch3 |
| US1.1 | Enregistrer les ingrédients sur la page web | 3 | thomas40404 |
| US1.2 | Changer un ingrédient | 2 | thomas40404 |
| US2.1 | Recettes préenregistrées | 0,5 | thomas40404 |
| US2.2 | Voir les cocktails réalisables | 2 | NiZuuuu, thomas40404 |
| US3.2 | Calibrer les pompes | 5 | NiZuuuu, Zdf667 |
| US5.3 | Matériaux alimentaires | 2 | / |

- Total de points : 22,5 points (63 heures estimées).
- Aspects intéressants du déroulement : le matériel est arrivé, donc le groupe a pu avancer en parallèle sur trois fronts : les schémas et le banc de test, la page web sur la Pico, et la calibration des pompes.
- Points de désaccord : aucun désaccord important. Comme les relais ne règlent pas la vitesse des pompes, le dosage se fera avec la durée de marche, d'où l'importance de mesurer le débit réel.

## B. Daily Scrum Meeting

*Étudiant responsable :* NA

- Communication pendant le sprint : messages Discord et rencontres en cours. Les tâches sont suivies dans le GitHub Project et la documentation dans le wiki.
- Daily Scrum organisés ? Pas de daily scrum tous les jours. Un point rapide est fait quand le groupe se voit.

## C. Sprint Review

*Étudiant responsable :* Thomas Charlier

- Déroulement de la démo, commentaires et avis du client (le groupe pour l'instant) :
  - **Page web (US1.1, US1.2, US2.1, US2.2)** : testée sur un téléphone connecté à la Pico (adresse 192.168.4.1). Le mode utilisateur affiche le contenu des 4 récipients et les cocktails réalisables avec leurs ingrédients. Le mode administrateur permet de choisir l'ingrédient de chaque récipient et liste les 28 recettes.
  - **Schémas (US0.2)** : architecture, hydraulique et électronique, visibles dans le wiki et dans le dossier `IMG` du dépôt.
  - **Dépôt et banc de test (US0.3)** : dépôt GitHub organisé et banc d'essai d'une pompe avec photos.
  - **Calibration des pompes (US3.2)** : chaque pompe a vidé une bouteille de 330 ml d'eau dans une gourde, avec le temps chronométré.

| Pompe | Débit moyen |
|---|---|
| Pompe 1 | 133,75 ml/min (2,23 ml/s) |
| Pompe 2 | 139,41 ml/min (2,32 ml/s) |
| Pompe 3 | 137,20 ml/min (2,29 ml/s) |
| Pompe 4 | 141,03 ml/min (2,35 ml/s) |

  Les 4 pompes dépassent les 100 ml/min prévus et sont proches les unes des autres.
  - Le groupe valide ce résultat.
- Impact sur la suite du projet : avec ces débits, la durée de marche d'une pompe se calcule avec volume ÷ débit. Les prochaines US du Kanban sont US3.1 (piloter les 4 pompes), US3.3 (séquenceur de recette), US3.4 (arrêt d'urgence) et US4.6 (modes réseau).

## D. Sprint Rétrospective

*Étudiant responsable :* Daniel Gokalp

- Déroulement du sprint : les 9 US prévues sont terminées. Le projet avance sur le logiciel et sur le matériel en même temps.
- Vélocité prévue : 22,5 points prévus et 22,5 points terminés. Les heures réelles ne sont saisies que pour 4 US (7,5 h) : à compléter dans le GitHub Project pour comparer avec les 63 h estimées.
- Ce qui a bien fonctionné : le découpage en US, les tests sur PC, les schémas qui ont clarifié le fonctionnement et la méthode simple pour mesurer le débit.
- Ce qu'il faut changer : saisir les heures réelles au fur et à mesure, et tester plus tôt sur la vraie Pico avec les 4 pompes branchées ensemble sur le module de commande.
- Pistes pour le sprint 3 : répartir les tâches dès le début du sprint et commencer par le pilotage des pompes (US3.1).

[Retour à l'accueil](Home)
