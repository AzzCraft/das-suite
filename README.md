# DAS Suite

DAS Suite is the exact locked closure manager for `das-standard`, `dasops`, and
`cadence-oss`. Its public source surface is deliberately limited to those three
repositories; it contains no GUI, private tiers, product scaffolding, or
unlocked branch-tip synchronization.

## Beta2 patch quick start

To create projects with DASOps, clone the [Beta2 patch](https://github.com/AzzCraft/das-suite/releases/tag/v1.2.2-beta.2).
`dasops create --from-suite` reads the Suite Git commit. A source ZIP or tarball
lacks that history even when all three components pass the workspace check.
For project creation, use Linux with Bash, Git 2.30+ and Python 3.10+.
Start in a virtual environment outside the checkout. Installing the Cadence
runtime also requires Go 1.26.9+.

```bash
git clone --branch v1.2.2-beta.2 https://github.com/AzzCraft/das-suite.git
cd das-suite
python3 -m pip install -r requirements.txt
python3 -m pip install .
dassuite sync --repo-root "$PWD"
dassuite report --workspace --repo-root "$PWD" --json
```

Use this clean checkout as `SUITE_ROOT` in the [DASOps installation instructions](https://github.com/AzzCraft/dasops/blob/main/README.md#1-install).
Install DASOps from the sources pinned by this checkout.
Run `bash scripts/verify --full` for the standalone Suite checks.

Inspect the closure with `dassuite closure check`, `dassuite status`, and
`dassuite report`. `dassuite sync` is locked by default and checks out the
exact selected commits named in `suite_lock.json`; a dirty or wrong-source module
fails instead of being silently rewritten.

The three closure artifacts are `suite_lock.json`,
`suite_version_closure.json`, and `suite.tooling_lock.json`. Use
`bash scripts/verify --workspace` only when the three synced component
repositories are expected to match those pins.

Suite `1.2.2-beta.2` (Python `1.2.2b2`) pins DASOps `1.2.2-beta.2`,
Standard `1.5.0-beta.2` and Cadence OSS `1.2.0-beta.2`.
Standard includes the Game material. The workspace check compares each
checkout under `src/` with the locked commits, versions and Standard schemas.
