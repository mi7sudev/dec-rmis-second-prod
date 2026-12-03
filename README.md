# dec-rmis-second-prod — RMIS v4.11.4 UPDATE PACK

This repository is the **latest RMIS update** (v4.11.4, state 2026-12-03) for the
production server, delivered as a surgical patch pack over the running tree
whose source base is [`dec-rmis-first-prod`](https://github.com/mi7sudev/dec-rmis-first-prod).

## Why a patch pack (and not a full source tree)

The production VM's tree carries runtime state git must never own: the live
database (`db/production-data.db`) and the applicant upload root
(`/home/rmis-mirdc/Desktop/RMISv4.1/upload` — outside the app root, wired by the
absolute `UPLOAD_DIR`). The server therefore **overlays this pack onto its
existing checkout**: unchanged files stay, changed files are replaced
byte-exactly, nothing is deleted. The update cannot touch the database or the
applicant files — by construction.

## Contents

| File | Purpose |
| --- | --- |
| `rmis-update.patch.b64.part-01..12` | The full code delta (95 files: src, prisma, scripts, tests, docs, configs) — xz + base64, split; sha256-pinned |
| `UPDATE-INSTRUCTIONS.md` | **The canonical server update procedure — start there** |
| `deploy/.env.production` *(inside the patch)* | The canonical production `.env` contract (`rmisv3-production` app root, `INTRANET_ENFORCEMENT=on`) |
| `deploy/asset-import/worklog-append-2026-12-03.md` *(inside the patch)* | Worklog continuation |

## What the update delivers

- **Audit realtime fixed for production** — `/api/audit-live` Server-Sent Events
  straight from the Next.js process; the "Reconnecting" chip (socket.io behind
  the sandbox-only Caddy gateway) is retired. No mini-service, no extra port.
- **Audit console redesign** (round 5) — richer, operator-friendly audit log UI
  + the 2026-12-03a state-machine registry (66 machines).
- **Mobile announcements empty state** wears the desktop artwork (the asset is
  already on the VM via the Dec-2 bundle).
- **Profile avatars verified** — `Applicant.avatarPath` renders in the mobile
  More sheet and the desktop rail (feature was complete; no code change needed).
- Engineering guardrails: contract test suite, `typecheck` script,
  `.agents/skills` pack, ADR-0001, `.env.example`.
- Docs: RELEASE-NOTES v4.11.4, DEPLOYMENT.md, DEPLOY-NOTES.txt, README, worklog.

## Red lines (enforced by the procedure, restated here)

1. `git apply` only — never `git clean` / `reset --hard` / branch switches.
2. The database (`db/production-data.db`) is never written by this pack.
3. The applicant upload folder (`RMISv4.1/upload`, absolute `UPLOAD_DIR`) is
   never written by this pack.
4. The old app root is never modified — the update runs on a copy
   (`rmisv3-production`), so rollback is a pm2 re-registration.
