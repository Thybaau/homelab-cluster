# JAROD RBAC

Définit les droits de J.A.R.O.D. sur le cluster. J.A.R.O.D. est l'agent IA (Hermes) qui tourne sur la VM `jarod-vm` et se pilote depuis Discord. Ce chart lui donne un compte dédié et limité, au lieu d'un accès administrateur, pour consulter l'état du cluster et faire quelques actions de maintenance.

Le dépôt `jarod` (rôle Ansible `kubernetes`) dépose sur la VM un kubeconfig utilisant le token de ce compte.

| Paramètre | Valeur |
|---|---|
| Chart | Local (`helm/jarod-rbac/`) |
| Namespace | `kube-system` |
| Sync wave | 1 |
| ServiceAccount | `jarod` |
| ClusterRole | `jarod-cluster-access` |
| Token longue durée | Secret `jarod-sa-token` (kubeconfig externe) |

## Droits accordés

Ils s'appliquent à tous les namespaces (`ClusterRoleBinding`).

| Ressources | Actions |
|---|---|
| pods, services, configmaps, PVC, events, nodes | lecture |
| logs des pods | lecture |
| deployments, statefulsets, daemonsets | lecture |
| échelle des deployments et statefulsets | lecture et modification |
| deployments | `patch` (rollout restart) |
| configmaps | `patch`, `update` |

Il n'a aucun droit sur les Secrets, ni de création, de suppression ou d'`exec` dans les pods.

L'approbation sur Discord avant une modification est gérée côté agent (dépôt `jarod`), pas par Kubernetes : le RBAC seul autorise ces actions. Le droit `patch` sur les deployments ne se limite pas au redémarrage, il permet de modifier tout leur contenu.

## Vérification sur le cluster

Vérifié le 2026-12-04 : le ClusterRole en place est identique au chart, et `jarod-cluster-access-binding` est la seule liaison qui vise ce compte directement.

Comme tout compte de service, `jarod` hérite aussi des droits par défaut de Kubernetes (découverte de l'API, vérification de ses propres droits, lecture des `clustertrustbundles`), ainsi que de `sealed-secrets-service-proxier` dans le namespace `sealed-secrets`, accordé à tout utilisateur authentifié (accès au contrôleur via le proxy, utilisé par `kubeseal`).

Il ne peut pas lire les Ingress, les namespaces, les Jobs ni les Applications ArgoCD.

Pour revérifier :

```bash
kubectl auth can-i --list --as=system:serviceaccount:kube-system:jarod -n default
kubectl auth can-i get secrets --as=system:serviceaccount:kube-system:jarod -A
```

Les droits sont définis dans `helm/jarod-rbac/templates/clusterrole.yaml`.
