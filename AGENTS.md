# Repository Guidelines

## Project Structure

- `Dockerfile` builds the Keycloak 26 image, installs the Cloudflare Turnstile provider, and packages the `kb` theme.
- `docker-compose.yml` runs the local development instance and mounts `themes/`. Login and Admin Console settings live in `themes/kb/login/` and `themes/kb/admin/`.
- `assets/favicon.svg` is the source for both theme favicons. `scripts/build-theme-icons.sh` generates the local copies under the mounted theme directories. Commit the source SVG and leave the generated copies ignored.

## Build and Local Development

Run commands from the repository root.

- `docker build -t kb-keycloak:26.0 .` builds the standalone image using the versions pinned in the Dockerfile.
- `docker compose up -d --build` rebuilds and starts Keycloak. Open the Admin Console at `http://localhost:8180`.
- `./scripts/build-theme-icons.sh` regenerates the mounted favicons after SVG changes. Install ImageMagick with the `magick` command available.

## Coding Style

Use two-space indentation in YAML and Bash blocks. Preserve Bash strict mode and quote paths and variable expansions. Use lowercase, hyphenated names for shell scripts. Keep theme settings in Keycloak's `key=value` properties format.

## Verification

The repository relies on a manual smoke test. Run `docker compose config --quiet` after Compose changes and `bash -n scripts/build-theme-icons.sh` after script changes. Build and start the image, then confirm the service becomes healthy with `docker compose ps`. For theme changes, select `kb` for the affected theme in a local realm and verify the favicon in the browser.

## Commits and Pull Requests

Use short, Conventional Commit-style subjects, such as `feat: update Keycloak image` or `chore(icon): update favicon`. Describe affected components and verification in the PR. Link the issue when available and include screenshots for visible theme changes. Pushing a `v*` tag publishes an image to GHCR and creates a GitHub Release.

## Runtime Configuration

Use `.env.example` for local settings and keep real credentials in the deployment environment. Follow the Turnstile setup in `README.md` when changing realm authentication flows or CSP.
