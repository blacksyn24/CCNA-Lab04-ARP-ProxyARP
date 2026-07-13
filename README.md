# 🔍 Lab 4 — ARP and Proxy ARP

![Cisco](https://img.shields.io/badge/Cisco-CCNA-blue?style=for-the-badge&logo=cisco&logoColor=white)
![PacketTracer](https://img.shields.io/badge/Packet%20Tracer-8.x-orange?style=for-the-badge&logo=cisco)
![Status](https://img.shields.io/badge/Status-✅%20Completed-brightgreen?style=for-the-badge)
![Lab](https://img.shields.io/badge/101%20Labs-Lab%204-purple?style=for-the-badge)
![ARP](https://img.shields.io/badge/ARP-Proxy%20ARP-red?style=for-the-badge)

---

## 📋 Description

Quatrième lab du livre **101 Labs Cisco CCNA (200-301)**.
L'objectif est de comprendre le fonctionnement d'**ARP**
et du **Proxy ARP** sur des routeurs Cisco. R2 joue le rôle
d'intermédiaire entre R1 et R3 en répondant aux requêtes
ARP à la place de R3.

### Objectifs
- ✅ Configurer les **hostnames** sur R1, R2 et R3
- ✅ Configurer les **interfaces Gigabit** sur les 3 routeurs
- ✅ Configurer des **routes statiques** par défaut
- ✅ Analyser le **cache ARP** sur R1
- ✅ Comprendre le **Proxy ARP** en action

---

## 📖 Théorie

### ARP (Address Resolution Protocol)
```
Problème :
→ Vous connaissez l'IP de destination
→ Mais pas son adresse MAC !
→ Sans MAC impossible d'envoyer la trame

Solution :
→ PC envoie broadcast "Qui a l'IP X.X.X.X ?"
→ Propriétaire répond "C'est moi, voici ma MAC"
→ Cache ARP mis à jour
→ Trame envoyée avec la bonne MAC ✅
```

### Proxy ARP
```
→ R2 répond aux requêtes ARP à la place de R3
→ R1 voit R3 dans son cache ARP
  mais avec la MAC de R2 !
→ R2 transmet ensuite les paquets vers R3
→ R1 ne sait pas que R2 est intermédiaire
```

---

## 🖥️ Équipements

| Équipement | Modèle | Nom | Rôle |
|-----------|--------|-----|------|
| 🔀 Routeur | Cisco 2911 | R1 | Client |
| 🔀 Routeur | Cisco 2911 | R2 | Proxy ARP |
| 🔀 Routeur | Cisco 2911 | R3 | Destination |

---

## 🗺️ Topologie

```
[R1]──Gig0/0────Gig0/0──[R2]──Gig0/1────Gig0/1──[R3]
     10.0.0.1  10.0.0.2       192.168.1.1  192.168.1.2
     10.0.0.0/8               192.168.1.0/24
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/859591df-b586-4afb-b967-10c3d7fa9369" />


---

## 📊 Plan d'adressage

| Interface | IP | Réseau | Routeur |
|-----------|-----|--------|---------|
| Gig0/0 | 10.0.0.1 | 10.0.0.0/8 | R1 |
| Gig0/0 | 10.0.0.2 | 10.0.0.0/8 | R2 |
| Gig0/1 | 192.168.1.1 | 192.168.1.0/24 | R2 |
| Gig0/1 | 192.168.1.2 | 192.168.1.0/24 | R3 |

---

## ⚙️ Configuration complète

### 🔧 Task 1 — Hostnames

```cisco
! Sur R1
enable
configure terminal
hostname R1
end

! Sur R2
enable
configure terminal
hostname R2
end

! Sur R3
enable
configure terminal
hostname R3
end
```

---

### 🔧 Task 2 — Configuration R1

```cisco
enable
configure terminal
hostname R1

interface gig0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 10.0.0.2

end
write
```

---

### 🔧 Task 2 — Configuration R2

```cisco
enable
configure terminal
hostname R2

interface gig0/0
ip address 10.0.0.2 255.0.0.0
no shutdown
exit

interface gig0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

end
write
```

---

### 🔧 Task 2 — Configuration R3

```cisco
enable
configure terminal
hostname R3

interface gig0/1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 192.168.1.1

end
write
```

---

### 🔧 Task 3 — Vérifications ARP

#### 1. Cache ARP sur R1

```cisco
R1# show arp
```

**Résultat attendu :**
```
Protocol  Address       Age  Hardware Addr   Type  Interface
Internet  10.0.0.1       -   xxxx.xxxx.xxxx  ARPA  Gig0/0  ← R1 lui-même
Internet  10.0.0.2      10   xxxx.xxxx.xxxx  ARPA  Gig0/0  ← R2
Internet  192.168.1.2    5   xxxx.xxxx.xxxx  ARPA  Gig0/0  ← R3 via Proxy ARP !
```

#### 2. Interfaces

```cisco
R1# show ip interface brief
R2# show ip interface brief
R3# show ip interface brief
```

#### 3. Routes

```cisco
R1# show ip route
R2# show ip route
R3# show ip route
```

---

## 🧪 Tests

```cisco
R1# ping 192.168.1.2
R1# show arp
R3# ping 10.0.0.1
R3# show arp
```

---

## ❓ Questions d'analyse

```
1. Dans show arp sur R1 :
   → Quelle est la MAC de R3 ?
   → C'est la MAC de R2 ! (Proxy ARP)

2. Le "-" dans la colonne Age :
   → C'est l'adresse propre du routeur
   → Elle n'expire jamais

3. Pourquoi R3 a la même entrée que R2 ?
   → R2 a répondu à la place de R3
   → C'est le Proxy ARP en action !
```

---

## 💡 Points clés à retenir

| 🔑 Commande | 📖 Rôle |
|-------------|---------|
| `show arp` | Affiche le cache ARP |
| `show ip arp` | Alternative à show arp |
| `ip route 0.0.0.0 0.0.0.0 X.X.X.X` | Route par défaut |
| `show ip route` | Table de routage |
| `show ip interface brief` | Statut des interfaces |

---

## 📊 Comparatif Labs 1 à 4

| | Lab 1 | Lab 2 | Lab 3 | Lab 4 |
|---|---|---|---|---|
| **Protocole** | IPv4 | IPv6 | IPv6 Auto | IPv4 |
| **Interface** | Serial | Serial | FastEthernet | Gigabit |
| **Notion clé** | Subnetting | IPv6 | SLAAC/EUI-64 | ARP/Proxy |
| **Commande clé** | show ip int brief | show ipv6 int brief | show ipv6 neighbors | show arp |

---

## 🛠️ Outils

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.x-orange?style=flat-square&logo=cisco)
![GNS3](https://img.shields.io/badge/GNS3-2.x-green?style=flat-square)
![Cisco IOS](https://img.shields.io/badge/Cisco%20IOS-15.x-blue?style=flat-square)
![GitHub](https://img.shields.io/badge/GitHub-black?style=flat-square&logo=github)

---

## 👨‍💻 Auteur

**Urbain Sedami Landjidé**
🎓 Étudiant en 2ème année — Licence Professionnelle
📡 Réseaux Informatique Mobilité Sécurité (RMS)
🏫 Cisco Networking Academy
📍 Cotonou, Bénin 🇧🇯

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connecter-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/urbain-sedami-landjide-9b49043a8/)

---

## 📄 Licence

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Libre d'utilisation pour l'apprentissage et la formation réseau.
