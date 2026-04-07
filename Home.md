# oiio-proxy-generator

**Serverless thumbnail and proxy generation for high-resolution media on VAST DataEngine.**

oiio-proxy-generator is a VAST DataEngine function that automatically generates thumbnails and H.264 proxies from EXR, DPX, and other high-resolution media files as they are ingested into a VAST S3 bucket. It applies color space transforms via OpenColorIO (ACES 1.3), persists generation metadata to VAST DataBase, and publishes completion events via Kafka.

## How It Works

```
EXR/DPX file uploaded to S3 bucket
  --> VAST DataEngine ElementCreated trigger (.exr/.dpx suffix filter)
    --> oiio-proxy-generator function container
      --> Read source (NFS direct or S3 download with automatic fallback)
      --> Detect color space (OCIO metadata + chromaticities heuristic)
      --> OCIO transform to sRGB --> oiiotool resize --> 256x256 JPEG thumbnail
      --> OCIO transform to Rec.709 --> oiiotool resize --> ffmpeg --> 1920x1080 H.264 MP4 proxy
      --> Persist to VAST DataBase (proxy_outputs table, shared file_id with exr-inspector)
      --> Publish ProxyGeneratedEvent to Kafka (spaceharbor.proxy topic)
```

Supports two I/O modes via `NFS_MOUNT_PATH` env var:
- **NFS mode** (recommended): Reads source and writes outputs directly on the VAST NFS mount. No S3 transfer. Fastest path.
- **S3 mode** (fallback): Downloads source via boto3, uploads outputs after generation. Automatic fallback if NFS path is unavailable.

## What It Generates

| Output | Format | Resolution | Color Space | Use Case |
|--------|--------|-----------|-------------|----------|
| Thumbnail | JPEG (quality 85) | 256x256 | sRGB | Web UI previews, asset browsers |
| Proxy | H.264 MP4 (CRF 23) | 1920x1080 | Rec.709 | Client review, editorial playback |

## Parallel Pipeline with exr-inspector

Both functions trigger on the same `ElementCreated` event and run in parallel:

```
ElementCreated (.exr)
  |
  +---> exr-inspector        --> files, parts, channels, attributes tables
  |     (256KB Range GET)
  |
  +---> oiio-proxy-generator --> proxy_outputs table
        (full file read)
```

Shared `file_id` computation (`SHA256(path + mtime + MD5(path))[:16]`) enables JOINs across all tables.

## Quick Start

```bash
# Install dependencies
pip install -r functions/oiio_proxy_generator/requirements.txt

# Run tests
cd functions/oiio_proxy_generator
python -m pytest test_vast_db_persistence.py -v

# Build for DataEngine
vastde functions build oiio-proxy-generator \
  --target functions/oiio_proxy_generator --pull-policy never

# Apply Dockerfile.fix and push
docker build --platform linux/amd64 --no-cache \
  -t $REGISTRY/oiio-proxy-generator:v1.2.0 -f Dockerfile.fix .
docker push $REGISTRY/oiio-proxy-generator:v1.2.0
```

## Wiki Pages

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Event flow, module design, NFS/S3 I/O modes, design decisions |
| [Configuration](Configuration) | Environment variables, resource sizing, pipeline setup |
| [Database Schema](Database-Schema) | proxy_outputs table, file_id computation, JOIN examples |
| [Deployment Guide](Deployment-Guide) | Build, push, create function, configure pipeline |
| [Performance Optimization](Performance-Optimization) | NFS tuning, resource allocation, autoscaling |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

## Requirements

- **VAST Cluster** 5.4+ with DataEngine enabled
- **vastde CLI** v5.4.1+
- **Docker** with `min-api-version: "1.38"`
- **Python** 3.12 (container runtime)
- **System tools**: oiiotool (OpenImageIO), ffmpeg
- **S3 bucket** with DataEngine element trigger
- **Database-enabled bucket** for VAST DataBase persistence
