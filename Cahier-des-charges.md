# Cahier des charges : Machine à cocktail

*Version 1.0, 29 septembre 2026. Document de travail, à valider par le groupe.*

## 1. Contexte et objectifs

Concevoir et réaliser une machine qui prépare des cocktails à partir de quatre liquides placés dans des récipients. Une page web, accessible en Wi-Fi depuis un téléphone, permet d'enregistrer les ingrédients, de choisir un cocktail réalisable et de suivre la préparation.

**Objectifs**

- Servir un cocktail dosé de façon fiable (écart de dosage de ±5 % visé).
- Proposer uniquement les cocktails réalisables avec les 4 ingrédients présents.
- Offrir un usage simple (2 à 3 actions pour lancer un cocktail) et un mode admin protégé.
- Garantir l'hygiène (matériaux alimentaires, nettoyage guidé) et la sécurité électrique.

## 2. Périmètre

**Inclus**

- 4 récipients, 4 pompes, 1 sortie vers le verre.
- Page web avec mode user et mode admin.
- Recettes préenregistrées (6 à 10).
- LED d'état sur l'appareil.
- Nettoyage guidé.
- Conseil de service en fin de préparation.

**Bonus (si le temps le permet)**

- Alerte « récipient presque vide ».
- Détection de la présence du verre.

**Exclus de cette version**

- Écran ou boutons de commande sur la machine.
- Ajout, modification ou suppression de recettes par l'utilisateur.
- Choix de la taille du verre.
- Connexion simultanée de plusieurs appareils.
- Statistiques, historique de consommation, mode aléatoire.

## 3. Acteurs et modes

| Acteur | Mode | Droits |
|---|---|---|
| Utilisateur | User | Voir les cocktails réalisables, consulter une recette, lancer une préparation |
| Administrateur | Admin (code PIN) | Droits du mode user, changer les ingrédients, lancer le nettoyage guidé |

Un seul appareil est connecté à la machine à la fois.

## 4. Exigences fonctionnelles

### 4.1 Configuration des ingrédients

| Réf. | Exigence | Priorité |
|---|---|---|
| EF-01 | L'admin associe un ingrédient à chacun des 4 récipients depuis la page web | Must |
| EF-02 | Un même ingrédient ne peut pas être enregistré dans deux récipients | Must |
| EF-03 | La configuration est conservée après un redémarrage | Must |
| EF-04 | L'admin peut modifier l'ingrédient d'un récipient ; la liste des cocktails est recalculée immédiatement | Must |

### 4.2 Catalogue de cocktails

| Réf. | Exigence | Priorité |
|---|---|---|
| EF-05 | La machine dispose de 6 à 10 recettes préenregistrées (nom, ingrédients, quantités en ml, conseil de service) | Must |
| EF-06 | Seuls les cocktails dont tous les ingrédients sont présents sont proposés | Must |
| EF-07 | La composition et les quantités d'un cocktail sont visibles avant le lancement | Should |
| EF-08 | Un conseil de service (ex. tranche de citron, glaçon) est affiché quand le verre est prêt | Should |

### 4.3 Préparation et dosage

| Réf. | Exigence | Priorité |
|---|---|---|
| EF-09 | Les 4 pompes sont commandées indépendamment | Must |
| EF-10 | Chaque pompe est calibrée (débit en ml/s) et la valeur est sauvegardée | Must |
| EF-11 | Le séquenceur verse chaque ingrédient selon `temps = volume ÷ débit`, sans bloquer le serveur web | Must |
| EF-12 | L'écart de dosage est inférieur ou égal à 5 % | Must |
| EF-13 | Un arrêt d'urgence coupe immédiatement toutes les pompes | Must |

### 4.4 Interfaces

| Réf. | Exigence | Priorité |
|---|---|---|
| EF-14 | En mode user, un cocktail se lance en 2 à 3 actions (choisir, confirmer, lancer) et aucune option de configuration n'est visible | Must |
| EF-15 | La page web affiche l'avancement de la préparation et signale quand le verre est prêt | Must |
| EF-16 | Une LED d'état indique l'état de la machine (voir section 8) | Must |
| EF-17 | Le mode admin est protégé par un code PIN et repasse en mode user après déconnexion ou inactivité | Must |
| EF-18 | Les erreurs sont affichées par un message clair (aucun cocktail réalisable, arrêt demandé, pompe en défaut) et la LED passe au rouge | Should |

### 4.5 Nettoyage

| Réf. | Exigence | Priorité |
|---|---|---|
| EF-19 | Le mode admin propose un assistant de nettoyage pas à pas (ex. eau chaude dans un grand récipient, tuyaux plongés dedans, confirmation) | Must |
| EF-20 | La routine de rinçage fait tourner chacune des 4 pompes | Must |
| EF-21 | Un message signale la fin du nettoyage | Should |

### 4.6 Bonus

| Réf. | Exigence | Priorité |
|---|---|---|
| EF-22 | Le volume initial est saisi en admin, décrémenté après chaque préparation ; une alerte s'affiche sous un seuil (ex. 10 %) | Could |
| EF-23 | Une cellule de charge détecte la présence du verre ; la machine refuse de verser sans verre | Could |

## 5. Exigences non fonctionnelles

| Réf. | Exigence |
|---|---|
| ENF-01 | Tout matériau en contact avec le liquide est de qualité alimentaire (tuyaux et raccords en silicone alimentaire) |
| ENF-02 | Le liquide ne doit jamais atteindre l'électronique : zone liquide séparée, boîtier étanche, bac de rétention |
| ENF-03 | Un bouton d'arrêt d'urgence, câblé en série sur le 12 V des pompes, fonctionne indépendamment du programme |
| ENF-04 | Le 12 V est protégé par un fusible |
| ENF-05 | La page web se charge en quelques secondes sur un téléphone et fonctionne sans connexion Internet |
| ENF-06 | L'interface est lisible sur téléphone (affichage adapté aux petits écrans) |
| ENF-07 | Une préparation ne bloque pas le serveur web : l'état reste consultable pendant le dosage |
| ENF-08 | Le code est versionné sur GitHub et le montage est documenté |

## 6. Architecture technique

**Choix retenus**

- **Contrôleur** : Raspberry Pi Pico W. Il héberge le serveur web, pilote les pompes et la LED.
- **Pompage** : une pompe péristaltique 12 V par récipient. Le liquide ne touche que le tuyau silicone, le dosage est précis et il n'y a pas de mélange entre lignes.
- **Puissance** : module MOSFET 4 canaux compatible 3,3 V, avec une diode de roue libre par pompe.
- **Alimentation** : 12 V pour les pompes, convertisseur 12 V vers 5 V pour le Pico.
- **Interface** : page web servie par le Pico, aucun écran sur la machine.

```
  Téléphone (page web)
          │  Wi-Fi
  ┌───────▼────────┐        ┌────────────┐
  │   Pico W       │───────►│ LED d'état │
  └───────┬────────┘        └────────────┘
          │ GPIO (3,3 V)
  ┌───────▼────────┐
  │ Module MOSFET  │◄── 12 V ◄── Fusible ◄── Arrêt d'urgence ◄── Alim 12 V
  └─┬───┬───┬───┬──┘
   P1  P2  P3  P4
    │   │   │   │
   R1  R2  R3  R4  ── tuyaux ──► verre
```

**Modèle de données minimal**

- **Récipient** : numéro (1 à 4), ingrédient, débit de la pompe (ml/s), volume restant (bonus).
- **Cocktail** : nom, liste de {ingrédient, quantité en ml}, conseil de service.
- **Configuration** : code PIN admin, réglages Wi-Fi.

**États de la machine** : prête, préparation en cours, verre prêt, erreur, nettoyage.

**Routes prévues (proposition)** : liste des cocktails réalisables, détail d'un cocktail, lancement, `/status` (interrogée régulièrement par la page pour l'avancement), configuration des ingrédients (admin), nettoyage (admin).

## 7. Liste du matériel (BOM)

Prix estimés en euros, à vérifier chez les fournisseurs.

| Pièce | Qté | Précisions | Prix estimé |
|---|---|---|---|
| Pompe péristaltique 12 V DC | 4 | Débit d'au moins 100 ml/min | 12–20 € pièce |
| Tuyau silicone alimentaire | 5 m | Diamètre adapté aux pompes (souvent 3×5 ou 4×6 mm) | 8–12 € |
| Raccords et connecteurs | 1 lot | À adapter au diamètre du tuyau | 5–10 € |
| Récipients 0,5 à 1 L | 4 | Bouchons percés | 0–15 € |
| Alimentation 12 V, 3 à 5 A | 1 | | 12–18 € |
| Module 4 canaux MOSFET | 1 | Compatible signal 3,3 V (« logic-level ») | 5–10 € |
| Diodes de roue libre 1N4007 | 4 | Une par pompe | 1–2 € |
| Fusible et porte-fusible 5 A | 1 | | 2–4 € |
| Bouton d'arrêt d'urgence (contact NF) | 1 | | 5–10 € |
| Raspberry Pi Pico W | 1 | | 8–12 € |
| Convertisseur 12 V vers 5 V | 1 | | 2–4 € |
| LED RGB + 3 résistances 220 Ω | 1 | | 1–2 € |
| Boîtier étanche | 1 | Séparé de la zone liquide | 8–15 € |
| Bac de rétention | 1 | | 5–10 € |
| Structure (bois ou acrylique) | 1 | Supports de bouteilles, pompes et bec | 10–25 € |
| Fils, borniers, colliers | 1 lot | Section suffisante pour le 12 V | 10–15 € |
| Breadboard ou plaque à souder | 1 | Prototype | 3–6 € |
| *Bonus* : cellule de charge 1 à 5 kg + module HX711 | 1 | Détection du verre | 7–12 € |

**Budget total estimé : environ 135 à 250 €.**

Outils nécessaires : multimètre, fer à souder, tournevis, pince à dénuder.

## 8. LED d'état (proposition)

| État | LED |
|---|---|
| Prête | Vert fixe |
| Préparation en cours | Orange clignotant |
| Verre prêt | Vert clignotant |
| Erreur | Rouge |
| Nettoyage | Bleu ou violet (à confirmer) |

## 9. Sécurité et hygiène

- Silicone alimentaire pour tout ce qui touche le liquide ; vérification des fiches techniques des pompes et tuyaux.
- Séparation physique zone liquide et zone électronique, bac de rétention sous la machine.
- Arrêt d'urgence matériel sur le 12 V, fusible de protection.
- Nettoyage guidé régulier pour éviter les mélanges de goûts et les dépôts.
- Test à l'eau avant d'utiliser de vrais ingrédients.

## 10. Découpage du projet

| Epic | Contenu | Sprint |
|---|---|---|
| Epic 0 – Cadrage et documentation | Choix techniques, matériel, schémas, banc de test | 1 |
| Epic 1 – Configuration des ingrédients | Enregistrement et modification des 4 ingrédients | 2 |
| Epic 2 – Catalogue et conseils | Recettes, cocktails réalisables, composition, conseil de service | 2 et 3 |
| Epic 3 – Préparation et dosage | Pompes, calibration, séquenceur, arrêt d'urgence | 1 et 2 |
| Epic 4 – Interfaces et modes | Page web user, suivi et LED, mode admin protégé, erreurs | 2 et 3 |
| Epic 5 – Nettoyage et sécurité | Nettoyage guidé, étanchéité, matériaux alimentaires | 1 et 3 |
| Epic 6 – Bonus | Alerte presque vide, détection du verre | Démo |

Le détail (22 user stories et leurs tâches techniques `HW`, `SW`, `DOC`, `TEST`) est suivi dans le GitHub Project du dépôt `Zdf667/Projet-Integration`.

## 11. Planning

| Sprint | Objectif |
|---|---|
| Sprint 1 | Cadrage, commande du matériel, schémas, banc de test d'une pompe, pilotage et calibration des pompes, arrêt d'urgence |
| Sprint 2 | Ingrédients, recettes, cocktails réalisables, séquenceur, page web en mode user |
| Sprint 3 | LED et suivi, mode admin, nettoyage guidé, erreurs, étanchéité, finitions |
| Démo | Tests de bout en bout, bonus, préparation de la démonstration |

Les dates sont à fixer avec le groupe selon le calendrier du cours.

## 12. Risques

| Risque | Impact | Parade |
|---|---|---|
| Débit des pompes trop faible ou irrégulier | Dosage imprécis, préparation trop longue | Choisir des pompes d'au moins 100 ml/min, calibrer chaque pompe, mesurer l'écart |
| Module MOSFET incompatible 3,3 V | Pompes qui ne démarrent pas | Vérifier le modèle « logic-level » avant de commander |
| Fuite ou éclaboussure sur l'électronique | Court-circuit | Zones séparées, boîtier étanche, bac de rétention, test à l'eau |
| Bulles d'air et amorçage des tuyaux | Doses fausses en début de service | Amorcer à la mise en service, garder des tuyaux courts et de même longueur |
| Plantage du programme pompes allumées | Débordement | Arrêt d'urgence matériel, durée maximale de pompage dans le code |
| Délai de livraison du matériel | Retard sur le Sprint 1 | Commander dès la validation de la liste, prévoir des pièces de rechange |
| Réseau Wi-Fi indisponible en démo | Interface inaccessible | Privilégier un réseau créé par le Pico (à décider) |

## 13. Livrables

- Machine fonctionnelle avec démonstration.
- Schémas : architecture, circuit hydraulique, schéma électrique.
- Code (firmware et page web) sur GitHub.
- Liste du matériel et procédures (calibration, nettoyage).
- README et documentation du projet.

## 14. Points à décider

1. **Mode Wi-Fi** : le Pico crée son propre réseau, ou rejoint le Wi-Fi de l'école ou de la maison.
2. **Langage du firmware** : MicroPython ou C/C++.
3. **Bouton d'arrêt d'urgence** : conservation recommandée, à confirmer.
4. **Recettes** : liste des 4 ingrédients de base, pour choisir les 6 à 10 cocktails réalisables.
5. **Code PIN admin** : mode de définition et de stockage.
6. **Équipe** : répartition matériel, logiciel, documentation.