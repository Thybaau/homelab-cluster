# Docker Hardened Images (DHI)

Migration progressive des images du cluster vers [Docker Hardened Images](https://docs.docker.com/dhi/) : images minimales, non-root, en général sans shell ni gestionnaire de paquets (sauf variantes `-dev`).

## État

Au 2026-12-18. Inventaire complet : `_bmad-output/specs/spec-dhi-migration/image-inventory.md`.

| Image | Tag | Fichier | Migrée le |
|---|---|---|---|
| `dhi.io/cloudflared` | `2026.11.2` | `helm/cloudflare/values.yaml` | 2026-12-03 |
| `dhi.io/blackbox-exporter` | `0.30.0-debian13` | `helm/blackbox-exporter/values.yaml` | 2026-12-16 |
| `dhi.io/postgres-exporter` | `0.21.1-debian13` | `helm/postgres-exporter/values.yaml` | 2026-12-16 |
| `dhi.io/stakater-reloader` | `1.4.25-debian13` | `helm/reloader/values.yaml` (clé racine `image`) | 2026-12-16 |
| `dhi.io/stakater-reloader-chart` (chart, remplace la surcharge d'image ci-dessus) | `2.2.21` | `argocd-apps/reloader-app.yml`, `helm/reloader/values.yaml` (`nameOverride`) | 2026-12-19 |
| `dhi.io/homepage` | `2.10.0-debian13` | `helm/homepage/values.yaml` (`app.image`, `runAsUser: 1000` conservé) | 2026-12-19 |
| `dhi.io/busybox` | `1.37.0-debian13` | `helm/homepage` (`app.initImage`), `helm/home-assistant/values.yaml` (init HACS), `helm/system-upgrade-controller/values.yaml` (`cleanup.image`), `argocd-apps/adguard-home-app.yml` (init du chart) | 2026-12-19 |
| `dhi.io/eclipse-mosquitto` | `2.1.4-debian13` | `helm/mosquitto/values.yaml` (`image`, `initImage` busybox pour l'init `init-passwd`) | 2026-12-19 |
| `dhi.io/kubectl` | `1.37.4-debian13` | `helm/system-upgrade-controller/values.yaml` (`kubectlImage`, cordon des Jobs d'upgrade K3s) | 2026-12-16 |
| `dhi.io/sealed-secrets-chart` (chart, avec l'image `sealed-secrets-controller:0.41.2-debian13`) | `2.22.0` | `argocd-apps/sealed-secrets-app.yml`, `helm/sealed-secrets/values.yaml` (`nameOverride`) | 2026-12-19 |

Autres images : inchangées. Les `runAsUser` existants sont conservés (ces images n'ont aucun volume ; l'UID natif DHI est 65532).

Vérifications du lot 2 : tirage sur les deux nœuds, Applications `Synced/Healthy`, sondes blackbox et `pg_up` à 1, `cordon --dry-run=server` réussi avec `dhi.io/kubectl`.

### Lot 3 : pile d'observabilité, par charts Helm DHI (déployé le 2026-12-19)

Depuis le 2026-12-19, trois charts viennent de `dhi.io` (dépôt OCI) et non plus de leur dépôt upstream. Le chart embarque et épingle (par digest) ses images : plus aucune surcharge d'image dans les values. Cela remplace la ligne « Autres images : inchangées » pour la pile `monitoring`.

| Chart DHI | Version | Remplace | Application | Images embarquées |
|---|---|---|---|---|
| `kube-prometheus-stack-chart` | `93.11.1` | `kube-prometheus-stack` 96.2.2 | `argocd-apps/prometheus-stack-app.yml` | Prometheus, Alertmanager, Prometheus Operator 0.96.0 et son config-reloader, kube-webhook-certgen, Grafana 13.4.0 et son sidecar, kube-state-metrics, node-exporter |
| `loki-chart` | `21.6.7` | `loki` 22.0.1 | `argocd-apps/loki-app.yml` | Loki, sidecar k8s |
| `alloy-chart` | `1.17.0` | `alloy` 1.16.1 | `argocd-apps/alloy-app.yml` | Alloy, config-reloader |

Seule image du namespace `monitoring` hors DHI : `deziss/du_exporter` (pas d'équivalent).

Ce qu'il faut savoir :

- **Noms :** le nom de chart se termine par `-chart`, ce qui renomme ressources, labels et sélecteurs (le sélecteur d'un Deployment est immuable). Chaque `values.yaml` pose donc `nameOverride` (`kube-prometheus-stack`, `loki`, `alloy`) : noms, sélecteurs et volumes sont identiques à avant (comparaison de `helm template`).
- **UID :** les charts DHI imposent 65532 ; les UID des volumes existants sont conservés par surcharge (Grafana 472, Loki 10001, Prometheus et Alertmanager 1000/2000). Alloy reste root (lecture de `/var/log/pods`). node-exporter : `image.distroless: false` (le chart parent force la variante distroless).
- **Dépôt OCI dans ArgoCD :** le secret `dhi-registry-repo` (SealedSecret dans `helm/argocd-config/templates/dhi-repo-sealedsecret.yaml`, type `helm`, `enableOCI`) donne à ArgoCD l'accès à `dhi.io`. Il est distinct de `registries.yaml`, qui ne sert qu'aux nœuds. Un seul secret couvre tous les charts `dhi.io`.
- **Renovate :** il suit les trois charts comme des dépendances `dhi.io/<chart>` (vérifié au Dependency Dashboard). Les groupes `monitoring-stack*` ont été supprimés : un chart = une dépendance. Deux avertissements `releaseTimestamp` apparaissent dans « Repository Problems » : voulus, liés à `timestamp-optional`.
- **Versions :** le chart DHI de la pile est plus ancien que l'upstream (93.11.1 contre 96.x) ; la différence est absorbée sans changement de CRD.
- **Vérifié après déploiement :** 23 Applications `Synced/Healthy`, mêmes 4 PVC et données conservées, 32/32 cibles Prometheus `up`, Alertmanager configuré, Grafana avec ses sources et dashboards, logs des deux nœuds dans Loki. Non testé : envoi d'une alerte vers Discord.

### Lot 4 : Sealed Secrets, Reloader et Homepage (déployé le 2026-12-19)

- **Sealed Secrets** (`sealed-secrets-chart` 2.22.0) : pod `Running`, 18 SealedSecrets déchiffrés, `kubeseal` inchangé ; clés sauvegardées avant (10).
- **Reloader** (`stakater-reloader-chart` 2.2.21) : même Deployment et même sélecteur grâce à `nameOverride`, contrôleurs ConfigMaps/Secrets démarrés.
- **Homepage** (`homepage:2.10.0-debian13`) : testée avant poussée avec un pod temporaire (UID 1000, racine en lecture seule), puis après déploiement : page, fond d'écran et sondes blackbox OK, vérifiée à l'œil le 2026-12-19.
- ArgoCD a pris le commit en environ 5 minutes (sondage de 3 minutes).

## Reste à migrer (analyse du 2026-12-19)

Principe : privilégier le chart DHI quand il existe. Les charts ci-dessous ont été tirés puis rendus avec nos values et comparés au rendu upstream (noms, sélecteurs, images, UID, CRD). Aucune image n'a été tirée ni démarrée pour cette analyse. Un chart introuvable sous le nom `<nom>-chart` n'est pas prouvé absent du catalogue : seuls ces noms ont été essayés.

### Par chart DHI

| Chart DHI | Version DHI (upstream actuel) | Remplace | Écarts de rendu avec `nameOverride` | Risque |
|---|---|---|---|---|
| `sealed-secrets-chart` (**migré le 2026-12-19**) | 2.22.0 (2.22.0) | Application `sealed-secrets` | Image `sealed-secrets-controller:0.41.2-debian13` ; `fsGroup` 65534 → 65532 ; CRD identique. `nameOverride: sealed-secrets` garde le nom du contrôleur (`kubeseal --controller-name=sealed-secrets` inchangé). Les clés sont des Secrets hors chart. | Faible. Sauvegarder les clés avant (`scripts/backup-sealed-secrets-keys.sh`) |
| `stakater-reloader-chart` (**migré le 2026-12-19**) | 2.2.21 (2.2.21) | Application `reloader` | UID 65534 → 65532 (+ `runAsGroup`), sans données ; noms et sélecteur identiques avec `nameOverride: reloader` ; surcharge `image:` retirée. | Très faible |
| `argocd-chart` | 10.20.12 (10.20.12) | `argo/argo-cd` du `helmfile.yaml` (pas une Application) | Noms et 6 NetworkPolicies identiques. Images `argocd` 3.6.7, `dex` 2.46.1, `redis` 8.12.2 `-compat` (8.6.4-alpine avant) ; Redis en UID 65532 avec un `emptyDir` pour ses logs. Inclut dex : plus de migration de dex à part. | Moyen : voir ci-dessous |
| `kured-chart` | 6.1.0 (6.1.0) | Application `kured` | Conteneur nommé `kured-chart`. Plus de `privileged` : UID 65532, capability `KILL`, `hostPID`, `--reboot-method=signal` au lieu de `nsenter`. Gain de sécurité important. | Moyen : la méthode `signal` est à valider par un vrai reboot (capability `KILL` pour un non-root, systemd des nœuds) |
| `blackbox-exporter-chart` | 11.26.2 (12.1.1) | Application `blackbox-exporter` | Chart DHI plus ancien d'une majeure ; perd `automountServiceAccountToken: false` ; image déjà en DHI. `nameOverride: prometheus-blackbox-exporter` | Faible, mais gain nul : à laisser tel quel |

ArgoCD : il est installé par Helmfile sur le master (rôle Ansible `gitops_tools`), pas géré par une Application. La bascule demande donc : `helm registry login dhi.io` dans le rôle (jeton déjà fourni à Ansible), `chart: oci://dhi.io/argocd-chart` dans le `helmfile.yaml`, et de vérifier que Renovate suit un chart OCI dans Helmfile. La mise à jour redémarre ArgoCD (interface indisponible quelques minutes, applications intactes) ; retour arrière par `helm rollback` depuis le master.

**Reconstruction du cluster (dépendance circulaire) :** le secret `dhi-registry-repo` est un SealedSecret, et le chart de Sealed Secrets vient désormais de `dhi.io`. Sur un cluster neuf, sans contrôleur, le secret n'est pas déchiffré, ArgoCD ne peut pas tirer le chart et le contrôleur ne s'installe jamais. Étape manuelle à prévoir : installer d'abord Sealed Secrets depuis l'upstream (`https://bitnami.github.io/sealed-secrets`, chart `sealed-secrets` 2.22.0), ou créer une fois le secret de dépôt en clair ; ArgoCD reprend ensuite la main avec le chart DHI. Correctif durable possible : déclarer le dépôt `dhi.io` dans Helmfile/Ansible, comme ArgoCD (à voir avec la migration d'ArgoCD). Aucun risque en fonctionnement normal : le secret déchiffré existe déjà.

### Sans chart DHI : changement d'image seul

Aucun chart DHI trouvé pour ces services (noms essayés : `metallb`, `metallb-controller`, `postgres-exporter`, `prometheus-postgres-exporter`, `postgresql`, `mosquitto`, `eclipse-mosquitto`, `zigbee2mqtt`, `adguard-home`, `home-assistant`). `homepage-chart` existe mais embarque Homepage 1.13.2 (nous sommes en 2.10.0) et ne remplace pas notre chart local (SealedSecrets, NetworkPolicies, ConfigMaps) : on migre l'image seule.

| Service | Image DHI | Classe | Point d'attention |
|---|---|---|---|
| Homepage (**migrée le 2026-12-19**) + init busybox | `homepage:2.10.0-debian13` ; init `busybox:1.37.0-debian13` (**migré le 2026-12-19**) | B | Même version qu'avant. Testé avec un pod temporaire (UID 1000, racine en lecture seule) : page, fond d'écran et API répondent. L'init busybox reste à migrer. |
| Mosquitto + init (**migrés le 2026-12-19**) | `eclipse-mosquitto:2.1.4-debian13` (2.0.23 avant) ; init `busybox:1.37.0-debian13` | B | `runAsUser: 1883` conservé. L'image n'a pas de shell : l'init `init-passwd` utilise busybox (`initImage` dans les values, non suivie par Renovate). Testé avant poussée avec la vraie base `mosquitto.db` (30 messages retained restaurés), authentification et identifiants de zigbee2mqtt OK. |
| PostgreSQL (Valhafin) | `postgres:15.20-alpine` | B | UID 999 conservé, `PGDATA` explicite, `pg_dump` avant |
| Init HACS, init AdGuard, CronJob cleanup k3s (**migrés le 2026-12-19**) | `busybox:1.37.0-debian13` | B | HACS : `runAsUser: 0` ajouté. AdGuard : surcharge de l'`alpine` codé en dur dans le chart (values inline : Renovate ne la suit pas). Testés avec des pods temporaires : `[[ ]]`, `readlink`, `xargs`, `basename`, `wget` HTTPS, `unzip`, `mv`, `cp`. |
| MetalLB (controller, speaker, frr-k8s, FRR) | `metallb-*`, `frr` | C | Speaker en root ; variante `-compat` pour frr-k8s ; touche le réseau du cluster |
| Home Assistant, AdGuard, Zigbee2MQTT, yq, du_exporter, SUC, k3s-upgrade, Valhafin | — | D | Conservées (voir `image-inventory.md`) |

### Ordre proposé

1. **sealed-secrets et reloader** par chart (faits le 2026-12-19) : sans données, rendu quasi identique.
2. **ArgoCD par chart** (avec Redis et dex) : un seul changement Helmfile/Ansible.
3. **kured par chart**, après un test de reboot contrôlé.
4. Images seules : Homepage et inits busybox (faits le 2026-12-19), Mosquitto (fait le 2026-12-19), PostgreSQL, puis MetalLB en dernier.

## Renovate et DHI

- **Tag (images migrées seules, hors chart) :** épingler la forme complète avec le suffixe de base (`0.30.0-debian13`). Renovate ne proposera que ce suffixe : `-debian14` sera à faire à la main. Ne concerne pas les services migrés par chart DHI (pile `monitoring`, Sealed Secrets) : le chart choisit et épingle lui-même ses images (tag et digest), la base Debian suit donc la version du chart.
- **Blocage corrigé (2026-12-16) :** `dhi.io` et `ghcr.io` ne donnent pas de date de publication, donc `minimumReleaseAge` mettait les versions en « pending » sans jamais créer de PR (`cloudflared` 2026.12.0, `homepage` resté en v2.2.0). La dernière règle de `renovate.json5` accepte l'absence de date (`timestamp-optional`) et limite PR et automerge au week-end. Plus de délai de 3 ou 7 jours pour ces images.
- **Image + chart :** blackbox-exporter et postgres-exporter ont chacun un groupe Renovate (celui de reloader a disparu avec son passage au chart) (values + Application) : une seule PR si les deux mises à jour sont disponibles ensemble, sans garantie sinon. Leurs mineures ne sont pas automergées.
- **Limite :** les images en values inline (`prometheus-stack-app.yml`, `adguard-home-app.yml`, `helmfile.yaml`) ne sont pas vues par Renovate.
- **À vérifier :** PR `cloudflared` 2026.12.0 et `homepage` le week-end des 19-20 décembre.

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
