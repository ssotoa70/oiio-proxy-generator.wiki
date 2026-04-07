# Configuration

All configuration via environment variables in the pipeline deployment.

## I/O Mode

| Variable | Description | Default |
|----------|-------------|---------|
| `NFS_MOUNT_PATH` | NFS mount point for direct I/O (e.g., `/vast-nfs`). If set and accessible, bypasses S3 download/upload. Automatic fallback to S3 if path unavailable. | (unset = S3 mode) |

## S3 Access

| Variable | Description |
|----------|-------------|
| `S3_ENDPOINT` | VAST S3 data VIP (e.g., `http://$DATA_VIP`) |
| `S3_ACCESS_KEY` | S3 access key |
| `S3_SECRET_KEY` | S3 secret key |

## VAST DataBase

| Variable | Description | Default |
|----------|-------------|---------|
| `VAST_DB_ENDPOINT` | DataBase endpoint | Falls back to `S3_ENDPOINT` |
| `VAST_DB_ACCESS_KEY` | DataBase access key | Falls back to `S3_ACCESS_KEY` |
| `VAST_DB_SECRET_KEY` | DataBase secret key | Falls back to `S3_SECRET_KEY` |
| `VAST_DB_BUCKET` | Database-enabled bucket | `sergio-db` |
| `VAST_DB_SCHEMA` | Schema name (auto-created, shared with exr-inspector) | `exr_metadata_2` |

## Kafka

| Variable | Description | Default |
|----------|-------------|---------|
| `KAFKA_BROKER` | Kafka broker address | `vastbroker:9092` |
| `KAFKA_TOPIC` | Topic for proxy completion events | `spaceharbor.proxy` |

## Processing

| Variable | Description | Default |
|----------|-------------|---------|
| `OCIO_CONFIG_PATH` | OCIO config file path | `/usr/share/color/opencolorio/aces_1.3/config.ocio` |
| `OIIO_TIMEOUT` | Subprocess timeout in seconds | `300` |
| `DEV_MODE` | Skip Kafka publishing and S3 I/O when `true` | `false` |

## Deployment Resources

| Resource | Recommended | Notes |
|----------|-------------|-------|
| CPU request | 500m | ffmpeg + OCIO are CPU-bound |
| CPU limit | 2000m | ffmpeg parallelizes internally |
| Memory request | 512Mi | Full EXR in memory for color transform |
| Memory limit | 2Gi | 4K EXR + OCIO + resize intermediates |
| Ephemeral disk | 1Gi (NFS) / 5Gi (S3) | NFS mode needs only OCIO intermediates |
| Timeout | 600s | 4K EXR encode can take 30-60s |
| RPS factor | 1 | One file per pod (CPU-bound) |
| minScale | 1 | Avoid cold start |
| maxScale | 5 | Cap memory (5 pods x 2GB = 10GB) |
| Delivery | unordered | Each file is independent |
| Scale-down delay | 60s | Avoid thrashing during burst ingestion |
