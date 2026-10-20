# One Cocktail

![Logo One Cocktail](images/logo.png)

Bienvenue dans le wiki du projet **One Cocktail**, la machine à cocktails connectée (Raspberry Pi Pico W + MicroPython).

**Équipe** : Thomas Charlier, Daniel Gokalp, Cyril Schweicher, Sofiane Amqrane, Nicolas Haulet

**Idée** : rendre les soirées entre étudiants plus animées grâce à un bar à cocktails.



> Les sections marquées **/** sont à compléter plus tard.

## 1. Le Client

**A. Description du client** : **/** (à compléter : qui, besoin exprimé)

**B. Description des utilisateurs**

| Utilisateur | Accès | Ce qu'il fait |
|---|---|---|
| Utilisateur (mode user) | page web, sans code | voit le contenu des récipients et les cocktails réalisables, consulte une recette, lance une préparation |
| Administrateur (mode admin) | page web, code PIN (prévu plus tard) | mêmes droits, plus le choix des ingrédients, la gestion des recettes et le nettoyage |

Un seul appareil connecté à la fois.

**C. Réunions avec le client** : **/** (liste des réunions, questions préparées, notes)

## 2. Le Projet

**Description.** Machine qui prépare des cocktails à partir de 4 liquides placés dans 4 récipients. Une page web, accessible en Wi-Fi depuis un téléphone, permet d'enregistrer les ingrédients, de choisir un cocktail réalisable et de suivre la préparation. À terme, un écran OLED et des boutons sont aussi prévus sur la machine.

**Objectifs**
- dosage fiable (écart visé de ±5 %)
- proposer uniquement les cocktails réalisables avec les ingrédients chargés
- usage simple : 2 à 3 actions
- mode administrateur protégé
- hygiène et sécurité électrique

**Périmètre**
- Inclus : 4 récipients, 4 pompes, une sortie vers le verre, page web (modes user et admin), 6 à 10 recettes préenregistrées, LED d'état, nettoyage guidé, conseil de service
- Bonus : alerte « presque vide », détection du verre
- Exclus : édition des recettes par l'utilisateur, choix de la taille du verre, connexion de plusieurs appareils, statistiques, historique, mode aléatoire

**Valeur ajoutée** : **/** (par rapport aux solutions existantes)

**Contraintes**
- Techniques : Pico W (3,3 V sur les GPIO), pompes 12 V, pas de PWM avec les relais (dosage par durée), page web légère sans accès Internet
- Financières : budget estimé de 135 à 250 € (prix à vérifier)
- Hygiène : matériaux alimentaires (silicone) pour tout ce qui touche le liquide
- Sécurité : séparation stricte entre liquide et électronique (boîtier étanche, bac de rétention)

**Livrables** : machine fonctionnelle et démonstration, schémas (architecture, circuit hydraulique, câblage électrique), code sur GitHub, liste du matériel, procédures de calibration et de nettoyage, README et documentation.

## 3. Backlog et gestionnaire de tâches

Lien du GitHub Project : https://github.com/users/Zdf667/projects/2

**Lien des sprints :** [Sprint 1](Sprint-1), [Sprint 2](Sprint-2), [Sprint 3](Sprint-3), [Sprint 4](Sprint-4), [Sprint 5](Sprint-5)

**Epics**

| Epic | Contenu |
|---|---|---|
| E0 | Cadrage et documentation |
| E1 | Configuration des ingrédients |
| E2 | Catalogue et conseils |
| E3 | Préparation et dosage |
| E4 | Interfaces et modes |
| E5 | Nettoyage et sécurité |
| E6 | Bonus (démo) |

Le détail (user stories, tâches de type **SW** logiciel, **HW** matériel, **TEST**, **DOC**) est suivi dans le GitHub Project.

## 4. Intégrations

- Développement : MicroPython sur la Pico, HTML / CSS pour la page web, JSON pour les données
- Gestion de projet : GitHub (dépôt, Project, wiki)
- Outils : Thonny (envoi du code sur la Pico), GitHub Desktop
- Électronique : module relais, pompes péristaltiques, écran OLED

## 5. Sprint Planning

- Sprint 1 : cadrage, commande du matériel, schémas, banc de test, calibration des pompes. Dates : **/**
- Sprint 2 : ingrédients, recettes, séquenceur, page web en mode user. Dates : **/**
- Sprint 3 : LED et suivi, mode admin, nettoyage guidé, erreurs, étanchéité, finitions. Dates : **/**
- Sprint 4 : **/**
- Sprint 5 : **/**
- Démo : tests de bout en bout, bonus, préparation de la présentation

## 6. Technologies

### Liste de nos choix et justifications

#### 6.1 Unités de traitement
- **Raspberry Pi Pico W** : Wi-Fi intégré (client ou point d'accès), assez pour un serveur web minimal et le pilotage des pompes
- **MicroPython** (serveur en `asyncio`, sans framework) : plus simple à écrire et à tester que du C/C++
- Données en fichiers **JSON** (écriture sûre : fichier temporaire puis renommage). Pas de base SQL sur la Pico.

| Langage / format | Rôle |
|---|---|
| MicroPython | logique de la machine, serveur web, pilotage des GPIO |
| HTML / CSS | pages utilisateur et administrateur |
| JSON | `recettes.json`, `config.json` (récipients), `wifi.json` (Wi-Fi) |

#### 6.2 Capteurs
- **/** (aucun capteur pour l'instant)
- Bonus : cellule de charge avec module HX711 pour détecter le verre
- Boutons poussoirs : voir 6.4

#### 6.3 Actionneurs
- 4 pompes péristaltiques 12 V (environ 250 à 300 mA chacune), une par récipient, tuyau silicone alimentaire
- Module 4 relais à optocoupleurs : marche / arrêt uniquement, **pas de PWM**. Le dosage se fait par la durée de marche (volume = débit × temps, calibration en ml/s)
- Ruban de 26 LED adressables (WS2812, 5 V, un fil de données) et écran OLED I²C

Ruban de LED d'état (proposition) : prête = vert doux, préparation = barre orange qui se remplit avec l'avancement, verre prêt = flashs verts, erreur = rouge clignotant, nettoyage = train violet qui tourne.

#### 6.4 Composants électroniques et câblage

<img width="500" alt="Schéma électrique version relais" src="https://github.com/user-attachments/assets/d680c5f3-8649-409a-b161-35326720851c" />

| Composant | Détail |
|---|---|
| Alimentation | 12 V CC, 2 à 3 A, fusible |
| Convertisseur | 12 V → 5 V (2 A mini), alimente la Pico (VSYS) et les relais |
| Module relais | 4 relais 5 V à optocoupleurs, commandables en 3,3 V |
| Diodes | 1N4007 en parallèle de chaque pompe (trait côté +12 V) |
| Écran | OLED I²C |
| Boutons | 4 boutons vers GND (résistance interne PULL_UP) |
| Ruban de LED | 26 LED WS2812 (5 V), résistance 330 Ω sur le fil de données, condensateur 1000 µF |

| GPIO | Usage |
|---|---|
| GP2 à GP5 | relais 1 à 4 (pompes des récipients 1 à 4) |
| GP8 / GP9 | OLED : SDA / SCL |
| GP10 à GP13 | boutons 1 à 4 |
| GP15 | Ruban de LED (fil de données) |
| GP23, GP24, GP25, GP29 | réservés à la puce Wi-Fi : **ne pas utiliser** |

Points d'attention : contact câblé en COM + NO (pompe arrêtée si la Pico plante), module relais parfois actif à l'état bas (à tester), toutes les masses reliées ensemble.

## 7. Méthodologie

- Méthode Agile en sprints, tableau Kanban dans le GitHub Project
- Epics, user stories découpées en tâches (SW, HW, TEST, DOC)
- Critères d'acceptation pour chaque user story
- **/** (rituels, rôles : matériel, logiciel, documentation)

## 8. Architecture et schémas

**Flux général** : téléphone → Wi-Fi → Pico W → relais → pompes → tuyaux vers le verre.

**Schéma d'architecture**

![Schéma d'architecture](images/schema_architecture.png)

**Schéma hydraulique** (4 pompes, 4 boissons, un verre)

![Schéma hydraulique](images/schema_hydraulique.png)

**Schéma de câblage** (relais, pompes, ruban LED, Pico 2 W) : [version PDF](images/schema_cablage.pdf)

![Schéma de câblage](images/schema_cablage.png)

**Pages de l'application**

| Page | Adresse | Contenu |
|---|---|---|
| Mode utilisateur | `/` | contenu des 4 récipients, cocktails réalisables avec leurs ingrédients |
| Mode administrateur | `/admin` | choix de l'ingrédient de chaque récipient, recettes chargées |

**Modèle de données** : récipient (numéro, ingrédient, débit, volume restant), cocktail (nom, ingrédients et quantités, conseil), configuration (PIN, Wi-Fi).

**États de la machine** : prête, préparation en cours, verre prêt, erreur, nettoyage.

**Routes prévues** : cocktails réalisables, détail, lancement, `/status`, configuration des ingrédients (admin), nettoyage (admin).

**Format de `recettes.json`**

```json
{ "version": 3,
  "ingredients": ["Vodka", "Jus d'orange"],
  "recettes": [ { "nom": "Screwdriver",
                  "ingredients": [ {"ingredient": "Vodka", "ml": 50}, {"ingredient": "Jus d'orange", "ml": 150} ],
                  "conseil": ["Glaçons", "Tranche d'orange"] } ] }
```

**Arborescence actuelle**

```
Projet-Integration/
├── pico/
│   ├── main.py            démarrage automatique de la Pico
│   ├── app/               code MicroPython (config, storage, ingredients, recettes, pages, serveur, réseau)
│   ├── web/               style.css, logo.png, favicon.png
│   ├── data/              recettes.json, config.json (créé par la machine), wifi.json (facultatif)
│   ├── tests/             tests sur PC
│   └── design/            logo d'origine et script de préparation
├── IMG/                   photos
└── README.md
```

**Maquettes de l'application**

| Mode utilisateur | Mode administrateur |
|---|---|
| ![Mode utilisateur](images/mode_USER.png) | ![Mode administrateur](images/mode_ADMIN.png) |

**Schéma électronique :**

<img width="918" height="1126" alt="Image schéma électronique" src="https://github.com/user-attachments/assets/d680c5f3-8649-409a-b161-35326720851c" />


## 9. Testing

- Tests automatiques sur PC : `python3 tests/test_sur_pc.py` (stockage, validation des recettes, cocktails réalisables, pages web)
- Test à l'eau avant les vrais ingrédients
- Tests sur la vraie Pico : Wi-Fi, mémoire, relais, calibration des pompes
- Précision du dosage : écart ≤ 5 %  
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

- Mode administrateur : accès libre pour l'instant, code PIN prévu plus tard
- `wifi.json` contient un mot de passe en clair : il est dans le `.gitignore`
- Pas de 12 V ni de 5 V sur un GPIO de la Pico
- Fusible sur l'alimentation, diode de roue libre sur chaque pompe
- Arrêt d'urgence matériel : **/** (retiré du sprint actuel, prévu plus tard)
- Hygiène : silicone alimentaire, nettoyage régulier, boîtier étanche et bac de rétention

**Risques**

| Risque | Parade |
|---|---|
| Débit trop faible ou irrégulier | pompes d'au moins 100 ml/min, calibration |
| Module relais incompatible 3,3 V | vérifier la fiche technique et tester avant de brancher les pompes |
| Fuite sur l'électronique | zones séparées, boîtier étanche, bac, test à l'eau |
| Bulles d'air | amorçage, tuyaux courts et de même longueur |
| Plantage avec pompes allumées | contact COM + NO, durée maximale de pompage dans le code |
| Retard de livraison | commande rapide, pièces de rechange |
| Wi-Fi indisponible en démo | réseau créé par la Pico (point d'accès) |

## 11. Hébergement / Déploiement

- L'application tourne **sur la Pico W** : `main.py` et les dossiers `app`, `web`, `data` à la racine de la Pico
- Sans `data/wifi.json`, la Pico crée le réseau **Cocktail-Machine** (adresse 192.168.4.1)
- Code versionné sur GitHub

## 12. Devops CI CD Outils

- GitHub (dépôt, Project, wiki), GitHub Desktop
- Thonny pour envoyer le code sur la Pico
- CI / CD : **/** (aucune pour l'instant ; les tests se lancent à la main sur PC)

## 13. RGPD

**/**

## 14. RSE

**/**

## 15. À mettre en avant

**/**

## 16. Manuel d'installation

1. Installer MicroPython sur la Pico W (fichier `.uf2` de micropython.org, en maintenant BOOTSEL)
2. Envoyer `main.py` et les dossiers `app`, `web`, `data` à la racine de la Pico (Thonny > Affichage > Fichiers > Téléverser vers `/`)
3. Câbler la machine selon le schéma en 6.4
4. Redémarrer la Pico : la console affiche `Ouvrir http://192.168.x.x/`
5. Se connecter au Wi-Fi **Cocktail-Machine** (ou au Wi-Fi de la maison via `data/wifi.json`) puis ouvrir l'adresse dans un navigateur

## 17. Ressources

- [MicroPython](https://docs.micropython.org/)
- [Documentation Raspberry Pi Pico W](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)
- [Thonny](https://thonny.org/)

## 18. Résumés personnels

**/** (un résumé par membre : Thomas, Daniel, Cyril, Sofiane, Nicolas)
