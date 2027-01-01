# 02 - Pod, Deployment, ReplicaSet, Service

## Pod
- Plus petite unité exécutée : un ou plusieurs conteneurs qui partagent une adresse IP.
- Un Pod ne change pas de nœud. Si son conteneur plante, le kubelet le relance dans le même Pod.
- Si le Pod est supprimé ou si son nœud tombe, il disparaît. Un Pod créé à la main n'a aucun contrôleur pour le remplacer.

## Deployment et ReplicaSet
- Un **Deployment** décrit une application : un modèle de Pod (template) et un nombre de réplicas.
- Le Deployment crée un **ReplicaSet**, dont le seul rôle est de maintenir le nombre de Pods voulu.
- Lors d'une mise à jour du template, le Deployment crée un second ReplicaSet et fait la bascule progressive (rollout).
- Notre base MongoDB est un Deployment à 1 réplica : si son Pod disparaît, un nouveau Pod est créé, avec un nouveau nom et peut-être une nouvelle IP.

## Service
- Un **Service** donne un point d'accès stable à un groupe de Pods changeants.
- Il sélectionne les Pods par **label** (clé/valeur), pas par nom.
- Il reçoit une IP fixe (cluster IP) et un nom DNS. Les connexions sont réparties entre les Pods prêts (endpoints prêts uniquement).

## Labels : le fil qui relie les objets
Dans `webapp.yaml`, le label `app: webapp` apparaît à trois endroits :
1. le template du Pod ;
2. le `selector` du Deployment ;
3. le `selector` du Service.

Pièges à retenir :
- Un Deployment dont le selector ne correspond pas au label du template est **refusé** par l'API server.
- Un Service avec une faute de frappe dans son selector est **créé sans erreur**, mais n'envoie de trafic vers aucun Pod.

## Ports
- `port` : port exposé par le Service (80 pour l'application).
- `targetPort` : port du conteneur (8080 pour l'application, 27017 pour MongoDB).

## Question de validation
Pourquoi le Service `mongodb` reste-t-il joignable après le remplacement du Pod MongoDB ?
