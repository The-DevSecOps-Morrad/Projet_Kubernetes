# Étape 1 - Cadrage et réseau

## Objectif
Vérifier que les 3 machines virtuelles se voient entre elles, avec des noms et des adresses stables, avant d'installer quoi que ce soit.

## Pourquoi cette étape
Kubernetes s'appuie entièrement sur le réseau : si un nœud ne joint pas un autre, le cluster ne se forme pas. Une erreur de réseau découverte à l'étape 3 coûte beaucoup plus de temps qu'une vérification faite ici.

## Architecture de référence

![Architecture globale du lab](../images/architecture-globale.svg)

Cette étape ne touche que le bloc **VMnet7** du schéma : les liaisons 1 et 2 doivent fonctionner avant toute installation.

## Prérequis de l'étape

| Élément | Attendu | Vérification |
|---|---|---|
| Snapshots `CHG-K8S-001` | Présents sur les 3 VM | Gestionnaire de snapshots VMware |
| Machines | `k8s-cp-01`, `k8s-w-01`, `k8s-w-02` allumées | Console VMware |
| Réseau | VMnet7 actif, DHCP avec réservations | `ip -4 addr show` |
| Compte | `sudo` sur les 3 VM | `sudo -v` |

## Machines concernées
| Nom | Rôle | Adresse (à remplacer par la vôtre) |
|---|---|---|
| k8s-cp-01 | Plan de contrôle | 192.168.50.10 |
| k8s-w-01 | Worker | 192.168.50.11 |
| k8s-w-02 | Worker | 192.168.50.12 |

## Procédure

### A1. Ouvrir le ticket
Créer le ticket `CHG-K8S-002` avec l'objectif « Préparer les nœuds du cluster ». Ce ticket doit être visible dans le rapport final.

### A2. Prendre le snapshot avant modification
Dans VMware Workstation, pour **chacune** des 3 VM : clic droit sur la VM, puis **Snapshot > Take Snapshot**. Nom : `PRE_cadrage-CHG-K8S-002`.

**Pourquoi :** si l'étape 2 casse quelque chose, on restaure en une minute au lieu de tout réinstaller.

### A3. Vérifier le nom de chaque machine
Sur chaque VM, dans le terminal :
```bash
hostname
```
Résultat attendu : `k8s-cp-01`, `k8s-w-01` ou `k8s-w-02` selon la machine.

Si le nom est faux, le corriger ainsi (exemple pour k8s-w-01) :
```bash
sudo hostnamectl set-hostname k8s-w-01
```

**Pourquoi :** Kubernetes identifie chaque nœud par son nom. Deux nœuds avec le même nom se remplacent l'un l'autre.

### A4. Relever l'adresse IP de chaque machine
```bash
ip -4 addr show
```
Repérer la ligne `inet 192.168.50.X/24` sur l'interface connectée à VMnet7.

**Pourquoi :** nous allons noter ces adresses dans le fichier hosts de chaque machine.

### A5. Réserver les adresses IP
Le réseau VMnet7 distribue les adresses par DHCP. Une adresse peut changer après un redémarrage, et le cluster ne retrouverait plus ses nœuds.

Dans la configuration DHCP du réseau (ou la fonction « DHCP reservation » de VMware), associer à chaque adresse l'adresse MAC de la VM. Adresse MAC visible avec :
```bash
ip link show
```

**Pourquoi :** une adresse stable est une condition de base d'un cluster. Sans elle, les certificats et la jonction des workers tombent en panne après redémarrage.

### A6. Renseigner le fichier hosts sur chaque machine
Sur **les 3 VM**, ouvrir le fichier :
```bash
sudo nano /etc/hosts
```
Ajouter à la fin (adresses à adapter) :
```text
192.168.50.10 k8s-cp-01
192.168.50.11 k8s-w-01
192.168.50.12 k8s-w-02
```
Enregistrer avec `Ctrl+O`, `Entrée`, puis quitter avec `Ctrl+X`.

**Pourquoi :** chaque nœud peut joindre les autres par leur nom, même si le DNS du réseau ne connaît pas encore ces noms.

### A7. Tester la connectivité
Depuis **chaque** machine, joindre les deux autres :
```bash
ping -c 3 k8s-cp-01
ping -c 3 k8s-w-01
ping -c 3 k8s-w-02
```

Résultat attendu : `3 packets transmitted, 3 received, 0% packet loss`.

## Validation de l'étape 1 (à cocher avant de continuer)
- [ ] Les 3 hostnames sont corrects (`hostname`).
- [ ] Les 3 IP sont réservées dans le DHCP.
- [ ] Le fichier `/etc/hosts` contient les 3 lignes sur les 3 machines.
- [ ] Tous les `ping` réussissent (0 % de perte).
- [ ] Snapshot `PRE_cadrage-CHG-K8S-002` pris sur les 3 VM.

## Question de compréhension
Pourquoi un ping réussi ne suffit-il pas à prouver que le cluster fonctionnera ? (Indice : pensez aux ports et aux conteneurs, traités dans les étapes suivantes.)
