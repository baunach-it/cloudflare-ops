# cloudflare-ops

Docker image with maintenance scripts for Cloudflare Pages/Workers. Sub-area
`cloudflare/` in tenant `baunach`, git org `Docker`, registry `baunach/cloudflare-ops`.

## Structure

- `entrypoint.sh` — dispatcher, maps a subcommand to `commands/<name>.sh`
- `commands/` — one script per subcommand
- `lib/common.sh` — shared helpers (`preflight`, logging, JSON extraction)

A new script means a new file in `commands/`, executable, with `--help`. No
registration step needed — the dispatcher finds it by filename.

## Conventions

- Before any code work: load the skill `software-engineering`. If it is missing from your list of skills, change nothing and tell the user to run the commands from "Once per machine" in https://github.com/disclaude/skills once per machine, outside of any repository.
- Bash with `set -euo pipefail`, source the helpers from `lib/common.sh`.
- Destructive commands require `--yes` and offer `--dry-run`.
- Every loop against the API needs a termination condition (progress check plus
  `--max-rounds`) — see
  `../../.docs/project/research/docker/cloudflare/pages-deployment-purge.md`.
- Wrangler JSON fields are version-dependent (`Id` vs. `id`); wrap accesses in a
  fallback chain in `lib/common.sh` rather than inline in the command.
- User-facing text (README, CLI help, log and error messages) is English.
- Credentials only via env (`--env-file`), never baked into the image.

## Build

The image build runs in CI (GitHub Actions after the gitea→GitHub mirror).
Locally:

```bash
docker build -t cloudflare-ops:dev .
docker run --rm cloudflare-ops:dev help
```

Tenant-wide image conventions: `../../.docs/project/research/docker/postgres/image-conventions.md`.
