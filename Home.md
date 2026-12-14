# One Cocktail

![Logo One Cocktail](images/logo.png)

Bienvenue dans le wiki du projet **One Cocktail**, la machine à cocktails connectée (Raspberry Pi Pico 2 W + MicroPython).

> Les passages marqués **/** sont à compléter par l'équipe.

## 0. Infos de base et liens

**A. Membres, projet, idée**

| Membre | Compte GitHub |
|---|---|
| Thomas Charlier | thomas40404 |
| Daniel Gokalp | Zdf667 |
| Cyril Schweicher | Cyrilsch3 |
| Sofiane Amqrane | SofianeAmqrane |
| Nicolas Haulet | NiZuuuu |

**Projet** : One Cocktail, une machine qui prépare des cocktails à partir de 4 liquides, pilotée depuis une page web.
**Idée** : rendre les soirées entre étudiants plus animées grâce à un bar à cocktails.

| Lien | Adresse |
|---|---|
| B. Résumé des activités | **/** (lien vers le fichier « Rapport Activités Rétrospective ») |
| C. Application | https://github.com/Zdf667/Projet-Integration/tree/main/pico (l'application tourne sur la Pico, elle n'est pas hébergée en ligne) |
| D. Gestionnaire de sources | https://github.com/Zdf667/Projet-Integration |
| E. Gestionnaire de tâches | https://github.com/users/Zdf667/projects/2 |

## 1. Le Client

**A. Description du client** : Sacha Peiffer. Il reçoit souvent et veut préparer des cocktails sans quitter ses invités : une machine qui sert les cocktails choisis sur un téléphone, pour continuer à discuter pendant la soirée.

**B. Description des utilisateurs cibles**

| Utilisateur | Accès | Ce qu'il fait |
|---|---|---|
| Utilisateur (mode user) | page web, sans code | voit le contenu des récipients et les cocktails réalisables, consulte une recette et lance une préparation, suit l'avancement |
| Administrateur (mode admin) | page web, code PIN | mêmes droits, plus le choix des ingrédients, le nettoyage, le changement de PIN et la gestion des réseaux Wi-Fi |

Un seul appareil connecté à la fois en mode administrateur.

**C. Réunions avec le client** : 

**Nom du client**

Sacha Peiffer

**Besoin du client**

Il souhaite pouvoir faire des cocktails sans avoir à se déplacer pour pouvoir continuer à discuter avec ses amis lors d'une soirée.
 
| Date | Participants | Questions préparées | Notes |
|---|---|---|---|
| **21/10** | Tout le groupe G1 / Sacha Peiffer | Comment voirais-tu l'esthétique de la machine ? / Quel usage ? / Des exigences particulières ? | Client satisfait de notre idée, il voudrait une interface 'fun' avec des couleurs (thème fête) et un accès à l'application facilité sans avoir à passer aux travers de plusieurs page |
|**28/10**|Cyril Schweicher|La taille et l'esthétique de la boite te convient ? / Des exigences particulières ? / Que pense tu de l'interface web ?  | La boite convient au client (il souhaite toutefois qu'elle soi peinte) / L'interface web lui plait / Il souligne le fait qu'un écran sur la boite depuis lequel on pourrait choisir son cocktail est une idée intéressante / Il souhaite pouvoir la tester lui même d'ici la fin de notre prochain sprint. |

## 2. Le Projet

**A. Description.** Machine qui prépare des cocktails à partir de 4 liquides placés dans 4 récipients. Une page web, accessible en Wi-Fi depuis un téléphone, permet d'enregistrer les ingrédients, de choisir un cocktail réalisable, de le lancer et de suivre la préparation. Un ruban de LED indique l'état de la machine. Le dosage se fait par la durée de marche des pompes. Un écran ST7789 et 6 boutons permettent aussi de choisir et lancer un cocktail directement sur la machine.

**Objectifs**
- dosage fiable (écart visé de ±5 %)
- proposer uniquement les cocktails réalisables avec les ingrédients chargés
- usage simple : 2 à 3 actions
- mode administrateur protégé par un code PIN
- hygiène et sécurité électrique

**Périmètre**
- Inclus : 4 récipients, 4 pompes, une sortie vers le verre, page web (modes user et admin), recettes préenregistrées, ruban de LED d'état, nettoyage guidé, conseil de service, Wi-Fi client ou point d'accès
- Aussi réalisés : recettes non réalisables affichées avec l'ingrédient manquant, filtre par ingrédient, service en parallèle, messages d'erreur clairs, écran et boutons, statistiques de service (nombre de cocktails servis, sans donnée personnelle), détection du verre, mise à jour des recettes depuis un serveur
- Bonus restant : alerte « presque vide » (US6.1)
- Exclus : édition des recettes par l'utilisateur, choix de la taille du verre, connexion de plusieurs appareils, mode aléatoire

**A (suite). Maquettes et schémas** : voir la section 8.

**B. Valeur ajoutée par rapport aux solutions existantes** : une machine peu chère, pilotée depuis n'importe quel téléphone sans application, avec des recettes modifiables, un dosage calibré et un point d'accès Wi-Fi intégré.

**C. Contraintes**
- Techniques : Pico 2 W (3,3 V sur les GPIO), pompes 12 V, pas de PWM avec les relais (dosage par durée), page web légère sans accès Internet, mémoire limitée
- Financières : budget estimé de 135 à 250 € (prix à vérifier)
- Hygiène : matériaux alimentaires (silicone) pour tout ce qui touche le liquide
- Sécurité : séparation stricte entre liquide et électronique (boîtier étanche, bac de rétention)
- Utilisateurs : usage sur téléphone, sans application à installer

**Livrables** : machine fonctionnelle et démonstration, schémas (architecture, circuit hydraulique, câblage électrique), code sur GitHub, liste du matériel, procédures de calibration et de nettoyage, README et documentation.

## 3. Backlog et gestionnaire de tâches

Backlog : GitHub Project https://github.com/users/Zdf667/projects/2 (les issues du dépôt sont les user stories, avec leurs sous-tâches SW, HW, TEST, DOC).

**Lien des sprints :** [Sprint 1](Sprint-1), [Sprint 2](Sprint-2), [Sprint 3](Sprint-3), [Sprint 4](Sprint-4), [Sprint 5](Sprint-5)

**A. Types d'utilisateurs** : utilisateur (mode user) et administrateur (mode admin), voir la section 1.B.

**B. Epics**

| Epic | Contenu |
|---|---|
| E0 | Cadrage et documentation |
| E1 | Configuration des ingrédients |
| E2 | Catalogue et conseils |
| E3 | Préparation et dosage |
| E4 | Interfaces et modes |
| E5 | Nettoyage et sécurité |
| E6 | Bonus (démo) |

**C. User stories** (le code US*e*.*n* donne l'epic ; l'ordre de priorité et les points sont dans le Project)

| US | Titre | Statut | Assignés |
|---|---|---|---|
| [US0.1](https://github.com/Zdf667/Projet-Integration/issues/8) | Choisir l'architecture et le matériel | terminée | toute l'équipe |
| [US0.2](https://github.com/Zdf667/Projet-Integration/issues/9) | Produire les schémas | terminée | Cyril, Sofiane |
| [US0.3](https://github.com/Zdf667/Projet-Integration/issues/10) | Mettre en place le dépôt et le banc de test | terminée | Daniel, Cyril |
| [US1.1](https://github.com/Zdf667/Projet-Integration/issues/11) | Enregistrer les ingrédients sur la page web | terminée | Thomas |
| [US1.2](https://github.com/Zdf667/Projet-Integration/issues/12) | Changer un ingrédient | terminée | Thomas |
| [US2.1](https://github.com/Zdf667/Projet-Integration/issues/13) | Recettes préenregistrées | terminée | Thomas |
| [US2.2](https://github.com/Zdf667/Projet-Integration/issues/14) | Voir les cocktails réalisables | terminée | Nicolas, Thomas |
| [US2.3](https://github.com/Zdf667/Projet-Integration/issues/15) | Voir la composition avant de lancer | terminée | Sofiane |
| [US2.4](https://github.com/Zdf667/Projet-Integration/issues/16) | Recevoir un conseil de service | terminée | Daniel |
| [US2.5](https://github.com/Zdf667/Projet-Integration/issues/88) | Mettre à jour recettes et ingrédients depuis le serveur | terminée | / |
| [US2.6](https://github.com/Zdf667/Projet-Integration/issues/109) | Voir toutes les recettes, réalisables ou non | terminée | Daniel |
| [US2.7](https://github.com/Zdf667/Projet-Integration/issues/110) | Filtrer les recettes par ingrédient | terminée | Nicolas |
| [US3.1](https://github.com/Zdf667/Projet-Integration/issues/17) | Piloter les 4 pompes | terminée | Daniel |
| [US3.2](https://github.com/Zdf667/Projet-Integration/issues/18) | Calibrer les pompes | terminée | Daniel, Nicolas |
| [US3.3](https://github.com/Zdf667/Projet-Integration/issues/19) | Séquenceur de recette | terminée | Thomas |
| [US3.4](https://github.com/Zdf667/Projet-Integration/issues/20) | Arrêt d'urgence | à faire (Sprint 5) | Nicolas |
| [US3.5](https://github.com/Zdf667/Projet-Integration/issues/100) | Construire l'ébauche de la machine : châssis, boîtier, assemblage | terminée | Cyril |
| [US3.6](https://github.com/Zdf667/Projet-Integration/issues/119) | Servir plus vite : pompes en parallèle | terminée | Thomas |
| [US3.7](https://github.com/Zdf667/Projet-Integration/issues/111) | Finir la machine proprement | à faire (Sprint 5) | toute l'équipe |
| [US4.1](https://github.com/Zdf667/Projet-Integration/issues/21) | Servir un cocktail depuis la page web (mode user) | terminée | Sofiane |
| [US4.2](https://github.com/Zdf667/Projet-Integration/issues/22) | Suivre la préparation : page web et LED d'état | terminée | Nicolas |
| [US4.3](https://github.com/Zdf667/Projet-Integration/issues/23) | Mode admin protégé | terminée | Thomas |
| [US4.4](https://github.com/Zdf667/Projet-Integration/issues/24) | Messages d'erreur clairs | terminée | Daniel |
| [US4.5](https://github.com/Zdf667/Projet-Integration/issues/75) | Servir un cocktail depuis l'écran et les boutons | terminée dans le Project (5 tâches encore « In Progress ») | Sofiane |
| [US4.6](https://github.com/Zdf667/Projet-Integration/issues/81) | Modes réseau : client Wi-Fi ou point d'accès | terminée | Cyril |
| [US5.1](https://github.com/Zdf667/Projet-Integration/issues/25) | Nettoyage guidé (mode admin) | terminée | Nicolas |
| [US5.2](https://github.com/Zdf667/Projet-Integration/issues/26) | Protéger l'électronique des fuites | à faire (Sprint 5) | toute l'équipe |
| [US5.3](https://github.com/Zdf667/Projet-Integration/issues/27) | Matériaux alimentaires | terminée | / |
| [US6.1](https://github.com/Zdf667/Projet-Integration/issues/28) | Alerte récipient presque vide | à faire (Sprint 5) | Thomas |
| [US6.2](https://github.com/Zdf667/Projet-Integration/issues/29) | Détecter la présence du verre | terminée | Nicolas |
| [US6.3](https://github.com/Zdf667/Projet-Integration/issues/94) | Bonus : mise à jour des recettes depuis le serveur | terminée | Cyril |
| [US6.4](https://github.com/Zdf667/Projet-Integration/issues/108) | Statistiques de service (historique) | terminée | Daniel |
| [#112](https://github.com/Zdf667/Projet-Integration/issues/112) | US personnelle (Thomas) : adresse `cocktail.local` | terminée | Thomas |

Les statuts sont ceux du 7 décembre 2026 : le Project fait foi. Le Project contient 130 éléments (US et tâches).
Pour chaque US : valeur pour le client, critères d'acceptation (scénarios), maquettes, analyse technique, sous-tâches et estimation sont dans l'issue et dans le Project. **/** (valeur pour le client à renseigner dans le Project)

## 4. Intégrations

Aspects « intégration » du projet : le logiciel (web, serveur, logique) pilote du matériel (relais, pompes, LED) à travers un réseau Wi-Fi, avec de l'hydraulique et un boîtier mécanique.

| Aspect | Compétences de la formation |
|---|---|
| Électronique (relais, pompes 12 V, alimentation, ruban LED) | électronique, sécurité électrique |
| Programmation embarquée (MicroPython, GPIO, asyncio) | programmation, systèmes embarqués |
| Réseau (Wi-Fi client / point d'accès, DNS, mDNS) | réseaux |
| Web (pages HTML/CSS, serveur HTTP, sessions) | développement web |
| Données (JSON, écriture sûre) | structures de données |
| Tests et automatisation (tests PC, GitHub Actions) | qualité logicielle, DevOps |
| Hydraulique et mécanique (tuyaux, châssis, boîtier) | conception, assemblage |

Cours mobilisés : administration, développement, déontologie et RSE, électronique, électricité, réseau.

Outils : Thonny (envoi du code sur la Pico), GitHub (dépôt, Project, wiki, Actions), GitHub Desktop.

## 5. Sprint Planning

- Sprint 1 : cadrage, commande du matériel, schémas, banc de test. Dates : du 28 septembre au 5 octobre 2026. Voir [Sprint 1](Sprint-1)
- Sprint 2 : du 6 au 15 octobre 2026 : 9 US, 22,5 points (63 h estimées), toutes terminées. Voir [Sprint 2](Sprint-2)
- Sprint 3 : du 20 octobre au 9 novembre 2026 : 10 US, 54 points (101 h estimées), plus l'US personnelle #112 (8 points), soit 62 points. Pompes, séquenceur, page de service, suivi et LED, mode admin, nettoyage, réseau, ébauche de la machine. Toutes terminées (test complet de la machine à finir). Voir [Sprint 3](Sprint-3)
- Sprint 4 : du 10 au 24 novembre 2026. 8 US, 36 points : écran et boutons, messages d'erreur, détection du verre, mise à jour depuis le serveur, statistiques, service en parallèle, recettes non réalisables, filtre par ingrédient. Voir [Sprint 4](Sprint-4)
- Sprint 5 : du 24 novembre au 8 décembre 2026. Prévu dans le Project : arrêt d'urgence, protection contre les fuites, alerte « presque vide », finition de la machine (30 points). Voir [Sprint 5](Sprint-5)
- Démo : tests de bout en bout, bonus, préparation de la présentation

## 6. Technologies

### Liste de nos choix et justifications

#### 6.1 Unités de traitement
- **Raspberry Pi Pico 2 W** : Wi-Fi intégré (client ou point d'accès), assez de puissance pour un serveur web minimal et le pilotage des pompes
- **MicroPython** (serveur en `asyncio`, sans framework) : plus simple à écrire et à tester que du C/C++
- Données en fichiers **JSON** (écriture sûre : fichier temporaire puis renommage). Pas de base SQL sur la Pico.

| Langage / format | Rôle |
|---|---|
| MicroPython | logique de la machine, serveur web, pilotage des GPIO |
| HTML / CSS | pages utilisateur et administrateur |
| JSON | `recettes.json`, `config.json` (récipients), `wifi.json` (Wi-Fi), `admin.json` (PIN) |

**Alternatives envisageables** (comparaison qualitative, sources dans la dernière ligne)

| Critère | Pico 2 W | ESP32 | Arduino Uno | Raspberry Pi (Linux) |
|---|---|---|---|---|
| Wi-Fi intégré | oui | oui | non | oui |
| MicroPython | oui | oui | non | Python complet |
| Prix | faible | faible | faible | plus élevé |
| Complexité | faible | moyenne | faible | plus élevée |
| Source | [docs Raspberry Pi](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html) | [datasheet Espressif](https://www.espressif.com/en/products/socs/esp32) | [docs Arduino](https://docs.arduino.cc/hardware/uno-rev3/) | [docs Raspberry Pi](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html) |

#### 6.2 Capteurs
- Cellule de charge et module HX711 (convertisseur 24 bits, DT sur GP6, SCK sur GP7, alimenté en 3,3 V) pour détecter le verre (US6.2) : le poids est lu toutes les 0,3 s, un verre est présent à partir de 20 g, la préparation ne démarre pas sans verre. Tare et facteur de calibration sont enregistrés dans `data/verre.json` et se règlent dans la page `/admin/verre`.
- Pesée des bouteilles envisagée pour l'alerte « presque vide » (US6.1, sprint 5) : 6 modules HX711 sont déjà achetés.
- Boutons poussoirs : voir 6.4

#### 6.3 Actionneurs
- 4 pompes péristaltiques 12 V (environ 250 à 300 mA chacune), une par récipient, tuyau silicone alimentaire
- Module 4 relais à optocoupleurs : marche / arrêt uniquement, **pas de PWM**. Le dosage se fait par la durée de marche (volume = débit × temps, calibration en ml/s). Les relais de notre module sont **actifs à l'état bas**.
- Ruban de 18 LED adressables (WS2812, 5 V, un fil de données) et écran couleur ST7789 (SPI)

Ruban de LED d'état : prête = vert doux, préparation = barre orange qui se remplit avec l'avancement, verre prêt = flashs verts, erreur = rouge clignotant, nettoyage = train violet qui tourne.

**Alternatives** : MOSFET avec PWM (réglage de vitesse, abandonné pour la simplicité et la sécurité), pompes à engrenages, électrovannes. Comparatif détaillé non réalisé : choix fait pour la simplicité (relais) et la sécurité.

#### 6.4 Composants électroniques et câblage

<img width="500" alt="Schéma électrique version relais" src="https://github.com/user-attachments/assets/d680c5f3-8649-409a-b161-35326720851c" />

| Composant | Détail |
|---|---|
| Alimentation | 12 V CC, 2 à 3 A, fusible |
| Convertisseur | 12 V → 5 V (2 A mini), alimente la Pico (VSYS), les relais et le ruban |
| Module relais | 4 relais 5 V à optocoupleurs, commandables en 3,3 V |
| Diodes | 1N4007 en parallèle de chaque pompe (trait côté +12 V) |
| Écran | ST7789 en SPI (SPI0) |
| Boutons | 6 boutons poussoirs vers GND (résistance interne PULL_UP) : haut, bas, ok, retour, info, stop |
| Capteur de verre | cellule de charge et module HX711 (alimenté en 3,3 V) |
| Ruban de LED | 18 LED WS2812 (5 V), résistance 330 Ω sur le fil de données, condensateur 1000 µF recommandé |

| GPIO | Usage |
|---|---|
| GP2, GP3, GP4, GP5 | boutons bas, ok, retour, info |
| GP6 / GP7 | HX711 : DT / SCK |
| GP9 | bouton haut |
| GP10 à GP13 | relais 1 à 4 (pompes des récipients 1 à 4) |
| GP14 | bouton stop |
| GP15 | ruban de LED (fil de données) |
| GP16 à GP21 | écran ST7789 : DC, CS, SCK, MOSI, RST, BL |
| GP23, GP24, GP25, GP29 | réservés à la puce Wi-Fi : **ne pas utiliser** |

Aucune broche n'est utilisée deux fois (vérifié dans le code ; `boutons.py` refuse une broche déjà prise par les relais, le ruban ou le HX711). Broches libres : GP0, GP1, GP8, GP22, GP26 à GP28.

Schéma avec le brochage réel de la Pico : voir la section 8.

Points d'attention : contact câblé en COM + NO (pompe arrêtée si la Pico plante), relais actifs à l'état bas, toutes les masses reliées ensemble, jamais de 12 V ni de 5 V sur un GPIO.

## 7. Méthodologie

**A. Bonnes pratiques et outils**
- Méthode Agile en sprints, tableau Kanban dans le GitHub Project
- Epics, user stories découpées en tâches (SW, HW, TEST, DOC), critères d'acceptation pour chaque US
- Outils de communication : Discord et git (GitHub)
- Consignes de sécurité et gestion du matériel : voir la section 10 
- Rôles dans l'équipe (Scrum master, Product Owner, …) : Discord et git ; le responsable de chaque réunion tourne à chaque sprint (voir les pages de sprint).

**B. Organisation du code**
- Un module par fonction, regroupés par user story : `pompes`, `sequenceur`, `led`, `reseau`, `admin`, etc. Les pages web (`pages_*.py`) et les routes (`routes_*.py`) sont séparées par fonctionnalité, et `serveur.py` les assemble.
- Un seul fichier de réglages : `config.py` (broches, débits, délais, noms)
- Linter : aucun pour l'instant ; le code est relu par les autres membres et vérifié par les tests.

**C. Utilisation de git**
- Dépôt unique `Zdf667/Projet-Integration` ; chaque membre pousse les fichiers de ses user stories ; les messages de commit citent l'US ou l'issue (`#112 …`)
- Branches et pull requests : push direct sur `main`, chacun sur ses propres fichiers ; pas de pull request pour l'instant.

**D. Échanges dans le groupe** : une réunion par sprint en cours, un point rapide à chaque rencontre, le reste sur Discord.

## 8. Architecture et schémas

**Flux général** : téléphone → Wi-Fi → Pico 2 W → relais → pompes → tuyaux vers le verre.

**Schéma d'architecture**

![Schéma d'architecture](images/schema_architecture.png)

**Schéma hydraulique** (4 pompes, 4 boissons, un verre)

![Schéma hydraulique](images/schema_hydraulique.png)

**Schéma de câblage actuel** (brochage réel de la Pico 2 W : relais, pompes, ruban LED, écran, boutons, capteur de verre) :

![Schéma de câblage actuel](images/schema_cablage_actuel.svg)

**Ancien schéma de câblage** (relais, pompes, ruban LED, sprint 3) : [version PDF](images/schema_cablage.pdf)

![Schéma de câblage](images/schema_cablage.png)

**Maquettes de l'application**

| Mode utilisateur | Mode administrateur |
|---|---|
| ![Mode utilisateur](images/mode_USER.png) | ![Mode administrateur](images/mode_ADMIN.png) |

**Schéma électronique :**

<img width="918" height="1126" alt="Image schéma électronique" src="https://github.com/user-attachments/assets/d680c5f3-8649-409a-b161-35326720851c" />

**B. Structure de l'application**

| Module (`pico/app/`) | Rôle |
|---|---|
| `config` | tous les réglages |
| `storage`, `ingredients`, `recettes`, `catalogue` | fichiers JSON, récipients, recettes, cocktails réalisables |
| `pompes` | marche / arrêt des 4 relais (jamais plus de `DUREE_MAX_S`) |
| `sequenceur` | une préparation à la fois, arrêt des pompes garanti en fin ou en erreur |
| `nettoyage`, `conseil` | rinçage des 4 lignes, conseil de service |
| `led`, `horloge` | effets du ruban LED, temps |
| `erreurs` | catalogue des messages d'erreur (US4.4) |
| `historique` | nombre de cocktails servis (US6.4) |
| `verre` | lecture du HX711, tare, calibration, présence du verre (US6.2) |
| `st7789`, `boutons`, `interface_machine` | écran, 6 boutons et menu de la machine (US4.5) |
| `admin` | PIN, session, blocage |
| `reseau`, `dns` | Wi-Fi multi-réseaux, point d'accès, noms d'adresse |
| `serveur`, `http_outils`, `pages*`, `routes*` | serveur HTTP et pages |

**États de la machine** : prête (`attente`), préparation en cours (`en_cours`), verre prêt (`termine`), erreur (`erreur`), nettoyage.

**Pages et routes**

| Adresse | Mode | Contenu |
|---|---|---|
| `/` (`/?ingredient=…`) | user | récipients, cocktails réalisables et non réalisables, filtre par ingrédient |
| `/cocktail`, `/servir` | user | composition et lancement d'une préparation |
| `/suivi`, `/status`, `/arreter`, `/acquitter` | user | avancement, état en JSON, arrêt, verre pris |
| `/connexion`, `/deconnexion` | public | entrée et sortie du mode admin |
| `/admin`, `/ingredients`, `/admin/pin` | admin | ingrédients des récipients, changement de PIN |
| `/admin/nettoyage` | admin | nettoyage guidé |
| `/admin/wifi`, `/admin/wifi/oublier` | admin | scan, ajout et oubli de réseaux Wi-Fi |
| `/admin/stats`, `/admin/stats/reset` | admin | statistiques de service et remise à zéro |
| `/admin/verre`, `/admin/verre/tare`, `/admin/verre/calibrer` | admin | capteur de verre : poids mesuré, tare, calibration |
| `/api/ingredients`, `/api/recettes` | user | données JSON |

**C. Base de données** : pas de base SQL. Les données sont des fichiers JSON dans `data/`, écrits de façon sûre (fichier temporaire puis renommage).

**D. API** : API HTTP interne, en JSON : `/api/ingredients`, `/api/recettes` et `/status`. Pas de documentation externe : les routes sont décrites dans la section 8.

**E. Fonctionnements intéressants**
- Dosage par durée : `durée = volume ÷ débit` de la pompe (débits mesurés), avec une durée maximale de sécurité
- Réseau : la machine essaie les Wi-Fi enregistrés (le plus fort d'abord), sinon crée son point d'accès `Cocktail-Machine` (192.168.4.1). `cocktail.local` en mode client (mDNS), et un mini serveur DNS qui répond à tous les noms en mode point d'accès
- Sécurité du PIN : sel aléatoire + SHA-256 répété 1000 fois, jamais en clair

**F. Configuration**

| Fichier | Rôle | Créé par |
|---|---|---|
| `app/config.py` | réglages | dans le git |
| `data/recettes.json` | recettes | dans le git |
| `data/config.json` | ingrédient de chaque récipient | la machine |
| `data/admin.json` | sel et empreinte du PIN | la machine |
| `data/wifi.json` | réseaux Wi-Fi et mots de passe | la machine (**dans le `.gitignore`**) |
| `data/historique.json` | nombre de cocktails servis | la machine |
| `data/verre.json` | tare et facteur de calibration du capteur de verre | la machine |

**Format de `recettes.json`**

```json
{ "version": 3,
  "ingredients": ["Vodka", "Jus d'orange"],
  "recettes": [ { "nom": "Screwdriver",
                  "ingredients": [ {"ingredient": "Vodka", "ml": 50}, {"ingredient": "Jus d'orange", "ml": 150} ],
                  "conseil": ["Glaçons", "Tranche d'orange"] } ] }
```

**Format de `historique.json`** : seulement des compteurs, aucune date ni donnée personnelle ; les proportions et la consommation en ml sont recalculées à l'affichage à partir des recettes.

```json
{ "version": 1, "services": 12, "cocktails": { "Screwdriver": 7, "Cuba libre": 5 } }
```

**Arborescence**

```
Projet-Integration/
├── pico/
│   ├── main.py            démarrage automatique de la Pico
│   ├── app/               code MicroPython (un module par fonction, voir ci-dessus)
│   ├── web/               style.css, logo.png, favicon.png
│   ├── data/              recettes.json (+ config.json, admin.json, wifi.json créés par la machine)
│   ├── tests/             tests sur PC
│   └── test_materiel.py   test du matériel pompe par pompe (menu)
├── .github/workflows/     tests automatiques (GitHub Actions)
├── IMG/                   photos
└── README.md
```

**G. Autres documents utiles** : README du dépôt, schémas de câblage (`images/`), procédure de calibration (section 9) et pages de sprint du wiki.

## 9. Testing

**A. Tests unitaires** : `python3 tests/test_sur_pc.py` (dans `pico/`) : 151 vérifications sur PC avec faux matériel : pompes et durées, séquenceur (dont service en parallèle), administration (PIN, blocage), réseaux Wi-Fi, LED, DNS, conseils, pages, recettes non réalisables et filtre, messages d'erreur, détection du verre, statistiques. Code coverage : non mesuré (aucun outil de couverture dans GitHub Actions).

**B. Tests d'intégration** : le même script lance le serveur web de la machine avec de faux relais et teste les routes de bout en bout (connexion, lancement d'une préparation, arrêt, nettoyage).

**C. Tests end-to-end** : sur la vraie Pico depuis un téléphone (connexion, choix d'un cocktail, préparation à l'eau). Réalisés à chaque démo de sprint ; résultats : fonctionnement correct, défauts corrigés au sprint suivant. GitHub Actions ne lance que les tests sur PC.

**D. Tests physiques**
- `test_materiel.py` : menu pour tester chaque pompe, la LED, etc. une par une
- Test à l'eau avant les vrais ingrédients
- Capteur de verre : script de test du HX711 seul (valeur brute, tare, calibration avec un poids connu), puis réglage dans `/admin/verre`
- Calibration des pompes (ci-dessous)

**E. Bilan** : tests sur PC à chaque push via GitHub Actions : les dernières exécutions sont toutes réussies. Tests physiques à chaque sprint. L'équipe les juge suffisants ; reste à mesurer la couverture.

Les tests sur PC se lancent aussi automatiquement à chaque push (voir la section 12).

### Procédure de test et calibration des pompes

Pour vérifier et calibrer le débit de chaque pompe, la méthode empirique suivante a été appliquée :

1. **Préparation du matériel :**
   - Une bouteille étalon de **330 ml** remplie d'eau.
   - Une gourde de récupération.
   - Un raccordement des deux récipients via deux tuyaux reliés à la pompe testée.

2. **Protocole de mesure :**
   - Lancement de la pompe pour vider entièrement la bouteille de 330 ml dans la gourde.
   - Chronométrage précis du temps nécessaire pour transférer l'intégralité du volume.
   - Calcul du débit moyen (en ml/min et ml/s) à partir des résultats obtenus.

3. **Test du débit moyen des pompes :**
   - Pompe 1 : 133,75 ml/min (2,23 ml/s)
   - Pompe 2 : 139,41 ml/min (2,32 ml/s)
   - Pompe 3 : 137,20 ml/min (2,29 ml/s)
   - Pompe 4 : 141,03 ml/min (2,35 ml/s)

## 10. Sécurité

Analyse : la machine n'est accessible que sur le réseau local ou son propre point d'accès ; les actions d'administration demandent un PIN (haché, blocage après plusieurs essais) ; aucune donnée personnelle ; pas d'outil d'analyse automatique utilisé. Flux : téléphone → Wi-Fi → serveur de la Pico → relais.

**Mesures en place**
- Mode administrateur protégé par un code PIN de 4 à 8 chiffres : sel aléatoire et empreinte SHA-256 (jamais en clair), PIN par défaut à changer
- Session administrateur : jeton aléatoire dans un cookie, fin après 5 minutes sans action, un seul administrateur à la fois
- 5 erreurs de PIN : blocage de 30 secondes
- `wifi.json` contient des mots de passe en clair sur la Pico : il est dans le `.gitignore`
- Pompes toujours arrêtées en fin de préparation ou en erreur, durée maximale de pompage
- Pas de préparation sans verre détecté (si la détection est active) ; erreurs affichées avec un message clair
- Pas de 12 V ni de 5 V sur un GPIO de la Pico
- Fusible sur l'alimentation, diode de roue libre sur chaque pompe
- Arrêt d'urgence matériel : prévu (US3.4, sprint 5) ; en attendant, bouton STOP et arrêt depuis la page web
- Hygiène : silicone alimentaire, nettoyage régulier, boîtier étanche et bac de rétention

**Risques**

| Risque | Parade |
|---|---|
| Débit trop faible ou irrégulier | pompes d'au moins 100 ml/min, calibration |
| Module relais incompatible 3,3 V | vérifier la fiche technique et tester avant de brancher les pompes |
| Fuite sur l'électronique | zones séparées, boîtier étanche, bac, test à l'eau |
| Bulles d'air | amorçage, tuyaux courts et de même longueur |
| Plantage avec pompes allumées | contact COM + NO, durée maximale de pompage dans le code |
| Accès non autorisé au mode admin | PIN avec hash, blocage après 5 erreurs, session de 5 minutes |
| Wi-Fi indisponible en démo | réseau créé par la Pico (point d'accès) |
| Retard de livraison | commande rapide, pièces de rechange |

Limite connue : un PIN court reste devinable par essais si quelqu'un lit `admin.json` (accès physique à la Pico).

## 11. Hébergement / Déploiement

- L'application tourne **sur la Pico 2 W** : `main.py` et les dossiers `app`, `web`, `data` à la racine de la Pico
- Sans réseau enregistré (ou si aucun n'est joignable), la Pico crée le réseau **Cocktail-Machine** (mot de passe dans `config.py`, adresse http://cocktail.box/)
- Déploiement : copie des fichiers sur la Pico avec Thonny (pas de déploiement automatique)
- Code versionné sur GitHub

## 12. Devops CI CD Outils

- GitHub (dépôt, Project, wiki), GitHub Desktop, Thonny pour envoyer le code sur la Pico
- **Pipeline** : GitHub Actions, workflow « Tests » (`.github/workflows/main.yml`) : à chaque push ou pull request touchant `pico/`, il lance `tests/test_sur_pc.py` sur un serveur Linux (onglet Actions du dépôt)
- Pull requests : aucune pour l'instant (push direct sur `main`)
- Site vitrine : workflow `deploy-vitrine.yml` qui le publie sur GitHub Pages à chaque mise à jour
- Pas de déploiement automatique sur la Pico : le code est copié à la main
- Gestion du projet : GitHub Project (Kanban, estimations, assignations)

## 13. RGPD

- Aucune donnée personnelle collectée : pas de compte utilisateur. Les statistiques de service ne comptent que les cocktails servis (pas de date, pas d'identité), remise à zéro possible en mode admin
- Données stockées sur la machine : recettes, ingrédients, réseaux Wi-Fi (mots de passe), empreinte du PIN, compteurs de cocktails servis, réglage du capteur de verre
- Le mot de passe Wi-Fi n'est pas envoyé hors de la machine et n'est pas versionné
- Réflexion juridique (cours de droit) : pas de compte ni de donnée personnelle, donc RGPD peu concerné ; le Wi-Fi de la machine est protégé par mot de passe.

## 14. RSE

Matériel réutilisable et peu coûteux ; boîtier et tuyaux réutilisables ; consommation faible (Pico) ; pompes calibrées pour éviter le gaspillage d'ingrédients ; service refusé sans verre. Alcool : machine destinée à un usage responsable, avec un arrêt à tout moment.

## 15. À mettre en avant

À mettre en avant :
- le dosage fiable par calibration des débits
- le point d'accès automatique avec Wi-Fi multi-réseaux
- le serveur web écrit pour un microcontrôleur
- les tests automatiques sur PC et sur GitHub

## 16. Manuel d'installation

1. Installer MicroPython sur la Pico 2 W (fichier `.uf2` de micropython.org, en maintenant BOOTSEL)
2. Envoyer `main.py` et les dossiers `app`, `web`, `data` à la racine de la Pico (Thonny > Affichage > Fichiers > Téléverser vers `/`)
3. Câbler la machine selon le schéma en 6.4 et en 8
4. Redémarrer la Pico : la console affiche l'adresse à ouvrir (`http://192.168.x.x/` ou `http://cocktail.local/`)
5. Se connecter au Wi-Fi **Cocktail-Machine** puis ouvrir `http://cocktail.box/` (les réseaux de la maison s'ajoutent ensuite depuis la page `/admin/wifi`)
6. Changer le PIN par défaut dans le mode administrateur
7. Capteur de verre (si branché) : mettre `VERRE_ACTIF = True` dans `config.py`, puis dans `/admin/verre`, plateau vide : « Tarer », puis poser un poids connu et « Calibrer »

## 17. Ressources

- [MicroPython](https://docs.micropython.org/)
- [Documentation Raspberry Pi Pico](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)
- [Thonny](https://thonny.org/)
- [GitHub Actions](https://docs.github.com/actions)

**Contenu généré avec une IA générative** (Claude, Anthropic) : Le wiki avant d'etre complété par nos soins, aide a la conception de code MicroPython (pages web, tests sur PC, script `test_materiel.py`, hash du PIN), les ébauches de schémas (câblage, relais) les PPT de présentation. Le détail par membre : **/**

## 18. Résumés personnels

Questionnaire en ligne

## 19. US personnelles et vidéos

| Étudiant | US personnelle | Backlog | Vidéo |
|---|---|---|---|
| Thomas Charlier | `cocktail.local` : la machine a un nom d'adresse (DNS en point d'accès, mDNS en mode client) | [#112](https://github.com/Zdf667/Projet-Integration/issues/112) | [Vidéo](https://www.youtube.com/watch?v=D78SGXW4Iw4) |
| Daniel Gokalp | pilotage des 4 pompes cablés aux relais   | [#17](https://github.com/Zdf667/Projet-Integration/issues/17) | [Vidéo](https://youtu.be/qzkqPr1OljI) |
| Cyril Schweicher | La machine peut se connecter à un wifi local | [#81](https://github.com/Zdf667/Projet-Integration/issues/81) | [Vidéo](https://www.youtube.com/watch?v=zO74_STIf00) |
| Sofiane Amqrane | écran ST7789 et 6 boutons (liste, détail, lancement, STOP, info réseau) | [#75](https://github.com/Zdf667/Projet-Integration/issues/75) | [Vidéo](https://youtu.be/o_bwkOW52kQ) |
| Nicolas Haulet | mode de nettoyage administrateur | [#25](https://github.com/Zdf667/Projet-Integration/issues/25)| [Vidéo](https://www.youtube.com/watch?v=O585H-1aDUQ) |

Pour chaque US : démo, description dans le backlog, tâches, commits, explication technique, tests (voir le plan de la vidéo).

## 20. Vidéo et screenshots du projet

### Vidéos

- Vidéo commune de 2 à 3 minutes (Teams) : **/**
- Vidéo promotionnelle : [voir la vidéo](https://drive.google.com/file/d/1Hp0yOAe3ZFsNZcQJiDr2UQYIby-U0WrZ/view?usp=sharing)

*Remarque : la vidéo promotionnelle peut être inaccessible pour cause de droits d'auteur.*

### Screenshots et photos du projet

<<<<<<< HEAD
**Interface de la machine**

| Mode utilisateur | Mode administrateur |
|:---:|:---:|
| ![Mode utilisateur](images/mode_USER.png) | ![Mode administrateur](images/mode_ADMIN.png) |
| Choix du cocktail | Gestion de la machine |

**Photos des tests de pompes**

| Montage 1 | Montage 2 | Montage 3 |
|:---:|:---:|:---:|
| ![Test pompes 1](images/photo_test_pompes_1.jpg) | ![Test pompes 2](images/photo_test_pompes_2.jpg) | ![Test pompes 3](images/photo_test_pompes_3.jpg) |

**Schémas**

| Hydraulique | Électronique |
|:---:|:---:|
| ![Schéma hydraulique](images/schema_hydraulique.png) | ![Schéma électronique](images/schema_electronique.png) |

![Schéma d'architecture logicielle](images/schema_architecture.png)

*Architecture logicielle de la machine.*

### Site de vente et Lighthouse

- Lien vers le site de vente : [ici](https://zdf667.github.io/Projet-Integration/)
- Notre page sur Google Lighthouse : **/**
=======
Lien vers le site de vente : [ici](https://zdf667.github.io/Projet-Integration/)

Notre page sur google lighthouse : 

<img width="823" height="800" alt="image" src="https://github.com/user-attachments/assets/1b967711-0b87-4a20-bd8d-d2592f8dac2e" />

>>>>>>> 16ac07f0cb53d60026bb612ab5615dea32937b11
