# Deployment Guide

## Prerequisites

- **vastde CLI** v5.4.1+ installed and configured
- **Docker** running with `"min-api-version": "1.38"` in daemon config
- **VAST Cluster** 5.4+ with DataEngine enabled
- **Container registry** connected to your DataEngine tenant (e.g., `selab-docker`)
- **S3 bucket** (source view) for EXR/DPX file ingestion
- **Database-enabled bucket** (S3 + DATABASE protocols) for persistence

## Step 1: Configure vastde CLI

```bash
vastde config init \
  --vms-url $VMS_URL \
  --tenant $TENANT_NAME \
  --username $USERNAME \
  --password $PASSWORD \
  --builder-image-url $BUILDER_IMAGE_URL

vastde config view
vastde functions list
```

## Step 2: Build the Function Image

```bash
vastde functions build oiio-proxy-generator \
  --target functions/oiio_proxy_generator \
  --pull-policy never
```

## Step 3: Apply Dockerfile.fix

CNB buildpack images require an additional layer for library paths:

```bash
docker build --platform linux/amd64 --no-cache \
  -t $REGISTRY_HOST/oiio-proxy-generator:v1.2.0 \
  -f Dockerfile.fix .
```

## Step 4: Push to Container Registry

```bash
docker push $REGISTRY_HOST/oiio-proxy-generator:v1.2.0
```

## Step 5: Create the Function

```bash
vastde functions create \
  --name oiio-proxy-generator \
  --description "Proxy and thumbnail generation from EXR/DPX with OCIO color transforms" \
  --container-registry selab-docker \
  --artifact-source oiio-proxy-generator \
  --image-tag v1.2.0
```

## Step 6: Create Element Trigger

Can share a trigger with exr-inspector for parallel execution:

```bash
vastde triggers create \
  --type Element \
  --name exr-dpx-trigger \
  --description "Watch for new EXR/DPX files" \
  --source-bucket $SOURCE_BUCKET \
  --events "ObjectCreated:*" \
  --name-suffix ".exr"
```

## Step 7: Create Pipeline (VMS UI)

1. **Manage Elements** -> **Pipelines** -> **Create New Pipeline**
2. **Name:** `oiio-proxy-pipeline`
3. **Add environment variables:**

   | Variable | Value |
   |----------|-------|
   | `NFS_MOUNT_PATH` | `/vast-nfs` (or your mount point) |
   | `S3_ENDPOINT` | `http://$DATA_VIP` |
   | `S3_ACCESS_KEY` | `$ACCESS_KEY` |
   | `S3_SECRET_KEY` | `$SECRET_KEY` |
   | `VAST_DB_BUCKET` | `sergio-db` |
   | `VAST_DB_SCHEMA` | `exr_metadata_2` |

4. **Add function deployment:** Select `oiio-proxy-generator`
5. **Link trigger:** Connect `exr-dpx-trigger`
6. **Set delivery:** `unordered`
7. **Deploy** the pipeline

## Step 8: Verify

```bash
vastde functions get oiio-proxy-generator -o json
vastde pipelines list
```

## Step 9: Test

Upload a test EXR file:

```bash
aws s3 cp sample.exr s3://$SOURCE_BUCKET/ \
  --endpoint-url http://$DATA_VIP
```

Check logs:

```bash
vastde logs get oiio-proxy-pipeline --since 5m
```

## Updating the Function

```bash
# Rebuild
vastde functions build oiio-proxy-generator \
  --target functions/oiio_proxy_generator --pull-policy never

# Apply fix + push with new tag
docker build --platform linux/amd64 --no-cache \
  -t $REGISTRY_HOST/oiio-proxy-generator:v1.3.0 -f Dockerfile.fix .
docker push $REGISTRY_HOST/oiio-proxy-generator:v1.3.0

# Update function
vastde functions update oiio-proxy-generator --image-tag v1.3.0

# Redeploy pipeline
vastde pipelines deploy oiio-proxy-pipeline
```
