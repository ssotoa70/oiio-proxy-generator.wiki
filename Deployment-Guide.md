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
# Run from the project root directory
vastde functions build oiio-proxy-generator \
  --target functions/oiio_proxy_generator \
  --pull-policy never
```

## Step 3: Apply Dockerfile.fix

CNB buildpack images require an additional layer to set `LD_LIBRARY_PATH` and `PATH` for apt-installed binaries (oiiotool, ffmpeg):

```bash
docker build --platform linux/amd64 --no-cache \
  -t $REGISTRY_HOST/oiio-proxy-generator:v2.0.0 \
  -f Dockerfile.fix .
```

## Step 4: Push to Container Registry

Always use unique version tags (not `:latest`) to avoid K8s image caching issues:

```bash
docker push $REGISTRY_HOST/oiio-proxy-generator:v2.0.0
```

## Step 5: Create or Update the Function

```bash
# First time
vastde functions create \
  --name oiio-proxy-generator \
  --description "Proxy and thumbnail generation from EXR/DPX" \
  --container-registry selab-docker \
  --artifact-source oiio-proxy-generator \
  --image-tag v2.0.0

# Subsequent updates
vastde functions update oiio-proxy-generator --image-tag v2.0.0
```

## Step 6: Configure Pipeline (VMS UI)

The function can share a pipeline with exr-inspector for parallel execution.

1. **Manage Elements** -> **Pipelines** -> Edit existing or create new
2. **Add environment variables:**

   | Variable | Value |
   |----------|-------|
   | `S3_ENDPOINT` | `http://$DATA_VIP` |
   | `S3_ACCESS_KEY` | your access key |
   | `S3_SECRET_KEY` | your secret key |
   | `VAST_DB_BUCKET` | `sergio-db` |
   | `VAST_DB_SCHEMA` | `exr_metadata_2` |

3. **Link trigger:** Use an element trigger with `.exr` suffix filter
4. **Set delivery:** `unordered`
5. **Deploy** the pipeline

## Step 7: Deploy and Verify

```bash
vastde pipelines deploy $PIPELINE_NAME
vastde pipelines get $PIPELINE_NAME    # Status should be "Ready"
```

## Step 8: Test

Upload a test EXR file:

```bash
aws s3 cp sample.exr s3://$SOURCE_BUCKET/ \
  --endpoint-url http://$DATA_VIP
```

Check logs:

```bash
vastde logs get $PIPELINE_NAME --since 5m
```

Verify outputs exist:

```bash
aws s3 ls s3://$SOURCE_BUCKET/.proxies/ \
  --endpoint-url http://$DATA_VIP
```

## Updating the Function

```bash
# 1. Rebuild from project root
vastde functions build oiio-proxy-generator \
  --target functions/oiio_proxy_generator --pull-policy never

# 2. Apply Dockerfile.fix with NEW version tag
docker build --platform linux/amd64 --no-cache \
  -t $REGISTRY_HOST/oiio-proxy-generator:v2.1.0 -f Dockerfile.fix .
docker push $REGISTRY_HOST/oiio-proxy-generator:v2.1.0

# 3. Update function and redeploy
vastde functions update oiio-proxy-generator --image-tag v2.1.0
vastde pipelines deploy $PIPELINE_NAME
```
