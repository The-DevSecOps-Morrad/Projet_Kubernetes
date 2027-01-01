# Projet Kubernetes : cluster et application team-directory

## Objectif
Monter un petit cluster Kubernetes et y déployer l'application « team-directory » (frontend web + base MongoDB), en suivant la vidéo d'introduction à Kubernetes, puis intégrer le déploiement dans la Software Factory GitLab (SAST, SCA, DAST).

## Source
Vidéo : https://youtu.be/o2zAj8WRNIY (transcription fournie par l'auteur du projet).

## Structure du dépôt
- `docs/01-concepts.md` : conteneurs, plan de contrôle, nœuds, kubelet, réseau
- `docs/02-objets-pod-deployment-service.md` : Pod, Deployment, ReplicaSet, Service, labels
- `docs/03-configuration-stockage.md` : ConfigMap, Secret, volume, PVC, StatefulSet
- `docs/04-exposition-namespaces-sante.md` : NodePort, LoadBalancer, Ingress, namespace, readiness
- `docs/05-exploitation-et-tests.md` : apply, scale, résilience, récupération
- `manifests/` : fichiers YAML de l'application

## Plan par étapes (une validation avant l'étape suivante)
1. **Cadrage** : ticket de changement, snapshot VMware des 3 VM (`k8s-cp-01`, `k8s-w-01`, `k8s-w-02`). Validation : les 3 VM se joignent sur 192.168.50.0/24.
2. **Compréhension** : lire les docs 01 et 02, répondre au quiz. Validation : réponses correctes.
3. **Installation du cluster** : 1 plan de contrôle, 2 workers, réseau de Pods. Validation : `kubectl get nodes` affiche 3 nœuds Ready.
4. **Base de données** : namespace, Secret, PVC, Deployment et Service MongoDB. Validation : le Pod MongoDB est Running et son volume est Bound.
5. **Application** : ConfigMap, Deployment et Service `webapp`, sonde `/readyz`. Validation : le Service répond.
6. **Tests de résilience** (doc 05) : supprimer un Pod, passer à 2 réplicas, arrêter puis relancer MongoDB. Validation : l'enregistrement survit.
7. **Intégration Software Factory** : image dans Nexus via GitLab CI, SAST et SCA avant déploiement, déploiement sur le cluster.
8. **Sécurité** : RBAC, NetworkPolicies, secrets hors du dépôt, chiffrement d'etcd, scan des images.
9. **Supervision et rapport de fin de projet** : métriques dans Grafana, rapport d'étape.

## Points de sécurité retenus de la vidéo
- Un Secret est encodé en base64, pas chiffré : limiter qui peut le lire et chiffrer etcd.
- Un fichier Secret contient des mots de passe : il ne doit jamais être poussé en clair dans Git.
- Un namespace n'est pas une frontière de sécurité : ajouter RBAC et NetworkPolicies.
- Un sélecteur de Service mal écrit ne produit aucune erreur : le contrôler dans le pipeline.
- Kubernetes ne sauvegarde pas la base : les sauvegardes restent à mettre en place.
