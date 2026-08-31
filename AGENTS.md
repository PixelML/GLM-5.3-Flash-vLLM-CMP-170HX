# Agent policies — hard requirements

These policies apply to every task in this repository. Violations block merge.

## 1. Storage gate

Weights, checkpoints, and large caches may exist **only** under `/library/models` (canonical shared storage).

Forbidden locations for weights/caches (never download, load, extract, or cache there):

- `/` (filesystem root), any non-`/library` root path
- `/home/ubuntu`
- `/home/ubuntu/WIP`
- this repository (any path inside the checkout)
- `/tmp`

Before any download or load:

1. Verify `/library` is mounted read-write (`findmnt /library`; reject ro remounts).
2. Verify safe free capacity for the full artifact plus working headroom (`df -h /library`).
3. Inventory existing bytes by identity: model id, HF revision/commit, file size, and hashes where available. Reuse verified bytes; never re-download identical artifacts.

If `/library` is missing, read-only, or ambiguous (unclear mount, competing tenant, unverifiable identity), **stop and report the storage gate**. Never silently fall back to root, home, repo, or tmp paths.

## 2. Evidence sanitization

Anything published (commits, PRs, issues, files, logs, CSVs, charts) must contain:

- no private IP addresses
- no hostnames
- no PIDs or other process identifiers

Redact or remove before commit. Generic device classes (e.g. `CMP 170HX`) are allowed and preferred over anything host-specific. Sanitize on capture, not retroactively.

## 3. Commit and attribution policy

- Conventional Commits format (`feat:`, `fix:`, `docs:`, `chore:`, ...).
- No AI attribution anywhere: commits, PR descriptions, files, or comments.

## 4. Execution discipline

- One candidate at a time; no co-tenancy of the node.
- GPU work is hard-gated; see [docs/PLAN.md](docs/PLAN.md) for gate conditions.
- Every number written to docs is labeled `inferred` or `externally reported`. Nothing is `measured-on-CMP` until a sanitized receipt exists.
