# google_workspace_mcp Docker Mirror

Automatically tracks releases from [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) and publishes multi-platform Docker images to GHCR.

## Usage

```bash
docker pull ghcr.io/jonhearsch/google_workspace_mcp:latest
# or pin to a specific version
docker pull ghcr.io/jonhearsch/google_workspace_mcp:v1.15.0
```

### Docker Compose

```yaml
services:
  gws_mcp:
    image: ghcr.io/jonhearsch/google_workspace_mcp:latest
    ports:
      - "8000:8000"
    environment:
      - GOOGLE_MCP_CREDENTIALS_DIR=/app/store_creds
    volumes:
      - ./client_secret.json:/app/client_secret.json:ro
      - store_creds:/app/store_creds:rw
    env_file:
      - .env

volumes:
  store_creds:
```

## How it works

A GitHub Action runs daily at 08:00 UTC (and on manual dispatch):

1. Queries the GitHub API for the latest upstream release tag
2. Checks GHCR to see if that tag has already been built
3. If new, checks out the upstream source at that tag and builds + pushes the image

Platforms: `linux/amd64`, `linux/arm64`
