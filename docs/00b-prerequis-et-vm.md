# 00b - Prérequis, machines virtuelles et architecture

Ce document est à lire **avant** la première étape. Il décrit ce qu'il faut avoir, quelles machines utiliser, et comment elles communiquent.

## 1. Architecture globale

![Architecture globale du lab](images/architecture-globale.svg)

Légende des numéros du schéma :
| N° | Liaison | Type | Port | Pourquoi |
|---|---|---|---|---|
| 1 | Poste administrateur vers k8s-cp-01 | GigaEthernet | TCP 6443 | Envoyer les commandes `kubectl` à l'API server |
| 2 | k8s-cp-01 vers k8s-w-01 | GigaEthernet | TCP 10250, UDP 8472 | Le plan de contrôle pilote le kubelet ; trafic des Pods (VXLAN) |
| 3 | k8s-w-01 vers k8s-w-02 | GigaEthernet | UDP 8472 | Les Pods se parlent entre nœuds |
| 4 | k8s-cp-01 vers le stockage | GigaEthernet | — | Le volume de MongoDB est créé sur un nœud |
| 5 | Software Factory vers le cluster | Liaison sortante du pipeline | TCP 6443 | Le pipeline déploie avec le compte `ci-deployer` |
| 6 | Réseau du lab vers Internet | Internet | TCP 443 | Téléchargements : GitHub, paquets Kubernetes, images |

## 2. Flux CI/CD (étapes 6 et 7)

![Flux CI/CD](images/flux-cicd.svg)

## 3. Machines virtuelles à utiliser

Toutes les VM sont dans VMware Workstation, sur le réseau **VMnet7** (NAT, DHCP avec réservations).

| Nom | Rôle | vCPU | RAM | Disque | OS | Adresse | Utilisée à partir de |
|---|---|---|---|---|---|---|---|
| k8s-cp-01 | Plan de contrôle, point de commande `kubectl` | 2 | 4 Go | 30 Go | Ubuntu Server 22.04 ou 24.04 | 192.168.50.10 | Étape 1 |
| k8s-w-01 | Worker | 2 | 4 Go | 30 Go | Ubuntu Server 22.04 ou 24.04 | 192.168.50.11 | Étape 1 |
| k8s-w-02 | Worker | 2 | 4 Go | 30 Go | Ubuntu Server 22.04 ou 24.04 | 192.168.50.12 | Étape 1 |
| grafana (existante) | Supervision du lab | — | — | — | Ubuntu | 192.168.10.10 | Non utilisée ici (le Grafana du cluster est installé à l'étape 8) |

**Pourquoi ces tailles :** le plan de contrôle fait tourner etcd, l'API server et le scheduler ; 4 Go évitent les ralentissements pendant les installations. Les workers exécutent MongoDB, l'application et la supervision.

**Snapshots déjà présents :** `CHG-K8S-001` (`PRE_config-reseau` et `REF_reseau-ok`) sur les 3 VM. Ils sont la base de départ.

## 4. Matériel hôte (poste VMware)

| Ressource | Minimum | Recommandé | Pourquoi |
|---|---|---|---|
| Processeur | 4 cœurs | 8 cœurs | 3 VM de 2 vCPU + l'hôte |
| Mémoire | 16 Go | 32 Go | 3 × 4 Go + système hôte |
| Disque libre | 120 Go | 200 Go | 3 × 30 Go + images Docker + snapshots |
| Réseau | VMnet7 actif | idem | Toutes les étapes en dépendent |

## 5. Logiciels requis sur le poste administrateur

| Logiciel | Version | Usage |
|---|---|---|
| VMware Workstation | 17 ou plus récent | Machines virtuelles et snapshots |
| Git | 2.30 ou plus récent | Clonage et pull requests |
| Navigateur web | récent | GitHub, GitLab, Grafana |
| Client SSH (optionnel) | OpenSSH | Accès aux VM depuis le poste |

## 6. Comptes et accès requis

| Accès | Où | Utilisé à l'étape |
|---|---|---|
| Compte GitHub membre de `The-DevSecOps-Morrad` | github.com | 2, 4, 5, 6 |
| Compte GitLab de la Software Factory | GitLab du lab | 6 |
| Compte Nexus (publication) | Nexus du lab | 6 |
| Accès `sudo` sur les 3 VM | VM | 1 à 8 |

## 7. Prérequis par étape

| Étape | Prérequis | VM utilisées | Ce qu'il faut avoir avant de commencer |
|---|---|---|---|
| 1 Cadrage | Snapshots `CHG-K8S-001` présents | 3 | Accès `sudo`, DHCP avec réservations possible |
| 2 Préparation | Étape 1 validée | 3 | Ubuntu à jour (`sudo apt-get update`) |
| 3 Cluster | Étape 2 validée, snapshots `REF_noeuds-prets` | 3 | Ports 6443, 10250 ouverts entre VM |
| 4 MongoDB et app | Cluster Ready, dépôt cloné | k8s-cp-01 (commandes), 3 (exécution) | Image `team-directory:1.0` (ou MongoDB seul) |
| 5 Tests | Étape 4 validée | k8s-cp-01 | Port-forward possible depuis le poste |
| 6 Pipeline | Runner Docker, Nexus, variables GitLab | k8s-cp-01, runner | Comptes GitLab et Nexus |
| 7 Sécurité | Étapes 1 à 6 validées, snapshot `PRE_securite` | 3 | Calico accessible sur Internet |
| 8 Supervision | Étape 7 validée | k8s-cp-01 | Helm installé, 4 Go libres sur les workers |
| 9 Rapport | Toutes les étapes validées | — | Captures et sorties de commandes conservées |

## 8. Règle d'or avant chaque étape
1. Ticket ouvert.
2. Snapshot `PRE_...` pris sur les VM concernées.
3. Prérequis de la ligne correspondante du tableau cochés.
4. Étape exécutée, validation cochée, snapshot `REF_...` pris.
