# Changelog

## 1.2.4-beta.2 — 2026-12-19

- Pin Standard 1.5.0-beta.4, Cadence OSS 1.2.2-beta.2 and DASOps 1.2.4-beta.2 for the updated requirement excerpts.

## 1.2.3-beta.2 — 2026-12-18

- Pin Standard 1.5.0-beta.3, Cadence OSS 1.2.1-beta.2 and DASOps 1.2.3-beta.2 for the corrected catalog and verification checks.

## 1.2.2-beta.2 — 2026-12-18

- Pin DASOps 1.2.2-beta.2 to keep nested and commented HTML examples out of verification plans.

## 1.2.1-beta.2 — 2026-12-18

- Pin the DASOps fix for verification plans in HTML examples.
- Keep the original Standard and Cadence OSS commits. Document the Git checkout needed for project creation.

## 1.2.0-beta.2 — 2026-12-17

- Pin the public Beta2 commits for Standard, DASOps and Cadence OSS.
- Require actual locked sources and report Game as material carried by Standard.


## 1.1.0 - 2026-07-20

- Advanced the Cadence OSS verification-runtime lock to the final public
  v1.1.0 tag-target commit, including the expanded public Cadence bundle.
- No DAS Suite API, schema, or supported-module changes from v1.0.1.

## 1.0.1 - 2026-07-20

- Re-pinned the public OSS closure to the final public DASOps and Cadence
  v1.0.0 tag-target commits instead of pull-request-head commits.
- No API, schema, or supported-module changes from v1.0.0.

## 1.0.0 - 2026-07-20

- Initial public OSS-only exact closure for das-standard, dasops, and cadence-oss.
- Added canonical schema validation, locked-default synchronization, closure
  status/report commands, and standalone/workspace verification.
- Supports Python 3.10+; the v1.0 public release intentionally excludes the
  prototype GUI, private tiers, and product-scaffolding commands.

## 1.2.0-beta.1 (source candidate)

- Support a fixed Standard 1.5 scaffold combination and validate real component
  and Python/SemVer identities in the existing closure/report entry points.
- Keep managed component clones separate from Suite source and move release
  verification environments outside the source tree.
- This candidate does not publish a tag or certify a product deployment.
