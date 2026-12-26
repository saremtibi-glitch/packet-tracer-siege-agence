# Projet Cisco Packet Tracer : Interconnexion Siège & Agence

Architecture réseau d'une entreprise reliant un **Siège social** (segmenté en VLANs) à une **Agence distante** (avec accès Wi-Fi), le tout appuyé par un **serveur central** gérant le DHCP, le DNS et un site web interne.

![Architecture réseau](./architecture.png)

## 🎯 Objectifs du projet
- Segmenter le réseau du Siège en **VLANs** (Direction, Vendeurs, IT, Serveurs).
- Mettre en place le routage Inter-VLAN (**Router-on-a-Stick**).
- Interconnecter deux sites distants via un **routage statique**.
- Centraliser l'attribution des adresses IP (**DHCP**) avec `ip helper-address`.
- Déployer un site intranet accessible par nom de domaine (**HTTP / DNS**).

## 🗺️ Plan d'adressage IP

| Zone / Groupe | VLAN | Réseau | Passerelle (Routeur) | Masque |
| :--- | :--- | :--- | :--- | :--- |
| **Direction** | VLAN 10 | `192.168.10.0/24` | `192.168.10.1` | `255.255.255.0` |
| **Vendeurs** | VLAN 20 | `192.168.20.0/24` | `192.168.20.1` | `255.255.255.0` |
| **Informaticiens (IT)** | VLAN 30 | `192.168.30.0/24` | `192.168.30.1` | `255.255.255.0` |
| **Serveur Central** | VLAN 99 | `192.168.40.0/24` | `192.168.40.1` | `255.255.255.0` |
| **Agence (Bureau distant)** | VLAN 1 | `192.168.50.0/24` | `192.168.50.1` | `255.255.255.0` |
| **Liaison WAN (2 routeurs)** | — | `10.0.0.0/30` | Siège: `10.0.0.1` / Agence: `10.0.0.2` | `255.255.255.252` |

- **Serveur Central (`Serveur-Central`)** : `192.168.40.10` (DHCP, DNS, HTTP)
- **Site interne** : `http://site.entreprise.local`

## 🛠️ Équipements utilisés
- **2 Routeurs** Cisco 2911 (`R-Siege`, `R-Agence`)
- **2 Switches** Cisco 2960 (`SW-Siege`, `SW-Agence`)
- **1 Serveur** (`Serveur-Central`)
- **9 PC**, **1 Point d'accès Wi-Fi** (`WiFi-Agence`), **1 Smartphone**

## ▶️ Comment tester
1. Ouvrir le fichier `.pkt` dans **Cisco Packet Tracer**.
2. Vérifier que les PC (Siège et Agence) et le Smartphone obtiennent une adresse IP en **DHCP**.
3. Tester la connectivité (`ping`) entre un PC de l'Agence et le Serveur (`192.168.40.10`).
4. Ouvrir le navigateur sur un appareil de l'Agence et accéder à `http://site.entreprise.local`.
5.
