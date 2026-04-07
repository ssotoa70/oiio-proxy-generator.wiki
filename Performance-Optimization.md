# Performance Optimization

## I/O Mode Impact

| Mode | Source Read | Output Write | Ephemeral Disk | Speedup |
|------|-----------|-------------|----------------|---------|
| S3 | Full download (50-200MB) | Full upload | 5Gi | Baseline |
| NFS | Direct read (zero copy) | Direct write | 1Gi (intermediates only) | ~2-3x faster |

**Always use NFS mode in production.** Set `NFS_MOUNT_PATH` to the VAST NFS mount point. S3 fallback is automatic if the mount becomes unavailable.

## NFS Mount Tuning

For Kubernetes pods mounting VAST NFS:

```
rsize=1048576,wsize=1048576,nconnect=8,noatime,nfsvers=3
```

| Option | Value | Why |
|--------|-------|-----|
| `rsize/wsize` | 1MB | Large sequential reads for EXR files |
| `nconnect` | 8 | Multi-connection parallelism |
| `noatime` | - | Avoid metadata updates on reads |
| `nfsvers` | 3 | Maximum throughput (avoids NFSv4 delegation overhead) |

## Resource Sizing by File Type

| Source | CPU | Memory | Processing Time |
|--------|-----|--------|----------------|
| 2K EXR (8MB) | 500m | 512Mi | ~5s |
| 4K EXR (50MB) | 1000m | 1Gi | ~15-30s |
| 4K DPX (25MB) | 1000m | 1Gi | ~10-20s |
| 8K EXR (200MB) | 2000m | 2Gi | ~60-120s |

## Autoscaling

| Setting | Value | Rationale |
|---------|-------|-----------|
| RPS factor | **1** | CPU-bound; don't share a pod |
| minScale | **1** | Avoid cold start (loads oiiotool + ffmpeg) |
| maxScale | **5** | Cap total cluster memory (5 x 2GB = 10GB) |
| Scale-down delay | **60s** | Avoid thrashing during burst ingestion |

## Bottlenecks

1. **ffmpeg H.264 encoding** -- single-threaded by default with `-preset fast`. Consider `-preset ultrafast` for 2x speed at cost of file size.
2. **OCIO color transform** -- CPU-bound, one transform per output. Two transforms per file (sRGB + Rec.709).
3. **oiiotool resize** -- Memory-bound for large files. Full image loaded into RAM.

## Optimization Roadmap

| Change | Impact | Status |
|--------|--------|--------|
| NFS direct I/O | ~2-3x throughput | Implemented (v1.2.0) |
| Automatic NFS/S3 fallback | Resilience | Implemented (v1.2.0) |
| Batch OCIO transform (single intermediate) | -1 transform per file | Planned |
| ffmpeg `-preset ultrafast` option | 2x encode speed | Planned |
| Sequence-aware processing (detect frame range) | Skip duplicate transforms | Planned |
