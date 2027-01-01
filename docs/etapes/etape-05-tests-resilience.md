# Étape 5 - Tests de résilience

## Objectif
Prouver que le cluster répare lui-même ce qui tombe : Pod supprimé, passage à 2 réplicas, base arrêtée puis relancée. Les données doivent survivre à tous ces incidents.

## Pourquoi cette étape
Une application n'est utile en production que si elle résiste aux pannes. Tester la panne **volontairement**, dans un environnement contrôlé, permet de vérifier la chaîne de réparation avant qu'un incident réel ne la mette à l'épreuve.

## Prérequis de l'étape

| Élément | Attendu | Vérification |
|---|---|---|
| Étape 4 | MongoDB Running, PVC Bound | `kubectl -n crash-course get pvc` |
| Application | Pods webapp présents (1 réplica) | `kubectl -n crash-course get pods -l app=webapp` |
| Snapshot | `PRE_tests-resilience` sur les 3 VM | Gestionnaire de snapshots |
| Accès | Port-forward possible depuis k8s-cp-01 | `kubectl version` répond |

## Plan des tests

![Tests de résilience : action, réaction, résultat](../images/etape-05-resilience.svg)

## Procédure

### E1. Créer une branche
```bash
cd ~/Projet_Kubernetes
git checkout main && git pull
git checkout -b feature/etape-05-tests
```

### E2. Test 1 : passer à 2 réplicas
Dans `manifests/webapp.yaml`, modifier `replicas: 1` en `replicas: 2`, puis :
```bash
kubectl apply -f manifests/webapp.yaml
kubectl -n crash-course get pods -l app=webapp -o wide
kubectl -n crash-course get endpoints webapp
```
**Pourquoi :** nous décrivons un nouvel état voulu (2 copies). Kubernetes compare et crée le Pod manquant.

**Résultat attendu :** 2 Pods `1/1 Running`, et 2 adresses dans les endpoints du Service `webapp`.

### E3. Test 2 : supprimer un Pod applicatif
```bash
kubectl -n crash-course delete pod $(kubectl -n crash-course get pods -l app=webapp -o jsonpath='{.items[0].metadata.name}')
kubectl -n crash-course get pods -l app=webapp -w
```
**Pourquoi :** on supprime volontairement un Pod. Le ReplicaSet constate qu'il en manque un et en recrée un nouveau, avec **un nouveau nom**.

**Résultat attendu :** un nouveau Pod apparaît, puis passe en `Ready`. Le Service continue de répondre grâce à l'autre Pod.

Contrôle d'accès à l'application (dans un second terminal) :
```bash
kubectl -n crash-course port-forward svc/webapp 8080:80
curl -s http://localhost:8080/readyz
```
Résultat attendu : réponse de succès de `/readyz`.

### E4. Test 3 : arrêter la base
```bash
kubectl -n crash-course scale deployment mongodb --replicas=0
kubectl -n crash-course get pods -l app=webapp
```
**Pourquoi `scale` et non `delete` :** on garde le Deployment, on met simplement le nombre de Pods à zéro. C'est une panne contrôlée et réversible.

**Résultat attendu :** les Pods webapp restent `Running` mais passent en `0/1 Ready` : leur sonde `/readyz` échoue car MongoDB ne répond plus. Ils ne sont **pas redémarrés**, car la sonde ne redémarre jamais le conteneur.

### E5. Test 4 : relancer la base
```bash
kubectl -n crash-course scale deployment mongodb --replicas=1
kubectl -n crash-course get pods -w
```
**Résultat attendu :** un nouveau Pod MongoDB est créé, il rattache le même PVC `mongo-data`, puis les Pods webapp redeviennent `1/1 Ready`.

Vérifier que les données sont intactes : ajouter un enregistrement via l'application (port-forward actif), l'arrêter puis le relancer, et le retrouver.

### E6. Consigner les résultats
Dans un fichier `docs/resultats-tests.md`, noter pour chaque test : heure, commande, résultat observé, capture ou sortie de commande. Cette trace est une preuve pour le rapport.

```bash
git add docs/resultats-tests.md manifests/webapp.yaml
git commit -m "test: valide la résilience du cluster (réplicas, panne de Pod, arrêt de la base)"
git push -u origin feature/etape-05-tests
```
Ouvrir la pull request vers `main`.

## Validation de l'étape 5
- [ ] Test 1 : 2 Pods webapp Ready.
- [ ] Test 2 : un Pod supprimé est recréé avec un nouveau nom.
- [ ] Test 3 : webapp passe en 0/1 Ready, sans redémarrage (`RESTARTS` inchangé).
- [ ] Test 4 : webapp revient en 1/1 Ready, et l'enregistrement est toujours là.
- [ ] Résultats consignés dans `docs/resultats-tests.md`.
- [ ] Snapshot `REF_resilience-ok` pris.

## Question de compréhension
Pourquoi l'application ne redémarre-t-elle pas pendant le test 3, alors que sa sonde échoue ?
