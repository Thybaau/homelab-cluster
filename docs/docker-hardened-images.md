# Docker Hardened Images (DHI)

Migration progressive des images du cluster vers [Docker Hardened Images](https://docs.docker.com/dhi/) : images minimales, non-root, en général sans shell ni gestionnaire de paquets (sauf variantes `-dev`).

## État

| Image | Statut |
|---|---|
| `dhi.io/cloudflared` | Migrée |
| Autres images | Inchangées |

## Authentification

`dhi.io` exige un compte Docker Hub (gratuit) et un jeton d'accès en lecture seule.

| Secret | Où | Utilisé par |
|---|---|---|
| `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | GitHub Actions | `deploy.yml` → rôle Ansible `registry_auth` |
| Mêmes noms | Mend (developer.mend.io, Credentials) | `hostRules` de `renovate.json5` |

Le rôle `registry_auth` écrit `/etc/rancher/k3s/registries.yaml` (root, `0600`) sur chaque nœud et redémarre k3s, un nœud à la fois, si le fichier change. Sans secrets, il ne modifie rien. Aucun `imagePullSecrets` n'est nécessaire.

**Renouveler le jeton :** mettre à jour le secret dans GitHub et dans Mend, puis lancer `Deploy k3s Cluster` (`workflow_dispatch`).

## Migrer une image

1. Vérifier dans le [catalogue](https://github.com/docker-hardened-images/catalog) : tag, UID, point d'entrée, présence d'un shell.
2. Comparer avec le manifest : `command`, `args`, sondes `exec`, initContainers, volumes et droits.
3. Écrire l'image dans `helm/<nom>/values.yaml` (`repository: dhi.io/<nom>`, tag épinglé) pour que Renovate la suive.
4. Tester le tirage sur un nœud : `sudo k3s crictl pull dhi.io/<nom>:<tag>`.
5. Après la synchronisation ArgoCD : pod `Ready`, logs sans erreur, fonction testée.

Retour arrière : revert du commit.

## Points d'attention

- Beaucoup d'images DHI tournent en UID 65532 : vérifier les volumes existants et les conteneurs qui ont besoin de root.
- Sans shell, déboguer avec `kubectl debug -it <pod> --image=dhi.io/busybox:1.37 --target=<conteneur>`.
- Une surcharge d'image sur un chart externe ne suit plus les montées du chart ; dans des values inline, Renovate ne la voit pas.
- L'offre gratuite n'a pas de SLA de correction ni de support étendu.
