# AIStor Docker Compose Deployment

This repository contains a Docker Compose deployment for MinIO AIStor Server as an S3-compatible data store for objects, tables, and files.

The default stack starts one AIStor server container for local development and end-to-end testing:

- S3 API: `http://localhost:9000`
- AIStor Console: `http://localhost:9001`
- Bootstrap buckets: `objects`, `tables`, `files`

![MinIO AIStor dashboard](screenshot.png)

> The included distributed Compose topology is available as an explicit alternate for licenses that support distributed mode. For production high availability, run AIStor across separate hosts with locally attached drives, or use the AIStor Kubernetes Operator.

## Files

- `docker-compose.yaml` - Default license-compatible single-node setup for local development and end-to-end testing.
- `docker-compose.distributed.yaml` - Four-node distributed topology with NGINX load balancing for licenses that support distributed mode.
- `nginx.conf` - S3 API and console reverse proxy configuration.
- `.env.example` - Environment template for image tags, ports, URLs, license path, and bucket names.
- `.gitignore` - Prevents committing AIStor license files, local secrets, and TLS material.

## Prerequisites

- Docker Engine with Docker Compose v2.
- A valid MinIO AIStor license file saved locally as `license`, or a custom path configured with `AISTOR_LICENSE_FILE`.
- License entitlement for the number of AIStor server instances you start. The default stack starts one AIStor instance.
- Enough disk capacity for the AIStor data volume. For distributed or production deployments, map each data path to a separate locally attached disk instead of Docker-managed volumes.

## Get a Free AIStor License

AIStor requires an active MinIO license before the container can start.

1. Open [min.io/download](https://www.min.io/download).
2. Select **Request License Key**.
3. Complete the MinIO license request flow.
4. Save the license token or downloaded license content into a local file named `license` in this directory.
5. Keep the file private. The repository ignores `license`, `minio.license`, and `*.license` so license material is not committed.

If you store the file somewhere else, set `AISTOR_LICENSE_FILE` in `.env`:

```sh
AISTOR_LICENSE_FILE=/secure/path/to/minio.license
```

## Quick Start

Create local configuration and secrets:

```sh
cp .env.example .env
mkdir -p secrets
printf '%s' 'aistoradmin' > secrets/aistor_root_user
openssl rand -base64 32 > secrets/aistor_root_password
```

Place your AIStor license in `./license`, or update `AISTOR_LICENSE_FILE` in `.env` before starting the stack.

Start the stack:

```sh
docker compose pull
docker compose up -d
```

If your license supports distributed mode and you want the four-node test topology, use:

```sh
docker compose -f docker-compose.distributed.yaml pull
docker compose -f docker-compose.distributed.yaml up -d
```

Check health:

```sh
docker compose ps
docker compose logs aistor-init
curl -f http://localhost:9000/minio/health/live
```

Open the console at `http://localhost:9001` and sign in with:

- Username: value of `secrets/aistor_root_user`
- Password: value of `secrets/aistor_root_password`

## S3 Client Setup

Install the MinIO client (`mc`) and create an alias:

```sh
mc alias set aistor http://localhost:9000 \
  "$(cat secrets/aistor_root_user)" \
  "$(cat secrets/aistor_root_password)"

mc admin info aistor
mc ls aistor
```

The `aistor-init` service creates the `objects`, `tables`, and `files` buckets and enables bucket versioning for each one. Change the bucket names in `.env` if your applications expect different names.

## Production Checklist

- Pin `AISTOR_IMAGE`, `MC_IMAGE`, and `NGINX_IMAGE` to tested immutable versions instead of `latest`.
- Replace the generated local root password with a managed secret from your secret manager.
- Keep `license`, `minio.license`, `.env`, `secrets/`, and `certs/` out of git.
- Rotate credentials immediately if a local secret or license file is ever copied into logs, tickets, screenshots, or commits.
- Put TLS in front of the service or configure AIStor/NGINX certificates before exposing it outside a trusted network.
- Set `AISTOR_SERVER_URL` and `AISTOR_BROWSER_REDIRECT_URL` to the real public HTTPS URLs.
- Use dedicated locally attached disks for each AIStor data path; avoid network-attached storage for AIStor drives.
- Monitor disk, network, and container health. Storage and network throughput are the primary performance constraints for AIStor.
- For real production HA, deploy across separate hosts or Kubernetes. A single Docker host remains a single point of failure even with distributed AIStor containers.
- Confirm your AIStor license supports the selected topology before switching from the default single-node stack to `docker-compose.distributed.yaml`.

## Operations

Stop services without deleting data:

```sh
docker compose down
```

Delete the cluster and all Docker-managed data volumes:

```sh
docker compose down -v
```

View AIStor logs:

```sh
docker compose logs -f aistor
```
