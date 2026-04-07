# Architecture

## Overview

oiio-proxy-generator is a stateless serverless function on VAST DataEngine. It processes EXR/DPX files as they are ingested into a VAST S3 bucket, generating color-correct thumbnails and review proxies.

## Event Flow

```
                    VAST S3 Bucket
                         |
                  [.exr/.dpx uploaded]
                         v
              DataEngine Element Trigger
          (ElementCreated, suffix: .exr,.dpx)
                         |
                    [VastEvent]
                         v
          oiio-proxy-generator container
         +-----------------------------+
         |  init(ctx)                  |
         |    - S3 client (boto3)      |
         |    - VastDB session         |
         |    - DDL table check        |
         |    - Tool availability check|
         +-----------------------------+
         |  handler(ctx, event)        |
         |    1. Parse VastEvent       |
         |    2. Extract bucket/key    |
         |    3. Resolve I/O mode      |
         |       (NFS or S3)           |
         |    4. OCIO detect colorspace|
         |    5. OCIO -> sRGB -> thumb |
         |    6. OCIO -> Rec.709       |
         |       -> oiiotool -> ffmpeg |
         |       -> proxy              |
         |    7. Persist to VastDB     |
         |    8. Publish Kafka event   |
         +-----------------------------+
                    |          |
           +-------+          +--------+
           v                           v
     VAST DataBase              Kafka Broker
   (proxy_outputs)         (spaceharbor.proxy)
```

## I/O Modes

### NFS Mode (NFS_MOUNT_PATH set)

```
VAST DASE Storage
    |
    +-- NFS export (/vast-nfs/bucket/key) ---> oiiotool reads directly
    |                                          oiiotool writes .proxies/
    +-- S3 export (s3://bucket/key) ---------- outputs visible immediately
```

- No download, no upload, no ephemeral disk for source
- OCIO intermediates written to NFS, cleaned up after
- Outputs in `.proxies/` subdirectory, visible via S3 immediately
- Automatic fallback to S3 if NFS path not accessible

### S3 Mode (NFS_MOUNT_PATH unset or unavailable)

```
S3 bucket --download--> /tmp/source.exr --oiiotool--> /tmp/thumb.jpg
                                        --ffmpeg----> /tmp/proxy.mp4
                                                         |
                                                    upload to S3
```

- Full file download to ephemeral disk
- Outputs uploaded back to S3 after generation
- Requires 5Gi ephemeral disk for large EXR files

## Module Responsibilities

| Module | Purpose |
|--------|---------|
| `main.py` | DataEngine handler: init/handler, I/O mode resolution, orchestration |
| `ocio_transform.py` | OCIO color space detection and transform via oiiotool CLI |
| `oiio_processor.py` | Thumbnail (oiiotool resize) and proxy (oiiotool + ffmpeg) generation |
| `publisher.py` | Kafka ProxyGeneratedEvent publishing |
| `vast_db_persistence.py` | VastDB proxy_outputs table: schema, DDL, persistence |

## Color Space Pipeline

```
Source EXR (detected: ACEScg / scene_linear / ARRI LogC / ...)
    |
    +--[OCIO colorconvert]--> sRGB ---------> oiiotool resize --> JPEG thumbnail
    |
    +--[OCIO colorconvert]--> Rec.709 ------> oiiotool resize --> PNG intermediate
                                                    |
                                              ffmpeg H.264 --> MP4 proxy
```

Detection priority:
1. Explicit `colorspace` EXR attribute
2. Chromaticities heuristic (ACES / Rec.709 detection)
3. Fallback: `scene_linear`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| NFS over S3 for source reads | FFmpeg/oiiotool need POSIX paths; avoids full download of 50-200MB files |
| Automatic NFS-to-S3 fallback | Resilience: mount goes down, processing continues via S3 |
| Two-step proxy (oiiotool + ffmpeg) | oiiotool handles EXR/DPX color; ffmpeg handles H.264 encoding |
| Shared file_id with exr-inspector | Enables JOINs across metadata and proxy tables without coordination |
| Custom Kafka publisher (not shared) | Different topic and event schema from other pipeline functions |
| OCIO via oiiotool CLI (not Python bindings) | Avoids PyOpenColorIO packaging issues in CNB buildpacks |
| CNB buildpack (not custom Dockerfile) | Consistent with exr-inspector; VAST runtime SDK included automatically |
