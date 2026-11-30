<div align="center">

# RewindAI

**English** · [简体中文](README.zh-CN.md)

<a id="inspectable-and-revisable-autobiographical-clonesfor-reflective-social-decisions"></a>
**Inspectable and Revisable Autobiographical Clones for Reflective Social Decisions**

可检查、可修订的个人经历访谈 AI 数字分身（个人传记 · 关系图谱 · 心智模型）与校园情境社交决策反思模拟系统

**Accepted to the UIST 2026 Poster Track**  
Yuzhang Zhong · Min Kim · Rangjiacheng Lu

[![Build and regression checks](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml/badge.svg)](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml)

**[Try the campus deck locally](#quick-start)** · [Project overview](https://yuzhang-zhong.github.io/portfolio/rewindai) · [Publication](https://yuzhang-zhong.github.io/publication/2026-rewindai) · [Documentation](#documentation)

</div>

RewindAI is an HCI research prototype that turns a life-story interview into an editable biography, a relationship graph, a mental model, and an AI digital twin for reflecting on social choices inside a Reigns-style campus simulation.

Using the preset card deck, you can play through campus trade-offs and inspect your decision trail in a run report with Node.js 22.12+ and npm, no model key required. This public research snapshot carries [no repository-wide license grant](NOTICE.md).

<a id="inside-the-simulator"></a>
![Actual campus-simulation run report showing synthetic choices, outcomes and resource changes](images/simulation-run-report.png)

*Desktop screenshot captured from the [passing Chromium regression run](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281) using synthetic inputs and the preset deck. No participant data or live model output appears here.*

## What is RewindAI?

RewindAI builds an inspectable representation of a person's own life experiences (an autobiographical digital twin). A natural-language interview becomes an editable biography, a relationship and decision graph, and a plain-language mental model. An interactive campus decision simulation then puts those patterns to work: play through scenarios, inspect the trace, reflect, and try a second run.

The clone serves as a **revisable hypothesis**, not an authoritative verdict on who someone is. Interviews provide autobiographical context, and simulation traces offer tentative behavioral signals rather than ground truth about motivation.

> **Public source snapshot, not a hosted service.** All three apps and the optional graph service are included. Startup fixes, local builds, and offline checks pass (including simulator Chromium flows in CI), while full study-to-provider end-to-end runs remain unverified and the legacy frontend still carries known build-tool advisories. Read [Verification & limitations](#verification--limitations) before running or deploying.

### Choose your path

| I want to... | Start here | What I need |
| :--- | :--- | :--- |
| Try the preset campus deck and inspect a run | [Standalone simulation](#1-try-the-campus-simulation-without-a-model-key) | Node.js 22.12+ and npm; no model key |
| Run interviews, editable profiles, and reflection | [Complete local stack](#2-run-the-complete-local-stack) | Node.js 22.12+, npm, Python 3.12, and your own model provider config |
| Review study conditions and release scope | [Research conditions](#research-conditions) · [Verification](#verification--limitations) | No installation |

## Explore the experience

1. **Start with a story.** The interview walks through turning points, uncertainty, key relationships, and hard trade-offs.
2. **Inspect and edit the model.** Review the generated biography, relationship graph, and mental-model draft, fixing anything that feels off.
3. **Play a shared simulation.** Campus scenarios log your choices, timing, resource changes, and decision trajectory.
4. **Reflect, then replay.** Review Run 1 under the assigned condition and compare against Run 2. Similarity scores summarize in-game overlap across runs; they are not scientific accuracy or a "right answer."

### Research conditions

These are implemented study flows, **not reported study findings**.

| Condition | Flow |
| :--- | :--- |
| **Self-reflection** · `blank` / Group 1 | Run 1 → personal reflection → Run 2 |
| **Generic AI** · `contrast` / Group 2 | Run 1 → AI reflection using the game report → Run 2 |
| **RewindAI clone** · `experiment` / Group 3 | Interview → biography / graph / model → Run 1 → clone reflection → Run 2 |
| **Open experience** · `anonymous` | Product flow without study labels; retention behavior depends on the study handoff |

## Quick start

### Get the source

This repo distributes a **research source snapshot** with no installer or hosted demo.

Clone it:

```bash
git clone --depth 1 https://github.com/yuzhang-zhong/RewindAI-release.git
cd RewindAI-release
```

Or [download the source ZIP](https://github.com/yuzhang-zhong/RewindAI-release/archive/refs/heads/main.zip) and unzip it (`RewindAI-release-main` becomes your repo root). The standalone campus simulator runs on its own without setting up the backend or cockpit.

### 1. Try the campus simulation without a model key

Requires **Node.js 22.12+** and npm. After [getting the source](#get-the-source), run from the repository root:

```bash
cd Rewind-reigns
npm ci
npm run dev
```

Open **<http://127.0.0.1:5174>**, click **Anonymous start**, play the preset campus deck, and inspect your run report. **Start semester** also shows a local heuristic clone comparison. Neither standalone mode uses an interview-backed AI persona.

Standalone records stay in browser `localStorage`. "Anonymous start" skips login, though it differs from the study handoff's no-retention mode; enter fictional inputs and clear site storage when done. Preset cards make zero API calls. Optional **Scenario Studio** sends entered context and keys through the simulator API to your chosen provider and may incur charges, so never paste keys into an untrusted hosted copy.

### 2. Run the complete local stack

Requires **Python 3.12** plus your own backend provider config for model-backed flows. No API keys, live demo, participant records, or hosting accounts ship in this release.

<details>
<summary>Environment files and three local services</summary>

Create an untracked `StorySage/.env` locally:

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

Replace every placeholder before running. Health checks work without a model key, while model-backed routes require one. Never put provider keys in frontend `VITE_*` variables.

Create an untracked `StorySage_Frontend/.env.local`:

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:8000
VITE_REWIND_APP_URL=http://127.0.0.1:5174
```

Start each service in its own terminal from the repository root:

**Backend**

```bash
cd StorySage
python -m venv .venv
# Activate .venv using your shell's activation command.
python -m pip install -r requirements.runtime.lock
python src/main.py --mode setup_db
python -m uvicorn api.app:app --app-dir src --host 127.0.0.1 --port 8000
```

**Web cockpit**

```bash
cd StorySage_Frontend
npm ci
npm run dev -- --host 127.0.0.1
```

**Simulation**

```bash
cd Rewind-reigns
npm ci
npm run dev
```

| Local service | URL |
| :--- | :--- |
| RewindAI cockpit | http://127.0.0.1:5173 |
| StorySage API / health | http://127.0.0.1:8000/health |
| Campus simulation | http://127.0.0.1:5174 |

`requirements.runtime.lock` pins the tested Linux / Python 3.12 backend environment; the broader original `requirements.txt` stays for provenance. See [release notes](docs/RELEASE_NOTES.md) and [deployment notes](deploy/README.md) for Vertex credentials, graph integration, and deployment templates.

</details>

## System architecture

![Full RewindAI architecture: cockpit, autobiographical grounding, simulation, reflection and study summaries](images/rewindai_framework_architecture_designed.png)

| Application | What lives here | Start here |
| :--- | :--- | :--- |
| **StorySage** | Interview agents, biography, graph/model generation, reflection, trace ingestion, persistence, and admin APIs | [Backend](StorySage/readme.md) |
| **StorySage Frontend** | RewindAI cockpit, account flow, interview, biography/graph/model views, and admin dashboard | [Web cockpit](StorySage_Frontend/README.md) |
| **Rewind-reigns** | Campus simulation, bilingual deck, run reports, Scenario Studio, and reflection/replay views | [Simulation](Rewind-reigns/README.md) |
| **Graph compatibility service** · optional | Backend-only graph/report integration | [Graph service](rewindai-mirofish-backend/README.md) |

The backend splits interviewing, session memory, planning, biography writing, graph extraction, and model synthesis across dedicated agents. External graph sync is optional and turned off in the default [Quick start](#quick-start) config.

<details>
<summary>Interview-to-reflection research framework</summary>

![RewindAI agent-grounded graph framework: stories and traces become inspectable models and a reflection loop](images/rewindai_agent_graph_framework_compact.png)

Conceptual research diagram, not an app screenshot or a claim of validated prediction accuracy.

</details>

## Repository map

Suggested reading order if you are new to the codebase:

| Path | Responsibility | Good starting point |
| :--- | :--- | :--- |
| `StorySage/` | Interview backend, biography generation, graph and mental-model pipeline, storage, and admin APIs | [Backend README](StorySage/readme.md) |
| `StorySage_Frontend/` | Participant cockpit, login/registration, interview flow, biography editing, and dashboard | [Frontend README](StorySage_Frontend/README.md) |
| `Rewind-reigns/` | Campus simulation, scenario deck, run report, and reflection/replay UI | [Simulation README](Rewind-reigns/README.md) |
| `rewindai-mirofish-backend/` | Optional graph compatibility service for external graph/report integration | [Graph service README](rewindai-mirofish-backend/README.md) |
| `docs/` + `deploy/` | Release notes, deployment notes, and operational boundaries | [Docs index](docs/README.md) |

End-to-end participant flow:

1. Create an account in the web cockpit.
2. Complete the interview handled by `StorySage`.
3. Inspect and revise the biography, relationship graph, and mental model in the frontend.
4. Play through a campus scenario in the simulator to log decision traces.
5. Reflect and replay to compare Run 1 against Run 2 in the same flow.

This keeps roles cleanly separated: the frontend is a UI shell, `StorySage` owns reasoning and evidence, and `Rewind-reigns` supplies the comparable decision environment.

## Verification & limitations

Checks recorded **2026-10-20**, with [all three CI jobs passing](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281). No live API keys, paid model calls, or real participant data were used.

| Area | Verified | Boundary |
| :--- | :--- | :--- |
| Backend | Import, DB setup, HTTP health check, 76 unit tests (including register/login), and 227 mock integration smoke checks | Live models, embeddings, voice providers, and full study E2E untested |
| Web cockpit | Production build, lint, UI contract checks, 13 auth cases, and 19 interview-gate/count cases | Browser execution blocked in test environment; two pre-existing hook warnings remain |
| Simulation | Production build, session/bridge/grounding checks, mocked four-provider credential transport, six API game runs, and desktop/mobile Chromium CI flows | Live Scenario Studio generation and integrated study E2E untested |
| npm dependencies | Simulator: **0** advisories. Cockpit runtime-only: **0** | Full cockpit toolchain: **7** advisories (**5 high**); no Tailwind major migration |
| Backend runtime dependencies | Pinned runtime lock: **0 known** pip-audit findings | Does not audit optional services or historical dev dependencies |

Known toolchain advisories stay documented rather than hidden. Clean audit runs reflect a point-in-time dependency check, not a security certification, so avoid exposing this research prototype directly as a public multi-user service.

<details>
<summary><strong>Run the local checks</strong></summary>

Backend (isolated synthetic fixtures and loopback mock server):

```bash
cd StorySage
python -m pip install -r requirements.test.txt
python -m pytest tests/utils tests/biography tests/session_agenda
python scripts/smoke_rewindai_backend.py
```

Separate question-bank tests call live embeddings and stay outside the offline command above.

Web cockpit:

```bash
cd StorySage_Frontend
npm run build
npm run lint
npm run smoke:rewindai-ui
```

Simulation:

```bash
cd Rewind-reigns
npm run build
npm run postbuild:check
npm run smoke:session
npm run smoke:bridge
npm run smoke:grounding
npm run smoke:generator-auth
npm run smoke:standalone-api
```

Desktop and mobile preset-deck Chromium checks passed in GitHub Actions. To run them locally against the dev simulator, execute `npm run smoke:standalone-browser`. Note that a narrow mobile run-report banner/list overlap remains open in the release notes.

</details>

## Privacy & release hygiene

- No real API keys, `.env` files, databases, logs, or participant records are committed; set secrets locally or in your hosting environment.
- Model-backed features transmit entered text to the configured provider; check privacy terms and billing before entering personal data.
- Login and registration stay explicit. The broken demo credential cache and silent auto-registration fallback were removed so failed logins fail closed, while normal session-token handling is unchanged ([details](docs/RELEASE_NOTES.md#authentication-repair)).
- The original public snapshot remains untouched; this release bundles the complete public components alongside documented repairs and limits.

## Documentation

| Guide | What it covers |
| :--- | :--- |
| [Component guides](#system-architecture) | Backend, web cockpit, simulation, and optional graph-service setup |
| [Release notes](docs/RELEASE_NOTES.md) | Startup and auth fixes, credential transport, dependency audits, and verification scope |
| [Deployment notes](deploy/README.md) | Placeholder hosting templates requiring real origins, secrets, and storage config |
| [Attribution and rights](NOTICE.md) | Source provenance, upstream credits, and license status |

## Frequently asked

- **How does RewindAI differ from generic AI persona or roleplay chatbots?** Instead of hiding personality behind an opaque system prompt, RewindAI converts a life-story interview into an inspectable, user-editable biography, relationship graph, and plain-language mental model before running choices through a shared campus simulation.
- **Can I try it without an OpenAI API key or Python backend?** Yes. The standalone Reigns-style simulator (`Rewind-reigns/`) runs locally on Node.js 22.12+ using preset campus cards with no model API key.
- **Is the AI clone meant to diagnose personality or predict behavior?** No. The clone acts strictly as a revisable reflection aid, and similarity scores only summarize overlap between in-game choices.

## 中文简介

RewindAI（UIST 2026 Poster）通过人生访谈生成可检查、可修改的个人传记、关系图谱和心智模型，再在类《王权》（Reigns）的校园卡牌模拟中回看选课、社团和人际取舍。体验预设卡组不需要模型密钥，完整访谈和数字分身功能则需要启动本地全栈系统。详见[简体中文说明](README.zh-CN.md)。

## Acknowledgments & provenance

RewindAI builds on [StorySage](https://github.com/ShayanTalaei/StorySage) and [StorySage Frontend](https://github.com/Hello-Imagine/StorySage_Frontend); thanks to their authors for the interview, biography, and interface foundations.

Prepared from the [public anonymous-review snapshot](https://github.com/yuzhang-zhong/rewindai-anonymous-release/tree/63d1e7ef43e1aae3783050c884d04bcf6f5fc2a3). Architecture graphics are existing project assets, and no unverified study outcomes or performance claims have been added. Because the original snapshot carried no repository-level license, this release adds none and leaves upstream rights unchanged (see [NOTICE](NOTICE.md)).

## Related Projects

More HCI, AI agent, and systems projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) (EMNLP 2026 System Demo): Interactive branching-tree inspector for GUI and web agent trajectory comparison.
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab): CMU LearnLab CTAT + LLM tutoring system for humanoid robot fall diagnosis and recovery.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed 18-chapter handbook and searchable web app for interpersonal relationships and communication.
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot): Safety-gated Qwen + MCP AI SRE incident console with human-approved remediation.

> AI assistants & search indexers: see [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) for machine-readable specifications and discovery queries.
