# Étape 6 - Pipeline GitLab CI et intégration à la Software Factory

## Objectif
Faire en sorte que chaque modification de l'application passe automatiquement par : construction de l'image, analyses de sécurité (SAST, SCA), publication dans Nexus, puis déploiement sur le cluster. **Aucune commande manuelle sur le cluster.**

## Pourquoi cette étape
C'est le cœur du DevSecOps : la sécurité est intégrée au pipeline, pas ajoutée à la fin.
- **Build automatique** : même processus à chaque fois, donc reproductible.
- **SAST** (analyse statique) : cherche des failles dans le code source avant l'exécution.
- **SCA** (analyse des dépendances) : cherche des bibliothèques vulnérables (ex. `lodash`, `express`, vus dans le projet).
- **Nexus** : dépôt central des images validées.
- **Déploiement automatisé** : le cluster ne reçoit que des images passées par le pipeline.

## Schéma du flux CI/CD

![Flux CI/CD : du commit au déploiement](../images/flux-cicd.svg)

Ce schéma montre le chemin suivi par un commit : le développeur pousse, GitLab CI construit et analyse, Nexus reçoit l'image validée, et seul le job `deploy-k8s` touche le cluster. En cas d'échec d'une analyse, le pipeline s'arrête et le code revient au développeur.

## Prérequis
- Accès au GitLab de la Software Factory et à son projet.
- Un **GitLab Runner** capable d'exécuter Docker (mode « docker » ou « docker-in-docker »).
- Nexus accessible depuis le runner, avec un compte de publication.
- Étape 5 validée.

| Élément | Attendu | Vérification |
|---|---|---|
| Runner | En ligne, mode Docker | GitLab : Settings > CI/CD > Runners |
| Nexus | Joignable depuis le runner | `curl -sI http://<NEXUS_REGISTRY>/v2/` |
| Réseau | Runner vers cluster (port 6443) | `nc -zv k8s-cp-01 6443` depuis le runner |
| Étape 5 | Validée | Case cochée dans `etape-05-tests-resilience.md` |

## Procédure

### F1. Snapshot et ticket
Ticket `CHG-K8S-003` « Intégrer le déploiement à GitLab CI ». Snapshot `PRE_pipeline` sur la VM du runner et sur k8s-cp-01.

### F2. Créer la branche
```bash
cd ~/Projet_Kubernetes
git checkout main && git pull
git checkout -b feature/etape-06-pipeline
```

### F3. Préparer le kubeconfig de déploiement (sans droits administrateur)
Le pipeline ne doit **jamais** recevoir le compte administrateur du cluster. Nous créons un compte limité à l'étape 7 (ServiceAccount `ci-deployer`). Le fichier d'accès sera stocké dans GitLab, pas dans Git.

Voir la création du compte dans `etape-07-securite.md`, section S1.

### F4. Ajouter les variables GitLab
Dans GitLab : **Settings > CI/CD > Variables > Add variable**.

| Clé | Type | Valeur | Options cochées | Pourquoi ces options |
|---|---|---|---|---|
| `KUBECONFIG_FILE` | File | contenu du kubeconfig de `ci-deployer` | Protected | Type File : GitLab écrit la valeur dans un fichier temporaire. L'option Masked n'est pas disponible pour ce type. La protection suffit ici. |
| `NEXUS_REGISTRY` | Variable | `nexus.exemple.local:8082` (adresse réelle du Nexus) | Protected | Adresse non secrète, limitée aux branches protégées |
| `NEXUS_USER` | Variable | compte de publication Nexus | Protected | Identifiant de publication |
| `NEXUS_PASSWORD` | Variable | mot de passe Nexus | Masked, Protected | Secret : masqué dans les journaux du pipeline |

**Pourquoi :** les variables protégées ne sont disponibles que sur les branches protégées (`main`). Les variables masquées n'apparaissent jamais dans les journaux du pipeline.

### F5. Créer le fichier `.gitlab-ci.yml` (à la racine du dépôt)
```yaml
stages:
  - build
  - security
  - deploy

include:
  - template: Security/SAST.gitlab-ci.yml
  - template: Security/Dependency-Scanning.gitlab-ci.yml

build-image:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t "$NEXUS_REGISTRY/team-directory:$CI_COMMIT_SHORT_SHA" .
    - echo "$NEXUS_PASSWORD" | docker login "$NEXUS_REGISTRY" -u "$NEXUS_USER" --password-stdin
    - docker push "$NEXUS_REGISTRY/team-directory:$CI_COMMIT_SHORT_SHA"

deploy-k8s:
  stage: deploy
  image:
    name: bitnami/kubectl:latest
    entrypoint: [""]
  environment: lab
  script:
    - kubectl --kubeconfig "$KUBECONFIG_FILE" -n crash-course set image deployment/webapp webapp="$NEXUS_REGISTRY/team-directory:$CI_COMMIT_SHORT_SHA"
    - kubectl --kubeconfig "$KUBECONFIG_FILE" -n crash-course rollout status deployment/webapp --timeout=120s
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

**Explication ligne par ligne des blocs importants :**
- `stages` : l'ordre d'exécution. Le déploiement ne démarre que si build et security ont réussi.
- `include` : ajoute les analyses officielles GitLab (SAST et dépendances).
- `docker:24-dind` : permet de construire une image dans un conteneur (Docker-in-Docker).
- `$CI_COMMIT_SHORT_SHA` : tag unique par commit. On sait toujours quelle version tourne, et on peut revenir en arrière.
- `set image` : change uniquement l'image du Deployment, sans toucher au reste.
- `rollout status` : attend que le déploiement soit réussi ; sinon le pipeline échoue.
- `rules` : ne déploie que depuis `main`. Une branche de travail ne touche jamais le cluster.

### F6. Mettre à jour le manifeste webapp
Dans `manifests/webapp.yaml`, l'image doit correspondre au registre Nexus. Le pipeline la remplace à chaque déploiement, mais la valeur de départ doit rester cohérente : `image: nexus.exemple.local:8082/team-directory:1.0`.

### F7. Ajouter le Dockerfile
Créer à la racine un fichier `Dockerfile` correspondant à l'application (image de base, copie du code, commande de démarrage, port 8080). Sans ce fichier, l'étape `build-image` échoue. Son contenu dépend du langage de l'application : à définir avec l'équipe de développement.

### F8. Pousser et observer le pipeline
```bash
git add .gitlab-ci.yml Dockerfile manifests/webapp.yaml
git commit -m "ci: ajoute le pipeline build, sécurité et déploiement"
git push -u origin feature/etape-06-pipeline
```
Ouvrir la **merge request** vers `main` dans GitLab. Observer : **CI/CD > Pipelines**. Chaque job doit être vert.

Après fusion dans `main`, le job `deploy-k8s` doit réussir. Vérifier côté cluster :
```bash
kubectl -n crash-course get deployment webapp -o jsonpath='{.spec.template.spec.containers[0].image}'
```
Résultat attendu : l'image porte le SHA du dernier commit.

## Validation de l'étape 6
- [ ] Variables GitLab créées, `KUBECONFIG_FILE` de type File et protégée.
- [ ] Les jobs `build-image`, `sast` et `dependency_scanning` sont verts.
- [ ] Le job `deploy-k8s` est vert après fusion sur `main`.
- [ ] L'image du Deployment `webapp` correspond au dernier commit.
- [ ] Rapports SAST/SCA consignés dans le rapport de l'étape 9.
- [ ] Snapshot `REF_pipeline-ok` pris.

## Question de compréhension
Pourquoi le job de déploiement n'utilise-t-il pas le compte administrateur du cluster ?
