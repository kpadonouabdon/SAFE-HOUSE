# 🏠 Safe House — Système d'alarme anti-intrusion connecté

> Système de surveillance et de contrôle à distance d'une maison, basé sur **Arduino UNO**, un **capteur à ultrasons HC-SR04** et un **module Bluetooth**, piloté depuis une **application Android** créée avec **MIT App Inventor**.

![Prototype final de la maquette Safe House](images/prototype-final.jpeg)

---

## 📑 Sommaire

1. [Présentation](#-présentation)
2. [Fonctionnalités](#-fonctionnalités)
3. [Matériel utilisé](#-matériel-utilisé)
4. [Schéma de branchement](#-schéma-de-branchement)
5. [Fonctionnement du système](#-fonctionnement-du-système)
6. [Application mobile](#-application-mobile)
7. [Code Arduino](#-code-arduino)
8. [Étapes de réalisation](#-étapes-de-réalisation)
9. [Installation et utilisation](#-installation-et-utilisation)
10. [Domaines d'utilisation](#-domaines-dutilisation)
11. [Difficultés rencontrées](#-difficultés-rencontrées)
12. [Améliorations futures](#-améliorations-futures)
13. [Équipe](#-équipe)

---

## 📖 Présentation

**Safe House** est un projet de maison intelligente dont l'objectif est de **sécuriser des biens matériels en l'absence du propriétaire** et de **contrôler l'éclairage à distance**.

Le cœur du système est une carte Arduino UNO qui :

- lit les mesures de distance d'un capteur à ultrasons ;
- envoie l'état de présence (« Présence détectée » / « Aucune présence ») au smartphone du propriétaire via Bluetooth ;
- reçoit les commandes de l'application pour **activer/désactiver manuellement le buzzer** (sirène) et **allumer/éteindre une lampe** via un relais.

Le buzzer sert à avertir l'intrus qu'il se trouve sur une propriété privée, ou à l'effrayer.

## ✨ Fonctionnalités

- 📡 **Détection de présence** par capteur à ultrasons (seuil : 15 cm)
- 📲 **Notification d'état** en temps réel dans l'application (« Aucune présence » / « Présence détectée »)
- 🚨 **Alarme (buzzer)** activée et désactivée manuellement depuis le smartphone
- 💡 **Commande de la lampe** (ON/OFF) via un module relais
- 🔗 **Communication sans fil** par Bluetooth (module HC-06, 9600 bauds)

## 🧰 Matériel utilisé

| Composant | Rôle |
|---|---|
| Carte **Arduino UNO** | Cerveau du système : lit le capteur, reçoit les commandes, pilote buzzer et relais |
| Capteur ultrason **HC-SR04** | Mesure la distance d'un objet sans contact grâce à des ondes sonores inaudibles |
| **Buzzer** | Produit un son lorsqu'il est alimenté |
| Module **Bluetooth HC-06** | Liaison série sans fil entre l'Arduino et le smartphone |
| **Module relais 1 canal** | Interface de puissance : commute la phase (220 V) pour allumer la lampe |
| **Lampe** + **douille** | Éclairage commandé par le relais |
| **Breadboard** + **jumpers** | Réalisation des connexions sans soudure |
| **Pile 9 V** / câble USB | Alimentation du montage |
| Smartphone Android | Interface de contrôle (application Safe House) |
| Maquette (carton, papier) | Prototype de maison pour la démonstration |

> ⚠️ **Sécurité** : le relais commute du **220 V**. Manipulez la partie secteur hors tension et avec précaution (isolation des fils, aucune partie nue accessible).

## 🔌 Schéma de branchement

Brochage utilisé dans le code Arduino :

| Élément | Broche Arduino |
|---|---|
| Relais (lampe) | `D2` |
| Buzzer | `D3` |
| HC-SR04 — **Trig** | `D4` |
| HC-SR04 — **Echo** | `D5` |
| Bluetooth — RX / TX (SoftwareSerial) | `D10` / `D11` |
| Alimentation capteur / modules | `5V` / `GND` |

> 💡 Pensez à croiser les lignes série : **TX du module Bluetooth → RX de l'Arduino** et inversement. Vérifiez que le sens correspond à votre déclaration `SoftwareSerial`.

![Montage électronique](images/montage-electronique-1.jpeg)
![Montage électronique - vue 2](images/montage-electronique-2.jpeg)

## ⚙️ Fonctionnement du système

1. L'Arduino mesure en continu la distance avec le HC-SR04 :
   ```
   distance (cm) = durée de l'écho (µs) × 0,034 / 2
   ```
2. Si `0 < distance ≤ 15 cm`, il envoie **« Présence détectée »** au smartphone par Bluetooth, sinon **« Aucune présence »**.
3. Le propriétaire voit l'état dans l'application et peut décider d'**activer le buzzer** pour avertir l'intrus.
4. Il peut aussi **allumer ou éteindre la lampe** à distance.

### Protocole de commandes Bluetooth

L'application envoie un caractère à l'Arduino :

| Caractère | Action |
|---|---|
| `A` | Allumer la lampe |
| `B` | Éteindre la lampe |
| `C` | Activer le buzzer (bips) |
| `D` | Désactiver le buzzer |

> Le module relais utilisé est **actif à l'état bas** : `LOW` = lampe allumée, `HIGH` = lampe éteinte (d'où l'inversion dans le code).

## 📱 Application mobile

L'application **Safe House – Contrôle & Sécurité** est développée avec **[MIT App Inventor](https://appinventor.mit.edu/)**.

**Écran principal :**

- bouton **« Connectez-vous ici »** : liste les appareils Bluetooth appairés (choisir **HC-06**) ;
- **État du système** : affiche « Aucune présence » ou « Présence détectée » ;
- **ALARME (Sirène)** : boutons `ON` / `OFF` ;
- **LAMPE (Maison)** : boutons `ON` / `OFF`.

**Logique des blocs :**

- `connexionbt.BeforePicking` → remplit la liste avec `BluetoothClient1.AddressesAndNames` ;
- `connexionbt.AfterPicking` → `BluetoothClient1.Connect` à l'adresse choisie ;
- chaque bouton appelle `BluetoothClient1.SendText` avec la lettre correspondante (`A`, `B`, `C`, `D`) ;
- `Clock1.Timer` → si connecté, lit `ReceiveText` et met à jour le label **Presence**.

> 📂 Ajoutez votre fichier `.aia` (export App Inventor) et/ou l'`.apk` dans un dossier `app/` pour que le projet soit reproductible.

## 💻 Code Arduino

- **Langage** : C/C++
- **IDE** : Arduino IDE
- **Bibliothèque** : `SoftwareSerial` (incluse par défaut)

```cpp
#include <SoftwareSerial.h>

const int relayPin = 2;
const int buzzer   = 3;
const int trigPin  = 4;
const int echoPin  = 5;

SoftwareSerial bluet(10, 11); // RX, TX

void setup() {
  pinMode(relayPin, OUTPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  digitalWrite(relayPin, LOW);
  digitalWrite(buzzer, LOW);

  Serial.begin(9600);
  bluet.begin(9600);
}

void loop() {
  if (bluet.available()) {
    char cmd = bluet.read(); // lecture du caractère

    // Allumer la sonnerie
    if (cmd == 'C') {
      for (int i = 0; i < 5; i++) {
        digitalWrite(buzzer, HIGH);
        delay(500);
        digitalWrite(buzzer, LOW);
        delay(500);
      }
      digitalWrite(buzzer, HIGH);
    }

    // Éteindre la sonnerie
    if (cmd == 'D') {
      digitalWrite(buzzer, LOW);
    }

    // Allumer la lampe (relais actif à l'état bas)
    if (cmd == 'A') {
      digitalWrite(relayPin, LOW);
    }

    // Éteindre la lampe
    if (cmd == 'B') {
      digitalWrite(relayPin, HIGH);
    }
  }

  // Mesure de distance
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  float duree = pulseIn(echoPin, HIGH);
  float distance = duree * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println("cm");

  if (distance > 0 && distance <= 15) {
    bluet.println("Présence detectée");
    Serial.println("OUI");
  } else {
    bluet.println("Aucune présence");
  }

  delay(100);
}
```

> La version ci-dessus reprend la logique du code de la documentation technique, avec la séquence de bips écrite sous forme de boucle `for` (plus lisible).

## 🛠️ Étapes de réalisation

**Étape 1 — Assemblage des composants électroniques**
Câblage de l'Arduino, du capteur HC-SR04, du buzzer, du module Bluetooth, du relais et de la lampe sur breadboard.

**Étape 2 — Construction du prototype**
Fabrication d'une maquette de maison (carton, papier brique, fenêtre, porte, jardin, route) dans laquelle le capteur est placé en façade, au niveau de l'entrée.

![Construction de la maquette](images/maquette-construction.jpeg)

**Étape 3 — Programmation et tests**
Écriture du code Arduino, création de l'application sous MIT App Inventor, puis tests de la communication Bluetooth et du contrôle des équipements.

**Résultat final :** voir la photo en tête de ce document.

## 🚀 Installation et utilisation

1. **Cloner** le dépôt :
   ```bash
   git clone https://github.com/<votre-compte>/safe-house.git
   ```
2. **Câbler** le montage selon le [tableau de brochage](#-schéma-de-branchement).
3. **Ouvrir** le code dans l'Arduino IDE, sélectionner la carte *Arduino UNO* et **téléverser**.
   *(Débrancher temporairement les fils RX/TX du Bluetooth si le téléversement échoue.)*
4. **Appairer** le smartphone avec le module Bluetooth **HC-06** (code PIN par défaut : `1234` ou `0000`).
5. **Installer et ouvrir** l'application Safe House, appuyer sur **« Connectez-vous ici »** et choisir **HC-06**.
6. **Contrôler** l'alarme et la lampe avec les boutons `ON` / `OFF` et suivre l'état de présence.

## 🏢 Domaines d'utilisation

- 🏦 Banques
- 🏭 Entreprises
- 🛍️ Boutiques
- 🏛️ Musées
- 🏡 Propriétés privées

## 🧩 Difficultés rencontrées

Lors des tests, un dysfonctionnement initial est apparu entre l'application mobile et le module Bluetooth. Il a été résolu grâce à des recherches et à un travail d'équipe.

## 🔮 Améliorations futures

- Remplacer le Bluetooth par le **Wi-Fi** (ESP8266/ESP32) pour un contrôle **via Internet**
- Ajouter des **notifications automatiques** sur smartphone
- Intégrer une **caméra de surveillance**
- Mettre en place un **enregistrement des événements** (journal d'intrusions)
- Faire varier la fréquence des bips selon la **distance** de l'intrus

## 👥 Équipe

| Nom |
|---|
| **AKPOLI F. Juvence** |
| **KAKPO Josaphat** |
| **SOVI Japhet** |

---

📄 *Pour plus de détails, consultez la [documentation technique complète](DOCUMENTATION_TECHNIQUE.pdf).*
