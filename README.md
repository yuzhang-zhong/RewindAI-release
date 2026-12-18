<div align="center">

# RewindAI

**English** · [简体中文](README.zh-CN.md)

<a id="inspectable-and-revisable-autobiographical-clonesfor-reflective-social-decisions"></a>
**Inspectable and Revisable Autobiographical Clones for Reflective Social Decisions**

**Accepted to the UIST 2026 Poster Track**  
Yuzhang Zhong · Min Kim · Rangjiacheng Lu

[![Build and regression checks](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml/badge.svg)](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml)

[Quick start](#quick-start) · [Project overview](https://yuzhang-zhong.github.io/portfolio/rewindai) · [Publication](https://yuzhang-zhong.github.io/publication/2026-rewindai) · [Documentation](#documentation)

</div>

Most AI personas hide their assumptions inside prompts you never see. RewindAI explores an inspectable and revisable autobiographical AI clone, or editable life-story digital twin: a life-story interview becomes an editable biography, a relationship graph, and a plain-language mental model that you can inspect and fix before testing your own social decisions inside a shared campus simulation.

You play through a Reigns-style campus deck of social and academic trade-offs, review your decision trail alongside the clone, and replay a second run to see what shifts. Throughout the experience, the clone is treated as a **revisable hypothesis**, not a verdict on who you are. Interviews supply autobiographical context and simulation traces offer tentative behavioral signals, while you keep control over correcting anything that feels off.

<a id="inside-the-simulator"></a>
<a href="images/simulation-run-report.png"><img src="images/simulation-run-report.png" width="455" alt="Actual campus-simulation run report showing synthetic choices, outcomes and resource changes" /></a>

*Desktop screenshot captured from the [passing Chromium regression run](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281) using synthetic inputs and the preset deck. No participant data or live model output appears here.*

> [!NOTE]
> **Public research source snapshot, not a hosted service.** All three apps and the optional graph service are included. Local builds, offline checks, and simulator Chromium flows pass in CI, while full live-provider study runs remain unverified and the legacy frontend toolchain still carries known build-tool advisories. This release carries [no repository-wide license grant](NOTICE.md).

[Explore the campus study](https://yuzhang-zhong.github.io/RewindAI-release/#exhibit) · [Try the preset deck](https://yuzhang-zhong.github.io/RewindAI-release/#start)

[Can I try a campus choice without an interview?](https://yuzhang-zhong.github.io/RewindAI-release/#anonymous) Start Rewind-reigns locally and choose Anonymous start for the preset deck. It can show a decision trail without your life story. The full interview and external-model workflow is separate and has not been verified end to end.

## How the experience works

1. **Tell your story.** A natural-language interview walks through turning points, uncertainty, close relationships, and hard trade-offs.
2. **Inspect and revise the model.** Read the generated biography, relationship graph, and mental-model draft, and edit anything that misses the mark.
3. **Play the campus simulation.** Make social and academic trade-offs while the simulator logs choices, timing, resource changes, and your decision trajectory.
4. **Reflect and replay.** Review Run 1 under your assigned reflection condition, then replay Run 2 to compare. Similarity scores summarize in-game choice overlap across runs; they are not scientific accuracy or a "right answer."

### Research conditions

These are implemented study flows, **not reported study findings**.

| Condition | Flow |
| :--- | :--- |
| Self-reflection (`blank` / Group 1) | Run 1 -> personal reflection -> Run 2 |
| Generic AI (`contrast` / Group 2) | Run 1 -> AI reflection using the game report -> Run 2 |
| RewindAI clone (`experiment` / Group 3) | Interview -> biography / graph / model -> Run 1 -> clone reflection -> Run 2 |
| Open experience (`anonymous`) | Product flow without study labels; retention depends on study handoff settings |

## Quick start

This repository distributes a research source snapshot with no installer or hosted demo. You can try the preset campus deck right away with **Node.js 22.12+** and npm, with no model key or Python backend required:

```bash
git clone --depth 1 https://github.com/yuzhang-zhong/RewindAI-release.git
cd RewindAI-release/Rewind-reigns
npm ci
npm run dev
```

You can also [download the source ZIP](https://github.com/yuzhang-zhong/RewindAI-release/archive/refs/heads/main.zip) and run the same commands inside `Rewind-reigns/`. Open **<http://127.0.0.1:5174>**, click **Anonymous start** to play the preset campus deck and inspect your run report, or **Start semester** for a local heuristic clone comparison.

Standalone records stay in browser `localStorage`; **Anonymous start** skips login, so enter fictional inputs and clear site storage when finished. Preset cards make zero API calls. Optional **Scenario Studio** sends entered context and keys to your chosen provider and may incur charges, so never paste keys into an untrusted hosted copy.

<details>
<summary>Run the complete local stack (Python 3.12 + three services)</summary>

Running interviews, editable profiles, and AI-backed reflection requires **Python 3.12**, **Node.js 22.12+**, and your own provider credentials. No API keys, participant records, or hosting accounts ship in this release.

Create untracked `StorySage/.env` (replacing placeholders; never put keys in `VITE_*`):

```dotenv
MODEL_NAME=gpt-4o
OPENAI_API_KEY=<your-own-provider-key>
DATABASE_URL=sqlite:///./data/interview_app.db
DATA_DIR=data
LOGS_DIR=logs
STORYSAGE_JWT_SECRET=<your-own-long-random-secret>
REWINDAI_ADMIN_TOKEN=<your-own-admin-token>
PUBLIC_FRONTEND_URL=http://127.0.0.1:5173
MIROFISH_GRAPH_SYNC_ENABLED=false
```

Create untracked `StorySage_Frontend/.env.local` with `VITE_API_BASE_URL=http://127.0.0.1:8000` and `VITE_REWIND_APP_URL=http://127.0.0.1:5174`, then start each service in its own terminal from the repository root:

```bash
# Backend (http://127.0.0.1:8000/health); activate .venv before pip/uvicorn
cd StorySage && python -m venv .venv && python -m pip install -r requirements.runtime.lock && python src/main.py --mode setup_db && python -m uvicorn api.app:app --app-dir src --host 127.0.0.1 --port 8000

# Web cockpit (http://127.0.0.1:5173)
cd StorySage_Frontend && npm ci && npm run dev -- --host 127.0.0.1

# Campus simulation (http://127.0.0.1:5174)
cd Rewind-reigns && npm ci && npm run dev
```

`requirements.runtime.lock` pins the tested Linux / Python 3.12 backend environment; external graph sync is optional and off by default. See [docs/RELEASE_NOTES.md](docs/RELEASE_NOTES.md) and [deploy/README.md](deploy/README.md) for Vertex credentials, graph integration, and deployment templates.

</details>

## System structure, verification, and limits

The codebase separates three roles: [`StorySage/`](StorySage/readme.md) handles interviews, biography/graph/model generation, reflection, and storage; [`StorySage_Frontend/`](StorySage_Frontend/README.md) is the participant cockpit and editor; and [`Rewind-reigns/`](Rewind-reigns/README.md) runs the campus simulation and run reports. An optional [`rewindai-mirofish-backend/`](rewindai-mirofish-backend/README.md) handles backend graph compatibility.

Offline checks recorded on **2026-10-20** pass across [all three CI jobs](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281) without live keys, paid calls, or participant data. Simulator dependencies and cockpit runtime dependencies show zero npm advisories, while the full legacy cockpit toolchain still carries 7 advisories (5 high) because Tailwind has not undergone a major-version migration. Because live provider study runs remain unverified and dependency audits are point-in-time checks, do not expose this research prototype directly as a public multi-user service. No secrets, databases, logs, or participant records are committed, and login/registration fails closed without silent auto-registration ([details](docs/RELEASE_NOTES.md#authentication-repair)).

<details>
<summary>Architecture diagrams</summary>

<a href="images/rewindai_framework_architecture_designed.png"><img src="images/rewindai_framework_architecture_designed.png" width="512" alt="Full RewindAI architecture: cockpit, autobiographical grounding, simulation, reflection and study summaries" /></a>

<a href="images/rewindai_agent_graph_framework_compact.png"><img src="images/rewindai_agent_graph_framework_compact.png" width="538" alt="RewindAI agent-grounded graph framework: stories and traces become inspectable models and a reflection loop" /></a>

*Conceptual research diagram, not an app screenshot or a claim of validated prediction accuracy.*

</details>

<details>
<summary>Verification matrix, local test commands, and privacy notes</summary>

| Area | Verified (2026-10-20) | Boundary |
| :--- | :--- | :--- |
| Backend | Import, DB setup, HTTP health check, 76 unit tests, 227 mock integration checks | Live models, embeddings, voice providers, and full study E2E untested |
| Web cockpit | Production build, lint, UI contract checks, 13 auth cases, 19 interview-gate cases | Browser execution blocked in test env; two pre-existing hook warnings remain |
| Simulation | Build, session/bridge/grounding checks, mocked provider transport, 6 API runs, Chromium CI flows | Live Scenario Studio generation and integrated study E2E untested; narrow mobile banner overlap open |
| Dependencies | Simulator npm: 0; cockpit runtime-only: 0; backend runtime lock: 0 pip-audit findings | Full cockpit toolchain: 7 npm advisories (5 high); optional/dev deps excluded |

Run the offline checks locally (`StorySage`: `pytest tests/utils tests/biography tests/session_agenda` + `python scripts/smoke_rewindai_backend.py`; `StorySage_Frontend`: `npm run build && npm run lint && npm run smoke:rewindai-ui`; `Rewind-reigns`: `npm run build && npm run postbuild:check` plus the `smoke:*` scripts in [`.github/workflows/verify-release.yml`](.github/workflows/verify-release.yml)). Model-backed features transmit entered text to your configured provider; review provider privacy terms and billing before entering personal data.

</details>

## Documentation

- [Docs index](docs/README.md) and component guides for [StorySage](StorySage/readme.md), [StorySage Frontend](StorySage_Frontend/README.md), [Rewind-reigns](Rewind-reigns/README.md), and [graph service](rewindai-mirofish-backend/README.md).
- [Release notes](docs/RELEASE_NOTES.md): startup and auth fixes, credential transport, dependency audits, and verification scope.
- [Deployment notes](deploy/README.md): placeholder hosting templates requiring real origins, secrets, and storage configuration.
- [Attribution and rights](NOTICE.md): source provenance, upstream credits, and license status.

## Provenance and acknowledgments

RewindAI builds on [StorySage](https://github.com/ShayanTalaei/StorySage) and [StorySage Frontend](https://github.com/Hello-Imagine/StorySage_Frontend). Prepared from the [public anonymous-review snapshot](https://github.com/yuzhang-zhong/rewindai-anonymous-release/tree/63d1e7ef43e1aae3783050c884d04bcf6f5fc2a3). Because the original snapshot carried no repository-level license, this release adds none and leaves upstream rights unchanged (see [NOTICE.md](NOTICE.md)).

## FAQ

**Can I try the campus simulation without an interview or an API key?**
Yes. Run `Rewind-reigns` locally with Node.js 22.12+ and click **Anonymous start** to play the preset campus deck. Preset cards make zero API calls, and no model key or Python backend is needed.

**Can I correct what the AI inferred about me?**
Yes. The generated biography, relationship graph and mental-model draft are all editable before you play. The clone is treated as a revisable hypothesis, not a verdict on who you are.

**What do the two runs compare?**
You play Run 1, reflect under your assigned research condition, then replay Run 2. Similarity scores summarize how much your in-game choices overlap across the runs; they are not scientific accuracy or a "right answer."

**Where does my data go?**
In the standalone simulator, records stay in your browser's `localStorage`. In the full local stack, the StorySage backend stores accounts, interviews, biographies and memory banks on your machine: in the database set by `DATABASE_URL` (SQLite under `StorySage/data/` by default) and in files under `DATA_DIR`.

Model-backed features send the text you enter to the provider you configure and may incur charges. Scenario Studio also sends the API key you type into it, through the local Rewind-reigns server, to that provider; the key is used for that request and is not saved.

**Is RewindAI open source?**
Not in the licensing sense. The source is public as a research snapshot, but the repository has no open-source license, so reuse rights stay with the respective rights holders. See [NOTICE.md](NOTICE.md).

**Can I host it as a public service?**
Not as is. Full live-provider study runs remain unverified and the legacy cockpit toolchain still carries known npm advisories, so do not expose this research prototype directly as a public multi-user service.

## Related projects

More HCI, AI agent, and systems projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) (EMNLP 2026): Branching-tree inspector for comparing same-task GUI and web agent runs.
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab): CMU LearnLab CTAT + LLM tutoring prototype for humanoid robot fall diagnosis and recovery.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed 18-chapter interpersonal relationship and communication handbook and web app.
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot): Safety-gated Qwen + MCP AI SRE console with human-approved remediation.
