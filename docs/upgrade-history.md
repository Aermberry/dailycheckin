# Qinglong customization / upgrade history

This fork records the customized `dailycheckin` version currently running in
the owner's Qinglong container (captured 2026-12-08). It is a sync of local
customizations only — no new pull request is opened here.

## What is customized

1. **BAIDUWP Cookie-leak fix** — `dailycheckin/baiduwp/main.py` in this branch
   replaces the upstream error text `签到请求失败: {status} {cookie}` with
   `签到请求失败: HTTP {status}`, so a failed sign-in cannot print the raw
   Baidu WP Cookie into Qinglong logs or notifications. The fixed source file
   is included directly, and the exact diff against upstream `main`
   (`Sitoi/dailycheckin` commit `135cc23`) is kept at
   `patches/qinglong-baiduwp-cookie-leak.patch`.

   Upstream reference: [Sitoi/dailycheckin PR #595](https://github.com/Sitoi/dailycheckin/pull/595).
   The fix was submitted from branch `fix/baiduwp-hide-cookie` (commit `1a27a41`).

2. **Persistent installation + restart-time patch** — Qinglong 2.24.0 does not
   keep pip packages across upgrades, so `/ql/data/config/extra.sh` re-installs
   `dailycheckin==25.12.9` into `/ql/data/dep_cache/python3/`, recreates the
   `dailycheckin` CLI wrapper, and re-applies the Cookie-leak patch
   idempotently on every restart. A sanitized copy of just these
   dailycheckin-related lines is in `docs/qinglong-extra.sh.snippet`.

## How to apply

- **Source install**: check out `sync/qinglong-custom-20261208` and install
  from the tree, or cherry-pick commit `1a27a41` (same as PR #595's patch).
- **Existing PyPI install in Qinglong**: append the snippet from
  `docs/qinglong-extra.sh.snippet` to `/ql/data/config/extra.sh` so the patch
  survives container upgrades/restarts. Alternatively apply
  `patches/qinglong-baiduwp-cookie-leak.patch` to the installed file at
  `/ql/data/dep_cache/python3/lib/python3.11/site-packages/dailycheckin/baiduwp/main.py`.

## Security note

No real Cookie, token, chat id, or credential is stored anywhere in this
branch. Credentials remain only in the owner's Qinglong environment. Do not
run a real sign-in from this repository; it exists solely to document and
restore the customizations.

## Timeline

- 2026-12-06 — dailycheckin installed in Qinglong after the 2.24.0 upgrade.
- 2026-12-08 — Cookie-leak fix applied, submitted upstream as PR #595, and
  synced into this fork on `sync/qinglong-custom-20261208`.
