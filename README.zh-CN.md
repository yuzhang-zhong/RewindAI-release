<div align="center">

# RewindAI

[English](README.md) · **简体中文**

<a id="inspectable-and-revisable-autobiographical-clonesfor-reflective-social-decisions"></a>
**面向社交决策反思的可检查、可修订自传式 AI 分身**

**已被 UIST 2026 Poster Track 接收**  
Yuzhang Zhong · Min Kim · Rangjiacheng Lu

[![构建与回归检查](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml/badge.svg)](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml)

[快速开始](#quick-start) · [项目概览](https://yuzhang-zhong.github.io/portfolio/rewindai) · [论文](https://yuzhang-zhong.github.io/publication/2026-rewindai) · [文档](#documentation)

</div>

大多数 AI 人格把对用户的假设藏在看不见的提示词里。RewindAI 想换一种做法：如果把一段人生访谈变成你可以直接打开、检查、修改的个人传记、关系图谱和心智模型，再让你带着这份分身走进校园情境模拟里做选择、复盘和重玩，会发生什么？

你可以在类《王权》的校园卡牌里经历选课、社团和人际取舍，对照自己的决策轨迹和分身反馈反思第一轮，再试一次第二轮看自己的判断有没有变化。系统里的分身是一份**随时可以推翻和改写的假设**，而不是对你这个人的定论。访谈记录提供经历背景，模拟轨迹给出初步的行为信号，觉得哪里不准确随时可以自己改。

<a id="inside-the-simulator"></a>
<a href="images/simulation-run-report.png"><img src="images/simulation-run-report.png" width="455" alt="校园模拟的实际运行报告，展示合成测试中的选择、结果和资源变化" /></a>

*桌面端实机截图，采自[通过的 Chromium 回归测试](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281)，使用合成测试数据与预设卡组，不含真实参与者数据或实时模型输出。*

> [!NOTE]
> **公开研究源码快照，非托管服务。** 仓库包含全部三个应用及可选图谱服务。本地构建、离线检查与模拟器 Chromium 流程均在 CI 中通过，但尚未验证接真实外部模型提供方的完整研究端到端流程，且旧版前端工具链仍带有已知安全通告。本仓库[未授予仓库级统一许可](NOTICE.md)。

[AI 分身怎样让人检查和修改它对自己的理解？](https://yuzhang-zhong.github.io/RewindAI-release/zh/)

[不提交人生访谈也能体验吗？](https://yuzhang-zhong.github.io/RewindAI-release/zh/#anonymous) 本地启动 Rewind-reigns，选 Anonymous start 进入预设题组，可直接查看决策轨迹。完整访谈与外部模型流程独立，尚未端到端验证。

<a id="how-the-experience-works"></a>
## 体验如何展开

1. **从一段经历说起。** 自然语言访谈围绕人生转折、犹豫时刻、重要关系和艰难取舍展开。
2. **检查并修改画像。** 查看生成的个人传记、关系图谱和心智模型草稿，觉得不贴合的地方直接改写。
3. **体验校园模拟。** 在校园社交与学业取舍中做决定，模拟器会记录选择、用时、资源变化与完整轨迹。
4. **反思后再试一轮。** 按所在研究条件复盘第一轮，再重玩第二轮对照。相似度分数只汇总两轮游戏选择的重合度，不代表科学准确性或标准答案。

<a id="research-conditions"></a>
### 研究条件

以下为已实现的研究分组流程，**不是已发布的研究实验结果**。

| 条件 | 流程 |
| :--- | :--- |
| 自我反思（`blank` / Group 1） | 第 1 轮 -> 个人反思 -> 第 2 轮 |
| 通用 AI（`contrast` / Group 2） | 第 1 轮 -> 基于游戏报告的 AI 反思 -> 第 2 轮 |
| RewindAI 分身（`experiment` / Group 3） | 访谈 -> 个人传记／图谱／模型 -> 第 1 轮 -> 分身反思 -> 第 2 轮 |
| 开放体验（`anonymous`） | 不带研究步骤标签的产品流程，是否留存数据取决于研究交接配置 |

<a id="quick-start"></a>
## 快速开始

本仓库只发布研究源码快照，不提供安装包或托管演示。只要本机装有 **Node.js 22.12+** 和 npm，无需模型密钥或 Python 后端即可直接试玩预设校园卡组：

```bash
git clone --depth 1 https://github.com/yuzhang-zhong/RewindAI-release.git
cd RewindAI-release/Rewind-reigns
npm ci
npm run dev
```

也可以直接[下载源码 ZIP](https://github.com/yuzhang-zhong/RewindAI-release/archive/refs/heads/main.zip)，解压后在 `Rewind-reigns/` 目录运行相同命令。打开 **<http://127.0.0.1:5174>**，点 **Anonymous start** 即可体验预设卡组并查看运行报告，点 **Start semester** 还能看到基于本地启发式规则的分身对比。

独立模式的数据保存在浏览器 `localStorage` 中。**Anonymous start** 只是跳过登录，请填写虚构测试信息并在用完后清理站点存储。预设卡组不发起任何模型 API 调用；可选的 **Scenario Studio** 会把填写的上下文和密钥发往所选模型商并可能产生费用，切勿在不可信的托管页面里输入密钥。

<details>
<summary>运行完整本地系统（Python 3.12 与三个本地服务）</summary>

运行完整访谈、可编辑画像与模型驱动反思需要 **Python 3.12**、**Node.js 22.12+** 以及你自己的模型商凭据。仓库不包含任何 API 密钥、参与者记录或托管账户。

在本地创建不纳入 Git 的 `StorySage/.env`（替换占位符，切勿把密钥放进 `VITE_*`）：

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

再创建不纳入 Git 的 `StorySage_Frontend/.env.local`，写入 `VITE_API_BASE_URL=http://127.0.0.1:8000` 与 `VITE_REWIND_APP_URL=http://127.0.0.1:5174`，然后在三个终端里从仓库根目录启动：

```bash
# 后端（http://127.0.0.1:8000/health），执行 pip/uvicorn 前先激活 .venv
cd StorySage && python -m venv .venv && python -m pip install -r requirements.runtime.lock && python src/main.py --mode setup_db && python -m uvicorn api.app:app --app-dir src --host 127.0.0.1 --port 8000

# Web 工作台（http://127.0.0.1:5173）
cd StorySage_Frontend && npm ci && npm run dev -- --host 127.0.0.1

# 校园模拟器（http://127.0.0.1:5174）
cd Rewind-reigns && npm ci && npm run dev
```

`requirements.runtime.lock` 锁定了实测通过的 Linux / Python 3.12 后端环境，外部图谱同步默认关闭。Vertex 凭据、图谱集成与部署模板见 [docs/RELEASE_NOTES.md](docs/RELEASE_NOTES.md) 与 [deploy/README.md](deploy/README.md)。

</details>

<a id="system-structure-verification-and-limits"></a>
## 系统组成、验证情况与限制

代码库拆成三个核心部分：[`StorySage/`](StorySage/readme.md) 负责访谈智能体、传记／图谱／模型生成、反思与持久化存储；[`StorySage_Frontend/`](StorySage_Frontend/README.md) 是参与者工作台与编辑界面；[`Rewind-reigns/`](Rewind-reigns/README.md) 运行校园模拟与运行报告。另有可选的 [`rewindai-mirofish-backend/`](rewindai-mirofish-backend/README.md) 提供后端图谱兼容接口。

**2026-10-20** 记录的离线检查中，[全部三个 CI 任务均已通过](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281)，全程未使用真实密钥、付费调用或参与者数据。模拟器依赖与工作台仅运行时依赖均无 npm 安全通告，工作台完整工具链仍有 7 项通告（含 5 项高危，未做 Tailwind 大版本迁移）。由于接真实外部模型的端到端研究流程尚未验证，且依赖审计只反映当时状态，请勿将本研究原型直接开放为公网多用户服务。仓库未提交任何密钥、数据库、日志或参与者数据，登录注册失败会直接拒绝访问，不再静默自动注册（[详情](docs/RELEASE_NOTES.md#authentication-repair)）。

<details>
<summary>架构图</summary>

<a href="images/rewindai_framework_architecture_designed.png"><img src="images/rewindai_framework_architecture_designed.png" width="512" alt="RewindAI 完整架构：工作台、自传性依据、模拟、反思和研究汇总" /></a>

<a href="images/rewindai_agent_graph_framework_compact.png"><img src="images/rewindai_agent_graph_framework_compact.png" width="538" alt="RewindAI 基于智能体的图谱框架：个人故事与轨迹转化为可检查的模型，并形成反思循环" /></a>

*概念研究框架图，非界面截图，也不代表预测准确度已经过实证检验。*

</details>

<details>
<summary>验证明细、本地测试命令与隐私说明</summary>

| 范围 | 已验证（2026-10-20） | 边界 |
| :--- | :--- | :--- |
| 后端 | 导入、建库、HTTP 健康检查、76 项单元测试、227 项模拟集成检查 | 未测真实模型、嵌入、语音提供方与完整研究 E2E |
| Web 工作台 | 生产构建、lint、UI 契约检查、13 个认证用例、19 个访谈准入用例 | 测试环境未跑浏览器测试，保留两条既有 Hook 警告 |
| 模拟器 | 生产构建、会话／桥接／依据关联检查、提供方凭据模拟、6 次 API 运行、Chromium CI 流程 | 未测真实 Scenario Studio 生成与集成研究 E2E；窄屏移动端横幅重叠待修 |
| 依赖审计 | 模拟器 npm 0 项；工作台仅运行时 0 项；后端锁定运行时 pip-audit 0 项 | 工作台完整工具链 7 项 npm 通告（5 项高危）；不含可选与历史开发依赖 |

本地复现离线检查可运行各模块测试（`StorySage`：`pytest tests/utils tests/biography tests/session_agenda` 与 `python scripts/smoke_rewindai_backend.py`；`StorySage_Frontend`：`npm run build && npm run lint && npm run smoke:rewindai-ui`；`Rewind-reigns`：`npm run build && npm run postbuild:check` 及 [`.github/workflows/verify-release.yml`](.github/workflows/verify-release.yml) 中的 `smoke:*` 脚本）。涉及外部模型的功能会将输入文本发给所选服务商，填写个人内容前请先核对隐私政策与计费规则。

</details>

<a id="documentation"></a>
## 文档

- [文档索引](docs/README.md)及各组件说明：[StorySage](StorySage/readme.md)、[StorySage Frontend](StorySage_Frontend/README.md)、[Rewind-reigns](Rewind-reigns/README.md)、[图谱服务](rewindai-mirofish-backend/README.md)。
- [发布说明](docs/RELEASE_NOTES.md)：启动与认证修复、凭据传输、依赖审计及验证范围。
- [部署说明](deploy/README.md)：占位托管模板，部署前需填写真实域名、密钥与存储配置。
- [署名与权利](NOTICE.md)：源码来源、上游致谢以及未授予仓库级许可的说明。

<a id="acknowledgments--provenance"></a>
## 来源与致谢

RewindAI 基于 [StorySage](https://github.com/ShayanTalaei/StorySage) 和 [StorySage Frontend](https://github.com/Hello-Imagine/StorySage_Frontend) 构建，整理自[公开匿名评审快照](https://github.com/yuzhang-zhong/rewindai-anonymous-release/tree/63d1e7ef43e1aae3783050c884d04bcf6f5fc2a3)。原快照未附带仓库级许可证，本发布版沿用这一状态且不改变上游权利，详见 [NOTICE.md](NOTICE.md)。

## 常见问题

**不做人生访谈、不填 API 密钥，能体验校园模拟吗？**
能。本机装有 Node.js 22.12+ 即可在本地运行 `Rewind-reigns`，点 **Anonymous start** 试玩预设校园卡组。预设卡组不发起任何模型 API 调用，也不需要模型密钥或 Python 后端。

**AI 推断出来的内容，我能自己改吗？**
能。生成的个人传记、关系图谱和心智模型草稿在开始游戏前都可以修改。分身被当作一份可以改写的假设，而不是对你这个人的定论。

**两轮游戏对比的是什么？**
先玩第一轮，按所在研究条件复盘，再重玩第二轮。相似度分数只汇总两轮游戏选择的重合度，不代表科学准确性或标准答案。

**我的数据会去哪里？**
独立模拟器的记录保存在浏览器 `localStorage` 中。完整本地版里，StorySage 后端会把账号、访谈、传记和记忆库存在你自己的机器上：`DATABASE_URL` 指定的数据库（默认是 `StorySage/data/` 下的 SQLite）和 `DATA_DIR` 下的文件。

依赖模型的功能会把你填写的文字发往你配置的模型商，并可能产生费用。Scenario Studio 还会把你在里面填的 API 密钥经本地 Rewind-reigns 服务器发给该模型商；密钥只用于这次请求，不会保存。

**RewindAI 是开源项目吗？**
不算。源码作为研究快照公开，但仓库没有开源许可证，使用权仍归各自的权利人，详见 [NOTICE.md](NOTICE.md)。

**可以直接部署成公开服务吗？**
不建议直接这样做。接真实外部模型的完整研究流程尚未验证，旧版工作台工具链仍有已知 npm 安全通告，请勿把本研究原型直接开放为公网多用户服务。

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他人机交互、AI 智能体与系统项目：

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)（EMNLP 2026）：GUI 与网页智能体同任务执行轨迹分叉对比可视化工具。
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab)：CMU CTAT + LLM 人形机器人跌倒诊断与安全起立智能导学原型。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：18 章循证分级的人际关系与沟通指南及在线检索应用。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带 HMAC 人工审批门控与防日志注入的 Qwen + MCP AI SRE 控制台。
