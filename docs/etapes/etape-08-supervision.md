# Étape 8 - Supervision du cluster

## Objectif
Voir en temps réel l'état du cluster (nœuds, Pods, CPU, mémoire, redémarrages) dans Grafana, avec des alertes de base.

## Pourquoi cette étape
Sans supervision, une panne se découvre quand l'utilisateur se plaint. Les métriques permettent de repérer une dérive (mémoire qui monte, redémarrages répétés) avant l'incident. Le DevSecOps inclut l'observabilité : on surveille aussi les résultats de sécurité.

## Architecture de la supervision

![Architecture globale : nœuds, Pods et flux réseau](../images/architecture-globale.svg)

La supervision s'ajoute au-dessus du cluster décrit dans ce schéma : Prometheus interroge les nœuds et les Pods, et Grafana lit Prometheus. Les deux vivent dans le namespace `monitoring`, séparé de `crash-course`.

## Outils
- **Prometheus** : collecte les métriques.
- **Grafana** : affiche les tableaux de bord.
- **Helm** : gestionnaire de paquets Kubernetes ; il installe l'ensemble en une commande.

## Prérequis

| Élément | Attendu | Vérification |
|---|---|---|
| Étape 7 | Validée (Calico, NetworkPolicy, RBAC) | Case cochée dans `etape-07-securite.md` |
| Snapshot | `PRE_supervision` sur k8s-cp-01 | Gestionnaire de snapshots VMware |
| Ressources | Au moins 2 Go de RAM libres sur les workers | `kubectl top nodes` (si metrics-server présent) ou `free -h` |
| Réseau | Sortie vers `prometheus-community.github.io` | `curl -sI https://prometheus-community.github.io \| head -1` |

## Procédure

### G1. Installer Helm (sur k8s-cp-01)
```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version --short
```
**Pourquoi :** Helm évite d'écrire des dizaines de fichiers YAML à la main pour Prometheus et Grafana.

### G2. Ajouter le dépôt de charts
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### G3. Installer la pile de supervision
```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace
kubectl -n monitoring get pods -w
```
**Pourquoi `--create-namespace` :** la supervision vit dans son propre namespace, séparé de l'application.

Attendre que tous les Pods soient `Running` (3 à 5 minutes).

### G4. Accéder à Grafana
```bash
kubectl -n monitoring get svc
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```
Dans un navigateur, ouvrir `http://localhost:3000`. Identifiant par défaut : `admin`. Mot de passe :
```bash
kubectl -n monitoring get secret monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
```
**Pourquoi le port-forward :** Grafana n'est exposé qu'à l'intérieur du cluster. Le port-forward est un accès temporaire, réservé au lab.

**Important :** changer le mot de passe administrateur dès la première connexion.

### G5. Vérifier les tableaux de bord
Dans Grafana, ouvrir les tableaux **Kubernetes / Compute Resources / Namespace (Pods)** et sélectionner le namespace `crash-course`. Vérifier :
- la courbe CPU et mémoire des Pods webapp et mongodb ;
- le compteur de redémarrages (doit être stable).

### G6. Tester une alerte
Provoquer volontairement un redémarrage, puis observer l'alerte dans Grafana (section Alerting) ou dans Prometheus (`Alerts`). Consigner l'alerte déclenchée dans le rapport.

### G7. Consigner et pousser
Ajouter dans `docs/supervision.md` : l'adresse Grafana utilisée, les tableaux consultés, les captures et l'alerte testée.
```bash
git checkout -b feature/etape-08-supervision
git add docs/supervision.md
git commit -m "docs: documente la supervision Prometheus et Grafana"
git push -u origin feature/etape-08-supervision
```

## Validation de l'étape 8
- [ ] Pods `monitoring` tous en `Running`.
- [ ] Grafana accessible, mot de passe administrateur changé.
- [ ] Tableau du namespace `crash-course` affiche des données.
- [ ] Une alerte a été observée et consignée.
- [ ] Snapshot `REF_supervision-ok` pris.

## Question de compréhension
Pourquoi Prometheus collecte-t-il les métriques au lieu de les recevoir des applications ?
