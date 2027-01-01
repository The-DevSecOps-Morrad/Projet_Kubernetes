# Étape 4 - MongoDB et application team-directory

## Objectif
Déployer dans le namespace `crash-course` : le namespace, le Secret, la ConfigMap, la base MongoDB (avec son volume) et l'application `webapp`, puis vérifier que tout est **Running** et **Ready**.

## Pourquoi cette étape
C'est le cœur de la vidéo : on décrit l'état voulu dans des fichiers YAML, puis Kubernetes le réalise. Chaque fichier répond à un besoin précis :
- **namespace** : isole nos objets des autres projets.
- **secret** : stocke le mot de passe hors de l'image et hors de la ConfigMap.
- **configmap** : stocke les réglages ordinaires (adresse de la base, nom de la base).
- **mongodb** : la base et son stockage persistant.
- **webapp** : l'application, qui n'est prête que lorsque MongoDB répond.

## Prérequis de l'étape

| Élément | Attendu | Vérification |
|---|---|---|
| Étape 3 | 3 nœuds `Ready` | `kubectl get nodes` |
| Dépôt | Cloné sur k8s-cp-01 | `ls ~/Projet_Kubernetes` |
| Image applicative | `team-directory:1.0` sur les workers, **ou** MongoDB seul si l'image n'existe pas encore (elle sera produite à l'étape 6) | `sudo crictl images \| grep team-directory` |
| Espace disque | 1 Go libre pour le PVC sur le nœud qui héberge MongoDB | `df -h` |

## Architecture de l'application

![Architecture globale : Pods, Services et stockage](../images/architecture-globale.svg)

Dans ce schéma, cette étape crée le bloc **Pod mongodb** et le bloc **Pod webapp** sur les workers, avec le PVC `mongo-data` et la liaison 4 vers le stockage.

## Procédure

### D1. Snapshot
Sur les 3 VM : `PRE_application`.

### D2. Cloner le dépôt et créer la branche (sur k8s-cp-01)
```bash
cd ~
git clone https://github.com/The-DevSecOps-Morrad/Projet_Kubernetes.git
cd Projet_Kubernetes
git checkout -b feature/etape-04-app
```
**Pourquoi la branche :** le travail reste isolé de `main` jusqu'à validation par pull request.

### D3. Créer le fichier Secret local (non versionné)
```bash
cp manifests/secret.example.yaml manifests/secret.yaml
nano manifests/secret.yaml
```
Remplacer `CHANGE_ME_USER` et `CHANGE_ME_PASSWORD` par de vraies valeurs (mot de passe long, généré par exemple avec `openssl rand -base64 24`).

Vérifier que le fichier est bien ignoré par Git :
```bash
git check-ignore -v manifests/secret.yaml
```
Résultat attendu : une ligne indiquant `.gitignore`. Si rien ne s'affiche, **ne pas continuer** : le mot de passe risquerait d'être publié.

**Pourquoi :** le fichier contient le mot de passe réel. Il reste sur la VM et n'est jamais poussé sur GitHub.

### D4. Appliquer les manifestes dans l'ordre
```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/secret.yaml
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/mongodb.yaml
kubectl apply -f manifests/webapp.yaml
```
**Pourquoi cet ordre :** le namespace doit exister avant les objets qui l'utilisent ; le Secret et la ConfigMap doivent exister avant les Pods qui les lisent.

### D5. Suivre le démarrage
```bash
kubectl -n crash-course get all,pvc
kubectl -n crash-course get pods -w
```
(`Ctrl+C` pour arrêter le suivi.)

Résultat attendu :
- `mongodb` : Pod `1/1 Running`, PVC `mongo-data` en `Bound`.
- `webapp` : Pod `1/1 Running` une fois l'image disponible.

### D6. En cas de problème
```bash
kubectl -n crash-course describe pod -l app=mongodb
kubectl -n crash-course logs deploy/mongodb --tail=50
kubectl -n crash-course get events --sort-by=.lastTimestamp
```
**Pourquoi ces commandes :** `describe` donne la cause (image introuvable, volume non monté), `logs` donne le message de MongoDB, `events` donne l'historique récent du namespace.

### D7. Vérifier la communication interne
```bash
kubectl -n crash-course run test-dns --rm -it --image=busybox:1.36 --restart=Never -- nslookup mongodb
```
Résultat attendu : une adresse IP (celle du Service `mongodb`).

**Pourquoi :** cela prouve que le DNS du cluster résout `mongodb`, que la ConfigMap utilise.

### D8. Enregistrer le travail et ouvrir une pull request
```bash
git status
```
Vérifier que `manifests/secret.yaml` **n'apparaît pas** dans la liste. Puis :
```bash
git add .gitignore docs manifests/namespace.yaml manifests/configmap.yaml manifests/mongodb.yaml manifests/webapp.yaml manifests/secret.example.yaml
git commit -m "feat: déploie MongoDB et l'application dans le namespace crash-course"
git push -u origin feature/etape-04-app
```
Sur GitHub, ouvrir une **pull request** de `feature/etape-04-app` vers `main`, avec la description : ticket `CHG-K8S-002`, résultats de D5 et D7.

## Validation de l'étape 4
- [ ] `kubectl -n crash-course get pvc` : `mongo-data` en `Bound`.
- [ ] Pod MongoDB en `1/1 Running`.
- [ ] `nslookup mongodb` renvoie une IP.
- [ ] `git status` ne liste jamais `secret.yaml`.
- [ ] Pull request ouverte.
- [ ] Snapshot `REF_application-ok` pris.

## Question de compréhension
Pourquoi le mot de passe n'est-il pas écrit directement dans `mongodb.yaml` ?
