# Contributing

Bug reports, hardware findings, feature ideas and pull requests are welcome!

## Workflow

1. **Open an issue first** — describe the bug or feature before writing any code
2. **Fork & branch** — `feature/short-description` or `fix/short-description`, based on `dev`
3. **Implement** — commit with `Closes #N` in the message
4. **Pull request** — against `dev`, see [Pull requests](#pull-requests) below

## Pull requests

Every PR must:

- **Link an issue** — `Closes #N` in the description (no PRs without a linked issue)
- **Do one thing** — keep the diff focused; split unrelated changes
- **Use a Conventional Commits title in English** — `feat:` `fix:` `docs:` `chore:` `refactor:` `test:` `build:`
- **Explain what and why** in the description, not just what
- **Pass CI** — `esphome config` and `esphome compile` green before requesting review
- **Be tested on a device** when it changes behaviour; say what you tested in the PR
- **Update `CHANGELOG.md`** for any user-facing change, and `PINOUT.md` for hardware findings
- **Disclose AI assistance** — see below
- **No real names** in commit messages, PR text, code comments or docs

### AI assistance

Be transparent about AI tool use so reviewers know what they are reviewing.

- **Per commit (machine-readable, required):** every commit an AI tool helped write carries a
  trailer, e.g. `Co-Authored-By: Claude <noreply@anthropic.com>` or
  `Co-Authored-By: Copilot <198982749+Copilot@users.noreply.github.com>`. For this repo the
  Claude trailer names the specific model, e.g. `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Per PR (summary, required):** the "AI assistance disclosure" section of the PR template —
  one of `none` / `assisted` / `substantial` / `generated`, plus the tool and model names.

CI blocks the PR until the disclosure section is filled in, and fails on a contradiction
(commits carry an AI trailer while the PR claims `none`).

## Building locally

```bash
pip install -r requirements-ci.txt
cp secrets.example.yaml secrets.yaml   # then fill in your own keys
esphome config perfume-genie3.yaml
esphome compile perfume-genie3.yaml
```

## Reporting a bug

Include the firmware commit or release, the ESPHome version, the board revision printed on
the PCB, expected vs. actual behaviour and the device log around the problem.
