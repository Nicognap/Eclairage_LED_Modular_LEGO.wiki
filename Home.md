Welcome to the Eclairage_LED_Modular_LEGO wiki!

# 🏙️ Éclairage Intelligent Modular LEGO — ESP32-C3 SuperMini

> **Note pour l'assistant IA (Contexte de reprise) :** Ce document décrit l'architecture matérielle et logicielle d'un projet d'éclairage automatisé pour une rue de bâtiments Modular LEGO. L'ensemble fonctionne en **3,3V direct** sans carte de puissance intermédiaire (pas de relais, pas de MOSFET externe) grâce à l'utilisation de micro-LEDs basse consommation pilotées directement par les broches GPIO d'un **ESP32-C3 SuperMini**.

---

## 📋 1. Architecture & Contraintes Techniques

* **Microcontrôleur :** ESP32-C3 SuperMini (logique 3,3V, format ultra-compact).
* **Alimentation :** PowerBank 5V via port USB-C (avec vigilance sur la mise en veille automatique si consommation trop faible) ou chargeur secteur USB 5V.
* **Type d'éclairage :** Micro-LEDs de modélisme (SMD 0603 ou 0805) pré-câblées en 3V (avec résistance intégrée, consommation ~5 à 15 mA par LED).
* **Intégration physique :** Les fils émaillés passent entre les tenons LEGO sans déformer les briques.
* **Règle électrique stricte :** Maximum 1 à 2 micro-LEDs en parallèle par broche GPIO (limite de sécurité : 20 mA par broche). Les broches de démarrage (`GPIO 2`, `GPIO 8`, `GPIO 9`) sont volontairement exclues pour garantir un boot fiable.

---

## 🔌 2. Plan de Câblage (Pinout Exact — 9 Zones)

Toutes les masses (`GND` / fils noirs) des 9 zones sont regroupées sur un bus commun relié à l'unique broche **GND** de l'ESP32-C3 SuperMini.

| ID | Bâtiment Modular | Zone d'éclairage | Broche ESP32-C3 | Type d'effet souhaité |
| :--- | :--- | :--- | :--- | :--- |
| **Z1** | **Palace Cinema** (10232) | Enseigne extérieure | `GPIO 0` | Scintillement léger façon néon / clignotement |
| **Z2** | **Palace Cinema** (10232) | Intérieur RDC | `GPIO 1` | Allumage progressif (PWM) |
| **Z3** | **Palace Cinema** (10232) | Intérieur Étage | `GPIO 3` | Extinction pendant les séances |
| **Z4** | **Bureau du Détective** (10246) | Intérieur RDC | `GPIO 4` | Éclairage fixe chaleureux |
| **Z5** | **Bureau du Détective** (10246) | Intérieur Étage | `GPIO 5` | Veille tardive (scénario nuit) |
| **Z6** | **Restaurant Parisien** (10243) | Intérieur RDC | `GPIO 6` | Allumage prioritaire en soirée (2 LEDs parallèles) |
| **Z7** | **Magasin / Shop** | Enseigne extérieure | `GPIO 7` | Allumage continu en soirée |
| **Z8** | **Magasin / Shop** | Intérieur RDC | `GPIO 10` | Éclairage commercial (éteint la nuit) |
| **Z9** | **Magasin / Shop** | Intérieur Étage | `GPIO 20` (RX) | Éclairage résidentiel |
| *Libre* | *Extension future (ex: Lampadaires)* | *Rue* | `GPIO 21` (TX) | *En réserve* |

---

## 🎭 3. Scénarios d'Automatisation Prévus

L'objectif est de piloter la ville à distance (via Wi-Fi / page web locale / ESPHome ou serveur web embarqué Arduino) selon des cycles de vie réalistes :

1. **Mode Jour :** Toutes les zones éteintes (`0%`).
2. **Fin d'après-midi / Crépuscule :** Allumage des enseignes extérieures (`Z1`, `Z7`) et du Restaurant Parisien (`Z6`).
3. **Soirée animée :** Allumage des commerces (`Z8`) et du cinéma (`Z2`, `Z3`).
4. **Nuit profonde :** Extinction des commerces (`Z8`), baisse d'intensité des enseignes, maintien d'une ambiance tamisée chez le Détective (`Z5`) et dans les appartements (`Z9`).
5. **Mode Manuel / Démo :** Contrôle individuel de chaque zone via interface web sur smartphone.

---

## 🛠️ 4. État d'Avancement & Prochaines Étapes

- [x] Définition de l'architecture 3,3V sans relais/MOSFET.
- [x] Cartographie complète des 9 zones sur les broches saines de l'ESP32-C3 SuperMini.
- [ ] Choix final de l'environnement logiciel (**Arduino IDE / C++** avec interface Web embarquée OU **ESPHome** pour Home Assistant).
- [ ] Écriture et téléversement du code de test des 9 broches en PWM.
- [ ] Câblage physique et tests d'autonomie / maintien de charge sur la PowerBank.

---

## 🤖 5. Prompt de Réveil (À copier-coller dans un nouvel onglet IA)

> *"Voici le README de mon projet d'éclairage Modular LEGO sur ESP32-C3 SuperMini. Lis attentivement le tableau de pinout et les contraintes matérielles. Pour la suite, je souhaite que tu me génères [indiquer ici : le code complet Arduino avec page web Wi-Fi / la configuration YAML ESPHome / le schéma de soudure du bus GND]."*
