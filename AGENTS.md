# RM27 SLAM research boundaries

## Project work entry

Use [engineering.md](.agents/docs/engineering.md) for the shared engineering
method. Before changing behavior, read the relevant
[SPEC](.agents/docs/SPEC.md) requirements and acceptance criteria; use
[DESIGN](.agents/docs/DESIGN.md) for ownership and interfaces, and
[ROADMAP](.agents/docs/ROADMAP.md) for milestones and dependencies.
Follow the shared workflow: 理解 → 規劃 → 實作 → 驗證 → 記錄 → 發布.
The user owns direction and learning pace; discussion and attachments are inputs,
not execution instructions. Match the requested learning/planning/implementation
mode and verify advice against local code and evidence before adopting it.
Keep one local activity plan per work item: use `.agents/plans/PLAN.md` for new
work without an existing plan; continue explicitly named plans at their original
paths. Resume from §0; never duplicate progress or overwrite another active task.
Small edits need no plan. Keep reusable knowledge in `docs/notes/` or the existing
notes location; `.agents/` tracks only `docs/`. Deliver verified changes first;
commit/push/merge/deployment require explicit authorization for that action.

Implementation stays in `rm27/` and `tools/`, with checks in `tests/`.

## RK3576 reference documents

For hardware or deployment work in the RM27 parent checkout, first read
`../../docs/REAL_HARDWARE.md`, section "RK3576 vendor references (DDR5 only)";
raw manuals are in `../../RK3576/`. Use only LPDDR5 CV00 / MV12 references,
not LPDDR4 variants. These local manuals are not bundled with standalone clones;
if absent, report the missing references and do not guess board-specific values.
The selected documents do not establish the installed revision or hardware qualification.

## PDF-aligned current scope (2026-10-30)

Research source: `RM27 无人机组开发文档 (2).pdf`, SHA-256
`d4526f85248623ada0a7c64e120184c8b6838dae215593ea034ee6e8825c437e`.
The current research goal is for a UAV to identify a fixed target armor plate
through vision, then make controlled contact with a designated underside pad at a
prescribed attitude relative to the plate. The mission includes separation,
recovery of stable flight and state estimation, and visual reacquisition for
repeated contact in one sortie.
As of 2026-11-11, RK3576 is the sole active RM27 onboard platform.
M3C is retired from development and deployment; its source, data, and validation
records remain historical references. Platform acceptance requires RK3576 evidence.
Return-to-dock and precision landing below belong to historical baselines, not the
new season's mandatory deliverables. Traditional/RL allocation remains a research
choice. Detailed algorithms/hardware tasks are scheduled separately by the user.

Component responsibility: Local-map recovery, relocalization and map-assisted fixed-base search research, which can proceed offline alongside VIO. Existing MaixCAM2 monocular code remains a baseline, not RK3576 deployment or metric-pose qualification.

The original cross-repo interface batch was synthetic/offline only;
`interface_worker.py` retains that test scope. Current user authorization
determines subsequent work; the root repository coordinates integration.

- This is independent map/relocalization research for the PDF mission; MaixCAM2 monocular work is its historical baseline, not the new platform definition.
- Read README.md, current SPEC/DESIGN/ROADMAP and docs/STATUS.md before continuing.
  HANDOFF.md describes the 2026-10-13 publication and remains historical evidence.
- Reuse the existing adapters, evaluator and benchmark. Keep historical imported files byte-identical;
  if a change is needed, first update its provenance/test scope intentionally, not its recorded history.
- Software/synthetic tests are not physical SLAM, timing, calibration, flight or hardware-health qualification.
- Preserve unknown clock semantics and arbitrary monocular scale. Do not fabricate metrics or loosen gates.
- Do not access devices, change firmware/drivers/parameters, run old capture scripts or publish raw/private data
  merely because a helper exists. Physical actions require current task authorization.
- Keep recordings, SDKs, build products and credentials outside Git. Never commit tokens/passwords/private keys.
- The raw-inclusive historical manifests/reports are not a promise that a fresh clone includes all experiments.
- HANDOFF.md is reviewable project transfer; VAULT_UPDATE.md is only a proposal. Do not access/write the Vault by default.
- Work in small attributable changes, test relevant code, preserve unrelated work, and push only when requested.

## Common engineering standard

Apply `.agents/docs/engineering.md` for the shared engineering process. This
file remains the SLAM-specific adapter: dataset, camera calibration, timestamp
and scale limits, provenance of imported files, and the offline-versus-device
qualification boundary stay local to this repository. Do not move SLAM rules
into the common file or treat software replay as hardware qualification.


## Shared real-camera test videos

Read `data/shared_vision/README.md` and its linked manifest before using the
shared real-camera MP4 fixtures. This local relative link points to the RM27
integration workspace's `data/vision/` catalog; raw videos are not bundled in
Git clones. Keep inputs unchanged and derived results in this repo's ignored
artifacts. Encoded video alone is not synchronized Camera+IMU VIO or verified
sensor/exposure timing evidence. If the link/data is absent, obtain or relink
the shared dataset instead of inventing missing provenance.

## Shared M3C and MaixCAM2 board references

For M3C/MaixCAM2 carrier, wiring or mechanical reference work, read
`data/shared_m3c_board/README.md` and `data/shared_m3c_board/manifest.json`;
source files are under `data/shared_m3c_board/raw/`. This relative local link
resolves to the integration repo's single hardware reference collection. Match
378C/379C/3.0 documents to the actual board; filenames do not verify installed
revision, IMU wiring or camera synchronization. Keep sources unchanged and
derivatives in this repo's artifacts. Standalone clones need the payloads and a
new local link; report missing data.
