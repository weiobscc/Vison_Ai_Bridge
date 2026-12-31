# Vision AI Bridge 当前技术规划与产品需求

**版本：** v0.1  
**文档状态：** 规划稿，尚未进入编码实现  
**整理日期：** 2026-12-31  
**整理依据：** ChatGPT 对话（`6b35a8bf-d9d8-83e8-9089-50440bdbc7da` 及接续对话 `6b35cbc6-88f8-83e8-b54f-03a3fa52166e`）

**标记说明：**

- **【已确认】**：对话中用户明确选择或已达成一致的产品决策。
- **【设计】**：对话中已形成方案，需在实现前评审确认。
- **【待验证】**：技术假设、外部依赖或需要真实样本/环境验证的内容。
- **【待补】**：原对话因上下文窗口上限被截断，或尚未定义的内容。

> **重要说明**：原对话最后一条回复在给出初始迁移 SQL 时被上下文窗口上限截断（停在 `rollback_events` 的外键定义处），因此本文件只记录对话中已出现的设计，不把未完成部分写成已确定方案；需要补齐的内容单独标注为【待补】。

---

## 1. 产品定义与已确认决策

### 1.1 一句话定位

**Vision AI Bridge**（早期也称 Vision AI Maintenance Bridge）是面向中小型机器视觉软件平台的 **AI 快速异常诊断与受控参数恢复中间件**。

它不替换原有视觉检测软件，不重构其核心算法、界面或数据库，只通过标准接口为原视觉软件增加异常分析、参数调整建议、受控调参和恢复验证能力。

### 1.2 已确认的产品形态【已确认】

| 维度 | 最终选择 | 含义 |
|---|---|---|
| 视觉平台 | A：中小厂商自研的 Windows 视觉检测软件 | 第一版只针对这一平台类型 |
| 接入方式 | Windows 软件界面 + MCP + API | 优先 API/SDK，其次文件/数据库/日志，必要时 Windows UI Automation / DSH Computer Use |
| 自动化程度 | AI 自动分析、给出参数建议；人工批准后应用 | 首版不做无人审批的生产参数自动写入 |
| 模型接入 | 客户自有 DeepSeek API，兼容其他模型 API | 不把客户绑定到单一模型供应商；API Key 由客户提供并本地保存 |
| 账户与记录 | 客户自己的账户，对话、分析、审批、执行可查询 | 账户、会话与业务审计以 Bridge 为主系统 |
| DeepSeek Harness 形态 | **Integrated** | 基于 DSH 集成开发，采用「DSH 集成运行 + Bridge 独立业务核心 + 独立桌面 UI」 |
| 部署方式 | **Local** | 全部核心服务部署在客户 Windows 电脑或工厂本地网络 |
| 客户操作界面 | **Separate** | 客户只使用独立的 Vision AI Bridge Windows 软件，不直接操作 DSH 原始界面 |

> 「Integrated」的工程定义：不把所有业务代码塞进 DSH。DSH 负责 Agent 会话、模型工具调用和桌面能力；Bridge 负责客户账户、视觉数据、参数规则、审批、执行和审计。两者通过稳定的内部 API 和 MCP 协作。

### 1.3 目标客户与核心价值

**首批客户**：中小型机器视觉软件厂商。他们已有自己的视觉检测软件、客户和现场项目，但未必有能力独立开发完整的 AI 异常诊断与参数优化系统。产品通过 B2B2B / OEM / 白标方式嵌入其软件。

**第二类客户**：拥有多套视觉检测系统的电池工厂。适合作为单站点方案直接落地，但不是首版获客的优先入口。

**现场问题与产品对应关系：**

| 现场问题 | 传统处理 | Vision AI Bridge |
|---|---|---|
| 产品表面反光变化 | 工程师重新调光 | 分析图像质量并给出调整建议 |
| 曝光不合适 | 人工试参数 | 生成受约束的曝光调整方案 |
| 检测阈值不合适 | 工程师反复修改 | 分析误检、漏检和样本表现 |
| 产品位置偏移 | 人工排查定位 | 检查定位结果及关联参数 |
| 产品型号切换后不稳定 | 重新调试 | 加载已验证的产品配方参数 |
| 检测误判持续增加 | 人工查历史记录 | 汇总异常趋势与历史案例 |

**必须区分的问题类型：**

- 参数漂移或检测配置问题：适合 AI 辅助分析与受控优化。
- 相机故障、镜头污染、机械偏移、光源损坏、产品本身异常：不能用调参掩盖，必须识别并升级人工处理。
- **不能为了提高通过率而放宽检测标准。**

### 1.4 首版（MVP）范围

**一个工站、一个视觉检测系统、一个 AI Agent。【已确认】**

首版仅支持以下两类异常【设计/已确认边界】：

1. 误检率突然升高。
2. 图像亮度 / 曝光分布发生漂移。

> 早期 90 天市场计划曾提出「三种异常类型」；后续技术方案明确首版只做上述两类，**不自动处理漏检**。漏检直接关系质量安全，验证门槛更高，第三类异常需另行评估。

**核心工作流：**

1. 视觉检测系统发现误检、漏检或检测异常。
2. AI Agent 获取检测结果、图像、报警和当前参数。
3. 分析原因（光照、曝光、阈值、位置偏移或图像质量变化）。
4. 结合产品型号、检测规则、历史案例和参数范围生成调整方案。
5. 规则引擎检查参数范围与单次变化幅度。
6. 在 Golden Sample 数据集上离线验证。
7. 人工审批。
8. 在授权和受控范围内执行参数调整。
9. 执行后读回参数并独立验证；通过则恢复生产，否则回滚或通知工程师。

**首版候选参数：**

| 参数 | AI 可做什么 | 首版执行边界 |
|---|---|---|
| 曝光时间 | 分析图像亮度并建议调整 | 受限、审批后测试 |
| 增益 | 分析亮度和噪声变化 | 受限、审批后测试 |
| 检测阈值 | 分析误检与漏检趋势 | 先只建议 |
| ROI 位置 | 分析定位偏移 | 先只建议 |
| 光源亮度 | 分析图像均匀性 | 先只建议 |
| 产品检测配方 | 选择已验证配方 | 可做授权加载 |

**首版异常边界：** 首版先只处理误检率升高与亮度/曝光漂移；不建议自动恢复漏检。验证不通过必须回滚并升级人工处理。

### 1.5 非目标（首版不做）

- 不做新的视觉检测算法，不取代原有视觉检测软件。
- 不做产线级多 Agent 自主运维；首版是一个 Agent + 确定性状态机。
- 不直接接管原有生产控制系统；参数写入必须经过 Bridge 执行网关。
- 不自动修改质量验收标准、检测规则或参数上下限。
- 首版不做全云端 SaaS，不默认把客户图像、产品缺陷信息、工艺参数上传到厂商云端。
- 首版不开放 UI Automation 对真实生产参数的直接写入；先在模拟器或测试环境完成读回与独立验证。
- 不把 DeepSeek Harness 的对话日志当作工业参数变更的唯一审计凭证。

### 1.6 客户角色与权限模型【设计】

| 角色 | 权限 |
|---|---|
| Tenant Admin | 配置模型、用户、Connector、权限 |
| Process Engineer | 查看异常、生成和审批参数建议 |
| Operator | 查看状态、提交异常、查看结果 |
| Auditor | 只读查看对话、审批、执行记录 |
| Service Engineer | 维护 Connector，不能默认审批生产变更 |

- 所有业务数据必须带 `tenant_id`；如果有多个工厂增加 `site_id`；多台视觉检测设备增加 `station_id`。
- 每次读取和修改的租户身份必须来自认证上下文，不能信任客户端传入的 `tenant_id`。
- 即使首版只有一个工厂，也保留租户结构。

### 1.7 产品与安全底线

1. **AI 负责分析和提出方案，确定性执行层负责校验和执行，人工负责授权。**
2. 不让大模型直接控制鼠标、修改生产参数或绕过质量规则。
3. AI 调整检测参数，不等于 AI 可以改变质量验收标准。
4. 所有参数变更保留旧值、新值、单位、理由、审批和执行结果。
5. 验证不通过自动回滚；无法判断时明确说明证据不足，不得编造数据。

---

## 2. 总体架构

### 2.1 架构总览

```text
┌──────────────────────────────────────────────────────────────┐
│ Vision AI Bridge Desktop（Tauri + React）                    │
│ 独立 Windows 应用 · 客户唯一操作入口                          │
│ AI 对话 · 异常看板 · 参数建议 · 审批 · 审计记录               │
└──────────────────────────┬───────────────────────────────────┘
                           │ 本机 HTTPS / IPC
┌──────────────────────────▼───────────────────────────────────┐
│ Vision AI Bridge Core（Python + FastAPI）                     │
│ 业务 Agent · MCP Server · 规则引擎 · 审批 · 执行网关          │
│ Connector · 验证服务 · 审计与数据库访问                       │
└───────┬──────────────────────────┬───────────────────────────┘
        │                          │
        │ 本地 API / MCP            │ 受控工具调用（MCP Client）
┌───────▼──────────────────┐   ┌───▼───────────────────────────┐
│ 本地数据                   │   │ DeepSeek Harness Runtime      │
│ PostgreSQL · 图像与证据目录 │   │ 固定版本 · 模型调用 · 工具编排  │
│ 审计记录 · 凭证引用         │   │ MCP Client · Computer Use 按需 │
└───────────────────────────┘   └───────────────────────────────┘
        │
        │ Connector（API/SDK → 文件/数据库/日志 → UI Automation）
┌───────▼──────────────────────────────────────────────────────┐
│ 客户原有 Windows 视觉检测软件                                 │
│ 不重构、不替换、不直接接管原有生产控制系统                     │
└──────────────────────────────────────────────────────────────┘

外部模型：客户自有 DeepSeek API 或其他 OpenAI 兼容 API（客户 Key）
```

### 2.2 关键架构原则

1. **DSH 是 Agent 运行引擎，不是客户业务主系统。** 客户只看到独立的 Vision AI Bridge Desktop；Bridge PostgreSQL 保存业务会话索引、审批、执行和质量验证事实，两者通过 `dsh_session_id` 关联。
2. **REST API 与 MCP 共用同一 Service 层。** 不允许 REST 做了权限校验而 MCP 绕过校验；两者只做协议适配，不重复实现业务逻辑。
3. **UI Automation 是最后的兼容手段。** 优先使用视觉软件厂商的 API/SDK 或本地数据库/文件接口。界面自动化容易受窗口变化、弹窗、分辨率、焦点和软件版本影响，不适合作为高可靠性的唯一控制接口。
4. **AI 不直接执行生产写入。** DSH Computer Use 可以用于打开软件、定位页面、读取状态，生产参数变更必须通过 Bridge 的 Execution Gateway。
5. **默认本地优先。** 图像、产品缺陷信息、工艺参数默认不离开工厂；只有客户明确配置允许时才调用外部模型 API。
6. **结构化保存关键业务。** 参数变更、审批、执行和验证不能塞进单个 JSON 字段；必须可查询、可审计、可追责。
7. **第一条纵向闭环优先。** 先完成模拟器上的「读取 → 诊断 → 建议 → 验证 → 审批 → 执行 → 验证 → 审计」，不并行铺开所有模块。

### 2.3 进程划分与首版简化

| 进程 | 技术建议 | 职责 |
|---|---|---|
| `vision-bridge-ui` | Tauri + React | 操作界面、对话、审批、审计页面 |
| `vision-bridge-api` | Python + FastAPI | 业务 API、用户认证、任务管理 |
| `vision-bridge-agent` | Python | Agent 状态机、模型路由、工具编排 |
| `vision-bridge-mcp` | Python MCP SDK | 向 DSH 提供受限工业工具 |
| `vision-bridge-connector` | Python；必要时 C# | Windows 软件接口、文件读取、界面自动化 |
| `vision-bridge-worker` | Python | 图像分析、Golden Sample 验证、后台任务 |
| PostgreSQL | 本地实例 | 用户、会话、审批、参数和审计 |

**首版可以简化成 4 个进程：** UI、API/Agent、MCP Server、Connector/Worker。图片放在本地独立文件目录，数据库只存路径、哈希和元数据。

### 2.4 DeepSeek Harness 集成方案【设计/待验证】

**集成原则：**

- 固定一个经过验证的 DSH 版本，封装为 Runtime；DSH 目前处于 Developer Preview，存在兼容性变化。
- 先做 out-of-tree 插件，不直接修改 DSH 的 `core/agent`、`core/tools`、`core/session`；只有某项功能没有可用扩展点时，才考虑 Fork。
- DSH Session 事件日志可用于恢复和查看 Agent 会话，但 Bridge 数据库仍是业务审计的主凭证。

**建议的 DSH 插件包：**

| 插件 | 职责 |
|---|---|
| `dsh-plugin-vision-bridge` | 注册 Bridge 工具和 Agent 指令 |
| `dsh-plugin-vision-session` | 将 DSH Session ID 与 Bridge Conversation ID 关联 |
| `dsh-plugin-vision-policy` | 对工具调用增加 Bridge 权限检查 |
| `dsh-plugin-vision-ui` | 可选，向 DSH 增加内部状态页，不作为客户主 UI |

> 【待验证】DSH 插件的确切 API、配置字段、启动方式、Session 事件格式，必须在选定的 DSH 版本上核对后再实现；本规划不把对话中引用的外部文档细节当作已验证事实。

### 2.5 技术栈【设计】

| 模块 | 建议技术 | 原因 |
|---|---|---|
| 桌面界面 | Tauri + React | Windows 桌面应用、资源占用较低 |
| 业务 API | Python + FastAPI | Python 生态和工业数据处理方便 |
| Agent | Python + 自研可持久化状态机（LangGraph 可选） | 首版流程固定，状态机更易追踪和调试 |
| MCP | Python MCP SDK | Bridge 工具标准化 |
| DSH | 官方 DeepSeek Harness，固定版本 | 复用桌面操作、Agent 会话和工具运行能力 |
| 数据库 | PostgreSQL | 事务、审计和租户隔离 |
| ORM / 迁移 | SQLAlchemy + Alembic | 数据模型管理与版本升级 |
| 图像处理 | OpenCV | 图像统计与预处理 |
| Windows 自动化 | UI Automation / pywinauto | 遗留软件兼容接口 |
| 文件存储 | 本地文件系统 | 首版不依赖云存储 |
| 日志 | structlog | 结构化日志 |
| 测试 | pytest | 自动化测试 |
| 凭证 | Windows Credential Manager / DPAPI | 本地保存客户 API Key，不把明文 Key 放数据库 |
| 安装 | Windows Installer / MSIX | 客户本地部署 |

### 2.6 代码仓库结构（Monorepo）

```text
vision-ai-bridge/
│
├── apps/
│   └── desktop/                    # Tauri + React
│       ├── src/
│       │   ├── pages/
│       │   ├── components/
│       │   ├── api/
│       │   └── stores/
│       └── src-tauri/
│
├── backend/
│   ├── pyproject.toml
│   ├── alembic.ini
│   ├── alembic/
│   │   └── versions/
│   └── src/vision_bridge/
│       ├── main.py
│       ├── config.py
│       ├── db.py
│       ├── security/
│       │   ├── auth.py
│       │   └── credentials.py
│       ├── models/
│       ├── schemas/
│       ├── api/v1/
│       │   ├── auth.py
│       │   ├── conversations.py
│       │   ├── stations.py
│       │   ├── incidents.py
│       │   ├── proposals.py
│       │   └── audit.py
│       ├── services/
│       │   ├── agent_service.py
│       │   ├── diagnosis_service.py
│       │   ├── optimizer.py
│       │   ├── approval_service.py
│       │   ├── execution_service.py
│       │   └── verification_service.py
│       ├── connectors/
│       │   ├── base.py
│       │   ├── simulator.py
│       │   └── windows_uia.py
│       └── mcp/
│           └── server.py
│
├── dsh/
│   └── dsh-plugin-vision-bridge/
│       ├── package.json
│       ├── index.ts
│       ├── tools.ts
│       └── policy.ts
│
├── simulator/
│   ├── fake_vision_app.py
│   ├── fault_injector.py
│   └── sample_data/
│
├── deployment/
│   ├── windows/
│   ├── scripts/
│   └── config/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── security/
│   └── safety/
│
└── docs/
    ├── architecture.md
    ├── database.md
    ├── api.md
    ├── mcp.md
    └── safety-case.md
```

**边界规则：**

- `desktop` 只调用 Bridge API，不直接连接数据库。
- `backend` 管理业务逻辑和账户权限。
- `mcp` 只提供受控工具入口，复用 `services` 中的业务函数。
- `connectors` 负责不同视觉软件适配。
- `dsh-plugin` 将 Bridge 能力接入 DSH，不重新实现工业业务。
- `simulator` 让你在没有工厂设备时开发和演示。

---

## 3. Agent、模型接入与对话记录

### 3.1 单 Agent + 确定性状态机

首版不建议多 Agent 协作；采用一个 Agent，加上可持久化、可审计的确定性工作流：

```text
用户提出异常问题
  → 获取工站状态
  → 读取报警、参数、检测结果与图像证据
  → 异常诊断
  → 诊断是否足够可靠？
       ├─ 否：请求更多证据或人工检查
       └─ 是：生成候选参数
  → 规则引擎检查参数范围与变化幅度
  → Golden Sample 离线验证
  → 质量指标全部通过？
       ├─ 否：拒绝建议或要求工程师介入
       └─ 是：生成审批申请
  → 人工审批
       ├─ 拒绝：记录拒绝原因
       └─ 批准：执行前重新读取参数
  → 版本与条件一致？
       ├─ 否：取消执行并重新分析
       └─ 是：应用参数
  → 独立验证
       ├─ 不通过：回滚并告警
       └─ 通过：记录完成并恢复生产
```

### 3.2 Agent 系统指令原则【设计】

Agent 是「视觉检测异常诊断助手」，允许：读取指定工站状态、分析图像/报警/检测结果、识别误检率升高与亮度漂移、提出受参数范围约束的候选值、使用 Golden Sample 离线验证、向授权工程师提交审批申请。

禁止：

1. 自行批准参数修改。
2. 绕过 Bridge 执行网关。
3. 直接调用 Windows 鼠标键盘修改生产参数。
4. 放宽检测标准以提高产品通过率。
5. 将真实产品缺陷解释成参数问题。
6. 未经授权读取其他租户的数据。

每次参数建议必须提供：当前参数及版本、建议参数及单位、诊断依据、可能副作用、误检率和漏检率验证结果、需要人工检查的项目。证据不足时必须明确表示无法判断，不得编造数据。

### 3.3 ModelProvider 与客户自有 API

不要把 DeepSeek 写死在 Agent 代码里，建立统一适配接口：

```python
class ModelProvider:
    async def chat(self, messages, tools=None):
        raise NotImplementedError

    async def chat_with_vision(self, messages, images=None):
        raise NotImplementedError

    async def health_check(self):
        raise NotImplementedError
```

模型配置示例：

```json
{
  "provider": "deepseek",
  "base_url": "https://api.deepseek.com",
  "model": "deepseek-chat",
  "api_key_ref": "credential_123",
  "timeout_seconds": 90,
  "enabled": true
}
```

- `api_key_ref` 是凭证库引用，**不能把明文 API Key 存进数据库配置表、对话或日志**。
- 第一版支持 DeepSeek API、OpenAI 兼容 API、客户自建兼容接口；接入前需确认协议兼容性。
- 模型能力存在差异（是否支持图像、工具调用、JSON 输出）；适配层需要检测能力，不能假定所有「兼容 API」功能一致。
- 客户可配置：是否允许图像发送到外部模型、是否允许检测数据发送到指定 API、是否使用本地模型、超时、调用预算、API Key 更新/撤销、失败时是否允许降级。

### 3.4 对话与操作记录

建议提供「AI 工作记录」页面，记录一次完整业务流程，而不只是聊天文本：

```text
Conversation
  ├── User Message
  ├── Assistant Message
  ├── Tool Call / Tool Result
  ├── Assistant Diagnosis
  ├── Parameter Proposal
  ├── Approval Request / Approval Event
  ├── Execution Event
  └── Verification Event
```

每个事件至少带：`tenant_id`、`user_id`、`conversation_id`、`station_id`、`request_id`、`timestamp`、`event_type`。

记录范围包括：客户/工厂/工站/软件版本、用户身份与角色、对话及附件引用、模型供应商与版本、模型请求 ID、每次工具调用参数/结果/状态、诊断依据、参数旧值/新值/单位/范围、审批人与意见、执行前后状态、Golden Sample 验证结果、回滚结果、失败原因。

> 模型的原始思维链（Chain-of-Thought）不应作为产品审计对象。保存用户输入、模型可见的最终答复、工具调用、结构化诊断依据和执行证据即可。

第一版数据全部放在客户 Windows 本地数据库。若未来提供云端 SaaS，再支持云端租户数据库和同步；首版不默认上传客户图像。

---

## 4. FastAPI 接口设计

### 4.1 基本约定

- 基础地址（本地）：`http://127.0.0.1:8765/api/v1`
- 统一响应格式：

```json
{
  "success": true,
  "request_id": "req_123",
  "data": {},
  "error": null
}
```

- 所有执行类 API 必须要求幂等键（如 `Idempotency-Key`），防止网络重试导致重复执行。
- 所有 API 从认证上下文获取租户和用户，不接受客户端任意传入的 `tenant_id` 作为权限依据。
- 创建建议不等于授权执行；审批和独立验证之前，执行接口必须拒绝。

### 4.2 接口清单

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/health` | Bridge 健康状态 |
| GET | `/stations` | 获取工站列表 |
| GET | `/stations/{id}/status` | 读取工站状态 |
| GET | `/stations/{id}/results` | 查询检测结果 |
| GET | `/stations/{id}/alarms` | 查询报警 |
| GET | `/stations/{id}/parameters` | 读取当前参数 |
| POST | `/incidents` | 创建异常事件 |
| GET | `/incidents/{id}` | 查询异常详情 |
| POST | `/incidents/{id}/diagnose` | 启动异常分析 |
| POST | `/proposals` | 创建参数建议 |
| GET | `/proposals/{id}` | 查询参数建议 |
| POST | `/proposals/{id}/validate` | 使用 Golden Sample 离线验证 |
| POST | `/proposals/{id}/approve` | 人工审批通过 |
| POST | `/proposals/{id}/reject` | 拒绝建议 |
| POST | `/proposals/{id}/execute` | 执行审批通过的建议 |
| POST | `/executions/{id}/verify` | 执行后验证 |
| POST | `/executions/{id}/rollback` | 回滚 |
| GET | `/conversations` | 查询对话 |
| GET | `/audit-events` | 查询操作审计 |

> 上述为对话中给出的第一版接口划分；认证方式、分页参数、错误码、状态枚举和具体请求/响应模型属于实现阶段待细化内容【待补】。

### 4.3 参数建议请求示例

```http
POST /api/v1/proposals
Authorization: Bearer <token>
Idempotency-Key: 5a9d...
Content-Type: application/json
```

```json
{
  "station_id": "station_001",
  "incident_id": "incident_001",
  "base_parameter_version": 12,
  "changes": [
    {
      "parameter": "exposure_time",
      "old_value": 1000,
      "new_value": 1020,
      "unit": "us"
    }
  ],
  "reason": "检测到图像亮度分布漂移",
  "evidence_ids": ["evidence_001"]
}
```

响应示例：

```json
{
  "success": true,
  "data": {
    "proposal_id": "proposal_001",
    "validation_status": "pending",
    "approval_status": "pending",
    "execution_allowed": false
  }
}
```

### 4.4 执行类接口的硬约束

- 审批必须绑定具体参数值与建议版本（`proposal_hash`），不能批准一次后让 Agent 偷偷改变候选值。
- 执行前必须重新读取当前参数，并比对 `base_parameter_version`；不一致则拒绝执行并要求重新分析。
- `confirmation_token` 必须是 Bridge 生成的一次性短期令牌，不能由模型自行编造；服务端要核对令牌与建议版本、审批记录、目标工站的绑定关系。
- 执行、回滚、审批等接口的权限检查放在 Service 层，REST 和 MCP 都必须走同一层。

---

## 5. Connector 设计

Connector 把不同厂商的 Windows 视觉软件包装成统一接口。AI 不直接认识某家视觉软件的控件、数据库字段或参数名称，只认识统一数据结构。

### 5.1 统一接口

```python
from abc import ABC, abstractmethod


class VisionConnector(ABC):
    @abstractmethod
    async def get_status(self):
        """读取软件和检测工站状态"""

    @abstractmethod
    async def get_recent_results(self, limit: int = 100):
        """读取最近检测结果"""

    @abstractmethod
    async def get_current_parameters(self):
        """读取当前检测参数"""

    @abstractmethod
    async def get_alarm_events(self, limit: int = 50):
        """读取报警和异常事件"""

    @abstractmethod
    async def get_image(self, image_id: str):
        """读取指定图像"""

    @abstractmethod
    async def validate_parameters(self, values: dict):
        """检查参数是否在允许范围内"""

    @abstractmethod
    async def apply_parameters(self, values: dict, request_id: str):
        """应用已审批参数"""

    @abstractmethod
    async def restore_parameters(self, snapshot_id: str):
        """恢复参数快照"""
```

每家视觉软件厂商只需实现一套适配器，不改变 Bridge 的 Agent 和业务逻辑。

### 5.2 适配优先级

| 优先级 | 方式 | 说明 |
|---|---|---|
| 1 | 原生 API / SDK | 最稳定；通过厂商接口读取参数和结果，使用明确的参数接口应用变更 |
| 2 | 本地文件 / 数据库 / 日志 | 适合没有开放 API 的软件；读取后经脱敏和映射统一数据格式 |
| 3 | Windows UI Automation / DSH Computer Use | 兼容遗留软件；读取控件、窗口状态和参数显示；仅在 UI 状态识别可靠、权限明确且经过验证时才考虑执行 |

### 5.3 Windows UI Automation 状态机与限制

```text
DISCONNECTED
  → WINDOW_FOUND
  → SOFTWARE_READY
  → READ_ONLY
  → PROPOSAL_APPROVED
  → EXECUTION_ARMED
  → PARAMETER_APPLIED
  → READBACK_CONFIRMED
  → VERIFICATION_REQUIRED
  → COMPLETED / ROLLBACK_REQUIRED
```

- 每个 UI 操作必须验证前置条件：窗口标题、软件版本、当前页面、工站 ID、参数名称、当前值。
- 不能仅凭「鼠标点击成功」认定参数已修改；必须读回确认。
- **第一版建议把 UI Automation 的参数写入关闭**，先验证不同软件的窗口识别与只读采集能力。生产写入优先厂商 SDK/API；若只有 UI 可写，只允许在测试环境完成读回和独立验证后再评估。
- Windows 桌面需要保持解锁；部分高权限窗口和 UAC 场景无法操作（DSH Computer Use 的已知限制）。

### 5.4 模拟视觉软件

- 建立模拟视觉软件，生成图像、报警和检测结果。
- 支持误检率升高与亮度/曝光漂移两类异常模拟。
- 提供 JSON/CSV 文件读取与参数快照，保证没有工厂设备时也能开发和演示。

---

## 6. MCP Server 与工具

### 6.1 服务位置与连接

Bridge 提供名为 `vision_bridge` 的 MCP Server，DSH 作为 MCP Client 连接，Agent 调用 Bridge 的工业工具。

**本地开发（stdio）：**

```yaml
- id: vision-bridge-mcp
  name: "@deepseek-ai/dsh-mcp-client"
  config:
    serverName: vision_bridge
    transport: stdio
    command: uv
    args:
      - run
      - python
      - -m
      - vision_bridge.mcp_server
```

**独立服务（Streamable HTTP）：**

```yaml
- id: vision-bridge-mcp
  name: "@deepseek-ai/dsh-mcp-client"
  config:
    serverName: vision_bridge
    transport: streamable-http
    url: "http://127.0.0.1:8765/mcp"
```

> 【待验证】配置字段和启动方式应按实际锁定的 DSH 版本核对；对话中引用的官方文档不能替代版本化验证。

### 6.2 工具清单

第一版不向 Agent 暴露几十个工具，先提供约 14 个：

| 工具名称 | 功能 | 允许自动调用 |
|---|---|---|
| `get_station_status` | 查询工站状态 | 是 |
| `get_recent_inspections` | 查询最近检测结果 | 是 |
| `get_alarm_history` | 查询报警 | 是 |
| `get_current_parameters` | 读取当前参数 | 是 |
| `get_inspection_image` | 读取检测图像 | 是 |
| `create_incident` | 创建异常事件 | 是 |
| `analyze_incident` | 分析异常 | 是 |
| `generate_parameter_proposal` | 生成参数建议 | 是 |
| `validate_parameter_proposal` | 离线验证候选参数 | 是 |
| `request_approval` | 发起人工审批 | 是 |
| `apply_approved_parameters` | 应用批准的参数 | **否，必须校验审批** |
| `verify_execution` | 检查执行结果 | 是 |
| `rollback_parameters` | 恢复参数快照 | **否，必须校验权限和条件** |
| `get_audit_history` | 查询审计记录 | 是，按权限过滤 |

### 6.3 关键工具契约示例

**生成参数建议：**

```json
{
  "name": "generate_parameter_proposal",
  "description": "生成符合工站参数约束的候选值。只创建建议，不执行修改。",
  "inputSchema": {
    "type": "object",
    "properties": {
      "incident_id": { "type": "string" },
      "diagnosis_id": { "type": "string" },
      "parameter_names": { "type": "array", "items": { "type": "string" } },
      "reason": { "type": "string" }
    },
    "required": ["incident_id", "diagnosis_id", "parameter_names", "reason"],
    "additionalProperties": false
  }
}
```

**应用审批通过的参数：**

```json
{
  "name": "apply_approved_parameters",
  "description": "执行已经审批且通过验证的参数建议。服务端必须再次校验审批人、参数版本、参数范围和执行条件。",
  "inputSchema": {
    "type": "object",
    "properties": {
      "proposal_id": { "type": "string" },
      "approval_id": { "type": "string" },
      "confirmation_token": { "type": "string" }
    },
    "required": ["proposal_id", "approval_id", "confirmation_token"],
    "additionalProperties": false
  }
}
```

### 6.4 MCP 安全约束

- MCP 工具只做协议适配，必须复用 Service 层的权限与业务校验。
- `apply_approved_parameters` 和 `rollback_parameters` 不得由模型自由调用；需要审批记录、权限、参数版本与一次性确认令牌。
- 所有工具调用记录到 `tool_calls` 与 `audit_events`，可按租户和角色查询。
- 只读工具同样需要租户隔离，不能通过构造 ID 越权读取其他租户数据。

---

## 7. 数据库与数据安全

### 7.1 设计原则

- 第一版使用本地 PostgreSQL；图片、检测样本和日志附件放本地文件系统，数据库只存路径、SHA-256、媒体类型和元数据。
- 统一 UUID 主键；时间字段使用 `TIMESTAMPTZ`；涉及租户的数据均带 `tenant_id`。
- 关键业务结构化保存，尤其是参数建议、审批、执行与验证。
- 原始 OOXML/图像文件之外的业务数据也必须有版本与审计。
- 第一版所有数据留在客户本地；不默认上传到厂商云端。

### 7.2 实体分组

**客户与权限：** `tenants`、`users`、`roles`、`user_roles`、`sites`、`stations`、`connectors`。

**AI 工作记录：** `model_providers`、`conversations`、`messages`、`model_requests`、`tool_calls`。

**工业业务：** `incidents`、`evidence_files`、`diagnoses`、`parameter_definitions`、`parameter_snapshots`、`parameter_proposals`、`sample_datasets`、`sample_items`、`verifications`、`approvals`、`executions`、`rollback_events`。

**审计与凭证：** `audit_events`、模型凭证引用（`credential_ref` 指向 Windows 凭证库或 DPAPI 加密存储）。

### 7.3 关键表与约束

| 表 | 关键字段 / 约束 |
|---|---|
| `stations` | `tenant_id`、`site_id`、软件名称/版本、`status`、`parameter_version` |
| `connectors` | `station_id`、`connector_type`、`config`、`last_seen_at`、`status` |
| `model_providers` | `provider`、`model_name`、`base_url`、`credential_ref`、`capabilities`、`enabled`（不存明文 Key） |
| `conversations` | `tenant_id`、`user_id`、`station_id`、`dsh_session_id`、`title` |
| `messages` | `conversation_id`、`role`、`content`、`attachments`、`metadata` |
| `model_requests` | `provider_id`、`model_name`、`external_request_id`、tokens、`latency_ms`、`status`、`error_code` |
| `tool_calls` | `conversation_id`、`message_id`、`tool_name`、`arguments`、`result`、`status`、`duration_ms` |
| `incidents` | `station_id`、`incident_type`、`severity`、`status`、`description` |
| `evidence_files` | `incident_id`、`file_path`、`sha256`、`media_type`、`metadata` |
| `diagnoses` | `incident_id`、`diagnosis`、`evidence_refs`、`confidence`、`model_name` |
| `parameter_definitions` | `station_id`、`parameter_key`、`unit`、`min_value`、`max_value`、`max_step`、`writable`、`requires_approval`；CHECK `min_value <= max_value`、`max_step > 0` |
| `parameter_snapshots` | `station_id`、`parameter_version`、`values`、`source`、`captured_at`；UNIQUE `(tenant_id, station_id, parameter_version)` |
| `parameter_proposals` | `station_id`、`incident_id`、`diagnosis_id`、`base_parameter_version`、`old_values`、`proposed_values`、`reason`、`risk_notes`、`validation_status`、`approval_status`、`expires_at` |
| `sample_datasets` | `station_id`、`name`、`version`、`dataset_hash`、`status` |
| `sample_items` | `dataset_id`、`file_path`、`sha256`、`ground_truth`、`defect_class`、`metadata` |
| `verifications` | `proposal_id`、`dataset_id`、`dataset_hash`、`metrics`、`result` |
| `approvals` | `proposal_id`、`approver_id`、`proposal_hash`、`decision`、`comment`；CHECK decision in approved/rejected |
| `executions` | `proposal_id`、`approval_id`、`before_values`、`after_values`、`status`、`connector_request_id`、`error_message`、`started_at`、`finished_at` |
| `rollback_events` | `execution_id`、`snapshot_id`、`status`、`reason` |
| `audit_events` | `tenant_id`、`actor_id`、`action`、`target_type`、`target_id`、`payload`、`request_id`、`created_at` |

> 实际迁移还必须补充外键、索引、CHECK、行级权限和完整的 `audit_events` 定义；不要在实现时直接复制对话中的半截 SQL。

### 7.4 参数版本并发与审批绑定

不能只记录「曝光时间从 1000 改为 1020」，还要解决：

1. 这条建议基于哪个参数版本（`base_parameter_version`）。
2. 生成建议后，现场参数是否被其他人修改。
3. 执行时当前参数是否仍等于建议中的旧值。
4. 该建议是否已经审批或执行过（`proposal_hash`、`expires_at`、幂等键）。

**执行前流程：**

1. 确认目标工站、视觉软件版本。
2. 重新读取当前参数，与 `base_parameter_version` 和旧值比对。
3. 验证审批是否有效，且审批绑定的 `proposal_hash` 与当前建议一致。
4. 验证候选值仍在白名单和 `min/max/max_step` 范围内。
5. 验证当前工站允许进行参数变更。
6. 通过后由 Execution Gateway 执行并读回；不满足条件则拒绝并重新分析。

### 7.5 初始迁移状态【待补】

原对话已起草 `backend/migrations/0001_initial.sql`，包含租户/用户/角色、站点/工站/Connector、模型配置、对话/消息/模型请求/工具调用、异常/证据/诊断、参数定义/快照/建议、Golden Sample 与验证、审批/执行/回滚等表。

**但原回复在 `rollback_events` 的外键定义处被上下文窗口截断**，因此以下内容需要在实现前补齐并评审：

- `rollback_events` 剩余外键与约束。
- `audit_events` 表、索引与只追加策略。
- 所有表的索引、CHECK、级联策略、RLS（如使用）与迁移回滚脚本。
- 凭证与密钥引用的具体存储契约。
- SQLAlchemy 模型、Alembic 迁移与 SQL 的一致性测试。

### 7.6 审计、隐私与数据保留

- `audit_events` 采用只追加策略；普通用户不能修改或删除。
- 重要执行记录可增加哈希链或签名，便于检测事后篡改。
- 图像按客户、工站、日期分目录；API Key 不进入对话、日志或数据库明文。
- 客户管理员可导出会话、事件、审批和执行记录。
- 支持配置每个客户的数据保留期限；删除客户数据时区分业务删除、备份过期和依法必须保留的记录。
- 保存「用户输入 + 模型可见最终答复 + 工具调用 + 结构化诊断依据 + 执行证据」，不保存原始思维链。

---

## 8. 工业安全、参数审批与验证

### 8.1 三层职责划分

| 层级 | 职责 | 技术实现 |
|---|---|---|
| AI 层 | 理解异常、给出原因和候选方案 | DeepSeek API / 兼容模型 |
| 优化层 | 在允许范围内搜索候选参数 | Python 数值优化、规则 |
| 安全层 | 判断是否能审批和执行 | 确定性规则引擎、Execution Gateway |

### 8.2 参数约束校验

参数的上下限、单次变化幅度、白名单由客户工艺工程师配置，不能让 Agent 自行修改。

```python
def validate_parameter_change(parameter, old_value, new_value, limits):
    if parameter not in limits:
        return False, "参数不在白名单"

    rule = limits[parameter]

    if new_value < rule["min"]:
        return False, "低于允许下限"

    if new_value > rule["max"]:
        return False, "超过允许上限"

    if abs(new_value - old_value) > rule["max_step"]:
        return False, "单次调整幅度过大"

    return True, "通过参数约束"
```

### 8.3 Golden Sample 验证

每个工站建立独立的标准样本集，至少覆盖：

- OK 样本与 NG 样本；
- 不同批次、不同光照条件、不同产品型号、已知缺陷类别。

验证指标：

```text
误检率 = FP / (FP + TN)
漏检率 = FN / (FN + TP)
准确率 = (TP + TN) / (TP + TN + FP + FN)
```

- 首版验证门槛由客户工艺和质量工程师设定。
- 不能仅凭误检率降低就认定恢复成功，也不能用「通过率提升」代替质量验证。
- 样本覆盖不足、数据集版本过期或漏检指标恶化时，系统应拒绝申请执行。
- 验证记录绑定 `dataset_hash`，保证可追溯到具体样本集版本。

### 8.4 执行前后双重校验

**执行前：** 确认目标工站、软件版本、当前参数、参数版本、审批有效性、候选值白名单与范围、工站是否允许变更（见 7.4）。

**执行后：** 重新读取参数，确认实际值与目标值一致；重新验证质量数据；不满足标准时执行预设回滚策略；记录所有动作。

### 8.5 回滚与人工升级

- 验证不通过必须回滚到执行前参数快照，并发出告警。
- **回滚参数不等于质量一定恢复**：如果镜头污染、光源损坏、机械偏移或真实产品缺陷导致异常，必须停止调参并通知人工检查。
- 不允许通过降低检测标准让生产线重新显示正常。
- 首版只处理参数漂移/配置问题；设备、机械、光源硬件和产品本身异常必须识别为「不适合调参」并升级人工。

### 8.6 首版异常类型边界

- 支持：误检率突然升高、图像亮度/曝光分布漂移。
- 不支持：漏检自动恢复；如果检测到可能影响质量安全的漏检异常，只告警并转人工，不自动调参。
- 不修改检测规则、验收标准、质量阈值；只允许在工程批准的参数白名单和上下限内提出变更。

---

## 9. 第一阶段开发任务与验收

### 9.1 开发阶段（12–16 周兼职基线）

| 阶段 | 时间 | 主要任务 | 交付 |
|---|---|---|---|
| 第 1 阶段：基础架构 | 第 1–2 周 | Git 工程与 Monorepo 结构、FastAPI、PostgreSQL、登录与租户隔离、ModelProvider、对话记录 | 可以登录、对话、保存记录 |
| 第 2 阶段：模拟视觉 Connector | 第 3–4 周 | 模拟视觉软件、图像/报警/检测结果生成、统一 Connector 接口、JSON/CSV 文件读取、参数快照、两类异常模拟器 | 不用工厂设备也能模拟异常 |
| 第 3 阶段：Agent + MCP | 第 5–7 周 | Bridge MCP Server、连接 DSH、读取类工具、异常分析工具、参数建议工具、结构化输出、工具调用日志 | Agent 能读取模拟工站并诊断异常 |
| 第 4 阶段：参数优化和审批 | 第 8–10 周 | 参数定义与约束引擎、候选生成、Golden Sample 数据集、离线验证、审批界面、审批令牌与参数版本检查 | AI 提建议，工程师审批 |
| 第 5 阶段：Windows Connector | 第 11–13 周 | 窗口识别、控件树读取、软件状态识别、当前参数读取、异常/弹窗处理、测试环境受控应用、参数读回验证 | 接入一个真实 Windows 测试软件 |
| 第 6 阶段：产品化和试点 | 第 14–16 周 | 客户配置界面、模型 API 管理、对话和操作审计页面、数据导入导出、安装程序、故障处理与恢复、试点文档 | 可演示、可安装、可试点的 MVP |

> 上述周期为对话中给出的「12–16 周兼职」估算，具体取决于 Windows UI Automation 适配复杂度；首版应优先用模拟器和文件接口降低对工厂现场的依赖。

### 9.2 第一阶段（Phase 1：基础架构，第 1–2 周）任务拆解【整理补充】

> 原对话最后一条在数据库 SQL 处截断，未完整输出「第一阶段开发任务」；以下是根据前文设计整理的 Phase 1 任务，需在开工前确认。

| 编号 | 任务 | 验收 |
|---|---|---|
| T1 | 建立 Monorepo 骨架、`pyproject.toml`、FastAPI 应用工厂、配置与结构化日志 | 本地可启动，`GET /health` 返回结构化响应 |
| T2 | 建立本地 PostgreSQL 开发实例与 Alembic；完成并评审 `0001_initial` 核心迁移 | 空库可升级/回滚；关键表、外键、约束通过检查 |
| T3 | 最小认证与租户上下文：创建租户、管理员、登录，所有 API 从认证上下文取 `tenant_id` | 租户 A 无法读取/修改租户 B 数据（含自动化测试） |
| T4 | 实现 `ModelProvider` 抽象、DeepSeek/OpenAI 兼容 provider 与凭证存储接口（Windows Credential Manager / DPAPI） | Key 不落数据库、日志、对话；可调用 mock 或客户 API |
| T5 | 对话/消息/模型请求/工具调用持久化与查询 API | 能创建会话、发送消息、查询历史，记录模型请求 ID 与状态 |
| T6 | 统一响应格式、`request_id`、错误处理、基础审计事件写入 | 错误可追踪；关键操作产生 `audit_events` |
| T7 | 测试与文档：pytest 单元/集成测试、`docs/architecture.md`、`docs/database.md` 初稿 | 测试可在本地/CI 运行；文档与实现一致 |

**Phase 1 完成定义：** 启动本地 API 后，可以创建租户与用户、登录、创建会话、调用模型（或模拟 Provider），保存并查询完整记录；租户隔离测试通过；数据库迁移可重复执行；没有任何明文 API Key 进入数据库或日志。

### 9.3 首个纵向闭环（第一个可演示 Demo）

1. 在 Windows 上启动 Vision AI Bridge。
2. 配置客户自己的 DeepSeek API Key。
3. 启动模拟视觉检测软件。
4. Agent 通过 MCP 读取工站状态和检测结果。
5. 模拟误检率升高，Agent 分析原因。
6. Agent 生成曝光参数候选值。
7. 规则引擎校验候选值，并运行 Golden Sample 验证。
8. 工程师在界面审批。
9. 在模拟软件中应用参数、验证并保存完整审计记录。

完成后即可录制第一条产品演示视频；第一版不要求自动控制真实生产设备。

### 9.4 开发优先级

| 优先级 | 开发内容 | 原因 |
|---|---|---|
| P0 | 模拟视觉软件和数据 | 没有工厂资源也能开发 |
| P0 | Connector 标准接口 | 决定以后能接多少种软件 |
| P0 | 异常诊断和参数建议 | 产品核心价值 |
| P0 | 参数规则和审批 | 工业安全底座 |
| P0 | 客户对话与审计 | 满足企业客户要求 |
| P1 | DSH MCP 集成 | 复用桌面 Agent 能力 |
| P1 | Windows UI Automation | 兼容没有 API 的软件 |
| P1 | Golden Sample 验证 | 建立质量验证闭环 |
| P2 | 多模型供应商 | 扩大客户适配能力 |
| P2 | 多工站管理 | 后续扩展 |
| P2 | 云端管理和 SaaS | 有付费客户后再开发 |

### 9.5 MVP 验收标准

| 验收项目 | 第一版通过标准 |
|---|---|
| 客户账户 | 能创建租户、用户和权限 |
| 模型 API | 能接入客户自己的 DeepSeek API |
| 对话 | 能查询完整历史 |
| 工站接入 | 能连接一个模拟 Windows 视觉软件 |
| 数据读取 | 能读取报警、图像、检测结果和参数 |
| 异常诊断 | 能识别两类预设异常（误检率升高、亮度/曝光漂移） |
| 参数建议 | 能生成有依据的候选参数 |
| 参数约束 | 越界建议必定被拒绝 |
| 样本验证 | 同时检查误检和漏检指标 |
| 人工审批 | 未审批的参数无法执行 |
| 参数执行 | 仅允许在授权测试环境执行 |
| 变更审计 | 能查到旧值、新值、审批人和执行结果 |
| DSH 集成 | 能通过 MCP 调用 Bridge 工具 |
| 故障处理 | 连接失败、超时、重复调用不产生错误执行 |

**首版不要求**：自动控制真实生产设备、全自动无人审批、产线级多 Agent、多租户云端 SaaS、漏检自动恢复。

### 9.6 预期文档产物

- `docs/architecture.md`：总体架构与进程边界
- `docs/database.md`：实体、约束、迁移与数据保留
- `docs/api.md`：FastAPI 接口与状态机
- `docs/mcp.md`：MCP 工具契约与权限
- `docs/safety-case.md`：工业安全、审批、验证和回滚论证

---

## 10. 风险清单与待验证事项

### 10.1 风险清单

| 风险 | 可能后果 | 应对 |
|---|---|---|
| DSH 仍处于 Developer Preview，插件/会话接口变化 | 集成被上游升级打断 | 固定经过验证的版本；out-of-tree 插件；保留替换 DSH 的边界；实施前核对官方文档 |
| 把 DSH 当成产品 | 核心价值被上游绑定 | Bridge 独立业务核心、数据库和审计；DSH 仅作 Runtime |
| Windows UI Automation 不稳定 | 页面/弹窗/版本变化导致读取或写入失败 | 优先 API/SDK；首版关闭 UI 写入；增加前置条件与读回；只在测试环境验证 |
| 客户自己的 API Key 不等于数据完全自主 | 图像、缺陷和会话可能离开工厂 | 明确模型调用、图片传输与留存设置；支持本地模型和禁用图像外传 |
| AI 越权或绕过审批 | 生产参数被未授权修改 | 确定性规则引擎、Execution Gateway、审批绑定、一次性令牌、Service 层统一权限 |
| 为提高通过率放宽质量标准 | 漏检与质量安全事故 | 不修改验收标准；同时监控误检率和漏检率；验证不通过回滚；漏检不自动处理 |
| 把硬件/机械/产品缺陷误判为参数问题 | 调参掩盖故障 | 识别并升级人工；回滚不等于质量一定恢复 |
| 参数版本并发冲突 | 基于过期参数执行变更 | `base_parameter_version`、`proposal_hash`、执行前重新读取比对 |
| 初始 SQL 被对话窗口截断 | 迁移不完整 | 补齐 `0001_initial` 并评审后再开始实现；用迁移测试校验 |
| 范围膨胀 | 首版做不完 | 单工站、一个 Agent、两类异常、一个人工审批闭环；多工站/多 Agent/云 SaaS 后置 |

### 10.2 待确认与待验证事项

| 事项 | 当前状态 |
|---|---|
| 锁定的 DSH 版本、插件 API、MCP 配置字段 | 【待验证】按版本实测 |
| 第一家视觉软件厂商与真实 Connector 接口 | 【待补】需业务确认 |
| 初始参数白名单、上下限、`max_step` | 【待补】由客户工艺工程师配置 |
| Golden Sample 数据集来源、规模、验证门槛 | 【待补】需合作方提供合法可用样本 |
| 完整初始迁移 SQL（含 `audit_events`、剩余外键/索引） | 【待补】原对话截断 |
| FastAPI 认证方案、错误码、分页、状态枚举 | 【待补】实现前设计评审 |
| 首版 UI 页面清单与交互原型 | 【待补】对话中仅给出「AI 工作记录」示意 |
| 定价与商业模式验证 | 见《Vision AI Bridge 未来战略规划 v0.1.md》，均为假设 |
| 第三类异常是否进入首版 | 【待验证】当前技术基线为两类；第三类需另行安全评估 |

### 10.3 来源与整理说明

- 主要来源：ChatGPT 对话「询问模型身份」：`https://chatgpt.com/c/6b35a8bf-d9d8-83e8-9089-50440bdbc7da`
- 接续与文档需求：`https://chatgpt.com/c/6b35cbc6-88f8-83e8-b54f-03a3fa52166e`
- 原对话中最后一条回复因上下文窗口上限在 `rollback_events` 外键处截断；本文件没有补造未出现的 SQL 或已验证的外部 API 细节。
- 本文件是规划稿，不构成安全认证、法律意见或已经实现的功能清单。
