<div align="center">

```
███████╗██████╗  ██████╗ ███████╗██╗    ██╗ █████╗ ██████╗ ██████╗ ███████╗███╗   ██╗
██╔════╝██╔══██╗██╔════╝ ██╔════╝██║    ██║██╔══██╗██╔══██╗██╔══██╗██╔════╝████╗  ██║
█████╗  ██║  ██║██║  ███╗█████╗  ██║ █╗ ██║███████║██████╔╝██║  ██║█████╗  ██╔██╗ ██║
██╔══╝  ██║  ██║██║   ██║██╔══╝  ██║███╗██║██╔══██║██╔══██╗██║  ██║██╔══╝  ██║╚██╗██║
███████╗██████╔╝╚██████╔╝███████╗╚███╔███╔╝██║  ██║██║  ██║██████╔╝███████╗██║ ╚████║
╚══════╝╚═════╝  ╚═════╝ ╚══════╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝ ╚══════╝╚═╝  ╚═══╝
```

**IoT Fire Detection & Security System**

![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square)
![Sprint](https://img.shields.io/badge/Sprint-1%20of%204-blue?style=flat-square)
![Team](https://img.shields.io/badge/Team-41%20Engineers-red?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-IoT%20%7C%20LoRaWAN%20%7C%20Docker%20%7C%20React-informational?style=flat-square)
![License](https://img.shields.io/badge/License-Academic-green?style=flat-square)
![School](https://img.shields.io/badge/ENSA%20Safi-Université%20Cadi%20Ayyad-darkred?style=flat-square)

</div>

---

## 🇬🇧 English

### What is EdgeWarden?

**EdgeWarden** is an end-to-end IoT fire detection and alerting system designed for commercial buildings and hotels. It intercepts alarm signals from existing Dahua smoke detectors, transmits them wirelessly over **LoRaWAN radio** — capable of penetrating reinforced concrete floors — and delivers real-time alerts to security personnel in under 3 seconds, via SMS, push notification, and a live web dashboard.

Unlike traditional wired alarm systems, EdgeWarden requires **no infrastructure modification**. It attaches non-invasively to existing certified detectors, preserving their EN14604 compliance, while adding a fully encrypted, tamper-resistant communication layer secured with **AES-128-CTR** and **HMAC-SHA256**.

The system is designed to operate on a **local server infrastructure** — independent of internet connectivity — ensuring alerts reach their destination even during network outages.

---

### Key Features

| Feature | Detail |
|---------|--------|
| 🔥 **Fire Detection** | Non-invasive integration with Dahua Wisualarm detectors |
| 📡 **LoRaWAN Radio** | Long-range signal through reinforced concrete, SF7–SF12 adaptive |
| ⚡ **< 3s Alert Latency** | From smoke detection to SMS received |
| 🔐 **End-to-End Encryption** | AES-128-CTR + HMAC-SHA256 anti-replay protection |
| 📱 **Multi-Channel Alerts** | SMS (Twilio), Push Notifications (FCM), Web Dashboard |
| 🖥️ **Live Dashboard** | React web interface with real-time building floor plan |
| 🔋 **3+ Year Battery Life** | Arduino deep sleep optimization (< 2µA) |
| 🏗️ **Local-First Architecture** | Full local server stack — no cloud dependency |

---

### System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        EDGEWARDEN SYSTEM                        │
├──────────────┬──────────────────┬───────────────────────────────┤
│   EDGE NODE  │     GATEWAY      │         LOCAL SERVER          │
│              │                  │                               │
│  ┌────────┐  │  ┌─────────────┐ │  ┌──────────┐  ┌──────────┐  │
│  │ Dahua  │  │  │ Raspberry   │ │  │Mosquitto │  │InfluxDB  │  │
│  │ Smoke  │──┼─▶│ Pi Gateway  │─┼─▶│  MQTT    │─▶│Time-     │  │
│  │Detector│  │  │ ChirpStack  │ │  │  Broker  │  │series DB │  │
│  └────────┘  │  └─────────────┘ │  └──────────┘  └──────────┘  │
│       │      │                  │        │                       │
│  ┌────────┐  │   LoRaWAN 868MHz │  ┌──────────┐  ┌──────────┐  │
│  │Arduino │  │   AES-128-CTR    │  │ FastAPI  │  │PostgreSQL│  │
│  │+ RFM95W│  │   HMAC-SHA256    │  │  Backend │  │ Database │  │
│  └────────┘  │                  │  └──────────┘  └──────────┘  │
│              │                  │        │                       │
│  Battery     │  TLS / MQTT      │  ┌──────────┐  ┌──────────┐  │
│  > 3 years   │  Encrypted       │  │  React   │  │  Twilio  │  │
│              │                  │  │Dashboard │  │SMS/Push  │  │
│              │                  │  └──────────┘  └──────────┘  │
└──────────────┴──────────────────┴───────────────────────────────┘
```

---

### Technology Stack

**Hardware**
- Arduino Pro Mini (ATmega328P) — Edge Node
- RFM95W LoRa Module — 868 MHz Radio
- Dahua Wisualarm — Smoke Detector (non-invasive integration)
- Raspberry Pi — LoRaWAN Gateway

**Software & Infrastructure**
- `Mosquitto` — Local MQTT Broker (replaces AWS IoT Core)
- `InfluxDB 2.7` — Time-series alert database (replaces Amazon Timestream)
- `PostgreSQL 16` — Structured data & device registry (replaces DynamoDB)
- `FastAPI Python 3.12` — Alert processing backend (replaces AWS Lambda)
- `React 18 + TypeScript` — Real-time web dashboard
- `ChirpStack` — LoRaWAN Packet Forwarder
- `Docker Compose` — Full local orchestration
- `Tailscale` — Secure remote access VPN
- `GitHub Actions` — CI/CD with self-hosted runner

**Security**
- AES-128-CTR encryption on every LoRa frame
- HMAC-SHA256 (4-byte truncated) integrity check
- Monotonic frame counter (EEPROM) — anti-replay protection
- ATmega Lock Bits — hardware key extraction prevention
- TLS mutual authentication — Gateway to MQTT Broker
- UFW + Fail2ban — Server hardening

---

### Project Timeline

| Sprint | Week | Objective |
|--------|------|-----------|
| **Sprint 1** | Week 1 | Foundations — Dev environments, hardware schematics, OS setup, local server stack |
| **Sprint 2** | Week 2 | First Signal — First LoRa packet received end-to-end, AES encryption active |
| **Sprint 3** | Week 3 | Secured Pipeline — Full E2E pipeline, React dashboard v1 live |
| **Sprint 4** | Week 4 | Validation & Go-Live — SLA validation, security pentest, pilot deployment |

---

### Team

**41 engineers** organized in 6 cross-functional squads, following the **Scrum framework** (1-week sprints, 55–70 SP velocity target).

| Squad | Domain | Lead |
|-------|--------|------|
| Squad 1 | Hardware & Embedded Firmware | Laamech Brahim |
| Squad 2 | LoRaWAN Gateway & Edge | Amine Oubenahmed |
| Squad 3 | Local Infrastructure & Backend | Amellah Elmahdi |
| Squad 4 | IoT Cybersecurity Ops | Hafsa Belfassi |
| Squad 5 | Frontend & Alerting | Tzouk Akram |
| Squad 6 | QA Hardware & SRE | Reqasse Mohammed |

**Product Owners & CISO:** Othmane EL MQIDDEM · Ranya Belmaachi

---

### Academic Supervision

> **Mr. Kamel Baraka**
> Chef de Filière — Génie Réseaux et Télécommunications
> ENSA Safi · Université Cadi Ayyad

---

---

## 🇫🇷 Français

### Qu'est-ce qu'EdgeWarden ?

**EdgeWarden** est un système IoT de détection incendie et d'alerte en temps réel, conçu pour les bâtiments commerciaux et les hôtels. Il intercepte les signaux d'alarme des détecteurs de fumée Dahua existants, les transmet sans fil via **radio LoRaWAN** — capable de traverser les dalles en béton armé — et délivre des alertes aux équipes de sécurité en moins de 3 secondes, par SMS, notification push et tableau de bord web en direct.

Contrairement aux systèmes d'alarme filaires traditionnels, EdgeWarden **ne nécessite aucune modification d'infrastructure**. Il se connecte de manière non-invasive aux détecteurs certifiés existants, préservant leur conformité EN14604, tout en ajoutant une couche de communication entièrement chiffrée et sécurisée avec **AES-128-CTR** et **HMAC-SHA256**.

Le système fonctionne sur une **infrastructure serveur locale** — indépendante de la connexion internet — garantissant que les alertes arrivent à destination même en cas de coupure réseau.

---

### Fonctionnalités Clés

| Fonctionnalité | Détail |
|----------------|--------|
| 🔥 **Détection Incendie** | Intégration non-invasive avec les détecteurs Dahua Wisualarm |
| 📡 **Radio LoRaWAN** | Signal longue portée à travers le béton armé, SF7–SF12 adaptatif |
| ⚡ **Latence < 3 secondes** | De la détection fumée à la réception du SMS |
| 🔐 **Chiffrement bout-en-bout** | AES-128-CTR + HMAC-SHA256 protection anti-rejeu |
| 📱 **Alertes Multi-Canal** | SMS (Twilio), Notifications Push (FCM), Tableau de bord web |
| 🖥️ **Dashboard Temps Réel** | Interface React avec plan de bâtiment interactif |
| 🔋 **Autonomie > 3 ans** | Optimisation Deep Sleep Arduino (< 2µA) |
| 🏗️ **Architecture Local-First** | Stack serveur locale complète — sans dépendance cloud |

---

### Stack Technologique

**Matériel**
- Arduino Pro Mini (ATmega328P) — Nœud capteur
- Module LoRa RFM95W — Radio 868 MHz
- Dahua Wisualarm — Détecteur fumée (intégration non-invasive)
- Raspberry Pi — Gateway LoRaWAN

**Logiciel & Infrastructure**
- `Mosquitto` — Broker MQTT local
- `InfluxDB 2.7` — Base de données time-series
- `PostgreSQL 16` — Données structurées & registre capteurs
- `FastAPI Python 3.12` — Backend de traitement des alertes
- `React 18 + TypeScript` — Dashboard web temps réel
- `ChirpStack` — Packet Forwarder LoRaWAN
- `Docker Compose` — Orchestration locale complète
- `Tailscale` — VPN d'accès distant sécurisé

---

### Équipe

**41 ingénieurs** organisés en 6 squads cross-fonctionnelles, suivant le **framework Scrum** (sprints d'1 semaine, vélocité cible 55–70 SP).

**Product Owners & CISO :** Othmane EL MQIDDEM · Ranya Belmaachi

---

### Encadrement Académique

> **M. Kamel Baraka**
> Chef de Filière — Génie Réseaux et Télécommunications
> ENSA Safi · Université Cadi Ayyad

---

<div align="center">

**ENSA Safi · Université Cadi Ayyad · 2025–2026**

*EdgeWarden — Protecting lives through intelligent IoT infrastructure*

</div>
