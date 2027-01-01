# 00 - Méthode de travail et sommaire

## Objectif du projet
Construire un cluster Kubernetes à 3 nœuds, y déployer l'application « team-directory » et sa base MongoDB, puis intégrer ce déploiement dans la chaîne DevSecOps (GitLab CI, Nexus, analyses SAST et SCA).

**Pourquoi ce projet ?** Kubernetes est aujourd'hui le standard pour exécuter des applications en conteneurs. Un DevSecOps doit savoir non seulement l'installer, mais aussi le sécuriser et l'automatiser. Ce projet couvre ces trois aspects dans un environnement contrôlé.

## Vue d'ensemble

![Chronologie des 9 étapes](images/chronologie-etapes.svg)

Avant de commencer, lire le dossier des prérequis : [00b - Prérequis, VM et architecture](00b-prerequis-et-vm.md).

## Règles de travail (environnement professionnel)
Chaque étape suit le même cycle. Cette discipline existe pour qu'on puisse toujours revenir en arrière et savoir qui a changé quoi.

| Étape du cycle | Ce qu'on fait | Pourquoi |
|---|---|---|
| 1. Ticket | Ouvrir un ticket de changement `CHG-K8S-00X` décrivant l'objectif | Tracer chaque modification, comme en entreprise |
| 2. Snapshot | Prendre un snapshot VMware nommé `PRE_...` avant toute modification | Pouvoir revenir à l'état précédent en quelques secondes |
| 3. Branche | Créer une branche Git `feature/etape-0X-nom` | Ne jamais modifier directement `main` |
| 4. Action | Exécuter les commandes de l'étape, vérifier le résultat attendu | Avancer une action à la fois |
| 5. Validation | Cocher les contrôles de validation de l'étape | Ne pas avancer sur une base instable |
| 6. Pull request | Ouvrir une pull request (GitHub) ou merge request (GitLab) vers `main` | Faire relire le travail avant intégration |
| 7. Snapshot final | Prendre un snapshot `REF_...` quand tout fonctionne | Disposer d'un point de référence propre |
| 8. Rapport | Remplir le rapport de fin d'étape (`etape-09-rapport.md` sert de modèle) | Garder une trace écrite des résultats |

### Convention de nommage
- Tickets : `CHG-K8S-002`, `CHG-K8S-003`, etc. (le `CHG-K8S-001` existe déjà : snapshots `PRE_config-reseau` et `REF_reseau-ok`).
- Snapshots : `PRE_<sujet>` avant, `REF_<sujet>-ok` après.
- Branches : `feature/etape-04-app`, `feature/etape-06-pipeline`.
- Messages de commit : un verbe à l'impératif et le « quoi » (`feat: ajoute le Service webapp`).

## Sommaire
- [00b - Prérequis, VM et architecture](00b-prerequis-et-vm.md) : à lire en premier
- [Étape 1 - Cadrage et réseau](etapes/etape-01-cadrage.md)
- [Étape 2 - Préparation des nœuds](etapes/etape-02-preparation-noeuds.md)
- [Étape 3 - Installation du cluster](etapes/etape-03-cluster-kubeadm.md)
- [Étape 4 - MongoDB et application](etapes/etape-04-mongodb-application.md)
- [Étape 5 - Tests de résilience](etapes/etape-05-tests-resilience.md)
- [Étape 6 - Pipeline GitLab CI](etapes/etape-06-pipeline-gitlab.md)
- [Étape 7 - Sécurité](etapes/etape-07-securite.md)
- [Étape 8 - Supervision](etapes/etape-08-supervision.md)
- [Étape 9 - Rapport de fin de projet](etapes/etape-09-rapport.md)

Les notes de cours de la vidéo se trouvent dans `docs/01` à `docs/05`. Les manifestes sont dans `manifests/`.
