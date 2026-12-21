# FinTrace · 金融研究 Agent

FinTrace 用于 A 股财报分析和投资逻辑复核。输入股票代码和研究问题，系统会查询财报、行情与公告，计算财务指标，并把研究结论、引用证据和计算依据保存在同一份档案中。新财报发布后，可以回看哪些判断需要更新。

例如，某公司年收入从 100 亿元增至 120 亿元。根据两期财报可以算出收入同比增长 20%，但这足以说明销量回升吗？要回答这个问题，还需要核对产品销量、售价和合并范围。如果缺少可比的销量数据，研究报告会指出证据缺口，说明暂时无法确认增长是否由销量回升带动。

> 以上数字为虚构示例。FinTrace 仅用于研究与模拟，不提供投资建议，也不执行交易。

## 快速开始

两种方式都在项目根目录（含 `docker-compose.yml` 的目录）执行。想先体验研究台，选 **Docker 部署**。需要修改 Python 或前端代码，选 **本地开发**。

### 配置环境变量

如果已有 `.env`，请沿用现有配置。首次使用时，复制示例文件。macOS 和 Linux 使用以下命令。

```bash
cp .env.example .env
```

Windows PowerShell 使用以下命令。

```powershell
Copy-Item .env.example .env
```

首次初始化空数据库时，MongoDB 会自动导入演示档案和证据。浏览这些内容无需 API Key。要发起新研究，请在 `.env` 中填写 `DEEPSEEK_API_KEY`，然后启动服务。

### 方式一 · Docker 部署

安装并启动 Docker Desktop，或在 Linux 上安装 Docker Engine 和 Compose v2。以下命令会构建前端并启动应用和 MongoDB。

```bash
docker compose up -d --build
```

打开 [FinTrace 研究台首页](http://localhost:8000)，点击「研究台」查看已有档案。若启动后才填写 API Key，再执行一次 `docker compose up -d app` 使配置生效。

查看启动日志用 `docker compose logs -f app`。停止服务用 `docker compose down`，已保存的研究档案会保留。

### 方式二 · 本地开发

准备 Python 3.12+、uv、Node.js 18+ 和 npm。此方式用 Docker Compose 启动 MongoDB，Python 服务和前端构建工具在本地运行。如果刚体验过方式一，先执行 `docker compose stop app` 释放 8000 端口。

```bash
docker compose up -d mongo
uv sync
npm --prefix web ci
npm --prefix web run build
uv run advisor serve
```

打开 [http://127.0.0.1:8000](http://127.0.0.1:8000)。修改前端时，保持 Python 服务运行，在另一个终端执行 `npm --prefix web run dev`，访问 [http://localhost:5173](http://localhost:5173) 即可预览改动。Vite 会将 `/api` 请求转发到 8000 端口。

## 发起一次研究

进入「研究台」，在「问顾问」中输入问题。研究完成后，打开档案，点击结论引用的证据，在「溯源」面板核对来源和数据。也可以在终端提交同一个问题。

**Docker 部署**

```bash
docker compose exec app advisor research "复核贵州茅台（600519）最新一期半年报，经营现金流能否支持净利润增长？"
```

**本地开发**

```bash
uv run advisor research "复核贵州茅台（600519）最新一期半年报，经营现金流能否支持净利润增长？"
```

命令行生成的研究底稿保存在 `reports/`。默认由系统选择研究流程。可在命令末尾添加 `--route deep` 指定多专家深研，或用 `--as-of 2025-08-31` 限定研究时点。

## 研究流程

| 流程 | 示例问题 | 处理方式 |
| --- | --- | --- |
| 快查 `quick` | 上半年营业收入是多少？ | 查找指定报告期的数据，核对数值和出处。 |
| 标准研究 `standard` | 收入增长的同时，经营现金流是否改善？ | 单个 Agent 对比财报指标，检索相关披露，逐条核验结论。 |
| 多专家深研 `deep` | 有人认为销量回升，有人认为只是提价，哪种解释更可信？ | 多位专家独立取证，反证官提出质疑，主席根据证据汇总结论和分歧。 |

### 任务规划与模型调度

LangGraph 管理任务状态、分支和检查点。系统先识别研究意图，再结合问题复杂度、潜在影响和证据分歧选择流程。路由器用温度缩放校准分类概率，置信度不足时升级到更完整的研究流程。标准研究也可以复用已有证据，转入多专家深研。

意图识别和路由可使用本地 Kev 小模型。当前 Kev 服务依赖 Apple Silicon 和 MLX，Docker 镜像未包含该服务。若已在本机的 8009 端口启动 Kev，可在 `.env` 中将 `DECISION_BASE_URL` 设为 `http://127.0.0.1:8009`，Docker 部署时改用 `http://host.docker.internal:8009`。留空时由大模型完成判别。

### 工具调用与证据核验

Python 工具负责批量取数、按披露日期过滤数据，并用 `Decimal` 计算可比指标。模型主要读取结构化结果和证据引用，减少重复调用和长文本输入。Pydantic 定义工具参数、证据卡和研究结论的数据结构。Harness 统一检查权限、调用预算和超时，FastMCP 向外部 Agent 提供只读工具。

| 证据等级 | 来源 | 用途 |
| --- | --- | --- |
| A | 结构化财报、行情、巨潮公告及系统计算结果 | 支撑定量结论，核对原始数值和计算过程 |
| B | 已保存快照的权威网页 | 核实事件及背景 |
| C | 其他搜索结果 | 提供补查线索 |

核验器逐条检查引用是否存在、披露时间是否符合研究时点、证据等级是否足够，以及数字能否根据引用复算。快查和标准研究最多补查一轮。仍缺少依据时，报告只保留能核实的部分，并列出待查问题。

### 多专家协作与上下文管理

深研采用 Supervisor–Worker 模式。规划器按问题选择专家并分配子任务，各专家并行取证，首轮只查看自己的任务和材料。通过核验的主张及引用随后进入共享区，供反证官（Critic）检查替代解释和口径差异。被质询的专家有一次回应机会，主席根据证据判断质疑是否成立，无法裁决的分歧会保留在报告中。

LangGraph 通过检查点保存任务进度。例如，问题涉及个人敏感信息时，流程会暂停，待用户确认后从中断处继续。

### 跨会话记忆与增量复核

MongoDB 按版本保存研究档案，并记录每条结论依赖的证据、报告期或行情时点。在「订阅与复核」中订阅已有档案后，系统会扫描新财报、公告和价格变化，标出可能受影响的旧结论。

选择「用新数据重新研究」后，系统生成新版本，并逐条对照原结论。你可以查看哪些判断发生了变化、哪些仍有依据，也可以随时回看旧版档案。


## 代码导航

| 目录 | 主要内容 |
| --- | --- |
| [config/](config/) | 模型角色、权限、预算和检索站点配置 |
| [graph/](src/advisor/graph/) · [routing/](src/advisor/routing/) · [experts/](src/advisor/experts/) | LangGraph 工作流、路由和专家协作 |
| [skills/](src/advisor/skills/) · [harness/](src/advisor/harness/) | 数据查询、财务计算和工具调用控制 |
| [contracts/](src/advisor/contracts/) · [evidence/](src/advisor/evidence/) | 数据结构、证据分级与主张核验 |
| [storage/](src/advisor/storage/) · [memory/](src/advisor/memory/) · [watch/](src/advisor/watch/) | 档案存储、版本比较与订阅复核 |
| [api/](src/advisor/api/) · [web/src/](web/src/) | FastAPI 接口与 React 研究台 |
| [evals/](evals/) · [tests/](tests/) | 评测用例、标注数据和自动化测试 |

## 数据限制

- 东方财富的结构化财报可能包含追溯调整。历史研究时点可以限制工具取数范围，但无法消除模型预训练中包含的后续信息。
- 公告检索目前只获取标题，尚未解析公告 PDF 正文。涉及具体条款时，需要查阅原文。
- 订阅扫描通过关键词匹配部分复核条件，提醒只表示该条件可能触发，仍需核实。
