# DAS Suite

DAS Suite is the exact locked closure manager for `das-standard`, `dasops`, and
`cadence-oss`. Its public source surface is deliberately limited to those three
repositories; it contains no GUI, private tiers, product scaffolding, or
unlocked branch-tip synchronization.

Install the CLI in a virtual environment outside the checkout and verify the Suite.

```bash
python3 -m pip install -r requirements.txt
python3 -m pip install .
bash scripts/verify --full
```

Inspect the closure with `dassuite closure check`, `dassuite status`, and
`dassuite report`. `dassuite sync` is locked by default and checks out the
exact selected commits named in `suite_lock.json`; a dirty or wrong-source module
fails instead of being silently rewritten.

The three closure artifacts are `suite_lock.json`,
`suite_version_closure.json`, and `suite.tooling_lock.json`. Use
`bash scripts/verify --workspace` only when the three synced component
repositories are expected to match those pins.

## Standard 1.5 Beta2

Suite `1.2.0-beta.2` (Python `1.2.0b2`) pins Standard `1.5.0-beta.2` and
DASOps and Cadence OSS `1.2.0-beta.2`. Standard includes the Game material.
Run these commands from the Suite checkout to fetch and verify all three repositories.

```bash
dassuite sync --repo-root "$PWD"
dassuite report --workspace --repo-root "$PWD" --json
bash scripts/verify --workspace
```

Each clone lives under `src/`. A failed sync stops at the affected module.
Check the report before retrying. The workspace check compares the actual
commits, component versions and Standard schemas. To create projects, use
the selected DASOps factory with Cadence and the `scaffold-v15` metadata.
