# Queue Sentinel

> **Archived.** This repository is a prototype we started for Microsoft Agent Academy (Special Ops track) in May 2026; it was never submitted. The live demo links below no longer work, and the code is not maintained. It stays public as a record of what we built.
>
> What we work on now: data scrapers on the Apify Store ([voiddo.com/scrapers](https://voiddo.com/scrapers/?src=gh)), data to order ([voiddo.com/data](https://voiddo.com/data/?src=gh)) and small command line tools ([voiddo.com/packages](https://voiddo.com/packages/?src=gh)).

`Queue Sentinel` is the first local-first slice for the Agent Academy `Special Ops` lane.

It turns current vøiddo ops evidence into a deterministic triage packet:

- `run_now`
- `repair_now`
- `defer`
- `owner_only`
- `revenue_risks`
- `handoff_packet`

## What is real now

- fixture mode is real and explorable locally
- recommendations are tied to current ops files and current daemon evidence
- the support demo is honest about what is blocked

## What is not claimed yet

- no Microsoft-backed working agent claim
- no Copilot Studio run captured
- no hackathon submission claim

## Evidence sources used in this slice

- `/root/voiddo-ops/state/voiddo-codex-jobs.json`
- `/root/.codex/memories/voiddo-live-ops-status.md`
- `/root/.codex/memories/voiddo-autonomy-revenue-doctrine.md`
- `/root/voiddo-ops/reports/codex-daemon/20260513-132208-fast-money-scout-and-action-loop.md`
- `/root/.claude/projects/-root-scrb/memory/ROADMAP.md`

## Main files

- `index.html`
- `assets/styles.css`
- `assets/app.js`
- `data/queue-sentinel-fixture.json`
- `docs/copilot-studio-proof-plan.md`
- `brand-spec.md`

## Verification

- `node --check /root/devpost-lab/agent-academy-2026/assets/app.js`
- `python3 -m json.tool /root/devpost-lab/agent-academy-2026/data/queue-sentinel-fixture.json`
- browser smoke via Playwright against local `file://` artifact

## Exact next proof trigger

Capture one authenticated `Copilot Studio` run using the same fixture contract, then store:

- one agent configuration screenshot
- one test-run transcript
- one structured-output capture
- one note explaining the delta from fixture mode

---

Built by [vøiddo](https://voiddo.com/) — a small studio shipping AI-flavoured products, free dev tools, Chrome extensions and weird browser games.
