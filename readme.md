# 🖥️ TP Arduino – Surveillance d’une salle serveur

---

## 🎯 Objectif général

Réaliser un **système de surveillance d’une salle serveur** à l’aide de **deux cartes Arduino Uno communicantes par liaison série**, simulé entièrement sur **Tinkercad**.

Le système permet :
- de **surveiller l’environnement** (température, lumière, présence),
- de **transmettre périodiquement les données**,
- de **détecter et signaler des alarmes**,
- de **configurer des seuils à distance** via un clavier.

---

## 🧩 Architecture du système

| Arduino | Rôle |
|-------|------|
| **Arduino n°1** | Acquisition des capteurs et envoi des données |
| **Arduino n°2** | Interface utilisateur, affichage et gestion des seuils |

Les deux cartes communiquent via une **liaison série filaire (UART)**.

```mermaid
flowchart LR
    %% ===== Arduino 1 : Salle serveur =====
    subgraph A1["Arduino n°1 (Salle serveur)"]
        T["Capteur Température (TMP36)"]
        L["Capteur Luminosité (LDR)"]
        P["Capteur Présence (PIR)"]

        T --> A1_CPU["Microcontrôleur"]
        L --> A1_CPU
        P --> A1_CPU
    end

    %% ===== Arduino 2 : Supervision =====
    subgraph A2["Arduino n°2 (Supervision)"]
        LCD["Écran LCD 16×2 (I2C)"]
        KEY["Clavier matriciel 4×4"]
        LED["LED rouge Alarme"]
        BUZ["Buzzer piezo Alarme"]

        A2_CPU["Microcontrôleur"] --> LCD
        KEY --> A2_CPU
        A2_CPU --> LED
        A2_CPU --> BUZ
    end

    %% ===== Communication série =====
    A1_CPU <-->|"Liaison série UART\n(DATA / ALARM / CFG)"| A2_CPU
```

---

## 🔌 Arduino n°1 – Surveillance de la salle serveur

### 🎛️ Capteurs utilisés
- Capteur de **température** (ex. TMP36)
- Capteur de **luminosité** (LDR)
- Capteur de **présence PIR**

### 🔍 Fonctionnement attendu
- Lire en continu les valeurs des capteurs
- Comparer les mesures aux **seuils reçus depuis Arduino n°2**
- Toutes les **60 secondes**, envoyer un message série contenant :
  - Température
  - Niveau de luminosité
  - État de présence
- En cas de **dépassement de seuil** ou de **détection de présence**, envoyer **immédiatement un message d’alarme** sans attendre la minute suivante

---

## 🖥️ Arduino n°2 – Supervision et interface utilisateur

### 📟 Éléments matériels
- Écran **LCD 16×2** (mode parallèle)
- **Clavier matriciel 4×4**
- **LED rouge** (alarme visuelle)
- **Buzzer piezo** (alarme sonore)

---

### 📊 Fonctionnalités attendues

#### ✅ Réception des données
- Réception des messages envoyés par Arduino n°1
- Analyse des données reçues

#### ✅ Affichage LCD
- Afficher différentes informations selon le choix utilisateur :
  - Température
  - Luminosité
  - Présence
  - État du système (alarmes)

Exemple :
```
Température :
28.0 °C
```

#### ✅ Clavier 16 touches
Le clavier permet :
- de **naviguer entre les données affichées**
- de **configurer les seuils** :
  - Seuil de température min
  - Seuil de température max
  - Seuil de luminosité max (lumière restée allumée)
- de **valider et envoyer les seuils** vers Arduino n°1


#### 🧠 Menu LCD hiérarchique (Arduino n°2)

---

##### 📟 Niveau 1 – Menu principal
```
1: Affichage données
2: Configuration
```

---

##### 📊 Menu 1 – Affichage des données
- 1 → Température
- 2 → Luminosité
- 3 → Présence
- 4 → État alarmes

Exemple LCD :
```
Température :
27.5 °C
```

---

##### ⚙️ Menu 2 – Configuration
- 1 → Seuil température
- 2 → Seuil luminosité
- # → Valider et envoyer

Exemple LCD :
```
Temp max:
30 °C
```

➡️ Après validation :
- envoi du message `CFG`
- affichage confirmation

---

## 🚨 Gestion des alarmes (Arduino n°2)

À la réception d’un message `ALARM` :
- LED rouge **ON**
- Buzzer **ON**
- LCD affiche :
```
!!! ALARME !!!
TEMP : 32.1
```

L’alarme s’arrête :
- par appui sur `*`
- ou retour à des valeurs normales (au choix)

---

## 📡 Protocole de communication série  

### 🎯 Objectif du protocole

Définir un **protocole série simple, robuste et lisible**, permettant :
- l’échange **bidirectionnel** entre deux Arduino,
- la transmission **périodique des données capteurs**,
- l’envoi **immédiat des alarmes**, avec la **valeur ayant déclenché l’alerte**,
- la **configuration des seuils** depuis un menu LCD hiérarchique.

Le protocole est compatible avec une **liaison UART classique (9600 bauds)** et simulable sur **Tinkercad**.

---

### 🔁 Communication série bidirectionnelle

| Sens | Contenu |
|----|--------|
| Arduino 1 → Arduino 2 | Données capteurs + alertes |
| Arduino 2 → Arduino 1 | Seuils configurés |

---


### ⚙️ Paramètres de la liaison série

| Paramètre | Valeur |
|---------|-------|
| Vitesse | 9600 bauds |
| Bits de données | 8 |
| Parité | Aucune |
| Bits de stop | 1 |
| Fin de trame | `\n` (newline) |
| Sens | Bidirectionnel |

---

### 🧱 Structure générale des messages

Chaque message est :
- une **ligne ASCII**
- composée de **champs clé=valeur**
- séparés par des **`;`**
- terminée par `\n`

#### 📐 Format général
```
TYPE;CLE=VALEUR;CLE=VALEUR\n
```

---

### 📤 Messages envoyés par Arduino n°1 → Arduino n°2

---

#### ✅ 1. Message de données périodiques (toutes les 60 s)

**Type :** `DATA`

```
DATA;TEMP=27.5;LUM=420;PIR=0
```

| Champ | Description |
|----|------------|
| TEMP | Température en °C |
| LUM | Luminosité (valeur ADC 0–1023) |
| PIR | 0 = aucune présence, 1 = présence |

---

#### 🚨 2. Message d’alarme (immédiat)

**Type :** `ALARM`

> Envoyé dès qu’un seuil est dépassé ou qu’une présence est détectée.

```
ALARM;SRC=TEMP;VALUE=32.1;TH=30
```

| Champ | Description |
|----|------------|
| SRC | Source de l’alarme (`TEMP`, `LUM`, `PIR`) |
| VALUE | Valeur mesurée ayant déclenché l’alerte |
| TH | Seuil correspondant (si applicable) |

##### Exemple – Lumière restée allumée
```
ALARM;SRC=LUM;VALUE=680;TH=500
```

##### Exemple – Présence détectée
```
ALARM;SRC=PIR;VALUE=1
```

---

### 📥 Messages envoyés par Arduino n°2 → Arduino n°1

---

#### ⚙️ 3. Configuration des seuils

**Type :** `CFG`

```
CFG;TEMP_MIN=15;TEMP_MAX=30;LUM_MAX=500
```

| Paramètre | Description |
|---------|------------|
| TEMP_MIN | Température minimale autorisée (°C) |
| TEMP_MAX | Température maximale autorisée (°C) |
| LUM_MAX | Seuil de luminosité max (lumière allumée) |

➡️ Arduino n°1 doit :
- mémoriser les seuils,
- répondre par un accusé de réception.

---

#### ✅ 4. Accusé de réception (optionnel mais recommandé)

**Type :** `ACK`

```
ACK;CFG=OK
```

---


### 🧪 Robustesse et bonnes pratiques

- Ignorer les messages incomplets
- Vérifier le champ `TYPE`
- Parser avec `strtok()` ou équivalent
- Prévoir des valeurs par défaut si aucun seuil reçu

---

### ✅ Résumé des types de messages

| Type | Sens | Rôle |
|----|----|----|
| DATA | A1 → A2 | Données périodiques |
| ALARM | A1 → A2 | Alerte immédiate |
| CFG | A2 → A1 | Configuration seuils |
| ACK | A1 → A2 | Confirmation |

---

## 🧠 Compétences travaillées

- Lecture de capteurs analogiques et numériques
- Communication série UART
- Structuration de messages
- Affichage LCD
- Gestion d’un clavier matriciel
- Détection d’événements critiques
- Programmation modulaire Arduino

---

## ✅ Contraintes

- Projet **entièrement simulé sous Tinkercad**
- Utilisation de `millis()` (pas de `delay()` pour la temporisation)
- Messages série lisibles et structurés

---

📌 **Livrables attendus**
- Un dossier de pésentation du projet type BTS
- Schéma Tinkercad des deux Arduino
- Code Arduino n°1
- Code Arduino n°2
