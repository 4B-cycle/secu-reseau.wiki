# Rapport de Projet : Sécurité des Réseaux - Novatech SARL

**Client :** Novatech SARL  
**Cours :** Sécurité des réseaux (Examen pratique - Seconde session)  
**Groupe :** Bastien Eloin, Julien Wilems, Marie, Gaylor  
**Date :** 24 aout  

---

## 1. Introduction et Analyse des Besoins

La société Novatech SARL est une PME de 180 employés spécialisée dans la fabrication de matériel électronique. L'entreprise est répartie sur deux sites :
* **Le Siège (Maison mère) :** Il regroupe les services administratifs, commerciaux, la majorité du département R&D, l'équipe IT et le Datacenter (virtualisé sous Proxmox). Ce site dispose d'une connexion fibre.
* **Le Site de Production & Entrepôt :** Il comprend la chaîne d'assemblage, la logistique et une partie de la R&D. Il est connecté via une liaison xDSL.

L'infrastructure actuelle, composée de matériel grand public, n'est plus adaptée aux besoins de sécurité de l'entreprise. L'objectif de ce projet est de concevoir une nouvelle architecture réseau segmentée et sécurisée. Celle-ci doit notamment permettre d'isoler strictement la R&D, de supporter le lancement d'un site e-commerce respectant la norme PCI-DSS, et d'assurer une connexion chiffrée entre les deux sites et pour les travailleurs nomades.

---

## 2. Topologie Globale et Segmentation

Afin de réduire la surface d'attaque et de limiter la propagation en cas d'intrusion, le réseau a été segmenté en plusieurs VLANs. Par ailleurs, conformément au cahier des charges, le protocole IPv6 a été désactivé sur l'ensemble des équipements.

**Topologie Logique Globale :**
<img width="1300" height="1200" alt="Topologie_Secu-Topologie_Logique drawio" src="https://github.com/user-attachments/assets/a69a3284-e91c-4546-a1ec-49253ced784f" />


### Plan d'adressage (Aperçu)
* **Siège (10.10.0.0/16) :** Découpage en VLANs par département (VLAN 10 Admin, VLAN 20 R&D, VLAN 30 Commerce, etc.).
* **Production (10.20.0.0/16) :** Reprise de la même logique avec l'ajout de VLANs dédiés à la chaîne de montage (VLAN 40) et à l'industriel.

---

## 3. Architecture du Datacenter

Le Datacenter, hébergé au siège, est divisé en deux grandes zones contrôlées par le pare-feu.

**Topologie Logique du Datacenter :**

<img width="896" height="729" alt="topo logique datacenter" src="https://github.com/user-attachments/assets/61a18e5a-cf18-4532-afa2-89479b734e5c" />


**Topologie Physique du Datacenter :**

<img width="1000" height="1000" alt="Topologie_Secu-Topologie_Physique" src="https://github.com/user-attachments/assets/64dba7ef-0e3f-4d91-8d86-138c5de09e74" />



### Séparation des zones
1. **La DMZ (Zone exposée) :** Elle héberge les services accessibles depuis Internet, comme le Reverse Proxy, le DNS public, et les serveurs Web. Le serveur e-commerce est placé dans un VLAN isolé au sein de cette DMZ pour respecter les contraintes PCI-DSS (accès limité au HTTPS via le Reverse Proxy).
2. **La Zone Interne :** Elle regroupe les services critiques (Active Directory, ERP, CRM) et les machines virtuelles de test de la R&D. Cette zone n'est pas accessible directement depuis l'extérieur.

---

## 4. Politique de Sécurité et Règles de Filtrage

La règle de base appliquée sur nos pare-feux est un refus par défaut (**Deny All**). Les flux sont ensuite autorisés au cas par cas.

* **Isolement de la R&D :** Le département R&D manipule des données sensibles (prototypes, code source). Son VLAN est isolé : aucun accès direct à Internet n'est permis et les communications vers les autres VLANs administratifs sont bloquées.
* **Wi-Fi Invités :** Le VLAN Guest (70) a uniquement l'autorisation d'accéder à Internet. Tout trafic à destination du réseau interne est rejeté.
* **Administration :** Pour configurer les équipements réseau et les serveurs, l'équipe IT doit obligatoirement passer par des serveurs de rebond (Jump Servers) situés dans des VLANs de management dédiés.

---

## 5. Preuve de Concept (POC) - Environnement CML

Pour valider le fonctionnement de notre architecture tout en respectant la contrainte technique de CML (maximum 5 machines actives simultanément), nous avons ciblé nos tests sur les aspects critiques :

1. **Test de la R&D :** Ping depuis une machine R&D vers Internet (résultat attendu : bloqué).
2. **Test DMZ :** Accès au serveur Web depuis une machine simulant l'extérieur (résultat attendu : succès).
3. **Test d'isolement :** Tentative de communication depuis la machine "Attaquant / Kali" vers des VLANs non autorisés.
4. **Validation du VPN :** Vérification du trafic chiffré dans le tunnel IPsec entre les deux sites.

*(Note : Détaillez ici brièvement quelles sont les 5 machines exactes que vous avez placées dans votre projet CML).*

---

## 6. Propositions d'évolutions (Hors Contexte)

Bien que ces éléments ne fassent pas partie des livrables techniques du POC, nous avons identifié plusieurs points essentiels pour pérenniser l'infrastructure :

**1. Stratégie de sauvegarde et de reprise après incident**
* Une analyse d'impact doit déterminer la perte de données maximale admissible (RPO) et la durée maximale d'interruption admissible (RTO) pour chaque service.
* Les services critiques sont l'annuaire, l'ERP/CRM, l'e-commerce et les VMs R&D[cite: 5].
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

## 7. Annexes Techniques

*(Insérez ici vos configurations CML brutes : règles d'ACL, configuration des trunks, paramètres IPsec, etc.)*