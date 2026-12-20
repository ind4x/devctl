# Generated Project Samples

Reference projects generated with `devctl` illustrating the default full-stack layout, Docker database configuration, and frontend dev proxy.

## Included Samples

- [`sample-api/`](sample-api/): Spring Boot (Maven) backend with a [`docker-compose.yml`](sample-api/docker-compose.yml) provisioning `postgres:15-alpine` (`sample_api_db` on port `5432`).
- [`sample-front/`](sample-front/): Angular 21 frontend configured with environment files and an `/api` proxy targeting `http://localhost:8080`. See [`sample-front/README.md`](sample-front/README.md) for scripts and proxy details.

## Generating Your Own Workspace

These directories are for reference. To scaffold a fresh project, run `devctl init` as documented in the [root README](../README.md).
