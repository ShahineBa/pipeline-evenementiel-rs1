# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> Toute modification ultérieure passe par une PR relue par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☐

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (S) |
| Clé S3 d'un fichier | `<job_id>/<filename>` |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2c9a1e-8b7d-4c5e-9f01-2a3b4c5d6e7f",
  "bucket": "uploads",
  "key": "3f2c9a1e-8b7d-4c5e-9f01-2a3b4c5d6e7f/rapport.txt",
  "filename": "rapport.txt"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition (UUID v4) |
| `status` | S | API puis Worker | `PENDING`, `DONE` ou `FAILED` |
| `filename` | S | API | nom nettoyé (`secure_filename`) |
| `submitted_at` | S | API | date ISO 8601 UTC |
| `processed_at` | S | Worker | date ISO 8601 UTC |
| `lines` | N | Worker | si `DONE` |
| `words` | N | Worker | si `DONE` |
| `bytes` | N | Worker | si `DONE` |
| `sha256` | S | Worker | empreinte hexadécimale, si `DONE` |
| `error` | S | Worker | raison de l'échec, si `FAILED` |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | multipart, champ `file` | `202 {"job_id": "…"}` · `400 {"error": "…"}` si `file` manquant |
| `GET /status/<job_id>` | — | `200` item DynamoDB en JSON · `404 {"error": "…"}` si inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": "…"}` · `503 {"status": "error"}` si Floci injoignable |
| `GET /metrics` | — | `200` format texte Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` + statistiques, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent | item `FAILED` + `error`, `delete_message`, `jobs_failed_total` +1 |
| Message illisible | pas de suppression, `VisibilityTimeout=0` pour un nouvel essai, puis DLQ `jobs-dlq` après 3 réceptions. Le worker ne plante jamais. |

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total` (Counter), `http_requests_total{route,code}` (Counter), `upload_bytes` (Histogram) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total` (Counter), `jobs_failed_total` (Counter), `job_processing_seconds` (Histogram) |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |
| `SECRETS_DIR` | `/run/secrets` |
| `METRICS_PORT` (worker) | `9100` |
| `APP_VERSION` (API) | `dev` |

**Secrets** : `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>` en mode Swarm (API, worker, init). S'ils sont absents (mode compose), repli sur les variables `AWS_ACCESS_KEY_ID` et `AWS_SECRET_ACCESS_KEY` (identifiants factices pour Floci).
