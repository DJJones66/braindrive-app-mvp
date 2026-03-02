# BrainDrive-MVP Work Completed

Date: 2026-02-26

## Objective
Consolidate separate workflow skill nodes (`interview/spec/plan`) into one unified Skill Node in `BrainDrive-MVP`, and verify interview/spec/plan flow parity.

## Implementation Summary

1. Baseline copy
- Initialized `BrainDrive-MVP` from the prior prototype baseline before unified-node migration.

2. Unified skill node implementation
- Added `braindrive_runtime/nodes/skill.py` implementing `SkillWorkflowNode` with:
  - Generic capabilities:
    - `skill.catalog.list`
    - `skill.execute.read`
    - `skill.execute.stateful`
    - `skill.execute.mutate`
    - `skill.execute.destructive`
  - Legacy compatibility capabilities:
    - `workflow.interview.start|continue|complete`
    - `workflow.spec.generate|propose_save`
    - `workflow.plan.generate|propose_save`
  - Action execution + legacy adapters.
  - Skill catalog hot-reload from `.braindrive/skills`.
  - Observability events:
    - `skill.catalog.loaded`
    - `skill.execution.started`
    - `skill.execution.completed`
    - `skill.execution.failed`
  - Session/output persistence under workflow state:
    - `skill_sessions[skill_id][folder]`
    - `skill_outputs[skill_id][folder]`

3. Removed dedicated workflow node implementations
- Deleted:
  - `braindrive_runtime/nodes/interview.py`
  - `braindrive_runtime/nodes/spec.py`
  - `braindrive_runtime/nodes/plan.py`

4. Runtime/service wiring updated to single node
- Updated imports/registration in:
  - `braindrive_runtime/nodes/__init__.py`
  - `braindrive_runtime/runtime.py`
  - `services/node_service.py`
- `NODE_KIND=skill` is now the workflow skill runtime target.

5. Docker Compose topology updated
- Updated `docker-compose.yml`:
  - Removed services:
    - `node-workflow-interview`
    - `node-workflow-spec`
    - `node-workflow-plan`
  - Added/kept single service:
    - `node-workflow-skill`
- Updated BrainDrive-MVP defaults:
  - ports: `BRAINDRIVE_ROUTER_PORT=9480`, `BRAINDRIVE_INTENT_PORT=9481`
  - registration token configured via `ROUTER_REGISTRATION_TOKEN` in `.env` / `.env.example`
  - app name configured via `BRAINDRIVE_OPENROUTER_APP_NAME` in `.env` / `.env.example`

6. Bootstrap and skill package layout support
- Updated `braindrive_runtime/nodes/runtime_bootstrap.py` to provision both:
  - legacy markdown skills (compatibility)
  - manifest/prompt directory layout (`skill.yaml` + `prompts/*.md`) for interview/spec-generation/plan-generation.

7. Scripts/docs updates
- Updated:
  - `README.md`
  - `.env.example`
  - `Test-1.md`
  - `scripts/cli.py` (`BRAINDRIVE_*` env vars)
  - `scripts/demo.py` (`BRAINDRIVE_*` env vars)
  - `pyproject.toml`
  - `braindrive_runtime/__init__.py`

8. Added tests for unified node
- Added `tests/test_skill_node.py` covering:
  - skill catalog listing
  - legacy capability mapping to `node.workflow.skill`
  - generic `skill.execute.stateful` behavior
  - tier mismatch validation (`E_BAD_MESSAGE`)

## Validation Runbook Executed

1. Unit test suite
- Command: `python -m pytest -q`
- Result: **50 passed**

2. Compose build/run
- Command: `docker compose up -d --build`
- Result: all services running

3. End-to-end workflow (NL)
- Executed interview -> spec -> plan sequence via `POST /intent/route`.
- Applied approval flows for `save spec` and `save plan`.
- Verified artifacts and git commits in `data/library/single-skill-node/`.
- Verified router dispatch to `node.workflow.skill` for workflow intents.

4. Detailed test evidence
- See `Test-Results.md` for full prompt table and outcomes.

## Notes
- One transient provider-side `E_NODE_UNAVAILABLE` occurred on first `save plan` attempt; retry succeeded and full flow completed.
- This did not indicate routing/safety regression in the unified node.

## Post-Migration CLI Updates (2026-02-26)

1. Prompt and color controls moved to `.env`
- Added prompt-specific color keys:
  - `BRAINDRIVE_CLI_COLOR_PROMPT_APP`
  - `BRAINDRIVE_CLI_COLOR_PROMPT_FOLDER`
  - `BRAINDRIVE_CLI_COLOR_PROMPT_ARROW`
- Added automatic `.env` load in `scripts/cli.py` for local runs (without overriding already-exported env vars).

2. Command discovery improvements
- Added `/commands <word>` search command (with `/command <word>` alias).
- Added usage hints for example prompts where required fields are known.

3. Real token streaming for fallback model chat
- Added real-time streaming output in `scripts/cli.py` for fallback `model.chat.*` responses.
- Added controls in `.env`:
  - `BRAINDRIVE_CLI_STREAM_MODEL_CHAT`
  - `BRAINDRIVE_CLI_STREAM_FALLBACK_ONLY`
  - `BRAINDRIVE_CLI_STREAM_DIAGNOSTICS`
- Added `context` support to intent analysis endpoint and enabled `/intent/analyze` in service runtime so CLI can decide streamability before routing.

## Skill Hardening + Interview Routing Fix Port (2026-02-27)

1. Skill hardening (BrainDrive-MVP)
- Updated `braindrive_runtime/nodes/skill.py`:
  - Added interview question normalization guard to block physical-folder phrasing.
  - Hardened interview prompt language to enforce digital workspace meaning of folder.
  - Added AGENT.md workspace context injection for better interview grounding.
  - Applied normalization in both interview start and continue paths.
- Updated `braindrive_runtime/nodes/runtime_bootstrap.py` interview prompt templates (`start/continue/complete`) with the same digital-workspace guidance.
- Updated live prompt files in `data/library/.braindrive/skills/interview/prompts/*.md` and `data/library/.braindrive/skills/interview.md` for immediate runtime behavior consistency.

2. Interview misroute fix (`work on` phrase)
- Updated `braindrive_runtime/intent_router.py`:
  - Prioritized context-aware interview continuation when `awaiting_answer=true` (except explicit `complete interview`/`finish interview`).
  - Tightened folder-switch detection from broad `work on` to explicit `work on folder`.

3. Timeout configuration port
- Updated `.env` and `.env.example` with expanded timeout controls:
  - `INTENT_ROUTER_CATALOG_TIMEOUT_SEC=5`
  - `INTENT_ROUTER_ROUTE_TIMEOUT_SEC=240`
  - `ROUTER_NODE_TIMEOUT_SEC=180`
  - `ROUTER_DIRECT_ROUTE_TIMEOUT_SEC=180`
  - `BRAINDRIVE_MODEL_TIMEOUT_SEC=180`
  - `BRAINDRIVE_CLI_TIMEOUT_SEC=300`
- Updated `docker-compose.yml` to:
  - consume these timeout values with matching defaults
  - pass `ROUTER_DIRECT_ROUTE_TIMEOUT_SEC` to all `node_service.py` containers

4. Test coverage added
- Updated `tests/test_skill_node.py` with:
  - interview prompt hardening assertion
  - interview question normalization assertion
- Updated `tests/test_router_behavior.py` with:
  - interview-context override for `work on ...` phrase
  - explicit completion routing while awaiting answer

5. Validation
- Targeted tests passed:
  - `tests/test_skill_node.py`
  - `tests/test_router_behavior.py`
- Full test suite passed:
  - `python -m pytest -q`
