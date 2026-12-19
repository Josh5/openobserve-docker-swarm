# Docker Swarm Stack Releases

## Setup Portainer

### Adding a stack

In the environment, add a new stack following these steps:

1. Name the stack according to the docker-compose YAML file name in this repo.
1. Configure the stack to pull from a git repository.
1. Enter in the details for this repo.
   - Repository URL: `https://github.com/Josh5/openobserve-docker-swarm`
   - Repository reference: `refs/heads/release/v1.1.2`
1. Enter the name of the docker-compose YAML file.
1. Enable GitOps updates.
1. Configure `Fetch interval` with an interval of `5m`.
1. Configure `Environment variables`. Refer to the `*.env` files published with the release assets. Copy their contents into Portainer's **Environment variables** section (toggled to "Advanced mode") and edit as required.

## Configuration options

Use the selected template's header for its environment variables and data-directory setup.

### Object storage

For OpenObserve, choose `ZO_S3_PROVIDER=minio` (default), `aws` or `azure`. Create the bucket or container before starting the stack.

- **MinIO:** set `ZO_S3_SERVER_URL` to the S3 API URL, e.g. `http://minio:9000`, and set the bucket, region and access keys.
- **AWS S3:** leave `ZO_S3_SERVER_URL` empty and set the bucket, AWS region and access keys.
- **Azure Blob:** leave `ZO_S3_SERVER_URL`, `ZO_S3_ACCESS_KEY` and `ZO_S3_SECRET_KEY` empty, and set the container name, `AZURE_STORAGE_ACCOUNT_NAME` and `AZURE_STORAGE_ACCOUNT_KEY`.

### MinIO / S3 access policy

OpenObserve needs bucket read/write/delete permissions. Replace `openobserve-data` with your bucket name in this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::openobserve-data",
        "arn:aws:s3:::openobserve-data/*"
      ]
    }
  ]
}
```

### OpenObserve metadata database

| Mode                | `ZO_META_STORE` | `POSTGRES_REPLICAS` | `ZO_META_POSTGRES_DSN`                                        |
| ------------------- | --------------- | ------------------- | ------------------------------------------------------------- |
| SQLite (default)    | `sqlite`        | `0`                 | Empty                                                         |
| Stack PostgreSQL    | `postgres`      | `1`                 | `postgres://openobserve:<password>@postgres:5432/openobserve` |
| External PostgreSQL | `postgres`      | `0`                 | External database connection URL                              |

For stack PostgreSQL, match the DSN to `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB`, and prepare `POSTGRES_DATA_PATH` as described in the header. URL-encode reserved characters in DSN credentials.

### OpenObserve Traefik

Enable Traefik routing with `TRAEFIK_ROUTER_ENABLED=true` and set `TRAEFIK_DOMAIN`; otherwise use the published host ports. Traefik should use `--providers.swarm.network=swarm-public`.

### OpenObserve Dex

SSO is disabled by default. Set `DEX_ENABLED=true`, `DEX_CLIENT_ID`, `DEX_CLIENT_SECRET` and the three URLs: `O2_DEX_BASE_URL` (Dex issuer), `O2_CALLBACK_URL` (OpenObserve `/web/cb`) and `O2_DEX_REDIRECT_URL` (OpenObserve `/config/redirect`, registered in Dex). For external Dex, keep `DEX_REPLICAS=0`. For bundled Dex, set `DEX_REPLICAS=1` and the connector credentials; use `https://<TRAEFIK_DOMAIN>/dex` as the issuer and register its `/callback` URL with the upstream provider.

## Upgrading existing stacks

Always back up metadata and persistent storage before performing upgrades.

When upgrading OpenObserve across multiple versions, upgrade incrementally through each intermediate major/minor version release rather than skipping directly to the latest release. This ensures that internal database schema migrations run sequentially and complete cleanly on startup without data corruption.

Stack templates are published to both `release/latest` and versioned branches (such as `release/v<version>`). To perform a multi-version upgrade, update the repository reference in Portainer to target each intermediate versioned branch sequentially, verify that the stack starts cleanly and migrations complete, and then advance to the next versioned branch.
