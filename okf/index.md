---
okf_version: "0.3"
title: oriz-misc knowledge
description: Durable notes for the container repo that holds oriz-kit and oriz-status.
license: "AGPL-3.0-or-later"
---

# oriz-misc knowledge

- Created 2026-12-17 for FR-110 in `oriz-site/PRD.md` section 3: supporting repos live in one repo,
  so the folder-equals-repo rule holds.
- Children: `subs/oriz-kit` (shared packages, docs site) and `subs/oriz-status` (status page).
- `site/` holds only `.gitkeep`. The `/docs/` site is built from `subs/oriz-kit/site`.
- oriz-status links the kit with `file:../../oriz-kit/...`, which resolves to its sibling under `subs/`.
