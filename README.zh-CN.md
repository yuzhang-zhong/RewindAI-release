<div align="center">

# RewindAI

[English](README.md) · **简体中文**

<a id="inspectable-and-revisable-autobiographical-clonesfor-reflective-social-decisions"></a>
**面向社交决策反思的可检查、可修订自传式 AI 分身**

**已被 UIST 2026 Poster Track 接收**  
Yuzhang Zhong · Min Kim · Rangjiacheng Lu

[![构建与回归检查](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml/badge.svg)](https://github.com/yuzhang-zhong/RewindAI-release/actions/workflows/verify-release.yml)

**[本地试玩校园卡组](#quick-start)** · [项目概览](https://yuzhang-zhong.github.io/portfolio/rewindai) · [论文](https://yuzhang-zhong.github.io/publication/2026-rewindai) · [文档](#documentation)

</div>

RewindAI 是一个人机交互研究原型。它把一段人生访谈整理成可编辑的个人传记、关系图谱、心智模型与 AI 数字分身，再放进类《王权》的校园决策模拟里，帮你回看自己的取舍方式。

本地试玩预设卡组只需要 Node.js 22.12+ 和 npm，无需模型密钥，玩完一轮就能在运行报告里查看决策轨迹。本仓库是公开的研究源码快照，[未授予仓库级统一许可](NOTICE.md)。

<a id="inside-the-simulator"></a>
![校园模拟的实际运行报告，展示合成测试中的选择、结果和资源变化](images/simulation-run-report.png)

*桌面端实机截图，采自[通过的 Chromium 回归测试](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281)，使用合成测试数据与预设卡组，不含真实参与者数据或实时模型输出。*

<a id="what-is-rewindai"></a>

## 什么是 RewindAI？

RewindAI 探索用透明、可修改的个人经历表征来辅助社交决策反思。自然语言访谈会被整理成可编辑的个人传记、关系/决策图谱以及通俗语言的心智模型，随后进入校园决策模拟：做出选择、查看轨迹、反思，再重玩一轮对照。

系统里的 AI 分身是一份**可以随时推翻和改写的假设**，而非对一个人的权威画像。访谈材料提供经历背景，模拟轨迹则是初步的行为信号，不能当成判断真实动机的定论。

> **公开源码快照，非托管生产服务。** 仓库包含全部三个应用及可选图谱服务。启动修复、本地构建和离线检查（含 CI 中的模拟器浏览器流程）均已跑通，但尚未验证从完整研究流程到外部模型提供方的端到端运行，且旧版前端仍有已知构建工具安全通告。运行或部署前请先读[验证与局限](#verification--limitations)。

<a id="choose-your-path"></a>

### 选择适合你的路径

| 我想…… | 从这里开始 | 所需条件 |
| :--- | :--- | :--- |
| 试玩预设校园卡组并复盘一轮选择 | [独立运行模拟器](#1-try-the-campus-simulation-without-a-model-key) | Node.js 22.12+ 和 npm，无需模型密钥 |
| 体验访谈、可编辑画像与完整反思流程 | [运行完整本地系统](#2-run-the-complete-local-stack) | Node.js 22.12+、npm、Python 3.12 与自己的模型提供方配置 |
| 了解研究分组和发布范围 | [研究条件](#research-conditions) · [验证情况](#verification--limitations) | 无需安装 |

<a id="explore-the-experience"></a>

## 体验流程

1. **从一段经历开始。** 访谈围绕人生转折、犹豫时刻、重要关系和关键取舍展开。
2. **让画像透明可见。** 查看生成的个人传记、关系图谱和心智模型草稿，不对的地方直接改。
3. **进入共用模拟环境。** 校园情境会记录你的每次选择、用时、资源变化与完整轨迹。
4. **反思后再试一轮。** 按所在研究条件回顾第一轮，再对比第二轮。相似度分数只汇总两轮游戏选择的重合度，不代表科学准确性或标准答案。

<a id="research-conditions"></a>

### 研究条件

下表是已实现的研究分组流程，**不是已发布的研究实验结果**。

| 条件 | 流程 |
| :--- | :--- |
| **自我反思** · `blank` / Group 1 | 第 1 轮 → 个人反思 → 第 2 轮 |
| **通用 AI** · `contrast` / Group 2 | 第 1 轮 → 基于游戏报告的 AI 反思 → 第 2 轮 |
| **RewindAI 克隆体** · `experiment` / Group 3 | 访谈 → 个人传记／图谱／模型 → 第 1 轮 → 克隆体反思 → 第 2 轮 |
| **开放体验** · `anonymous` | 不带研究步骤标签的产品流程，是否留存数据取决于研究交接配置 |

<a id="quick-start"></a>

## 快速开始

<a id="get-the-source"></a>

### 获取源码

本仓库只提供**研究源码快照**，不包含安装包或在线托管演示。

克隆仓库：

```bash
git clone --depth 1 https://github.com/yuzhang-zhong/RewindAI-release.git
cd RewindAI-release
```

也可以直接[下载源码 ZIP](https://github.com/yuzhang-zhong/RewindAI-release/archive/refs/heads/main.zip)并解压（解压后的 `RewindAI-release-main` 即仓库根目录）。如果只想玩校园模拟，独立运行模拟器即可，无需配置后端或工作台。

<a id="1-try-the-campus-simulation-without-a-model-key"></a>

### 1. 无需模型密钥，体验校园模拟

需要 **Node.js 22.12+** 和 npm。先[获取源码](#get-the-source)，再在仓库根目录执行：

```bash
cd Rewind-reigns
npm ci
npm run dev
```

打开 **<http://127.0.0.1:5174>**，点 **Anonymous start** 完成一轮预设卡组，即可在运行报告里查看决策轨迹。**Start semester** 还会展示基于本地启发式规则的克隆体对比。这两条独立路径都不调用基于访谈的 AI 分身。

独立运行的数据存在浏览器 `localStorage` 中。**Anonymous start** 只是跳过登录，不等同于研究交接时的无留存匿名模式；请填虚构测试内容，用完可清除站点存储。玩预设卡组不调用任何模型 API；可选的 **Scenario Studio** 会把上下文和密钥发往所选模型商并可能产生费用，请勿在不可信的托管页面里填写密钥。

<a id="2-run-the-complete-local-stack"></a>

### 2. 运行完整本地系统

完整系统还需要 **Python 3.12** 以及你自己的后端模型配置。仓库不包含密钥、在线演示、参与者数据或托管账户。

<details>
<summary>环境文件与三个本地服务</summary>

在本地创建不纳入 Git 的 `StorySage/.env`：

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

请先替换所有占位符。健康检查不需要模型密钥，模型功能则必须配置；切勿把模型商密钥写进前端 `VITE_*` 变量。

再创建不纳入 Git 的 `StorySage_Frontend/.env.local`：

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:8000
VITE_REWIND_APP_URL=http://127.0.0.1:5174
```

在三个独立终端中分别从仓库根目录启动：

**后端**

```bash
cd StorySage
python -m venv .venv
# Activate .venv using your shell's activation command.
python -m pip install -r requirements.runtime.lock
python src/main.py --mode setup_db
python -m uvicorn api.app:app --app-dir src --host 127.0.0.1 --port 8000
```

**Web 工作台**

```bash
cd StorySage_Frontend
npm ci
npm run dev -- --host 127.0.0.1
```

**模拟器**

```bash
cd Rewind-reigns
npm ci
npm run dev
```

| 本地服务 | URL |
| :--- | :--- |
| RewindAI 工作台 | http://127.0.0.1:5173 |
| StorySage API／健康检查 | http://127.0.0.1:8000/health |
| 校园模拟器 | http://127.0.0.1:5174 |

`requirements.runtime.lock` 锁定了实测通过的 Linux / Python 3.12 后端依赖；原始的宽泛 `requirements.txt` 仅作来源留存。Vertex 凭据、图谱集成和部署模板详见[发布说明](docs/RELEASE_NOTES.md)与[部署说明](deploy/README.md)。

</details>

<a id="system-architecture"></a>

## 系统架构

![RewindAI 完整架构：工作台、自传性依据、模拟、反思和研究汇总](images/rewindai_framework_architecture_designed.png)

| 应用 | 包含内容 | 入口 |
| :--- | :--- | :--- |
| **StorySage** | 访谈智能体、个人传记、图谱／模型生成、反思、轨迹接收、持久化存储和管理 API | [后端](StorySage/readme.md) |
| **StorySage Frontend** | RewindAI 工作台、账户流程、访谈、传记／图谱／模型视图和管理面板 | [Web 工作台](StorySage_Frontend/README.md) |
| **Rewind-reigns** | 校园模拟、双语卡组、运行报告、Scenario Studio，以及反思／重玩界面 | [模拟器](Rewind-reigns/README.md) |
| **图谱兼容服务** · 可选 | 仅供后端使用的图谱／报告集成 | [图谱服务](rewindai-mirofish-backend/README.md) |

后端把访谈、会话记忆、规划、传记撰写、图谱抽取和模型构建拆交给各自专注的智能体；外部图谱同步为可选组件，在[快速开始](#quick-start)的默认配置中处于关闭状态。

<details>
<summary>从访谈到反思的研究框架</summary>

![RewindAI 基于智能体的图谱框架：个人故事与轨迹转化为可检查的模型，并形成反思循环](images/rewindai_agent_graph_framework_compact.png)

概念研究架构图，非界面截图，也不代表预测准确度已经过实证检验。

</details>

<a id="verification--limitations"></a>

## 验证与局限

检查日期为 **2026-10-20**，[全部三个 CI 任务均已通过](https://github.com/yuzhang-zhong/RewindAI-release/actions/runs/39393270281)，全程未使用真实模型凭据、付费调用或参与者数据。

| 范围 | 已验证内容 | 验证边界 |
| :--- | :--- | :--- |
| 后端 | 导入、数据库初始化、实际 HTTP 健康检查、76 项单元测试（含真实注册／登录）和 227 项模拟集成冒烟测试 | 未测真实模型、嵌入、语音提供方及完整研究端到端流程 |
| Web 工作台 | 生产构建、lint、UI 契约检查、13 个认证用例和 19 个访谈准入／计数用例 | 受测试环境限制未跑浏览器测试，保留两条既有 Hook 警告 |
| 模拟器 | 生产构建、会话／桥接／依据关联检查、四家提供方凭据传输模拟、六次完整 API 游戏运行，以及 CI 桌面／移动端 Chromium 流程 | 未测真实 Scenario Studio 生成及集成研究端到端流程 |
| npm 依赖 | 模拟器：**0** 项安全通告；工作台仅运行时依赖：**0** 项 | 工作台完整工具链：**7** 项安全通告（**5 项高危**），未做 Tailwind 大版本迁移 |
| 后端运行时依赖 | 锁定运行时：pip-audit **0 项已知问题** | 不覆盖可选服务或历史开发依赖 |

已知的构建工具通告如实保留在文档里。零通告只反映检查当日的依赖状态，不等同于安全认证；请勿在未经审查的情况下把本研究原型直接开放为公网多用户服务。

<details>
<summary><strong>运行本地检查</strong></summary>

后端（隔离合成测试数据与回环模拟服务）：

```bash
cd StorySage
python -m pip install -r requirements.test.txt
python -m pytest tests/utils tests/biography tests/session_agenda
python scripts/smoke_rewindai_backend.py
```

单独的题库测试依赖真实嵌入服务，不在上述离线命令内。

Web 工作台：

```bash
cd StorySage_Frontend
npm run build
npm run lint
npm run smoke:rewindai-ui
```

模拟器：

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

桌面与移动端预设卡组浏览器测试已在 GitHub Actions 通过；本地复现可先启动模拟器，再运行 `npm run smoke:standalone-browser`。窄屏移动端下运行报告的横幅与列表仍有重叠问题，已记录在发布说明中。

</details>

<a id="privacy--release-hygiene"></a>

## 隐私与发布清理

- 仓库不含真实密钥、`.env` 文件、数据库、日志或参与者记录，机密配置需在本地或托管平台单独设置。
- 涉及外部模型的功能会将输入内容发送给所选服务商，填写真实个人信息前请先核对隐私政策与费用。
- 登录与注册保持显式交互，已移除失效的演示凭据缓存和静默自动注册回退：登录失败会直接拒绝访问，常规会话令牌逻辑不变（[详情](docs/RELEASE_NOTES.md#authentication-repair)）。
- 原始匿名评审仓库保持原样，本仓库整合了完整公开源码及对应修复和边界说明。

<a id="documentation"></a>

## 文档

| 指南 | 内容 |
| :--- | :--- |
| [组件指南](#system-architecture) | 后端、Web 工作台、模拟器和可选图谱服务的配置 |
| [发布说明](docs/RELEASE_NOTES.md) | 启动与认证修复、凭据传输、依赖检查及验证边界 |
| [部署说明](deploy/README.md) | 占位托管模板，上线前需填写真实域名、密钥与存储配置 |
| [署名与权利](NOTICE.md) | 源码来源、上游致谢以及未授予仓库级许可的说明 |

## 常见问题 · FAQ

<details>
<summary>没有大模型 API Key 可以本地体验吗？它与 MBTI 测试或黑盒 AI 伴侣有何不同？</summary>

可以。`Rewind-reigns` 只需 Node.js 22+ 即可免 API Key 本地运行（`npm ci && npm run dev`），直接体验类《王权》（Reigns）校园社交决策卡牌复盘。与黑盒 **Replika / Character.AI** 伴侣或静态 **MBTI** 性格标签不同，这个 ACM UIST 2026 人机交互研究原型把人生访谈生成的个人传记、关系图谱与数字分身当成用户随时能审阅、改写和推翻的「工作假设」，不做临床心理诊断。

</details>

<a id="acknowledgments--provenance"></a>

## 致谢与来源

RewindAI 基于 [StorySage](https://github.com/ShayanTalaei/StorySage) 和 [StorySage Frontend](https://github.com/Hello-Imagine/StorySage_Frontend) 构建，感谢原作者和贡献者打下的访谈、传记与界面基础。

本发布版整理自[公开匿名评审快照](https://github.com/yuzhang-zhong/rewindai-anonymous-release/tree/63d1e7ef43e1aae3783050c884d04bcf6f5fc2a3)。架构插图均为原有项目素材，未虚构新的研究结论或性能数据。原快照未附带仓库级许可证，本仓库沿用这一状态，不擅自设定统一许可或扩大第三方授权，详见 [NOTICE](NOTICE.md)。

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他人机交互、AI 智能体与系统研究项目：

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)（EMNLP 2026）：GUI/网页智能体同任务执行轨迹分叉对比可视化工具。
- [RobotLearnLab](https://github.com/yuzhang-zhong/RobotLearnLab)：CMU CTAT + LLM 双足人形机器人跌倒诊断与起立恢复智能导学系统。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：18 章 274 条 A/B/C 循证分级的人际关系与沟通指南及在线检索应用。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带 HMAC 人工审批门控与防日志注入的 AI SRE 运维排障控制台。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
