## Environment Variables Guide — `docker-compose.yml`

`docker-compose.local.yml` needs no configuration — it's a dev-only Postgres container with hardcoded `postgres`/`default` and trust auth.

### Required (compose will fail to start without these)

| Variable                | Used by        | Notes                                                         |
| ----------------------- | -------------- | ------------------------------------------------------------- |
| `POSTGRES_DB`           | `db`, `backup` | Database name                                                 |
| `POSTGRES_USER`         | `db`, `backup` | Database user                                                 |
| `POSTGRES_PASSWORD`     | `db`, `backup` | Database password                                             |
| `JWT_SECRET_KEY`        | `webapi`       | JWT signing key, must be ≥32 characters                       |
| `GOOGLE_AUTH_CLIENT_ID` | `webapi`       | Google OAuth 2.0 web client ID from Google Cloud Console      |
| `HETZNER_S3_ENDPOINT`   | `backup-sync`  | S3-compatible endpoint for Hetzner Storage Box/Object Storage |
| `HETZNER_S3_ACCESS_KEY` | `backup-sync`  | Access key for backup uploads                                 |
| `HETZNER_S3_SECRET_KEY` | `backup-sync`  | Secret key for backup uploads                                 |
| `HETZNER_S3_BUCKET`     | `backup-sync`  | Bucket name where nightly DB backups get synced               |

### Optional (have defaults / empty is fine)

| Variable                      | Used by  | Notes                                                                                                             |
| ----------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| `CONNECTION_STRING`           | `webapi` | Only set if you want to override the auto-built `Host=db;...` connection string (e.g. pointing at an external DB) |
| `LETTERMINT_API_KEY`          | `webapi` | Transactional email provider (Lettermint). Leave blank to disable email sending                                   |
| `OTEL_SERVICE_NAME`           | `webapi` | Grafana/OpenTelemetry service name for traces                                                                     |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `webapi` | OTLP collector endpoint (Grafana Alloy/Cloud)                                                                     |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `webapi` | Usually `grpc` or `http/protobuf`                                                                                 |
| `OTEL_RESOURCE_ATTRIBUTES`    | `webapi` | e.g. `deployment.environment=production`                                                                          |
| `OTEL_EXPORTER_OTLP_HEADERS`  | `webapi` | Auth headers for the OTLP endpoint (e.g. Grafana Cloud API key)                                                   |
