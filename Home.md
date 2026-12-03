Welcome to the Eclairage_LED_Modular_LEGO wiki!

# 🏙️ Éclairage Intelligent Modular LEGO — ESP32-C3 SuperMini (V3 — Validée sur banc)

> **Note pour l'assistant IA (Contexte de reprise) :** Ce document décrit l'architecture matérielle et logicielle **validée sur banc d'essai** d'un projet d'éclairage automatisé pour une rue de **5 bâtiments Modular LEGO** et **6 candélabres**. L'ensemble fonctionne en **3,3V direct** sur un **PCB passif conçu sous EasyEDA** (0 relais, 0 MOSFET, 0 résistance externe) grâce à des micro-LEDs de modélisme pré-câblées (3V) pilotées par un **ESP32-C3 SuperMini**, déclenché au toucher par un capteur capacitif **TTP223** et synchronisé à l'heure française par **NTP**.

---

## 📋 1. Architecture Matérielle & Découvertes Techniques Validées

* **Microcontrôleur :** ESP32-C3 SuperMini (logique 3,3V, format ultra-compact).
* **Alimentation amovible :** PowerBank 5V reliée via un **câble USB-C magnétique rond (rotation 360°)**. L'embout magnétique détachable traverse une **brique LEGO Technic 1x2 à trou (8 mm)** placée à l'arrière d'un bâtiment pour affleurer proprement la façade.
* **Maintien anti-veille PowerBank :** Wi-Fi actif (`WiFi.setSleep(false)`) + veilleuse permanente à **5 %** (`analogWrite` à `12/255`) sur l'étage du Détective (`GPIO 4`) lorsque toutes les autres zones sont éteintes, empêchant la coupure automatique de la batterie.
* **Déclenchement tactile invisible (`GPIO 2`) :** Capteur capacitif **TTP223** dissimulé derrière une tuile lisse LEGO (Tile 2x2).
  * **Configuration matérielle obligatoire :** Souder le **pont `A`** au dos du module TTP223 (mode *Active Low* : LED rouge allumée au repos, s'éteint au toucher) pour contourner la résistance de *pull-up* interne de `GPIO 2`.
* **Contrainte PWM matérielle de l'ESP32-C3 :** La puce est limitée à **6 canaux PWM simultanés** (`ledc`). Le firmware utilise strictement **5 canaux PWM** sur les zones à intensité variable ou multi-LEDs, et pilote les **5 autres zones en tout-ou-rien (`digitalWrite`)**.
* **Stabilité Wi-Fi antenne céramique :** Puissance d'émission bridée à **`WIFI_POWER_8_5dBm`** pour éviter la saturation de l'antenne miniature de l'ESP32-C3 SuperMini lors de la connexion à la Freebox.

---

## 🔌 2. Plan de Câblage Exact (10 Zones + Capteur Tactile)

Toutes les masses (`GND` / fils noirs) sont regroupées sur le plan de masse commun du PCB EasyEDA (Pin 1 de chaque prise JST-XH).

| Zone | Bâtiment / Élément | Détail de l'éclairage | Nb LEDs | Broche ESP32-C3 | Mode & Bridage Max | Effet & Usage prévu |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TOUCH** | **Trottoir / Façade** | Capteur capacitif **TTP223** *(Pont A soudé)* | — | **`GPIO 2`** | Entrée `INPUT` | 1er toucher = Boot Wi-Fi/NTP + Chenillard ; Court = Scénario ; Long = Auto |
| **Z1** | **Palace Cinema** (10232) | Enseigne extérieure | 1-2 | **`GPIO 0`** | **PWM** 100 % (`255`) | Clignotement aléatoire façon « vieille ampoule » |
| **Z2+Z3** | **Palace Cinema** (10232) | Intérieur complet (RDC + Étage fusionnés) | 2 | **`GPIO 1`** | **Digital** (`HIGH/LOW`) | Ambiance intérieure soirée (19h30) |
| **Z4** | **Bureau du Détective** (10246) | Intérieur RDC (Salle de jeu) | 1 | **`GPIO 3`** | **Digital** (`HIGH/LOW`) | Peu ou pas utilisé (mode Expo / Démo) |
| **Z5** | **Bureau du Détective** (10246) | Intérieur Étage (Bureau) | 1 | **`GPIO 4`** | **PWM** 100 % (`255`) | Soirée, nuit tamisée et **veilleuse 5 % anti-veille PowerBank** |
| **Z6** | **Restaurant Parisien** (10243) | 3 appliques dehors + Intérieur RDC | 4 | **`GPIO 5`** | **PWM** **65 %** (`165`) | Allumage prioritaire dès le crépuscule (18h45) |
| **Z7** | **Magasin / Shop** | Enseigne extérieure | 1 | **`GPIO 6`** | **Digital** (`HIGH/LOW`) | Éclairage façade soirée (éteint à 20h00) |
| **Z8** | **Magasin / Shop** | Intérieur RDC | 1-2 | **`GPIO 7`** | **Digital** (`HIGH/LOW`) | Éclairage commercial (19h30 – 20h00) |
| **Z9** | **Magasin / Shop** | Intérieur Étage | 1 | **`GPIO 10`** | **Digital** (`HIGH/LOW`) | Très rarement utilisé (mode Expo / Démo) |
| **Z10** | **Pet Shop** (10218) | 2 petites appliques en façade | 2 | **`GPIO 20`** (RX) | **PWM** **85 %** (`215`) | Éclairage extérieur soirée |
| **Z11** | **Rue (Mobilier urbain)** | 6 candélabres en parallèle | 6 | **`GPIO 21`** (TX) | **PWM** **50 %** (`127`) | Chenillard test au boot + éclairage rue doux (~15 mA total) |

---

## 🛠️ 3. Conception PCB sous EasyEDA (Nomenclature & Brochage JST-XH)

La carte électronique est un **PCB 100 % passif** reliant l'ESP32-C3 SuperMini à **7 connecteurs traversants JST-XH (pas 2,54 mm)** dédiés par bâtiment et fonction (aucun croisement de pistes entre les Modular).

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
 │  [3V3, GND, GPIO 2] ──┼──► Connecteur JST 3P [TACTILE]   (Capteur TTP223 Pont A)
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
| **`TACTILE`** | 1 | `B3B-XH-A (LF)(SN)` | JST-XH 3 broches | Pin 1: `GND` \| Pin 2: `3V3` \| Pin 3: `GPIO 2` |
| **`RESTO`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 5` |
| **`PETSHOP`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 20` |
| **`RUE`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 21` |

---

## 🎭 4. Séquence de Démarrage & Programmation Horaire (NTP)

L'horloge interne est synchronisée automatiquement via `pool.ntp.org` sur le fuseau horaire français (`CET-1CEST,M3.5.0,M10.5.0/3`, gestion automatique été/hiver).

### Séquence de démarrage tactile
1. **Branchement PowerBank :** Le système démarre en veille (`Scénario 0`), seule la veilleuse de maintien 5 % (`Z5`) est active.
2. **1er effleurement sur TTP223 (`GPIO 2`) :** Connexion au Wi-Fi → Synchronisation heure NTP → **Clignotement chenillard de 2 secondes sur les 6 candélabres (`GPIO 21`)** confirmant que le circuit et l'horloge sont opérationnels → Application immédiate du scénario correspondant à l'heure actuelle.
3. **Commandes tactiles en cours de fonctionnement :**
   * **Appui court (< 1,5 s) :** Passe en mode manuel et fait défiler les scénarios (`1 → 2 → 3 → 4 → 0`).
   * **Appui long (≥ 1,5 s) :** Réactive la programmation horaire automatique.

### Grille horaire automatique

| Créneau horaire | Scénario | État des éclairages |
| :--- | :--- | :--- |
| **22h00 → 18h45** | **0 — Mode Jour / Nuit** | Tout éteint (`0 %`), maintien veilleuse 5 % sur `Z5` (Détective Étage) pour la PowerBank. |
| **18h45 → 19h30** | **1 — Crépuscule** | Allumage des **6 candélabres** (`Z11`), du **Restaurant** (`Z6`), du **Pet Shop** (`Z10`) et des **enseignes** (`Z1` effet vieille ampoule, `Z7`). |
| **19h30 → 20h00** | **2 — Soirée Animée** | Ouverture du **RDC du Shop** (`Z8`), éclairage du **Bureau du Détective** (`Z5`) et ambiance intérieure au **Palace** (`Z2+Z3`). |
| **20h00 → 22h00** | **3 — Nuit Profonde** | Fermeture du Shop (`Z7`, `Z8`), baisse d'intensité de l'enseigne du Palace (`Z1` à 60 %) et ambiance tamisée dans la rue (`Z11` à 60 %), Resto (`Z6` à 50 %) et Pet Shop (`Z10` à 50 %). |
| **Manuel uniquement** | **4 — Mode Expo / Démo** | Allumage complet à 100 % des plafonds autorisés (incluant `Z4` salle de jeu Détective et `Z9` étage Shop). |

---

## 💻 5. Compilation PlatformIO & Flashage ESPTool (ChromeOS Linux)

* **Dossier projet :** `~/C3_LightModular/` (source dans `src/main_C3_LightModular.cpp`).
* **Vitesse console série :** `115200` bauds.
* **Commande de compilation + génération du binaire complet fusionné (à flasher à l'adresse `0x0` sur puce vierge) :**

```bash
cd ~/C3_LightModular && pio run -s && ESPTOOL=$(find ~/.platformio /usr -name "esptool.py" 2>/dev/null | head -n 1) && python3 "$ESPTOOL" --chip esp32c3 merge_bin -o ~/merged_C3_LightModular_$(date +"%d%m_%H%M").bin --flash_mode dio --flash_size 4MB 0x0 .pio/build/esp32-c3-devkitm-1/bootloader.bin 0x8000 .pio/build/esp32-c3-devkitm-1/partitions.bin 0x10000 .pio/build/esp32-c3-devkitm-1/firmware.bin && ls -lh ~/merged_C3_LightModular_*.bin
```

---

## 🛠️ 6. État d'Avancement & Prochaines Étapes

- [x] Définition de l'architecture 3,3V passive (0 MOSFET, 0 relais).
- [x] Attribution finale des broches de l'ESP32-C3 SuperMini (5 bâtiments + 6 candélabres + capteur tactile `GPIO 2`).
- [x] Sélection des connecteurs JST-XH EasyEDA (`B2B`, `B3B`, `B4B-XH-A`) et alimentation USB-C magnétique.
- [x] Développement et validation complète du firmware sur banc d'essai (NTP, chenillard `GPIO 21`, logique inversée TTP223 pont A, 5 canaux PWM).
- [ ] Finalisation du routage PCB sur EasyEDA et commande des cartes.
