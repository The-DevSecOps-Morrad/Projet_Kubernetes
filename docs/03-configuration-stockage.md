# 03 - Configuration et stockage

## ConfigMap
Réglages ordinaires stockés hors de l'image, sous forme de clés et valeurs.
Dans notre projet : `app-config` contient `MONGO_HOST=mongodb` et `MONGO_DB=team_directory`.

## Secret
Même principe pour les valeurs confidentielles, avec des droits d'accès plus stricts.
Dans notre projet : `mongo-secret` contient le nom d'utilisateur et le mot de passe.

Attention, à retenir pour la sécurité :
- Un Secret est **encodé** en base64, il n'est **pas chiffré**. Qui peut lire le Secret peut décoder la valeur.
- Ce qui protège réellement : limiter les droits de lecture (RBAC) et chiffrer les données dans etcd.
- Le fichier YAML d'un Secret contient les valeurs : il ne doit jamais être poussé en clair dans Git. Voir `manifests/secret.example.yaml`.

Le Deployment ne contient que des **références** (`configMapRef`, `secretKeyRef`). Les valeurs restent dans leurs propres objets.

## Volumes et PVC
- Les données de MongoDB vivent dans `/data/db`. Sans volume, elles disparaissent avec le conteneur.
- Un **volume** est relié au conteneur par un `volumeMount`.
- Le Pod ne nomme pas un disque : il nomme une **PersistentVolumeClaim (PVC)**, une demande de stockage (ici `mongo-data`, 1 Gi).
- Le cluster répond par un **PersistentVolume (PV)**, le stockage réel. Sur un petit cluster local, c'est souvent un dossier du nœud.
- La PVC et son volume existent indépendamment de tout Pod : un Pod remplacé retrouve les mêmes données.
- Un volume n'est pas une sauvegarde : si le stockage est perdu, les données le sont aussi.

## StatefulSet
Utilisé pour les bases en cluster : chaque réplica a un nom stable (numéroté) et sa propre PVC.
Kubernetes ne synchronise pas les données entre réplicas : c'est la réplication propre à la base.
Notre base est unique : un **Deployment** suffit, avec la stratégie `Recreate` (l'ancien Pod s'arrête avant que le nouveau démarre, pour ne jamais avoir deux Pods sur les mêmes fichiers). Contrepartie : une brève indisponibilité lors d'une mise à jour.

## Question de validation
Pourquoi la stratégie `Recreate` est-elle préférable ici à `RollingUpdate` ?
