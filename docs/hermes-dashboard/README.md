# Hermes Dashboard

Expose dans le cluster le dashboard de l'agent JAROD, qui tourne hors cluster sur la VM `192.168.0.150`, port 9119.

| Paramètre | Valeur |
|---|---|
| Chart | Local (`helm/hermes-dashboard/`) |
| Namespace | `hermes` |
| Sync wave | 1 |
| Accès | `https://hermes.caremelle.org` |

Le chart déploie un Service, les endpoints pointant vers la VM, un Middleware Traefik de réécriture d'hôte et un Ingress. L'IP et le port se changent dans `values.yaml` (`externalService`).
