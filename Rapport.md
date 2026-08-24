# Rapport de projet : Sécurité des réseaux - Novatech SARL

**Client :** Novatech SARL  
**Cours :** Sécurité des réseaux (Examen pratique - seconde session)  
**Groupe :** Julien Willems, Marie Pierrard, Gaylor Lamand, Bastien Eloin                                                                                     
**Date :** 24 aout  

---

## 1. Introduction et analyse des besoins

La société Novatech SARL est une PME de 180 employés spécialisée dans la fabrication de matériel électronique. L'entreprise est répartie sur deux sites :
* **Le Siège (Maison mère) :** Il regroupe les services administratifs, commerciaux, la majorité du département R&D, l'équipe IT et le datacenter (virtualisé sous Proxmox). Ce site dispose d'une connexion fibre.
* **Le Site de Production & Entrepôt :** Il comprend la chaîne d'assemblage, la logistique et une partie de la R&D. Il est connecté via une liaison xDSL.

L'infrastructure actuelle, composée de matériel grand public, n'est plus adaptée aux besoins de sécurité de l'entreprise. L'objectif de ce projet est de concevoir une nouvelle architecture réseau segmentée et sécurisée. Celle-ci doit notamment permettre d'isoler strictement la R&D, de supporter le lancement d'un site e-commerce respectant la norme PCI-DSS, et d'assurer une connexion chiffrée entre les deux sites et pour les travailleurs nomades.

---

## 2. Topologie globale et segmentation

Afin de réduire la surface d'attaque et de limiter la propagation en cas d'intrusion, le réseau a été segmenté en plusieurs VLANs. Par ailleurs, conformément au cahier des charges, le protocole IPv6 a été désactivé sur l'ensemble des équipements.

**Topologie logique globale :**
<img alt="image" src="https://github.com/user-attachments/assets/e64016f1-6b37-47b1-871e-652e79712349" />

### 2.1 Plan d'adressage du siège (10.10.0.0/16)

| VLAN | NOM | RESEAU | DESCRIPTION |
|:---:|---|---|---|
| **10** | Administration | `10.10.10.0/24` | Postes des employés administratifs (RH, direction, comptabilité) |
| **20** | R&D | `10.10.20.0/24` | Ingénieurs R&D, prototypes et développement |
| **30** | Commerce | `10.10.30.0/24` | Equipe commerciale |
| **50** | DMZ | `10.10.50.0/24` | Serveurs accessibles depuis internet |
| **70** | WiFi invité | `10.10.70.0/24` | Réseau WiFi isolé pour les visiteurs |
| **99** | IT / Management | `10.10.99.0/24` | Administration des équipements réseau |
| **100** | Security | `10.10.100.0/24` | Caméras de surveillance et alarmes |
| **200** | DataCenter | `10.10.200.0/24` | Active Directory, ERP, CRM, NAS |

### 2.2 Plan d'adressage du site de production (10.20.0.0/16)

| VLAN | NOM | RESEAU | DESCRIPTION |
|:---:|---|---|---|
| **10** | Administration | `10.20.10.0/24` | Postes administratifs |
| **20** | R&D | `10.20.20.0/24` | Ingénieurs R&D |
| **40** | Production | `10.20.40.0/24` | Chaîne d'assemblage informatisée et gestion des stocks |
| **45** | Industrial | `10.20.45.0/24` | Automates et équipements industriels |
| **99** | IT / Management | `10.20.99.0/24` | Administration des équipements réseau |
| **100** | Security | `10.20.100.0/24` | Caméras de surveillance et alarmes |


## 3. Architecture du datacenter

Le datacenter, hébergé au siège, est divisé en deux grandes zones contrôlées par le pare-feu.

**Topologie logique du datacenter :**

<img alt="topologiquedatacenter" src="https://github.com/user-attachments/assets/b79802a5-c741-47e5-99bb-23c55a1501a1" />


**Topologie physique du datacenter :**

<img alt="Topologie_Secu-Topologie_Physique" src="https://github.com/user-attachments/assets/64dba7ef-0e3f-4d91-8d86-138c5de09e74" />



### Séparation des zones
1. **La DMZ (Zone exposée) :** Elle héberge les services accessibles depuis Internet, comme le Reverse Proxy, le DNS public, et les serveurs Web. Le serveur e-commerce est placé dans un VLAN isolé au sein de cette DMZ pour respecter les contraintes PCI-DSS (accès limité au HTTPS via le Reverse Proxy).
2. **La Zone Interne :** Elle regroupe les services critiques (Active Directory, ERP, CRM) et les machines virtuelles de test de la R&D. Cette zone n'est pas accessible directement depuis l'extérieur.

---

## 4. Diagramme des flux et règles de filtrage

Le diagramme ci-dessous illustre les principaux flux traversant notre infrastructure, en mettant en évidence le rôle central du pare-feu et du tunnel VPN IPsec. La règle de base appliquée sur nos équipements est un refus par défaut (**Deny All**). Les flux sont ensuite autorisés au cas par cas.

<img alt="Topologie_Secu-Flux drawio" src="https://github.com/user-attachments/assets/316e9690-ad7b-42b2-a731-24f9d051694c" />


### Matrice des principaux flux réseau

| COULEUR | NOM DU FLUX | Source (IP : Port) | Destination (IP : Port) | DESCRIPTION |
|:---:|---|---|---|---|
| **Vert** | Sortie Web R&D | `10.10.20.x` | Internet (80, 443) | Les postes du VLAN R&D accèdent à Internet via le pare-feu. Seuls les flux Web (HTTP/HTTPS) autorisés sont transmis. |
| **Noir** | Wifi Invités (Guest) | `10.10.70.x` | Internet (80, 443) | Réseau WiFi isolé destiné aux visiteurs. Accès Internet uniquement, sans communication avec les réseaux internes de l'entreprise. |
| **Rouge** | Accès client E-commerce | Internet : Publique | DMZ - Serveur Web (`10.10.50.x : 443`) | Le Pare-feu redirige les clients Internet vers le serveur Web en DMZ. Le LAN interne reste invisible. |
| **Jaune** | Accès industrial datacenter | `10.20.45.x` | Data Center - Proxmox / ERP / CRM (`10.10.200.x`) | Flux métier critique. Traverse le tunnel VPN IPsec établi sur la liaison xDSL entre l'Entrepôt et le Siège (Routage pur). |
| **Violet** | Accès commerciaux datacenter | `10.10.30.x` | Data Center - Proxmox / Active Directory, ERP, CRM (`10.10.200.x`) | Les postes du service Commercial accèdent aux applications métier (ERP, CRM, Active Directory) hébergées dans le datacenter. |


* **Isolement de la R&D :** Le département R&D manipule des données sensibles (prototypes, code source). Son VLAN est isolé : aucun accès direct à Internet n'est permis et les communications vers les autres VLANs administratifs sont bloquées.
* **Wi-Fi Invités :** Le VLAN Guest (70) a uniquement l'autorisation d'accéder à Internet. Tout trafic à destination du réseau interne est rejeté.
* **Administration :** Pour configurer les équipements réseau et les serveurs, l'équipe IT doit obligatoirement passer par des serveurs de rebond (Jump Servers) situés dans des VLANs de management dédiés.

---

## 5. Preuve de Concept (POC)

Pour valider le fonctionnement de notre architecture de manière opérationnelle, nous avons réalisé une maquette virtuelle sous **GNS3**. Nous avons ciblé nos tests sur les aspects critiques de la topologie :
* **Test d'isolation R&D :** Vérification que les requêtes ping depuis le VLAN R&D vers Internet ou d'autres VLANs sont bien bloquées par les listes de contrôle d'accès (ACL).
* **Accès DMZ :** Vérification du bon acheminement du trafic entrant (Internet vers Reverse Proxy) en HTTP/HTTPS.
* **Routage Inter-VLAN :** Validation des communications autorisées par nos commutateurs de niveau 3 (ex: Admin vers AD/ERP).
* **VPN Site-to-Site :** Vérification de l'établissement du tunnel IPsec et validation du trafic chiffré entre le réseau du siège et celui de l'atelier de production.
---

## 6. Propositions d'évolutions (Hors Contexte)

Bien que ces éléments ne fassent pas partie des livrables techniques du POC, nous avons identifié plusieurs points essentiels pour pérenniser l'infrastructure :

**1. Stratégie de sauvegarde et de reprise après incident**
* Une analyse d'impact doit déterminer la perte de données maximale admissible (RPO) et la durée maximale d'interruption admissible (RTO) pour chaque service.
* Les services critiques sont l'annuaire, l'ERP/CRM, l'e-commerce et les VMs R&D.
* Nous recommandons des sauvegardes régulières, une copie sur un support distinct, une copie hors site ou hors ligne et des exercices de restauration.
* Ces mesures permettent de maintenir l'activité malgré un problème, et de reconstruire et remettre en route le système après un sinistre plus rapidement.

**2. Plan de monitoring, logging centralisé et gestion des incidents**
* Les journaux du firewall, des équipements réseau, des hyperviseurs Proxmox, du VPN et des serveurs devraient être centralisés afin de faciliter la surveillance et l'analyse des incidents.
* Des alertes pourraient être configurées pour détecter les connexions refusées répétées, les erreurs d'authentification, les anomalies VPN, les changements de configuration et l'indisponibilité des services.
* La synchronisation de l'heure via NTP serait également importante afin que tous les équipements utilisent une référence temporelle commune, ce qui permettrait de remettre les événements dans le bon ordre lors de l'analyse des journaux.
* En cas d'incident, l'équipe IT devrait identifier l'événement, isoler la machine ou le VLAN concerné, analyser les journaux, restaurer le service si nécessaire et documenter l'incident.

**3. Partage centralisé**
* Un partage centralisé pourrait être placé dans le VLAN Services internes.
* Les droits seraient appliqués selon les rôles des utilisateurs, conformément au principe du moindre privilège.
* Les données R&D seraient séparées des données administratives et commerciales, et seuls les membres autorisés du département R&D pourraient y accéder.
* Le partage ne serait pas exposé à Internet et les accès seraient contrôlés par l'annuaire.

**4. Politiques de mise à jour**
* Une politique de maintenance doit reposer sur un inventaire des équipements, l'identification des vulnérabilités et une priorisation selon leur criticité.
* Les composants exposés à Internet, comme le firewall, le VPN, le serveur web et le site e-commerce, sont prioritaires.
* Les mises à jour sont d'abord testées lorsque cela est possible, puis déployées durant une fenêtre de maintenance.
* Une sauvegarde de la configuration et une procédure de retour arrière doivent être prévues.

---

## 7. Annexes techniques


Voici les extraits de configuration de nos équipements principaux, démontrant le routage, le filtrage (ACL) et le durcissement (DHCP Snooping, Port-Security).

### 7.1 Switch couche 3 - Siège (MSW-HQ-01)
*Ce switch L3 gère le routage inter-VLAN côté siège (partie gauche).*


```cisco
! Configuration MSW-HQ-01
hostname MSW-HQ-01
!
no ip domain lookup
ip domain name novatech.lab
!
spanning-tree vlan 10 priority 8192
spanning-tree vlan 20 priority 8192
spanning-tree vlan 30 priority 8192
spanning-tree vlan 99 priority 16384
spanning-tree vlan 100 priority 16384
spanning-tree vlan 200 priority 16384
!
interface FastEthernet1/10
 description "-> FW-HQ-01"
 no switchport
 ip address 10.10.0.250 255.255.255.252
 duplex full
 speed 100
!
interface Vlan10
 description "ADMINISTRATION"
 ip address 10.10.10.252 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.254
 standby 10 priority 105
 standby 10 preempt
 standby 10 track FastEthernet1/10
 ip access-group VLAN10-IN in
!
interface Vlan20
 description "R&D"
 ip address 10.10.20.252 255.255.255.0
 standby version 2
 standby 20 ip 10.10.20.254
 standby 20 priority 105
 standby 20 preempt
 standby 20 track FastEthernet1/10
 ip access-group VLAN20-IN in
!
! (Configuration HSRP similaire pour les VLANs 30, 99, 100, 200)
!
router ospf 1
 log-adjacency-changes
 network 10.10.0.0 0.0.255.255 area 0
!
ip route 0.0.0.0 0.0.0.0 10.10.0.253
!
!
ip access-list extended VLAN10
 deny   ip 10.10.10.0 0.0.0.255 10.10.20.0 0.0.0.255
 deny   ip 10.10.10.0 0.0.0.255 10.10.30.0 0.0.0.255
 deny   ip 10.10.10.0 0.0.0.255 10.10.70.0 0.0.0.255
 deny   ip 10.10.10.0 0.0.0.255 10.10.100.0 0.0.0.255
 permit ip any any
!
ip access-list extended VLAN70
 deny   ip 10.10.70.0 0.0.0.255 10.10.10.0 0.0.0.255
 deny   ip 10.10.70.0 0.0.0.255 10.10.20.0 0.0.0.255
 deny   ip 10.10.70.0 0.0.0.255 10.10.30.0 0.0.0.255
 deny   ip 10.10.70.0 0.0.0.255 10.10.50.0 0.0.0.255
 deny   ip 10.10.70.0 0.0.0.255 10.10.100.0 0.0.0.255
 deny   ip 10.10.70.0 0.0.0.255 10.10.200.0 0.0.0.255
 permit ip any any
```
### 7.2 Switch couche 3 - Atelier/Production (MSW-PS-01)

```
! Configuration MSW-PS-01
hostname MSW-PS-01
!
interface FastEthernet1/10
 description *** LINK TO FIREWALL ***
 no switchport
 ip address 10.20.0.254 255.255.255.0
 duplex full
 speed 100
!
interface Vlan10
 description ADMINISTRATION
 ip address 10.20.10.254 255.255.255.0
 ip access-group VLAN10
!
interface Vlan20
 description R&D
 ip address 10.20.20.254 255.255.255.0
 ip access-group VLAN20
!
! (Interfaces SVI pour VLANs 40, 45, 99, 100)
!
ip route 0.0.0.0 0.0.0.0 10.20.0.253
!
! --- ACLs de sécurité---
ip access-list extended
 deny   ip 10.20.0.0 0.0.255.255 10.20.0.0 0.0.255.255
 permit ip any any
!
ip access-list extended VLAN10
 deny   ip 10.20.10.0 0.0.0.255 10.20.20.0 0.0.0.255
 deny   ip 10.20.10.0 0.0.0.255 10.20.40.0 0.0.0.255
 deny   ip 10.20.10.0 0.0.0.255 10.20.45.0 0.0.0.255
 deny   ip 10.20.10.0 0.0.0.255 10.20.99.0 0.0.0.255
 deny   ip 10.20.10.0 0.0.0.255 10.20.100.0 0.0.0.255
 permit ip any any
!
! (ACLs similaires appliquées pour restreindre les VLANs 20, 40, 45 et 100)
```
### 7.3 Switch couche 2 - Accès Siège (SW-HQ-10)

```
! Configuration SW-HQ-10
hostname SW-HQ-10
!
! --- Sécurisation Niveau 2 ---
ip arp inspection vlan 10
ip dhcp snooping vlan 10
no ip dhcp snooping information option
ip dhcp snooping
!
interface GigabitEthernet0/0
 switchport trunk allowed vlan 10,99
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport port-security mac-address sticky
 ip arp inspection trust
 ip dhcp snooping trust
!
interface GigabitEthernet3/3
 switchport access vlan 10
 switchport mode access
 switchport nonegotiate
 switchport port-security mac-address sticky
!
interface Vlan99
 description MANAGEMENT
 ip address 10.10.99.200 255.255.255.0
!
ip default-gateway 10.10.99.254
!
! --- Désactivation de ports inutilisés ---
interface GigabitEthernet0/2
 shutdown
! (Les autres ports non connectés sont également administrativement éteints)
```


### 7.4 Règles de pare-feu

Voici la retranscription des règles de filtrage principales appliquées sur nos équipements.

#### FW-HQ-01 (Pare-feu principal siège)

**Interface DMZ (VLAN 120)**
| ID | Source | Destination | Protocole/Port | Interface | Action / Description |
|:---:|---|---|---|:---:|---|
| D01 | DMZ_NET | APP_NET | TCP 443 (HTTPS) | DMZ | **ALLOW** – DMZ → APP (Reverse proxy vers API interne) |

**Interface LAN (Trafic Utilisateurs)**
| ID | Source | Destination | Protocole/Port | Interface | Action / Description |
|:---:|---|---|---|:---:|---|
| L01 | GUEST_NET | EVERYONE_EXCEPT_GUEST | Any | LAN | **DENY** – Invités isolés, aucun accès aux autres réseaux. |
| L02 | USER_NETS | APP_NET | TCP 443 (HTTPS) | LAN | **ALLOW** – Accès des utilisateurs internes vers ERP/CRM. |
| L03 | USER_NETS | APP_NET | TCP 636 (LDAPS) | LAN | **ALLOW** – LDAP sécurisé vers l'Active Directory. |
| L04 | USER_NETS | APP_NET | TCP/UDP 53 (DNS) | LAN | **ALLOW** – Résolution DNS interne via AD. |
| L05 | RD_NET | RDLAB_NET | TCP 22 (SSH) | LAN | **ALLOW** – Accès R&D vers VMs labo en SSH. |
| L06 | RD_NET | RDLAB_NET | TCP 3389 (RDP) | LAN | **ALLOW** – Accès R&D vers VMs labo en RDP. |
| L07 | IT_NET | JUMP_ADMIN | TCP 22, 443, 3389| LAN | **ALLOW** – Accès de l'IT vers le bastion d'administration. |
| L08 | Any | Any | Any | LAN/WAN | **DENY** – Règle implicite par défaut (Deny All). |

#### FW-DC-01 (Pare-feu datacenter)

**Interface WAN (Entrée du datacenter)**
| ID | Source | Destination | Protocole/Port | Interface | Action / Description |
|:---:|---|---|---|:---:|---|
| W01 | RFC 1918 networks | * | Any | WAN | **DENY** – Bloquer réseaux privés non autorisés. |
| W02 | Reserved / Bogon | * | Any | WAN | **DENY** – Bloquer adresses bogon en WAN. |

**Interface LAN (Serveurs)**
| ID | Source | Destination | Protocole/Port | Interface | Action / Description |
|:---:|---|---|---|:---:|---|
| L01 | EMP_NET | APP_NET | TCP 135, 88 | LAN | **ALLOW** – Services RPC et Kerberos vers l'AD. |
| L02 | RD_NET | RDLAB_NET | TCP 22, 3389, 443 | LAN | **ALLOW** – Accès complet (SSH, RDP, HTTPS) de la R&D vers son labo. |
| L03 | Any | Any | Any | LAN/WAN | **DENY** – Tout trafic non explicitement autorisé est bloqué. |

### 7.5 Lien du wiki
https://github.com/4B-cycle/secu-reseau/wiki/Rapport

## 8. Répartition du travail

Les différentes tâches de conception et de rédaction ont été réparties au sein du groupe de la manière suivante :

| Membre de l'équipe | Tâches principales et responsabilités |
|:---|:---|
| **Julien Willems** | Topologie logique du datacenter, Maquettage / Proof of Concept (GNS3) |
| **Marie Pierrard** | Topologies logiques (Siège & Production), Topologie physique du datacenter |
| **Gaylor Lamand** | Topologies logiques (Siège & Production), Réalisation du diagramme des flux |
| **Bastien Eloin** | Topologie logique du datacenter, Rédaction du rapport |             