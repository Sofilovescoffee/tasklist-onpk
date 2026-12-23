# Mongodb Helm chart

Nasadzuje MongoDB 7, internú Service a Secret s automaticky generovanými prihlasovacími údajmi. Pri upgrade sa využijú existujúce údaje. Úložisko emptyDir nie je perzistentné.

## Konfigurácia

| Parameter | Default | Popis |
|---|---|---|
| `replicaCount` | `1` | Počet inštancií (ponechať 1). |
| `image.repository` | `docker.io/library/mongo` | Repozitár image. |
| `image.tag` | `7` | Tag image. |
| `image.pullPolicy` | `IfNotPresent` | Pravidlo sťahovania image. |
| `service.port` | `27017` | Port Service. |
| `auth.secretName` | `tasklist-mongodb-secret` | Názov vytvoreného Secretu. |
| `resources.requests.cpu` | `100m` | Požadované CPU. |
| `resources.requests.memory` | `256Mi` | Požadovaná RAM. |
| `resources.limits.cpu` | `1` | CPU limit. |
| `resources.limits.memory` | `1Gi` | RAM limit. |

## Nasadenie

Z koreňového adresára repozitára:

```bash
helm upgrade --install tasklist-mongodb ./charts/mongodb -n tasklist --create-namespace
```

[Kompletný runbook](../../README.md)
