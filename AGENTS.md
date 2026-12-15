# tailscale-admin-mcp

Go MCP server for the Tailscale API (policy file, devices, OpenAPI-driven calls) and Aperture admin config; stdio or `-tsnet` (own tailnet node, WhoIs-gated), shipped as a Docker image.

## Shipping

- Branch/PR policy: direct pushes to `main` are allowed (or open a PR).
- Pre-commit: run `just check` (`gofmt`, `go vet`). If tools, env vars, or transport behavior changed, update the matching `README.md` sections. Keep `go.sum` committed.
- Never stage `.env*` (except `.env.example`), `temp/`, `target/`, or anything containing `TS_OAUTH_CLIENT_SECRET` or other Tailscale/Aperture credentials.
- Suggested scopes: `policy`, `devices`, `aperture`, `api`, `tsnet`, `docker`.
- Release (only when asked, or when the diff changes shipped behavior): bump the image tag in `docker-compose.yml` (`image: ...:vX.Y.Z`) and `Version` in `main.go` (`mcp.Implementation`), commit `chore: release vX.Y.Z`, push, wait for `Check` to pass on that commit, then `git tag vX.Y.Z && git push origin vX.Y.Z`. Patch for `fix`/`chore`, minor for `feat`. Skip if the tag exists (`git tag -l vX.Y.Z`). Never move or delete a published tag unless told to.
- CI: watch `Check` (`.github/workflows/check.yml`): `gofmt`, `go vet`, Docker build. `Publish` runs on `v*` tags and pushes `ghcr.io/barolinecrewer/tailscale-admin-mcp` (`vX.Y.Z` + `latest`, amd64); report both runs and confirm the package stays public.
