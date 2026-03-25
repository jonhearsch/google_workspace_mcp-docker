# google_workspace_mcp Docker Mirror

Automatically tracks releases from [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) and publishes Docker images to GHCR.

## Images

```
ghcr.io/jonhearsch/google_workspace_mcp:latest
ghcr.io/jonhearsch/google_workspace_mcp:<version>
```

## How it works

A scheduled GitHub Action runs daily at 08:00 UTC:
1. Fetches the latest release tag from upstream
2. Checks if that version already exists in GHCR
3. If new, checks out the upstream source at that tag and builds + pushes the image

Platforms built: `linux/amd64`, `linux/arm64`
