## Checks and releases

This guide describes the proposed workflow for [PR #15](https://github.com/YuvalAnteby/AURA/pull/15). Check the PR and repository settings for rollout status.

Every pull request, including a stacked PR against a feature branch, and every push to `main` runs `ci.yml`. Gitleaks scans repository history. The **CI passed** gate requires successful change detection, a clean scan and success from each selected workflow. An unexpected skip, failure or cancellation blocks the gate.

| Changes | Additional checks | Delivery on main |
|---|---|---|
| `backend/` | Format, typed lint, strict TypeScript, Vitest, build, SQLite migration drift, ARM64 image build, Trivy and Compose smoke test | GHCR and Release Please |
| `deploy/`, backend workflows or release configuration | Same backend checks | None on their own |
| `firmware/` or `firmware-ci.yml` | PlatformIO ESP32-S3 build with nonfatal warnings | None |
| `ci.yml` | Both services | Only if backend files changed |
| Other files alone | No service builds | None |

The path filters use the PR target or previous main tip. Mixed changes run the union of checks. The smoke test starts the built image with fresh SQLite storage and a password-protected Mosquitto broker. It checks HTTP health, MQTT connectivity and the package version. Verify flashing, IR timing, loopback and actual appliance behavior on hardware.

## Branch rules and GitHub setup

| Target | PR required | Approvals | CI passed | Resolve conversations | Up to date before merge | Force pushes and deletion |
|---|---|---|---|---|---|---|
| `dev` | Yes | 0 | Required | Yes | Optional | Blocked |
| `main` | Yes | 1 | Required | Yes | Required | Blocked |

1. Run the new workflow on a PR so GitHub recognizes **CI passed**. Require that check from GitHub Actions on both branches. Replace the former standalone **Compile firmware** requirement when enabling the gate. The reusable workflow can change the displayed job name.
2. Allow GitHub Actions to create PRs in Settings → Actions → General. Review pending bot workflow runs before approving them. Apply the same main checks to release PRs.
3. Squash feature PRs into `dev` using the conventional PR title. Promote `dev` to `main` with a merge commit so Release Please sees individual changes. Use a conventional title for promotions that touch the backend, such as `chore: promote dev to main`.
4. Confirm access to `ubuntu-24.04-arm` and GHCR package writes. After the first release, compare the digest of the full SHA tag with the version and `latest` tags.

## Backend versions and deployment

Use `fix(backend): reject blank room names` for a patch, `feat(backend): expose node status` for a minor release and `feat(backend)!: change the room response` for a breaking change. Breaking changes bump minor before 1.0 and major thereafter. Use `ci:`, `test:` or `docs:` for maintenance.

On a backend push to main, `backend-ci.yml` uploads the tested image. After the gate passes, `backend-cd.yml` downloads that run’s artifact and publishes `main` and `sha-<full commit SHA>` to `ghcr.io/yuvalanteby/aura-backend`. A missing artifact fails publishing.

Release Please opens a backend PR with the version, lockfile, manifest and changelog. The initial release is configured as 0.1.0. Review and merge when ready. The release creates `backend-vX.Y.Z` and a GitHub release, then promotes the matching verified image to `X.Y.Z` and `latest`. Deployment stays manual. On the Pi, set `AURA_TAG` in `deploy/.env` and run `docker compose pull && docker compose up -d` from `deploy/`. Pin the previous compatible version to roll back. See the deployment README for setup and hardware checks.

## Provision an ESP node

Pending [PR #10](https://github.com/YuvalAnteby/AURA/pull/10). On a fresh install, copy `deploy/mosquitto/acl.example` to `deploy/mosquitto/acl` and create the backend and monitor passwords as described in the deployment README. From the repository root, run `./deploy/scripts/add-node.sh esp-a1b2c3` with the actual node ID. Enter a unique password at the prompt and configure the same credentials on the board. The script grants access only to that node’s topics and signals a running broker to reload. Keep the generated ACL and password file out of Git.

## Local checks

In `backend/` with Node 26, run the following checks. The migration check includes the build.

```bash
npm ci --ignore-scripts
npm run format:check
npm run lint
npm run typecheck
npm test
npm run migration:check
```

In `firmware/esp32-ir-node/` run `pio run` with PlatformIO Core 6.2.0. For the stack test on Apple Silicon, free ports 1883 and 3000, start Docker and run from the repository root.

```bash
docker build --pull -t aura-backend:ci backend
bash deploy/scripts/smoke-test.sh
```

When the client or language layer has a buildable implementation, add its paths, reusable workflow and gate result in `ci.yml`. Add release configuration only for independently shipped services.