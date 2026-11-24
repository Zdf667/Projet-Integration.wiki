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

**A. Description du client** : **/** (qui, besoin exprimé)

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

**A. Description.** Machine qui prépare des cocktails à partir de 4 liquides placés dans 4 récipients. Une page web, accessible en Wi-Fi depuis un téléphone, permet d'enregistrer les ingrédients, de choisir un cocktail réalisable, de le lancer et de suivre la préparation. Un ruban de LED indique l'état de la machine. Le dosage se fait par la durée de marche des pompes. À terme, un écran OLED et des boutons sont prévus sur la machine.

**Objectifs**
- dosage fiable (écart visé de ±5 %)
- proposer uniquement les cocktails réalisables avec les ingrédients chargés
- usage simple : 2 à 3 actions
- mode administrateur protégé par un code PIN
- hygiène et sécurité électrique

**Périmètre**
- Inclus : 4 récipients, 4 pompes, une sortie vers le verre, page web (modes user et admin), recettes préenregistrées, ruban de LED d'état, nettoyage guidé, conseil de service, Wi-Fi client ou point d'accès
- Bonus : alerte « presque vide », détection du verre, mise à jour des recettes depuis un serveur
- Exclus : édition des recettes par l'utilisateur, choix de la taille du verre, connexion de plusieurs appareils, statistiques, historique, mode aléatoire

**A (suite). Maquettes et schémas** : voir la section 8.

**B. Valeur ajoutée par rapport aux solutions existantes** : **/**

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
| [US3.1](https://github.com/Zdf667/Projet-Integration/issues/17) | Piloter les 4 pompes | terminée | Daniel |
| [US3.2](https://github.com/Zdf667/Projet-Integration/issues/18) | Calibrer les pompes | terminée | Daniel, Nicolas |
| [US3.3](https://github.com/Zdf667/Projet-Integration/issues/19) | Séquenceur de recette | terminée | Thomas |
| [US3.4](https://github.com/Zdf667/Projet-Integration/issues/20) | Arrêt d'urgence | à faire | / |
| [US3.5](https://github.com/Zdf667/Projet-Integration/issues/100) | Construire l'ébauche de la machine : châssis, boîtier, assemblage | terminée (test complet US3.5F à finir) | Cyril |
| [US4.1](https://github.com/Zdf667/Projet-Integration/issues/21) | Servir un cocktail depuis la page web (mode user) | terminée | Sofiane |
| [US4.2](https://github.com/Zdf667/Projet-Integration/issues/22) | Suivre la préparation : page web et LED d'état | terminée | Nicolas |
| [US4.3](https://github.com/Zdf667/Projet-Integration/issues/23) | Mode admin protégé | terminée | Thomas |
| [US4.4](https://github.com/Zdf667/Projet-Integration/issues/24) | Messages d'erreur clairs | à faire | / |
| [US4.5](https://github.com/Zdf667/Projet-Integration/issues/75) | Servir un cocktail depuis l'écran et les boutons | à faire | Sofiane |
| [US4.6](https://github.com/Zdf667/Projet-Integration/issues/81) | Modes réseau : client Wi-Fi ou point d'accès | terminée | Cyril |
| [US5.1](https://github.com/Zdf667/Projet-Integration/issues/25) | Nettoyage guidé (mode admin) | terminée | Nicolas |
| [US5.2](https://github.com/Zdf667/Projet-Integration/issues/26) | Protéger l'électronique des fuites | à faire | / |
| [US5.3](https://github.com/Zdf667/Projet-Integration/issues/27) | Matériaux alimentaires | terminée | / |
| [US6.1](https://github.com/Zdf667/Projet-Integration/issues/28) | Alerte récipient presque vide | à faire | / |
| [US6.2](https://github.com/Zdf667/Projet-Integration/issues/29) | Détecter la présence du verre | à faire | / |
| [US6.3](https://github.com/Zdf667/Projet-Integration/issues/94) | Bonus : mise à jour des recettes depuis le serveur | à faire | / |
| [#112](https://github.com/Zdf667/Projet-Integration/issues/112) | US personnelle (Thomas) : adresse `cocktail.local` | terminée | Thomas |

Les statuts sont ceux du jour de la rédaction : le Project fait foi.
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

**/** (à valider par l'équipe avec les intitulés exacts des cours)

Outils : Thonny (envoi du code sur la Pico), GitHub (dépôt, Project, wiki, Actions), GitHub Desktop.

## 5. Sprint Planning

- Sprint 1 : cadrage, commande du matériel, schémas, banc de test. Dates : du 28 septembre au 5 octobre 2026. Voir [Sprint 1](Sprint-1)
- Sprint 2 : du 6 au 15 octobre 2026 : 9 US, 22,5 points (63 h estimées), toutes terminées. Voir [Sprint 2](Sprint-2)
- Sprint 3 : du 20 octobre au 9 novembre 2026 : 10 US, 54 points (101 h estimées), plus l'US personnelle #112 (8 points), soit 62 points. Pompes, séquenceur, page de service, suivi et LED, mode admin, nettoyage, réseau, ébauche de la machine. Toutes terminées (test complet de la machine à finir). Voir [Sprint 3](Sprint-3)
- Sprint 4 : **/**. Voir [Sprint 4](Sprint-4)
- Sprint 5 : **/**. Voir [Sprint 5](Sprint-5)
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

**Alternatives envisageables** (sources et valeurs à compléter : **/**)

| Critère | Pico 2 W | ESP32 | Arduino Uno | Raspberry Pi (Linux) |
|---|---|---|---|---|
| Wi-Fi intégré | oui | oui | non | oui |
| MicroPython | oui | oui | non | Python complet |
| Prix | faible | faible | faible | plus élevé |
| Complexité | faible | moyenne | faible | plus élevée |
| Source | [docs Raspberry Pi](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html) | **/** | **/** | **/** |

#### 6.2 Capteurs
- Aucun capteur pour l'instant
- Bonus : cellule de charge avec module HX711 pour détecter le verre
- Boutons poussoirs : voir 6.4

#### 6.3 Actionneurs
- 4 pompes péristaltiques 12 V (environ 250 à 300 mA chacune), une par récipient, tuyau silicone alimentaire
- Module 4 relais à optocoupleurs : marche / arrêt uniquement, **pas de PWM**. Le dosage se fait par la durée de marche (volume = débit × temps, calibration en ml/s). Les relais de notre module sont **actifs à l'état bas**.
- Ruban de 26 LED adressables (WS2812, 5 V, un fil de données) et écran OLED I²C (plus tard)

Ruban de LED d'état : prête = vert doux, préparation = barre orange qui se remplit avec l'avancement, verre prêt = flashs verts, erreur = rouge clignotant, nettoyage = train violet qui tourne.

**Alternatives** : MOSFET avec PWM (réglage de vitesse, abandonné pour la simplicité et la sécurité), pompes à engrenages, électrovannes. **/** (comparatif et sources)

#### 6.4 Composants électroniques et câblage

<img width="500" alt="Schéma électrique version relais" src="https://github.com/user-attachments/assets/d680c5f3-8649-409a-b161-35326720851c" />

| Composant | Détail |
|---|---|
| Alimentation | 12 V CC, 2 à 3 A, fusible |
| Convertisseur | 12 V → 5 V (2 A mini), alimente la Pico (VSYS), les relais et le ruban |
| Module relais | 4 relais 5 V à optocoupleurs, commandables en 3,3 V |
| Diodes | 1N4007 en parallèle de chaque pompe (trait côté +12 V) |
| Écran | OLED I²C (plus tard) |
| Boutons | 4 boutons vers GND (résistance interne PULL_UP) (plus tard) |
| Ruban de LED | 26 LED WS2812 (5 V), résistance 330 Ω sur le fil de données, condensateur 1000 µF recommandé |

| GPIO | Usage |
|---|---|
| GP2 à GP5 | relais 1 à 4 (pompes des récipients 1 à 4) |
| GP8 / GP9 | OLED : SDA / SCL |
| GP10 à GP13 | boutons 1 à 4 |
| GP15 | ruban de LED (fil de données) |
| GP23, GP24, GP25, GP29 | réservés à la puce Wi-Fi : **ne pas utiliser** |

Points d'attention : contact câblé en COM + NO (pompe arrêtée si la Pico plante), relais actifs à l'état bas, toutes les masses reliées ensemble, jamais de 12 V ni de 5 V sur un GPIO.

## 7. Méthodologie

**A. Bonnes pratiques et outils**
- Méthode Agile en sprints, tableau Kanban dans le GitHub Project
- Epics, user stories découpées en tâches (SW, HW, TEST, DOC), critères d'acceptation pour chaque US
- Outils de communication : **/**
- Consignes de sécurité et gestion du matériel : voir la section 10 ; **/** (qui garde le matériel)
- Rôles dans l'équipe (Scrum master, Product Owner, …) : **/**

**B. Organisation du code**
- Un module par fonction, regroupés par user story : `pompes`, `sequenceur`, `led`, `reseau`, `admin`, etc. Les pages web (`pages_*.py`) et les routes (`routes_*.py`) sont séparées par fonctionnalité, et `serveur.py` les assemble.
- Un seul fichier de réglages : `config.py` (broches, débits, délais, noms)
- Linter : **/** (aucun pour l'instant)

**C. Utilisation de git**
- Dépôt unique `Zdf667/Projet-Integration` ; chaque membre pousse les fichiers de ses user stories ; les messages de commit citent l'US ou l'issue (`#112 …`)
- Branches et pull requests : **/**

**D. Échanges dans le groupe** : rythme des réunions et des discussions : **/**

## 8. Architecture et schémas

**Flux général** : téléphone → Wi-Fi → Pico 2 W → relais → pompes → tuyaux vers le verre.

**Schéma d'architecture**

![Schéma d'architecture](images/schema_architecture.png)

**Schéma hydraulique** (4 pompes, 4 boissons, un verre)

![Schéma hydraulique](images/schema_hydraulique.png)

**Schéma de câblage** (relais, pompes, ruban LED, Pico 2 W) : [version PDF](images/schema_cablage.pdf)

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
| `admin` | PIN, session, blocage |
| `reseau`, `dns` | Wi-Fi multi-réseaux, point d'accès, noms d'adresse |
| `serveur`, `http_outils`, `pages*`, `routes*` | serveur HTTP et pages |

**États de la machine** : prête (`attente`), préparation en cours (`en_cours`), verre prêt (`termine`), erreur (`erreur`), nettoyage.

**Pages et routes**

| Adresse | Mode | Contenu |
|---|---|---|
| `/` | user | récipients et cocktails réalisables |
| `/cocktail`, `/servir` | user | composition et lancement d'une préparation |
| `/suivi`, `/status`, `/arreter`, `/acquitter` | user | avancement, état en JSON, arrêt, verre pris |
| `/connexion`, `/deconnexion` | public | entrée et sortie du mode admin |
| `/admin`, `/ingredients`, `/admin/pin` | admin | ingrédients des récipients, changement de PIN |
| `/admin/nettoyage` | admin | nettoyage guidé |
| `/admin/wifi`, `/admin/wifi/oublier` | admin | scan, ajout et oubli de réseaux Wi-Fi |
| `/api/ingredients`, `/api/recettes` | user | données JSON |

**C. Base de données** : pas de base SQL. Les données sont des fichiers JSON dans `data/`, écrits de façon sûre (fichier temporaire puis renommage).

**D. API** : API HTTP interne, en JSON : `/api/ingredients`, `/api/recettes` et `/status`. Pas de documentation externe : **/**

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

**Format de `recettes.json`**

```json
{ "version": 3,
  "ingredients": ["Vodka", "Jus d'orange"],
  "recettes": [ { "nom": "Screwdriver",
                  "ingredients": [ {"ingredient": "Vodka", "ml": 50}, {"ingredient": "Jus d'orange", "ml": 150} ],
                  "conseil": ["Glaçons", "Tranche d'orange"] } ] }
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

**G. Autres documents utiles** : **/**

## 9. Testing

**A. Tests unitaires** : `python3 tests/test_sur_pc.py` (dans `pico/`) : 94 vérifications sur PC avec faux matériel : pompes et durées, séquenceur, administration (PIN, blocage), réseaux Wi-Fi, LED, DNS, conseils, pages. Code coverage : **/**

**B. Tests d'intégration** : le même script lance le serveur web de la machine avec de faux relais et teste les routes de bout en bout (connexion, lancement d'une préparation, arrêt, nettoyage).

**C. Tests end-to-end** : sur la vraie Pico depuis un téléphone (connexion, choix d'un cocktail, préparation à l'eau). **/** (date et résultats)

**D. Tests physiques**
- `test_materiel.py` : menu pour tester chaque pompe, la LED, etc. une par une
- Test à l'eau avant les vrais ingrédients
- Calibration des pompes (ci-dessous)

**E. Bilan** : **/** (quels tests, quand, comment, avis de l'équipe)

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

Document de sécurité à joindre au wiki : **/** (analyse, résultats d'outils d'analyse, diagramme de flux de données)

**Mesures en place**
- Mode administrateur protégé par un code PIN de 4 à 8 chiffres : sel aléatoire et empreinte SHA-256 (jamais en clair), PIN par défaut à changer
- Session administrateur : jeton aléatoire dans un cookie, fin après 5 minutes sans action, un seul administrateur à la fois
- 5 erreurs de PIN : blocage de 30 secondes
- `wifi.json` contient des mots de passe en clair sur la Pico : il est dans le `.gitignore`
- Pompes toujours arrêtées en fin de préparation ou en erreur, durée maximale de pompage
- Pas de 12 V ni de 5 V sur un GPIO de la Pico
- Fusible sur l'alimentation, diode de roue libre sur chaque pompe
- Arrêt d'urgence matériel : **/** (US3.4, prévu plus tard)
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
- **Pipeline** : GitHub Actions, workflow « Tests » (`.github/workflows/tests.yml`) : à chaque push ou pull request touchant `pico/`, il lance `tests/test_sur_pc.py` sur un serveur Linux (onglet Actions du dépôt)
- Pull requests : **/** (liens)
- Pas de déploiement automatique : le code est copié à la main sur la Pico
- Gestion du projet : GitHub Project (Kanban, estimations, assignations)

## 13. RGPD

- Aucune donnée personnelle collectée : pas de compte utilisateur, pas d'historique, pas de statistiques
- Données stockées sur la machine : recettes, ingrédients, réseaux Wi-Fi (mots de passe), empreinte du PIN
- Le mot de passe Wi-Fi n'est pas envoyé hors de la machine et n'est pas versionné
- Réflexion juridique (cours de droit) : **/**

## 14. RSE

**/** (réflexions, analyses et actions : cours de Mme Hecquet)

## 15. À mettre en avant

**/** À proposer :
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
| Sofiane Amqrane | **/** | **/** | **/** |
| Nicolas Haulet | **/** | **/** | **/** |

Pour chaque US : démo, description dans le backlog, tâches, commits, explication technique, tests (voir le plan de la vidéo).

## 20. Vidéo et screenshots du projet

- Vidéo commune de 2 à 3 minutes (Teams) : **/**
- Screenshots et photos (5 à 15) : **/**



Lien vers le site de vente : [ici](https://zdf667.github.io/Projet-Integration/)
