# Étape 2 - Préparation des nœuds

## Objectif
Configurer les 3 machines avec les réglages exigés par Kubernetes : swap désactivé, modules réseau chargés, runtime de conteneurs (containerd) et outils kubeadm, kubelet, kubectl installés.

## Pourquoi cette étape
Kubernetes suppose un système prévisible :
- **Swap désactivé** : le kubelet refuse de démarrer si la mémoire peut être déplacée sur disque, car il ne peut pas garantir les limites de ressources des Pods.
- **Modules `overlay` et `br_netfilter`** : ils permettent aux conteneurs de communiquer à travers le réseau de pont et de voir le trafic traité par iptables.
- **containerd** : le moteur qui démarre réellement les conteneurs. Le kubelet lui demande de lancer les images.
- **kubeadm, kubelet, kubectl** : kubeadm installe le cluster, kubelet tourne sur chaque nœud, kubectl est la commande que nous utilisons.

## Prérequis de l'étape

| Élément | Attendu | Vérification |
|---|---|---|
| Étape 1 | Validée (ping OK, hosts renseignés) | `ping -c 1 k8s-w-02` |
| Système | Ubuntu Server 22.04 ou 24.04 à jour | `lsb_release -a` |
| Accès | `sudo` sur les 3 VM | `sudo -v` |
| Espace disque | Au moins 10 Go libres | `df -h /` |
| Internet | Accès à `pkgs.k8s.io` et aux dépôts Ubuntu | `curl -sI https://pkgs.k8s.io \| head -1` |

## Composants installés sur chaque nœud

| Composant | Rôle | Installé à l'étape |
|---|---|---|
| containerd | Exécute les conteneurs | B5 |
| kubelet | Agent du nœud, démarre les Pods | B7 |
| kubeadm | Installe et joint le cluster | B7 |
| kubectl | Commande d'administration | B7 (utile surtout sur k8s-cp-01) |

## Schéma de la préparation

![Architecture globale (rappel)](../images/architecture-globale.svg)

Cette étape s'applique aux trois nœuds du bloc **Réseau VMnet7** : le plan de contrôle et les deux workers doivent être strictement identiques.

## Procédure (à exécuter sur **chacune des 3 VM**)

### B1. Snapshot
Sur chaque VM : **Snapshot > Take Snapshot**, nom `PRE_prerequis-noeuds`.

### B2. Désactiver le swap
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```
- La première commande coupe le swap immédiatement.
- La seconde le désactive **au prochain démarrage** en commentant la ligne dans `/etc/fstab`.

**Pourquoi :** sans cette double action, le swap reviendrait après un redémarrage et le kubelet ne démarrerait plus.

Vérification (ne doit rien afficher) :
```bash
swapon --show
```

### B3. Charger les modules noyau
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```
**Pourquoi :** `tee /etc/modules-load.d/` fait charger ces modules à chaque démarrage, et `modprobe` les charge tout de suite.

### B4. Régler les paramètres réseau du noyau
```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```
**Pourquoi :** `ip_forward` autorise le routage entre les réseaux des Pods, et les `bridge-nf-call` font passer le trafic des ponts par iptables, sans quoi les règles des Services ne s'appliquent pas.

Vérification :
```bash
sysctl net.ipv4.ip_forward
```
Résultat attendu : `net.ipv4.ip_forward = 1`.

### B5. Installer containerd
```bash
sudo apt-get update
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```
**Pourquoi chaque commande :**
- `containerd config default` crée une configuration complète.
- `SystemdCgroup = true` fait utiliser à containerd le même gestionnaire de ressources (systemd) que le kubelet. Deux gestionnaires différents provoquent des instabilités.
- `enable` fait démarrer containerd au boot.

Vérification :
```bash
sudo systemctl status containerd --no-pager
```
Résultat attendu : `active (running)`.

### B6. Ajouter le dépôt Kubernetes
```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```
**Pourquoi :** la clé GPG permet à apt de vérifier l'authenticité des paquets. Le dépôt `v1.30` fixe la version : on évite une mise à jour surprise. Vérifier la version stable la plus récente avant l'installation.

### B7. Installer kubeadm, kubelet et kubectl
```bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```
**Pourquoi `apt-mark hold` :** bloque les mises à jour automatiques de ces trois paquets. Une mise à jour non coordonnée entre nœuds peut casser le cluster.

Vérification :
```bash
kubeadm version -o short
kubectl version --client
```

## Validation de l'étape 2 (sur les 3 VM)
- [ ] `swapon --show` ne retourne rien.
- [ ] `lsmod | grep br_netfilter` affiche le module.
- [ ] `sysctl net.ipv4.ip_forward` vaut `1`.
- [ ] `systemctl status containerd` est `active (running)`.
- [ ] `kubeadm version` répond avec la version 1.30.x.
- [ ] Snapshot `REF_noeuds-prets` pris sur les 3 VM.

## Question de compréhension
Pourquoi faut-il désactiver le swap, alors que la machine a assez de mémoire vive ?
