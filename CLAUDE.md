# CLAUDE.md — cloudless-genie3

Working rules for this repo, following the same standard as the GLP repos.

- **Naming**: repos for local replacements of cloud devices are named `cloudless-<device>`, with no
  manufacturer or product brand in the name; the device appears only as a compatibility note and a
  trademark notice in the README.
- **Language**: code/comments/commits/issues/PRs/docs in English.
- **Issue first, then code** — no implementation without a GitHub issue number
  (`gh issue create --repo mxkissnr/cloudless-genie3`). Only exception: typos.
  Close via `Closes #N` in the commit message.
- **Branches**: work goes to `dev` (PRs target `dev`); `main` only receives release merges.
  Release PRs dev→main and the main→dev resync use merge commits, not squash.
- **Commits**: `CHANGELOG.md` entry in the same commit as the change if user-facing;
  hardware findings go to `PINOUT.md` in the same commit. Trailer required, model spelled
  out: `Co-Authored-By: Claude <model name> <noreply@anthropic.com>`.
- **PR AI disclosure** — every PR fills the PR template's "AI assistance disclosure" section;
  CI enforces it. See CONTRIBUTING.md.
- **No merge or release without the maintainer's explicit go** for that PR or release.
- **Secrets**: `secrets.yaml` never goes into the repo (gitignored). Never commit flash dumps
  (`*.bin`): they contain the vendor firmware and Wi-Fi credentials.
- **No internal infrastructure** (LAN IPs, host names, real names) in code, docs or commits.
- **Verify on hardware**: `esphome config` does not compile lambdas; CI runs
  `esphome compile`. Behaviour changes are tested on a real device before merge.
- **Entity names** stay stable (they define the Home Assistant entity IDs); renaming one is a
  breaking change and goes into the changelog.
