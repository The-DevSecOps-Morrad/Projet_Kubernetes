# Étape 3 - Installation du cluster avec kubeadm

## Objectif
Créer un cluster avec 1 plan de contrôle (`k8s-cp-01`) et 2 workers (`k8s-w-01`, `k8s-w-02`), où les 3 nœuds sont en état **Ready**.

## Pourquoi cette étape
Le plan de contrôle prend les décisions (où démarrer un Pod, quel état garder). Les workers exécutent réellement les conteneurs. Séparer les deux rôles permet de garder le plan de contrôle stable même si un worker tombe.

## Prérequis de l'étape

| Élément | Attendu | Vérification |
|---|---|---|
| Étape 2 | Validée sur les 3 VM | `kubeadm version -o short` |
| Snapshots | `REF_noeuds-prets` sur les 3 VM | Gestionnaire de snapshots |
| Ports | 6443 (API), 10250 (kubelet) joignables entre nœuds | `nc -zv k8s-cp-01 6443` depuis un worker |
| Réseau des Pods | `10.244.0.0/16` réservé, non utilisé sur le LAN | `ip route` ne doit pas contenir `10.244.` |

## Procédure pas à pas en images

![Séquence d'installation kubeadm](../images/etape-03-kubeadm.svg)

## Choix technique : réseau des Pods
Nous utilisons **Flannel** pour la première mise en route, car il est simple. **Attention :** Flannel n'applique pas les NetworkPolicies. Pour l'étape 7 (sécurité), il faudra passer à **Calico** ; la procédure est décrite dans `etape-07-securite.md`.

Le réseau des Pods doit être `10.244.0.0/16` (valeur attendue par Flannel).

## Procédure

### C1. Snapshot
Sur les 3 VM : `PRE_installation-cluster`.

### C2. Initialiser le plan de contrôle (sur k8s-cp-01 uniquement)
Remplacer `192.168.50.10` par l'IP de `k8s-cp-01` :
```bash
sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=192.168.50.10
```
**Pourquoi chaque option :**
- `--pod-network-cidr` réserve la plage d'adresses des Pods (doit correspondre à Flannel).
- `--apiserver-advertise-address` indique l'IP sur laquelle l'API server écoute. Sans elle, kubeadm peut choisir la mauvaise interface.

Durée : 1 à 3 minutes. En fin de sortie, kubeadm affiche une commande `kubeadm join` : la garder de côté.

### C3. Configurer kubectl pour l'utilisateur courant (sur k8s-cp-01)
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
**Pourquoi :** `admin.conf` contient les identifiants administrateur du cluster. On le copie dans le dossier personnel, sans `sudo`, pour que kubectl fonctionne sans privilège root. Ce fichier est un secret : il ne doit jamais être publié (voir `.gitignore`).

Vérification :
```bash
kubectl get nodes
```
Résultat attendu : `k8s-cp-01` en `NotReady`. C'est normal : aucun réseau de Pods n'est encore installé.

### C4. Installer le réseau des Pods Flannel (sur k8s-cp-01)
```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```
**Pourquoi :** sans CNI (Container Network Interface), les Pods ne peuvent pas recevoir d'adresse ni se joindre. Le nœud reste `NotReady`.

Attendre 30 secondes puis :
```bash
kubectl get pods -n kube-flannel
kubectl get nodes
```
Résultat attendu : pod `kube-flannel-ds-...` en `Running`, et `k8s-cp-01` en `Ready`.

### C5. Générer la commande de jonction (sur k8s-cp-01)
```bash
kubeadm token create --print-join-command
```
Cette commande contient un jeton valable 24 heures et le certificat du plan de contrôle.

### C6. Joindre les workers (sur k8s-w-01 puis k8s-w-02)
Coller la commande obtenue en C5, précédée de `sudo`. Exemple :
```bash
sudo kubeadm join 192.168.50.10:6443 --token <jeton> --discovery-token-ca-cert-hash sha256:<empreinte>
```
**Pourquoi :** le worker vérifie l'empreinte du certificat du plan de contrôle avant de lui faire confiance. C'est une protection contre un faux plan de contrôle sur le réseau.

### C7. Vérifier le cluster (sur k8s-cp-01)
```bash
kubectl get nodes -o wide
kubectl get pods -A
```
Résultat attendu :
- 3 nœuds en `Ready` (`k8s-cp-01`, `k8s-w-01`, `k8s-w-02`).
- Tous les Pods système (`kube-system`, `kube-flannel`) en `Running`.

Si un worker reste `NotReady`, sur ce worker :
```bash
sudo systemctl status kubelet --no-pager
sudo journalctl -u kubelet -n 50 --no-pager
```

## Validation de l'étape 3
- [ ] `kubectl get nodes` affiche 3 nœuds `Ready`.
- [ ] `kubectl get pods -A` : aucun Pod en `CrashLoopBackOff` ou `Error`.
- [ ] Le fichier `$HOME/.kube/config` existe sur k8s-cp-01 (`ls -l ~/.kube/config`).
- [ ] Snapshot `REF_cluster-ok` pris sur les 3 VM.

## Question de compréhension
Que se passerait-il si on lançait `kubeadm join` avec une empreinte de certificat fausse ?
