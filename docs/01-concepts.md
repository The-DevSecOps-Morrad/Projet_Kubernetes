# 01 - Concepts de base

## 1. Le problème
Une application (annuaire d'équipe) enregistre des données dans une base MongoDB. Chacune tourne dans son propre conteneur. Si un conteneur est remplacé, il faut retrouver l'application, la joindre, et conserver les données.

## 2. Conteneurs
- Une **image** contient le code, ses bibliothèques et la commande de démarrage.
- Un **conteneur** est une copie en cours d'exécution d'une image.
- Notre projet utilise deux images : une image construite à partir de notre code, et une image MongoDB existante.
- Kubernetes démarre des conteneurs à partir d'images existantes. Il ne construit pas l'application.

## 3. Pourquoi Kubernetes
Sans orchestrateur, il faut choisir la machine de chaque conteneur, relancer ceux qui tombent, ajouter des copies et mettre à jour les adresses réseau à la main.

On décrit l'**état voulu** (par exemple : 2 copies de l'application). Kubernetes compare cet état à l'état réel et agit sur l'écart.

Contrepartie : un cluster est un logiciel de plus à installer, mettre à jour, sécuriser et superviser. Pour une petite application, une seule VM peut suffire. Kubernetes ne corrige pas le code et ne sauvegarde pas la base.

## 4. Plan de contrôle
- **Contrôleur** : programme qui tourne en boucle et comble l'écart entre état voulu et état réel.
- **Plan de contrôle** : ensemble des programmes qui gèrent le cluster.
- **API server** : passage obligatoire de toute demande de changement.
- **etcd** : base clé-valeur où l'état voulu est stocké.
- **Scheduler** : choisit le nœud sur lequel un Pod démarre.
- **Nœud** : machine physique ou virtuelle qui exécute les conteneurs. Sur un petit cluster, un seul nœud peut tenir les deux rôles.

## 5. Kubelet et réseau
- **Kubelet** : agent présent sur chaque nœud. Il démarre les conteneurs demandés via le runtime et remonte leur statut à l'API server.
- Chaque Pod reçoit une adresse IP. Le réseau du cluster relie les Pods entre nœuds.
- **DNS du cluster** : transforme les noms de Service en adresses IP.
- Le trafic applicatif ne passe **pas** par l'API server : le plan de contrôle décide, il ne transporte pas les requêtes.

## Question de validation
Pourquoi l'API server ne voit-il pas les requêtes des utilisateurs envoyées à l'application ?
