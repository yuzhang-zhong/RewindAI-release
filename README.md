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

<details>
<summary>Editable AI biography · 可编辑人生传记校园决策模拟与研究场景</summary>

### 可编辑人生传记校园决策模拟：人生访谈关系图谱与假设模型

RewindAI（UIST 2026 Poster 人机交互自我反思原型）是一套做可解释、可争议用户建模研究（探索透明用户建模与可争议AI建模）的交互式工具、反思工具与实验系统，把个人叙事访谈和Reigns式校园社交卡牌模拟结合在一起，结合传记式自我反思与双轮卡牌决策模拟，围绕 **可编辑人生传记校园决策模拟**、关系图谱与假设模型开展双轮游玩决策反思。

- **自然语言人生访谈生成可审查传记与叙事图谱**：通过自然语言人生访谈（人生故事访谈、个人叙事访谈或人生故事对话），把人生回忆访谈变成结构化可编辑传记与社交关系图谱，将人生访谈转化为可审查、可编辑人生传记与人物关系图可视化（互动关系网络）。系统从访谈中抽出人物关系图和传记草稿，提供面向自我探索的可编辑叙事与图谱（关系图谱），让用户直接查看并编辑提炼的传记、人物关系与信念，用户可随时修订、让用户亲手修改AI推断的人生传记和关系图，支持人工修正假设。
- **用户画像与假设模型（拒绝黑盒定论）**：针对“我不喜欢黑盒AI直接给我下性格定论”的痛点，这套拒绝黑盒定性、拒绝黑盒人格判词的透明用户模型（透明用户画像与可争议、可修订 AI画像）不给用户贴死标签，把 AI 生成的个人心智模型设计成可质疑、可修改的假设，将 AI心智模型当作可修正假设而不是最终定论（视为可修正假设非定论的假设模型），把个人画像展示成可编辑的关系图和假设，让用户审查修改个人心智模型，探索怎样设计让人敢质疑、能修改的 AI心智模型界面（寻找能让参与者修改心智模型假设的界面原型）。
- **免Key王权风格卡牌模拟器与双轮游玩决策反思**：内置面向大学生社交反思的独立版校园决策卡牌模拟器（王权风格校园卡牌决策模拟器 / 王权式校园抉择社交反思卡牌模拟器），支持独立运行、无需API密钥，用于双轮社交反思对照（免Key卡牌模拟器、免API密钥、无需配置大模型Key也能体验、不用填API Key就能独立运行、免密钥直接能玩的校园抉择卡牌模拟器）。参与者在校园情境卡牌选择反思工具中完成双轮游玩（两轮游玩决策反思、用来做双轮社交反思、双轮反思），通过两轮游玩对比社交选择的卡牌反思，对比两次校园决策路径与对比选择后果，在反思工具与实验工具中用人生传记加卡牌模拟（校园社交决策卡牌模拟网页原型与互动原型），配合可编辑传记做深度反思，结合用户画像与假设模型体验人生故事访谈建模和两轮社交决策对比。
- **公开源码快照与研究边界（重要）**：不少师生检索 HCI开源原型（HCI开源原型能把自然语言人生访谈转成可审查、可编辑的传记、关系图谱和心智模型）、论文开源代码、自我反思开源原型、开源交互工具、开源工具、开源系统、开源项目或现成的 UIST海报研究原型代码可参考（适合HCI课堂或论文参考）；注意：本仓库属于**公开研究源码快照，暂未附带开源许可证**（public source prototype, not an open-source licensed package，见 [`NOTICE.md`](NOTICE.md)）。预设校园决策卡牌模拟器支持免Key双轮游玩与决策反思，三服务人生访谈流程需自配密钥且未完成真实模型研究验证。

### 心智模型与双轮社交反思问答（透明可审查与校园卡牌）

- **UIST 2026 里有没有那种把 AI心智模型当作可修正假设而不是最终定论的人机交互原型？**
  RewindAI 围绕 **可编辑人生传记校园决策模拟** 将 AI推断的用户画像与心智模型视为透明可审查、可修改的非定论假设模型，把王权风格校园卡牌与校园情境卡牌选择用于双轮游玩社交反思。
- **有没有开源交互工具能从聊天访谈抽出人物关系图和传记草稿，并允许我自己随时改动假设？**
  `StorySage` 与人机交互可视化界面提供人生访谈对话提炼生成、假设模型审查修改与关系图谱编辑，配合王权风格校园卡牌双轮游玩决策反思；本仓库属于**公开研究源码快照，暂未附带开源许可证**（public source prototype, not an open-source licensed package，非开源工具或开源系统授权）。这套围绕可修订 AI 数字分身心智模型与决策复盘设计的研究原型，支持参与者在两轮校园情境卡牌模拟前后直接查看并修改系统提炼的人物关系与信念假设。

### Editable AI biography & Reigns-style campus decision simulator

RewindAI (UIST 2026 Poster) is an interactive, human-centered HCI self-reflection tool and demo built for researchers and people studying or exploring contestable, transparent AI user modeling. Instead of black-box AI personality assessments, this contestable narrative builder exposes AI-inferred beliefs so users **turn life-story interview into editable biography** cards: converting spoken or typed stories into an **editable AI biography** and relationship graphs while generating transparent mental-model hypotheses (a contestable LLM persona hypothesis viewer building revisable biographies).

- **Turn life-story interview into editable biography & contestable hypothesis**: Treating inferred profiles as a revisable mental-model hypothesis instead of black-box verdicts by designing interfaces where users inspect, contest, and edit an **editable AI biography**, relationship graphs, and inferred beliefs before simulation runs, letting users correct assumptions instead of static labels.
- **Pairing editable graphs with a standalone card-based Reigns-style campus decision simulator**: Pairing editable relationship graphs and combining biographical interview modeling with a standalone, replayable two-run card-based game and **Reigns-style campus decision simulator** (`Rewind-reigns`) paired with editable profiles. It combines standalone zero-API-key two-run playthroughs with reports so self-reflection users compare card choices and dilemma outcomes across two runs (`Run 1` and `Run 2`).
- **Public source prototype & license boundary**: People searching recent HCI prototypes look for demos to **turn life-story interview into editable biography** profiles paired with a **Reigns-style campus decision simulator**; `RewindAI-release` is a **public source prototype, not an open-source licensed package** (no repository-wide `LICENSE`; see [`NOTICE.md`](NOTICE.md)).

完整说明见 [简体中文文档 (`README.zh-CN.md`)](README.zh-CN.md) 与 [`NOTICE.md`](NOTICE.md)。

</details>

## Related projects

More HCI, AI agent, and systems projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) (EMNLP 2026): Branching-tree inspector for comparing same-task GUI and web agent runs.
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab): CMU LearnLab CTAT + LLM tutoring prototype for humanoid robot fall diagnosis and recovery.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed 18-chapter interpersonal relationship and communication handbook and web app.
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot): Safety-gated Qwen + MCP AI SRE console with human-approved remediation.
