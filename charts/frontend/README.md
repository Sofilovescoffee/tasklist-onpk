# Frontend Helm chart

Nasadzuje webové rozhranie aplikácie TaskList. Frontend komunikuje s backendom cez internú Service.

## Konfigurácia

| Parameter | Default | Popis |
|---|---|---|
| `replicaCount` | `2` | Počet replík. |
| `image.repository` | `docker.io/sofilovescoffee/tasklist-frontend` | Repozitár image. |
| `image.tag` | `1.0.0` | Tag image. |
| `image.pullPolicy` | `IfNotPresent` | Pravidlo sťahovania image. |
| `service.port` | `3000` | Port Service. |
| `service.type` | `NodePort` | Typ Service. |
| `service.nodePort` | `30080` | Port pri použití NodePort. |
| `config.appVersion` | `1.0.0` | Hodnota APP_VERSION. |
| `config.backendUrl` | `http://tasklist-backend:8080` | Adresa backendu. |
| `resources.requests.cpu` | `100m` | Požadované CPU. |
| `resources.requests.memory` | `128Mi` | Požadovaná RAM. |
| `resources.limits.cpu` | `500m` | CPU limit. |
| `resources.limits.memory` | `256Mi` | RAM limit. |

## Nasadenie

Z koreňového adresára repozitára:

```bash
helm upgrade --install tasklist-frontend ./charts/frontend -n tasklist
```

[Kompletný runbook](../../README.md)
