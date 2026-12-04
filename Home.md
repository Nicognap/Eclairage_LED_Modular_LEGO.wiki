Welcome to the Eclairage_LED_Modular_LEGO wiki!

# 🏙️ Éclairage Intelligent Modular LEGO — ESP32-C3 SuperMini & CYD (V5)

> **Note pour l'assistant IA (Contexte de reprise) :** Ce document décrit l'architecture matérielle et logicielle finale d'un projet d'éclairage automatisé pour une rue de **5 bâtiments Modular LEGO** et **6 candélabres**. L'ensemble fonctionne en **3,3V direct** sur un **PCB passif conçu sous EasyEDA** (0 relais, 0 MOSFET, 0 résistance externe) grâce à des micro-LEDs de modélisme pré-câblées (3V) pilotées par un **ESP32-C3 SuperMini**. Le système est déclenché localement au toucher par un capteur capacitif **TTP223** (`GPIO 8`), synchronisé à l'heure française via **NTP**, et pilotable à distance depuis la centrale tactile **CYD SmartDORMOY (ESP32-2432S028R)** via **ESP-NOW (Canal 1)**.

---

## 📋 1. Architecture Matérielle & Découvertes Techniques Validées

* **Microcontrôleur :** ESP32-C3 SuperMini (logique 3,3V, format ultra-compact).
* **Alimentation amovible :** PowerBank 5V reliée via un **câble USB-C magnétique rond (rotation 360°)**. L'embout magnétique détachable traverse une **brique LEGO Technic 1x2 à trou (8 mm)** placée à l'arrière d'un bâtiment pour affleurer proprement la façade.
* **Maintien anti-veille PowerBank :** Wi-Fi/ESP-NOW actif (`WiFi.setSleep(false)`) + veilleuse permanente à **5 %** (`analogWrite` à `12/255`) sur l'étage du Détective (`GPIO 4`) lorsque toutes les autres zones sont éteintes, empêchant la coupure automatique de la batterie.
* **Déclenchement tactile invisible (`GPIO 8`) :** Capteur capacitif **TTP223** dissimulé derrière une tuile lisse LEGO (Tile 2x2).
  * **Configuration matérielle :** Ponts `A` et `B` **ouverts** (configuration d'usine *Active High* : LED rouge du capteur **éteinte au repos**, s'allume uniquement au toucher) câblé sur **`GPIO 8`** (évite le *pull-up* matériel de `GPIO 2`).
* **Contrainte PWM matérielle de l'ESP32-C3 :** La puce est limitée à **6 canaux PWM simultanés** (`ledc`). Le firmware utilise strictement **5 canaux PWM** sur les zones à intensité variable ou multi-LEDs, et pilote les **5 autres zones en tout-ou-rien (`digitalWrite`)**.
* **Stabilité Radio (Antenne céramique + ESP-NOW) :**
  * Puissance d'émission bridée à **`WIFI_POWER_8_5dBm`** pour éviter la saturation de l'antenne miniature lors de la connexion NTP à la Freebox.
  * Après récupération de l'heure NTP, verrouillage radio permanent sur le **Canal 1 fixe (2412 MHz)** en mode promiscuité (`esp_wifi_set_promiscuous(true)`) pour recevoir les trames `"LEGO"` de la centrale CYD.

---

## 🔌 2. Plan de Câblage Exact (10 Zones + Capteur Tactile)

Toutes les masses (`GND` / fils noirs) sont regroupées sur le plan de masse commun du PCB EasyEDA (Pin 1 de chaque prise JST-XH).

| Zone | Bâtiment / Élément | Détail de l'éclairage | Nb LEDs | Broche ESP32-C3 | Mode & Bridage Max | Effet & Usage prévu |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TOUCH** | **Trottoir / Façade** | Capteur capacitif **TTP223** *(Ponts A/B ouverts)* | — | **`GPIO 8`** | Entrée `INPUT` | 1er toucher = Boot Wi-Fi/NTP/ESP-NOW + Chenillard ; Court = Scénario ; Long = Auto |
| **Z1** | **Palace Cinema** (10232) | Enseigne extérieure | 1-2 | **`GPIO 0`** | **PWM** 100 % (`255`) | Clignotement aléatoire façon « vieille ampoule » |
| **Z2+Z3** | **Palace Cinema** (10232) | Intérieur complet (RDC + Étage fusionnés) | 2 | **`GPIO 1`** | **Digital** (`HIGH/LOW`) | Ambiance intérieure soirée |
| **Z4** | **Bureau du Détective** (10246) | Intérieur RDC (Salle de jeu) | 1 | **`GPIO 3`** | **Digital** (`HIGH/LOW`) | Mode Démo / Test / Filtre Rdc |
| **Z5** | **Bureau du Détective** (10246) | Intérieur Étage (Bureau) | 1 | **`GPIO 4`** | **PWM** 100 % (`255`) | Soirée, nuit tamisée et **veilleuse 5 % anti-veille PowerBank** |
| **Z6** | **Restaurant Parisien** (10243) | 3 appliques dehors + Intérieur RDC | 4 | **`GPIO 5`** | **PWM** **65 %** (`165`) | Allumage prioritaire dès le crépuscule |
| **Z7** | **Magasin / Shop** | Enseigne extérieure | 1 | **`GPIO 6`** | **Digital** (`HIGH/LOW`) | Éclairage façade soirée |
| **Z8** | **Magasin / Shop** | Intérieur RDC | 1-2 | **`GPIO 7`** | **Digital** (`HIGH/LOW`) | Éclairage commercial |
| **Z9** | **Magasin / Shop** | Intérieur Étage | 1 | **`GPIO 10`** | **Digital** (`HIGH/LOW`) | Mode Démo / Test / Filtre Etage |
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
 │  ESP32-C3 SuperMini   │  (Monté sur PCB EasyEDA + Antenne ESP-NOW Canal 1)
 │                       │
 │  [3V3, GND, GPIO 8] ──┼──► Connecteur JST 3P [TACTILE]   (Capteur TTP223)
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
| **`TACTILE`** | 1 | `B3B-XH-A (LF)(SN)` | JST-XH 3 broches | Pin 1: `GND` \| Pin 2: `3V3` \| Pin 3: `GPIO 8` |
| **`RESTO`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 5` |
| **`PETSHOP`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 20` |
| **`RUE`** | 1 | `B2B-XH-A (LF)(SN)` | JST-XH 2 broches | Pin 1: `GND` \| Pin 2: `GPIO 21` |

---

## 🎭 4. Séquence de Démarrage & Programmation Horaire Saisonnière (NTP)

L'horloge interne est synchronisée automatiquement via `pool.ntp.org` sur le fuseau horaire français (`CET-1CEST,M3.5.0,M10.5.0/3`). La saison bascule automatiquement entre **Hiver (Octobre à Mars)** et **Été (Avril à Septembre)** pour s'adapter au coucher du soleil.

### Séquence de démarrage tactile (`GPIO 8`)
1. **Branchement PowerBank :** Le système démarre en veille (`Scénario 0`), seule la veilleuse de maintien 5 % (`Z5`) est active.
2. **1er effleurement sur TTP223 (`GPIO 8`) :** Connexion Wi-Fi → Synchronisation heure NTP → Verrouillage **ESP-NOW Canal 1** → **Clignotement chenillard de 2 secondes sur les 6 candélabres (`GPIO 21`)** confirmant le bon état du circuit → Application immédiate du scénario horaire en cours.
3. **Commandes tactiles locales :**
   * **Appui court (< 1,5 s) :** Passe en mode manuel (temporisé 5 min max) et fait défiler les scénarios.
   * **Appui long (≥ 1,5 s) :** Réactive immédiatement la programmation horaire automatique.

### Grille horaire automatique (Hiver ❄️ / Été ☀️)

| Scénario | Horaires Hiver ❄️ *(Oct. → Mars)* | Horaires Été ☀️ *(Avr. → Sept.)* | État des éclairages |
| :--- | :--- | :--- | :--- |
| **0 — Jour / Nuit** | **22h00 → 18h45** | **23h30 → 20h45** | Tout éteint (`0 %`), maintien veilleuse 5 % sur `Z5` (Détective Étage) pour la PowerBank. |
| **1 — Crépuscule** | **18h45 → 19h30** | **20h45 → 21h30** | Allumage des **6 candélabres** (`Z11`), du **Restaurant** (`Z6`), du **Pet Shop** (`Z10`) et des **enseignes** (`Z1` effet vieille ampoule, `Z7`). |
| **2 — Soirée Animée** | **19h30 → 20h00** | **21h30 → 22h15** | Ouverture du **RDC du Shop** (`Z8`), éclairage du **Bureau du Détective** (`Z5`) et ambiance intérieure au **Palace** (`Z2+Z3`). |
| **3 — Nuit Profonde** | **20h00 → 22h00** | **22h15 → 23h30** | Fermeture du Shop (`Z7`, `Z8`), baisse d'intensité de l'enseigne du Palace (`Z1` à 60 %) et ambiance tamisée dans la rue (`Z11` à 60 %), Resto (`Z6` à 50 %) et Pet Shop (`Z10` à 50 %). |

---

## 📱 5. Pilotage Tactile à Distance via CYD SmartDORMOY (ESP-NOW Canal 1)

Depuis la centrale domotique **CYD** (**Accueil → Maison → Bloc Salon**), l'écran **`SCREEN_MODULAR`** permet de piloter la ville LEGO via des trames ESP-NOW signées **`"LEGO"` (`0x4F47454C`, 7 octets)** sur le **Canal 1**.

* **Sécurité Batterie (Auto-Reset 5 min) :** Tout forçage manuel déclenché depuis le CYD expire automatiquement au bout de **5 minutes** pour économiser la PowerBank et repasser en mode **`AUTO: ON`**.
* **Indicateur Saisonnier :** Icône automatique **Flocon bleu ❄️** (Hiver) ou **Soleil jaune ☀️** (Été) en haut à gauche du bandeau.
* **Sélection Cumulative des Bâtiments × Filtres de Zone :**
  * Touchez une ou plusieurs des **6 icônes vectorielles** (*Palace*, *Detective*, *Resto*, *Shop*, *PetShop*, *Rue x6*) pour les cumuler.
 * Combinez avec les filtres de la barre inférieure : Rdc (rez-de-chaussée uniquement), Etage (étages uniquement), Enseigne (Palace et Shop uniquement), Veille (Nuit profonde 5 min), ou Test (séquence dégressive de vérification matérielle : 100 % pendant 10 s → 50 % jusqu'à 1 min → 10 % jusqu'à 5 min → extinction + maintien veilleuse 5 % sur Z5).

💻 6. Compilation PlatformIO & Flashage ESPTool (ChromeOS Linux)

* **Dossier projet : ~/C3_LightModular/ (source dans src/main_C3_LightModular.cpp).
* **Vitesse console série : 115200 bauds.
* **Commande de compilation + génération du binaire complet fusionné (à flasher à l'adresse 0x0) :
bash cd ~/C3_LightModular && pio run && python3 -m esptool --chip esp32c3 merge_bin -o ~/merged_C3_LightModular_$(date +"%d%m_%H%M").bin --flash_mode dio --flash_size 4MB 0x0 .pio/build/esp32-c3-devkitm-1/bootloader.bin 0x8000 .pio/build/esp32-c3-devkitm-1/partitions.bin 0x10000 .pio/build/esp32-c3-devkitm-1/firmware.bin 

🛠️ 7. État d'Avancement & Prochaines Étapes

* **Définition de l'architecture 3,3V passive (0 MOSFET, 0 relais).
* **Attribution finale des broches de l'ESP32-C3 SuperMini (5 bâtiments + 6 candélabres + capteur tactile GPIO 8).
* **Sélection des connecteurs JST-XH EasyEDA (B2B, B3B, B4B-XH-A) et alimentation USB-C magnétique.
* **Développement et validation complète du firmware (NTP Hiver/Été, chenillard GPIO 21, TTP223 sur GPIO 8, 5 canaux PWM, minuterie 5 min).
* **Intégration de l'écran tactile haute précision SCREEN_MODULAR sur le CYD SmartDORMOY (ESP-NOW Canal 1).
* **Finalisation du routage PCB sur EasyEDA et commande des cartes.
* **Câblage des micro-LEDs dans les Modular et validation finale de l'autonomie sur PowerBank.

🤖 8. Prompt de Réveil (À copier-coller dans un nouvel onglet IA)

"Voici le Wiki complet (V5) de mon projet d'éclairage Modular LEGO sur ESP32-C3 SuperMini piloté par mon CYD SmartDORMOY via ESP-NOW (Canal 1).
Respecte strictement le tableau de pinout (GPIO 8 pour le TTP223 sans pont soudé), la limite matérielle de 5 canaux PWM max (les autres broches en digitalWrite), le verrouillage promiscuité Canal 1 et la minuterie d'économie batterie de 5 minutes sur les forçages manuels.
Je souhaite maintenant travailler sur [indiquer : le routage PCB EasyEDA / l'ajustement d'un scénario / le câblage des LEDs]."