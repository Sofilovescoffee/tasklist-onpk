# Backend Helm chart

Nasadzuje API aplikácie. Connection string získava z MongoDB Secretu a INSTANCE_NAME z názvu podu.

## Konfigurácia

| Parameter | Default | Popis |
|---|---|---|
| `replicaCount` | `3` | Počet replík. |
| `image.repository` | `docker.io/sofilovescoffee/tasklist-backend` | Repozitár image. |
| `image.tag` | `1.0.0` | Tag image. |
| `image.pullPolicy` | `IfNotPresent` | Pravidlo sťahovania image. |
| `service.port` | `8080` | Port Service. |
| `config.appVersion` | `1.0.0` | Hodnota APP_VERSION. |
| `config.mongoDb` | `todos` | Názov databázy. |
| `mongodb.secretName` | `tasklist-mongodb-secret` | Názov MongoDB Secretu. |
| `mongodb.secretKey` | `MONGO_URL` | Kľúč s connection stringom. |
| `resources.requests.cpu` | `100m` | Požadované CPU. |
| `resources.requests.memory` | `128Mi` | Požadovaná RAM. |
| `resources.limits.cpu` | `500m` | CPU limit. |
| `resources.limits.memory` | `256Mi` | RAM limit. |

## Nasadenie

Z koreňového adresára repozitára:

```bash
helm upgrade --install tasklist-backend ./charts/backend -n tasklist
```

[Kompletný runbook](../../README.md)
