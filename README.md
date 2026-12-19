# DAS Suite

DAS Suite is the exact locked closure manager for `das-standard`, `dasops`, and
`cadence-oss`. Its public source surface is deliberately limited to those three
repositories; it contains no GUI, private tiers, product scaffolding, or
unlocked branch-tip synchronization.

## Beta2 patch quick start

For a new project, follow the [Beta2 source installation guide](https://github.com/AzzCraft/dasops/blob/main/README.md#1-install).
It selects a fixed Suite commit with the corrected Standard requirement excerpts
and matching Cadence runtime sources. The original release tag selects the earlier
sources. Use a Git checkout because DASOps records its commit when creating a project.

Use Linux with Bash, Git 2.30+ and Python 3.10+. Installing the Cadence runtime
also requires Go 1.26.9+. Keep the virtual environment outside the checkout.

After installation, check the workspace from the same environment:

```bash
dassuite report --workspace --repo-root "$SUITE_ROOT" --json
```

All three modules must report `present_locked_match`. Run
`bash scripts/verify --full` in the Suite checkout for the standalone checks.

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
