# Infra-CI

This repository contains reusable GitHub Actions workflows for deploying applications to a VPS.

## Workflows

### Deploy to VPS

A reusable workflow that deploys an application to a VPS via SSH.

#### Usage

In your app repository, create a `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    uses: your-org/infra-ci/.github/workflows/deploy-to-vps.yml@main
    with:
      deploy_path: '/opt/your-app'
      compose_file: 'docker-compose.yml'  # optional, defaults to docker-compose.yml
    secrets:
      SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
      VPS_HOST: ${{ secrets.VPS_HOST }}
      SSH_USER: ${{ secrets.SSH_USER }}
```

#### Requirements

- VPS with Docker and Docker Compose installed.
- SSH access with private key.
- GitHub secrets configured in the calling repository.