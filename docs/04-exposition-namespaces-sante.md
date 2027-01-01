# 04 - Exposition, namespaces et sonde de disponibilité

## Types de Service
| Type | Accès | Usage dans le projet |
|---|---|---|
| ClusterIP (défaut) | Depuis l'intérieur du cluster uniquement | `mongodb` et `webapp` |
| NodePort | Port ouvert sur chaque nœud | Tests rapides |
| LoadBalancer | IP externe fournie par le cloud ou un load balancer | Non utilisé ici |

- NodePort : les clients doivent connaître les adresses des nœuds, qui changent.
- LoadBalancer : un load balancer souvent facturé à part ; sans fournisseur, pas d'adresse externe.
- **Ingress** et **Gateway API** : routage HTTP (par nom de site ou par chemin) vers plusieurs Services. Ils exigent un contrôleur installé dans le cluster. Ingress n'évolue plus ; Gateway API est la référence pour l'avenir.

Dans notre lab, on accède à l'application par une connexion de développement : `kubectl port-forward`, réservé aux tests.

## Namespaces
- Un namespace est un groupe nommé d'objets dans le cluster (ici `crash-course`).
- Les noms doivent être uniques seulement dans un namespace.
- Dans un même namespace, le nom court `mongodb` suffit pour joindre la base.
- **Un namespace n'est pas une barrière de sécurité** : des Pods d'autres namespaces peuvent joindre nos Services, sauf si des NetworkPolicies l'interdisent.

## Sonde de disponibilité (readiness)
- Un Pod peut être `Running` sans être `Ready` : le conteneur tourne, mais l'application ne peut pas encore répondre.
- La sonde `readinessProbe` interroge `/readyz` sur le port 8080. L'application répond « prête » seulement si MongoDB répond.
- Pendant l'échec, le Service retire le Pod de ses endpoints prêts : aucune nouvelle connexion ne lui est envoyée.
- La sonde **ne redémarre pas** le conteneur : redémarrer l'application ne ramènerait pas la base.

## Question de validation
Pourquoi un Pod non prêt reste-t-il dans le Deployment mais sort-il des endpoints du Service ?
