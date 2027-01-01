# Étape 7 - Sécurité du cluster

## Objectif
Réduire la surface d'attaque : un compte limité pour le pipeline, un filtrage réseau entre les Pods, et un chiffrement des secrets dans etcd.

## Pourquoi cette étape
La vidéo montre trois faiblesses par défaut :
1. Un Secret n'est qu'encodé en base64 : il doit être **chiffré** au repos (dans etcd) et son accès **limité**.
2. Un namespace n'isole pas le réseau : tout Pod peut joindre MongoDB, même depuis un autre namespace.
3. Le compte administrateur a tous les droits : un pipeline compromis prendrait le contrôle du cluster.

## Schéma des trois couches

![Trois couches de sécurité : RBAC, NetworkPolicy, chiffrement etcd](../images/etape-07-securite.svg)

Chaque couche répond à une question différente : **qui peut agir** (RBAC, S1), **qui peut joindre** (NetworkPolicy, S2), **que voit-on si on lit la base** (chiffrement, S3). Les trois sont indépendantes : si une couche est contournée, les deux autres limitent encore les dégâts.

## Prérequis

| Élément | Attendu | Vérification |
|---|---|---|
| Étapes 1 à 6 | Validées | Cases cochées dans chaque fiche |
| Snapshot | `PRE_securite` sur les 3 VM | Gestionnaire de snapshots VMware |
| Accès | `sudo` sur k8s-cp-01 (fichiers de l'API server) | `sudo -v` |
| Outils | `etcdctl` disponible (preuve du chiffrement) | `etcdctl version` |

**Attention :** une erreur dans `kube-apiserver.yaml` peut bloquer le cluster. Le snapshot `PRE_securite` est obligatoire.

## Procédure

### S1. Compte limité pour le pipeline (RBAC)
RBAC = contrôle d'accès basé sur les rôles. On crée un compte qui ne peut agir que sur le namespace `crash-course`, et seulement sur les objets nécessaires au déploiement.

Créer `manifests/rbac-ci.yaml` :
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: crash-course
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ci-deployer-role
  namespace: crash-course
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "update", "patch"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer-binding
  namespace: crash-course
subjects:
  - kind: ServiceAccount
    name: ci-deployer
    namespace: crash-course
roleRef:
  kind: Role
  name: ci-deployer-role
  apiGroup: rbac.authorization.k8s.io
```
Appliquer et vérifier :
```bash
kubectl apply -f manifests/rbac-ci.yaml
kubectl auth can-i update deployments -n crash-course --as=system:serviceaccount:crash-course:ci-deployer
kubectl auth can-i delete secrets -n crash-course --as=system:serviceaccount:crash-course:ci-deployer
```
Résultats attendus : `yes` pour la première, `no` pour la seconde.

**Pourquoi ce test :** vérifier qu'un droit est **refusé** est aussi important que vérifier qu'il est accordé.

Créer le jeton du compte (valable 1 an) :
```bash
kubectl -n crash-course create token ci-deployer --duration=8760h
```
Construire ensuite le kubeconfig de ce compte et le stocker dans GitLab (étape 6, F4). Ne jamais écrire ce jeton dans Git.

### S2. Filtrage réseau (NetworkPolicy)
**Prérequis technique :** Flannel n'applique pas les NetworkPolicies. Il faut remplacer Flannel par Calico.

Procédure de remplacement (après snapshot) :
```bash
kubectl delete -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml
```
Puis créer `manifests/calico-custom.yaml` :
```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    ipPools:
      - blockSize: 26
        cidr: 10.244.0.0/16
        encapsulation: VXLANCrossSubnet
        natOutgoing: Enabled
        nodeSelector: all()
```
```bash
kubectl create -f manifests/calico-custom.yaml
kubectl get pods -n calico-system
kubectl get nodes
```
Attendre que tous les nœuds soient `Ready` (quelques minutes).

Ensuite, créer `manifests/networkpolicy-mongodb.yaml` :
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: mongodb-allow-webapp
  namespace: crash-course
spec:
  podSelector:
    matchLabels:
      app: mongodb
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: webapp
      ports:
        - protocol: TCP
          port: 27017
```
```bash
kubectl apply -f manifests/networkpolicy-mongodb.yaml
```
**Explication :** la règle dit : « MongoDB n'accepte de connexion entrante que depuis les Pods `app=webapp`, sur le port 27017. Tout le reste est refusé. »

**Test négatif (obligatoire) :** lancer un Pod sans le label `app=webapp` et tenter de joindre MongoDB :
```bash
kubectl -n crash-course run intrus --rm -it --image=busybox:1.36 --restart=Never -- nc -zv -w 3 mongodb 27017
```
Résultat attendu : échec de connexion (timeout). Puis tester depuis `webapp` : la connexion doit réussir.

### S3. Chiffrement des secrets dans etcd
Générer une clé de 32 octets :
```bash
head -c 32 /dev/urandom | base64
```
Sur **k8s-cp-01**, créer `/etc/kubernetes/enc/enc.yaml` (remplacer `<CLE>`) :
```bash
sudo mkdir -p /etc/kubernetes/enc
sudo nano /etc/kubernetes/enc/enc.yaml
```
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <CLE>
      - identity: {}
```
Modifier `/etc/kubernetes/manifests/kube-apiserver.yaml` (le kubelet redémarre l'API server automatiquement) :
- dans `command:`, ajouter `- --encryption-provider-config=/etc/kubernetes/enc/enc.yaml` ;
- dans `volumeMounts:`, ajouter un montage `/etc/kubernetes/enc` (readOnly) ;
- dans `volumes:`, ajouter le volume `hostPath` correspondant, type `DirectoryOrCreate`.

Attendre le redémarrage puis vérifier :
```bash
kubectl -n crash-course get pods
```
Pour prouver le chiffrement (sur k8s-cp-01, nécessite `etcdctl`) : lire le Secret brut dans etcd doit afficher un préfixe `k8s:enc:aescbc:v1:key1` et non le mot de passe en clair.

**Pourquoi :** sans ce réglage, une sauvegarde d'etcd contient les mots de passe lisibles. L'ordre des providers compte : `aescbc` en premier pour chiffrer les nouvelles écritures.

**Attention :** si la clé est perdue, les secrets chiffrés sont irrécupérables. Sauvegarder `enc.yaml` dans un coffre (gestionnaire de mots de passe), jamais dans Git.

## Validation de l'étape 7
- [ ] `auth can-i` : `update deployments` = yes, `delete secrets` = no.
- [ ] Calico en place, nœuds Ready.
- [ ] Test négatif : l'intrus ne joint pas MongoDB ; webapp le joint.
- [ ] Chiffrement etcd actif, clé sauvegardée hors Git.
- [ ] `rbac-ci.yaml` et `networkpolicy-mongodb.yaml` versionnés dans Git (sans jeton ni clé).
- [ ] Snapshot `REF_securite-ok` pris.

## Question de compréhension
Pourquoi le chiffrement etcd ne protège-t-il pas contre quelqu'un qui a déjà un accès administrateur au cluster ?
