# Troubleshooting

## Build Issues

### "client version 1.38 is too old"
vastde embeds Docker client API 1.38; Docker Desktop v4.40+ requires 1.40.
**Fix:** Add `{"min-api-version": "1.38"}` to Docker Engine config (Settings -> Docker Engine).

### "run-image does not exist on the daemon"
CNB run image not cached after Docker restart. **Fix:**
```bash
docker pull docker.io/paketobuildpacks/run-jammy-full:0.1.76
```

### "builder image does not exist on the daemon"
Builder image not cached. **Fix:**
```bash
docker pull docker.selab.vastdata.com:5000/vast-builder:latest
```

### Build succeeds but "failed to save image"
Disk full. Check with `df -h /`. Docker needs ~3-4GB free for the build.
**Fix:** `docker system prune -f` or free disk space.

## Deployment Issues

### RevisionMissing
Container fails to start on K8s.
- **Missing Dockerfile.fix layer** -- apply it after `vastde functions build`
- **Cached old image** -- use unique version tags, not `:latest`
- **Local revision** -- uncheck "Make local revision" in VMS UI

### Pipeline 500 on create
Bug in vastde pipeline API. **Fix:** Create pipeline via VMS UI instead.

### 401 Unauthorized on `vastde functions create`
Session expired. **Fix:** Re-run `vastde config init` with credentials.

## Runtime Issues

### "oiiotool not found in PATH"
Aptfile packages not installed during build. **Verify:** Check build log for `libopenimageio-dev` installation.

### "ffmpeg not found in PATH"
Aptfile missing `ffmpeg` entry. **Verify:** `Aptfile` contains `ffmpeg`.

### OCIO transform fails with "config not found"
OCIO config path doesn't exist in container. **Fix:** Set `OCIO_CONFIG_PATH` env var, or verify ACES 1.3 package is installed (`/usr/share/color/opencolorio/aces_1.3/config.ocio`).

### "NFS path not accessible -- falling back to S3"
Expected behavior when NFS mount is unavailable. The function automatically falls back to S3 download/upload. Check:
- NFS mount point exists on the pod
- `NFS_MOUNT_PATH` matches the actual mount point
- NFS export is accessible from the Kubernetes node

### VastDB "connection refused"
- Check `VAST_DB_ENDPOINT` is reachable from the pod
- Verify database-enabled bucket exists with DATABASE protocol
- Check credentials (`VAST_DB_ACCESS_KEY` / `VAST_DB_SECRET_KEY`)

### Kafka delivery error
- Verify `KAFKA_BROKER` is reachable from the pod
- Check topic `spaceharbor.proxy` exists on the broker
- VAST Event Broker: use VAST local users, not AD/LDAP

## Logs

Key log markers to search for:

| Marker | Meaning |
|--------|---------|
| `INITIALIZING OIIO-PROXY-GENERATOR` | Container started, init() running |
| `I/O mode: NFS` | Using direct NFS access |
| `I/O mode: S3` | Using S3 download/upload |
| `falling back to S3` | NFS unavailable, automatic fallback |
| `Thumbnail generated` | Step 1 complete |
| `Proxy generated` | Step 2 complete |
| `PROXY GENERATION RESULTS` | Processing complete, summary follows |
| `Persisted proxy_outputs` | VastDB write successful |
| `Published proxy.generated` | Kafka event sent |
