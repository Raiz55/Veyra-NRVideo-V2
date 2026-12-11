# Progress and handoff

## Status (2026-12-11)
- Done: license review, code map, architecture, pillar mapping, verified 5060 facts, Windows install list, cloud estimate, questions.
- Doing: waiting for Grem's answers (QUESTIONS.md).
- Blocked: no building before Tue 2026-12-15 7:15 AM ET. Phase 1 build/baseline needs Grem's PC (no Windows/GPU in the cloud container).
- Needs: answers to Q1-Q8.

## Handoff for the next session
- Read `v2-planning/README.md` then `LICENSE_REVIEW.md`.
- Upstream dev logs are mostly Chinese under `docs/`; `docs/CURRENT_STATUS.md` and `THIRD_PARTY_NOTICES.md` are the most useful.
- Upstream known open issues (from its README/CURRENT_STATUS): NR TDR / VRAM-growth reports, ~10 s hot-switch stalls, capture-card start-up stalls, RTX 30/40 community paths unverified.
- Next phase (after approval + start gate): build on Grem's PC, run baseline (FPS, 1%/0.1% lows, latency, VRAM, startup, crashes) with PresentMon + in-app GPU stage times, capture-card → virtual camera → OBS path first.
