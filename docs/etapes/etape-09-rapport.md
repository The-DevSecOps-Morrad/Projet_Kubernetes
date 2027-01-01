# Étape 9 - Rapport de fin de projet (modèle)

Copier ce modèle pour chaque étape (`docs/rapports/rapport-etape-0X.md`) puis le remplir. Un rapport sans preuve (sortie de commande, capture, lien de pull request) n'est pas valide.

## Vue d'ensemble pour le rapport final

![Chronologie des 9 étapes](../images/chronologie-etapes.svg)

Le rapport final suit cette chronologie : chaque bloc doit renvoyer vers son rapport d'étape et sa pull request.

![Architecture globale de référence](../images/architecture-globale.svg)

Le schéma ci-dessus est à reprendre dans la section 1 du rapport final, avec les adresses réelles de votre lab.

## 1. Identification
- Projet : Projet Kubernetes (GIT / Software Factory)
- Étape : X - nom de l'étape
- Ticket de changement : CHG-K8S-00X
- Date de début et de fin :
- Branche Git et pull request : `feature/etape-0X-...`, lien :
- Snapshots pris : `PRE_...` et `REF_...`

## 2. Objectif
Rappeler en une phrase ce que l'étape devait prouver.

## 3. Actions réalisées
Pour chaque action : la commande exécutée, ce qu'elle fait et pourquoi on l'a lancée.

| # | Commande ou action | Pourquoi | Résultat observé |
|---|---|---|---|
| 1 | | | |

## 4. Validation
Reprendre la liste de validation de l'étape et cocher chaque point, avec la preuve associée.

## 5. Problèmes rencontrés
Décrire chaque incident : symptôme, cause trouvée, correction appliquée, commande de vérification.

## 6. Bilan de sécurité (étapes 6 à 8)
- Analyses SAST et SCA : nombre de problèmes par gravité, décision (corrigé, accepté avec justification, reporté).
- Points de sécurité vérifiés (RBAC, NetworkPolicy, chiffrement etcd).

## 7. Suite
Ce qui reste à faire et la prochaine étape.

## Rapport de fin de projet
En plus des rapports d'étape, le rapport final contient :
1. Schéma de l'architecture (nœuds, Services, Pods, flux réseau).
2. Tableau récapitulatif des tickets `CHG-K8S-00X` et des pull requests fusionnées.
3. Liste des points de sécurité appliqués, avec la vidéo source et les documents du dépôt.
4. Leçons apprises : ce qui a été plus difficile que prévu et pourquoi.
