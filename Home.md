Welcome to the Eclairage_LED_Modular_LEGO wiki!

# 🏙️ Éclairage Intelligent Modular LEGO — ESP32-C3 SuperMini (V2)

> **Note pour l'assistant IA (Contexte de reprise) :** Ce document décrit l'architecture matérielle et logicielle finale d'un projet d'éclairage automatisé pour une rue de **5 bâtiments Modular LEGO** et **6 candélabres**. L'ensemble fonctionne en **3,3V direct** sur un **PCB passif conçu sous EasyEDA** (0 relais, 0 MOSFET, 0 résistance externe) grâce à l'utilisation de micro-LEDs de modélisme pré-câblées (3V) pilotées en PWM par les 10 broches GPIO fiables d'un **ESP32-C3 SuperMini**.

---

## 📋 1. Architecture Matérielle & Contraintes Techniques

* **Microcontrôleur :** ESP32-C3 SuperMini (logique 3,3V, format ultra-compact).
* **Alimentation amovible :** PowerBank 5V reliée via un **câble USB-C magnétique rond (rotation 360°)**. L'embout magnétique détachable traverse une **brique LEGO Technic 1x2 à trou (8 mm)** placée à l'arrière d'un bâtiment pour affleurer proprement la façade.
* **Maintien anti-veille PowerBank :** Wi-Fi actif en continu et/ou maintien d'une faible luminosité (5 %) sur une zone intérieure en mode veille pour garantir une consommation minimale (~80 mA) empêchant la coupure automatique de la batterie.
* **Type d'éclairage :** Micro-LEDs de modélisme (SMD 0603 ou 0805) pré-câblées 3V (résistance intégrée, ~5 à 10 mA par LED à pleine puissance).
* **Intégration physique :** Les fils émaillés passent entre les tenons LEGO sans déformer les briques.
* **Sécurité électrique stricte :**
  * Maximum **20 mA par broche GPIO** (bridage logiciel en PWM obligatoire sur les broches alimentant 3 à 6 LEDs en parallèle).
  * Exclusion stricte des broches de démarrage (`GPIO 2`, `GPIO 8`, `GPIO 9`) pour garantir un boot sans blocage.

---

## 🔌 2. Plan de Câblage Exact (10 Broches Saines / 10 Zones)

Pour éviter tout composant de puissance externe (sobriété matérielle) tout en gardant chaque bâtiment 100 % indépendant sur le PCB, l'intérieur du **Palace Cinema** (RDC + Étage) est fusionné sur `GPIO 1`.

| Zone | Bâtiment Modular / Élément | Détail de l'éclairage | Nb LEDs | Broche ESP32-C3 | Bridage PWM Max | Effet & Usage prévu |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Z1** | **Palace Cinema** (10232) | Enseigne extérieure | 1-2 | **`GPIO 0`** | 100 % (variable) | Clignotement aléatoire façon « vieille ampoule » |
| **Z2+Z3** | **Palace Cinema** (10232) | Intérieur complet (RDC + Étage fusionnés) | 2 | **`GPIO 1`** | **80 %** (`204/255`) | Rarement utilisé (allumage progressif soirée) |
| **Z4** | **Bureau du Détective** (10246) | Intérieur RDC (Salle de jeu) | 1 | **`GPIO 3`** | 100 % (`255/255`) | Peu ou pas utilisé (mode démo / manuel) |
| **Z5** | **Bureau du Détective** (10246) | Intérieur Étage (Bureau) | 1 | **`GPIO 4`** | 100 % (`255/255`) | Usage courant soirée et veille tardive |
| **Z6** | **Restaurant Parisien** (10243) | 3 appliques dehors + Intérieur RDC | 4 | **`GPIO 5`** | **65 %** (`165/255`) | Allumage prioritaire dès le crépuscule |
| **Z7** | **Magasin / Shop** | Enseigne extérieure | 1 | **`GPIO 6`** | 100 % (`255/255`) | Éclairage façade soirée |
| **Z8** | **Magasin / Shop** | Intérieur RDC | 1-2 | **`GPIO 7`** | 100 % (`255/255`) | Éclairage commercial (éteint la nuit) |
| **Z9** | **Magasin / Shop** | Intérieur Étage | 1 | **`GPIO 10`** | 100 % (`255/255`) | Très rarement utilisé |
| **Z10** | **Pet Shop** (10218) | 2 petites appliques en façade | 2 | **`GPIO 20`** (RX) | **85 %** (`215/255`) | Éclairage extérieur soirée |
| **Z11** | **Rue (Mobilier urbain)** | 6 candélabres en parallèle | 6 | **`GPIO 21`** (TX) | **50 %** (`127/255`) | Éclairage de rue doux (~15 mA total pour les 6) |

---

## 🛠️ 3. Conception PCB sous EasyEDA (Nomenclature & Brochage JST-XH)

La carte électronique est un **PCB 100 % passif** reliant l'ESP32-C3 SuperMini à **6 connecteurs traversants JST-XH (pas 2,54 mm)** dédiés par bâtiment (aucun croisement de pistes entre les Modular).

### Schéma synoptique de raccordement

```text
  [ POWERBANK 5V ]
         │
         │  Câble USB-C Magnétique Rond (360°)
         ▼
 ┌───────────────────────┐
 │   Port USB-C (5V)     │
 │                       │
 │  ESP32-C3 SuperMini   │  (Monté sur PCB EasyEDA)
 │                       │
 │  [GPIO 0, 1] ─────────┼──► Connecteur JST 3P [PALACE]    (Z1, Z2+Z3)
 │  [GPIO 3, 4] ─────────┼──► Connecteur JST 3P [DETECTIVE] (Z4, Z5)
 │  [GPIO 5] ────────────┼──► Connecteur JST 2P [RESTO]     (Z6)
 │  [GPIO 6, 7, 10] ─────┼──► Connecteur JST 4P [SHOP]      (Z7, Z8, Z9)
 │  [GPIO 20] ───────────┼──► Connecteur JST 2P [PETSHOP]   (Z10)
 │  [GPIO 21] ───────────┼──► Connecteur JST 2P [RUE]       (Z11 - 6 candélabres)
 │                       │
 │  [GND] ───────────────┼──► Plan de masse commun (Pin 1 de chaque prise JST)
 └───────────────────────┘
```

### Nomenclature LCSC / EasyEDA (BOM)

| Sérigraphie PCB | Quantité | Référence Exacte EasyEDA | Type | Brochage (Pin 1 = Masse commune) |
| :--- | :--- | :--- | :--- | :--- |
| **`SHOP`** | 1 | `B4B-XH-A (LF)(SN)` | JST-XH 4 broches | Pin 1: `GND` \| Pin 2: `GPIO 6` \| Pin 3: `GPIO 7` \| Pin 4: `GPIO 10` |
| **`PALACE`** | 1 | `B3B-XH-A (LF)(SN)` | JST-XH 3 broches | Pin 1: `GND` \| Pin 2: `GPIO 0` \| Pin 3: `GPIO 1` |
| **`DETECTIVE`** | 1 | `B3B-XH-A (LF)(SN)` | JST-XH 3 broches | Pin 1: `GND` \| Pin 2: `GPIO 3` \| Pin 3: `GPIO 4` |
| **`RESTO`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 5` |
| **`PETSHOP`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 20` |
| **`RUE`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 21` |

---

## 🎭 4. Scénarios d'Automatisation Prévus

Pilotage à distance via interface Web embarquée (Arduino C++) ou intégration Home Assistant (ESPHome) :

1. **Mode Jour :** Toutes les zones éteintes (`0 %`), maintien anti-veille PowerBank actif.
2. **Crépuscule :** Allumage des **6 candélabres** (`Z11`), du **Restaurant Parisien** (`Z6`), des **appliques Pet Shop** (`Z10`) et des **enseignes** (`Z1` avec effet vieille ampoule, `Z7`).
3. **Soirée animée :** Allumage du **RDC du Shop** (`Z8`) et du **Bureau du Détective** (`Z5`).
4. **Nuit profonde :** Extinction du Shop (`Z7`, `Z8`), maintien tamisé des candélabres (`Z11`), du Restaurant (`Z6`) et du bureau du Détective (`Z5`).
5. **Mode Expo / Démo :** Allumage complet incluant les zones rarement utilisées (`Z2+Z3` Palace intérieur, `Z4` salle de jeu Détective, `Z9` étage Shop) avec respect strict des plafonds PWM.

---

## 🛠️ 5. État d'Avancement & Prochaines Étapes

- [x] Définition de l'architecture 3,3V passive (0 MOSFET, 0 relais).
- [x] Attribution finale des 10 broches saines de l'ESP32-C3 SuperMini (5 bâtiments + 6 candélabres).
- [x] Sélection des connecteurs JST-XH EasyEDA (`B2B`, `B3B`, `B4B-XH-A`) et solution d'alimentation USB-C magnétique.
- [ ] Finalisation du routage PCB sur EasyEDA et commande des cartes.
- [ ] Développement du firmware (PWM bridé + animation « vieille ampoule » sur `GPIO 0` + page web Wi-Fi).
- [ ] Câblage des micro-LEDs dans les Modular et validation de l'autonomie sur PowerBank.

---

## 🤖 6. Prompt de Réveil (À copier-coller dans un nouvel onglet IA)

> *"Voici le Wiki complet (V2) de mon projet d'éclairage Modular LEGO sur ESP32-C3 SuperMini. Respecte strictement le tableau de pinout (Z1 à Z11) et les plafonds de bridage PWM par broche pour ne jamais dépasser 20 mA par GPIO. Génère maintenant [indiquer : le code complet Arduino C++ avec serveur web Wi-Fi et effet 'vieille ampoule' sur GPIO 0 / la configuration YAML ESPHome]."*
