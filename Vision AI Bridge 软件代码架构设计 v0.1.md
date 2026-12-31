# Vision AI Bridge 软件代码架构设计

**版本：** v0.1  
**文档状态：** 代码架构设计稿（对应 P0 工程骨架与 0.1 MVP）；尚未编写实现  
**整理日期：** 2026-12-31  
**配套文档：**
- 《Vision AI Bridge 当前技术规划与产品需求 v0.1.md》
- 《Vision AI Bridge 未来战略规划 v0.1.md》
- 《Vision AI Bridge 开源试点可行性评估 v0.1.md》

**标记说明：**
- **【决策】**：本文件确定或继承自前序规划的代码级约束。
- **【建议】**：推荐实现方式，可在实现评审时调整。
- **【待补】**：前序规划被截断或尚未定义，需要在编码前补 ADR/契约。

> 本文只设计结构和契约，不展开业务实现代码。产品形态、功能范围、工业安全规则和前序文档保持一致，重点回答「代码如何分、模块如何依赖、数据如何流、失败如何收口」。

---

## 1. 架构目标与原则

### 1.1 目标【决策】

1. **单一业务核心**：REST API、MCP 工具、DSH 插件都调用同一套 Service 层，不允许两套业务逻辑或两套权限校验。
2. **AI 与执行分离**：LLM 只做诊断和候选建议；参数范围、审批、版本校验、执行、回滚、审计全部由确定性代码完成。
3. **本地优先、单机可运行**：客户 Windows 电脑上可启动「桌面 UI + Bridge Core + 本地 PostgreSQL + DSH Runtime（集成运行）」，不依赖厂商云服务。
4. **先单站点闭环**：0.1 只实现单工站、单视觉软件、两类异常、人工审批、模拟/测试环境执行；不为多工站/多租户 SaaS 预埋复杂框架。
5. **安全默认关闭**：真实生产参数写入默认关闭（feature flag / 配置显式开启），首版只允许模拟器或测试环境受控执行。
6. **可审计、可回滚**：任何参数建议、审批、执行、验证、回滚都要留下结构化记录。
7. **简单可维护**：后端采用模块化单体（Modular Monolith）+ 清晰分层；不拆微服务、不引入消息队列/事件总线/通用工作流引擎。

### 1.2 运行时形态

```text
┌──────────────────────────────┐
│ Desktop UI (Tauri + React)    │ 只调用本机 Bridge REST API
└──────────────┬───────────────┘
               │ HTTP /api/v1（127.0.0.1）
┌──────────────▼─────────────────────────────────────────────┐
│ Vision AI Bridge Core（单个 FastAPI 应用，可同时挂载 MCP）  │
│  api/   mcp/   services/   domain/   connectors/   providers/ │
│  db/    security/                                        │
│                          │                                 │
│  ┌───────────────┐       │      ┌───────────────────────┐  │
│  │ PostgreSQL    │       │      │ DSH Runtime（独立进程）  │  │
│  │ 本地数据/审计  │       │      │ MCP Client / Agent Loop│  │
│  └───────────────┘       │      └──────────┬────────────┘  │
│                          │                 │ /mcp          │
│  本地文件存储（图像/证据） │                 │               │
└──────────────────────────┴─────────────────┴───────────────┘
               │ Connector（API/SDK / 文件 / 只读 UI）
┌──────────────▼─────────────────────────────┐
│ 客户 Windows 视觉检测软件（不重构）           │
└────────────────────────────────────────────┘
```

**进程边界【决策】：**

- `desktop`：独立进程；只访问 REST API，不访问数据库、不直接调用 DSH、不直接操作视觉软件。
- `vision_bridge`：FastAPI 主应用；包含业务 API、MCP Server（同进程挂载或独立 ASGI 挂载均可，首版建议同一应用双入口）、Service、Connector、Provider。
- `DSH Runtime`：独立进程；通过 MCP 调用 Bridge 工具；负责模型会话、Agent Loop、Computer Use（按需）。
- 可选 `connector-worker`：仅当 Windows UI Automation 或长耗时样本验证需要隔离时拆分；首版不必拆。

---

## 2. 代码分层与目录

### 2.1 后端目录【建议】

```text
backend/
├── pyproject.toml
├── alembic.ini
├── migrations/
│   └── versions/
└── src/vision_bridge/
    ├── main.py                  # FastAPI 应用工厂、路由挂载、MCP 挂载、生命周期
    ├── config.py                # Pydantic Settings：DB、存储、开关、超时、模型配置引用
    ├── db.py                    # SQLAlchemy engine/session factory、Base、get_session
    ├── observability.py         # structlog、request_id/tenant_id 上下文、脱敏工具
    │
    ├── api/
    │   ├── deps.py              # 认证上下文、数据库会话、权限、幂等依赖
    │   ├── errors.py            # 统一异常处理与响应 envelope
    │   └── v1/
    │       ├── auth.py
    │       ├── stations.py
    │       ├── incidents.py
    │       ├── proposals.py
    │       ├── executions.py
    │       ├── conversations.py
    │       └── audit.py
    │
    ├── mcp/
    │   ├── server.py            # MCP Server 入口、工具注册、调用上下文
    │   └── tools.py             # 14 个工具的薄封装（参数校验 → service 调用）
    │
    ├── domain/                  # 纯领域逻辑：不依赖 FastAPI/SQLAlchemy
    │   ├── enums.py             # 异常类型、提案/审批/执行状态
    │   ├── errors.py            # DomainError 层次与稳定错误码
    │   ├── permissions.py       # 权限点与角色→权限映射
    │   ├── parameter_rules.py   # 白名单、上下限、max_step 校验
    │   ├── proposal_policy.py   # 提案哈希、过期、审批绑定规则
    │   ├── execution_policy.py  # 执行前/后校验规则
    │   ├── state_machine.py     # 状态迁移判定与守卫
    │   └── metrics.py           # 误检率/漏检率/准确率计算
    │
    ├── services/                # 用例/应用服务：事务、权限、编排
    │   ├── auth_service.py
    │   ├── station_service.py
    │   ├── incident_service.py
    │   ├── diagnosis_service.py
    │   ├── optimizer.py
    │   ├── verification_service.py
    │   ├── approval_service.py
    │   ├── execution_service.py
    │   ├── audit_service.py
    │   ├── conversation_service.py
    │   └── idempotency_service.py
    │
    ├── db/
    │   ├── models.py            # SQLAlchemy ORM 模型（与迁移一致）
    │   └── repositories.py      # 租户作用域查询、行锁、复杂聚合读取
    │
    ├── providers/               # 模型供应商适配
    │   ├── base.py              # ModelProvider Protocol/ABC、能力声明
    │   ├── gateway.py           # 能力检测、超时、结构化输出校验、调用记录
    │   ├── deepseek.py
    │   ├── openai_compatible.py
    │   └── fake.py              # 测试/离线 Demo 用
    │
    ├── connectors/              # 视觉软件适配
    │   ├── base.py              # VisionConnector Protocol/ABC
    │   ├── registry.py          # station.connector_type → 实例
    │   ├── simulator.py         # 模拟视觉软件（两类异常）
    │   ├── file_connector.py    # JSON/CSV 文件适配
    │   └── windows_uia.py       # 只读优先的 UI Automation 适配器
    │
    └── security/
        ├── credentials.py       # CredentialStore：Windows Credential Manager/DPAPI
        └── tokens.py            # confirmation_token 生成、哈希、过期、绑定校验
```

### 2.2 依赖方向【决策】

```text
api/ ─┐
      ├──► services/ ───► domain/
mcp/ ─┘        │
               ├──► db/（models/repositories）
               ├──► connectors/（通过 base 接口）
               ├──► providers/（通过 base 接口）
               └──► security/

domain/ 不依赖以上任何一层；connectors/providers/security 不依赖 services/api/mcp。
```

**硬性规则：**

- `api/` 和 `mcp/` 只做协议适配：参数解析、认证上下文、调用 Service、返回 envelope；**不写业务逻辑，不直接访问数据库**。
- `services/` 是唯一允许开启/提交数据库事务、协调 Connector/Provider/Audit 的层。
- `domain/` 用纯 Python 写规则和状态迁移，便于单测；不得 import FastAPI、SQLAlchemy、requests/httpx。
- `connectors/` 和 `providers/` 只能通过 `base.py` 暴露的能力被 Service 调用；Service 不依赖具体厂商类。
- 不允许跨模块直接调用别的 `api` 路由或 MCP 工具；需要复用就下沉到 Service。
- 不允许 `services` 相互 import 形成环；公共能力（审计、幂等、哈希）放到独立 Service 或 domain。

### 2.3 与 0.1 之前的目录映射

前序规划中的 `services/agent_service.py` 在本文中不再作为第二个 Agent 运行时：**LLM Agent Loop 由 DSH Runtime 承担**；Bridge 侧拆为确定性的 `diagnosis_service.py`、`optimizer.py`、`verification_service.py`、`execution_service.py` 等，避免「DSH 调模型 + Bridge 再跑一个 Agent」的双重编排。`mcp/`、`api/v1/`、`connectors/`、`services/` 的命名与前序规划保持一致，便于从规划过渡到实现。

---

## 3. 核心领域模型与状态机

### 3.1 核心枚举【决策/建议】

```python
class IncidentType(str, Enum):
    FALSE_REJECT_INCREASE = "false_reject_increase"
    IMAGE_BRIGHTNESS_DRIFT = "image_brightness_drift"

class ValidationStatus(str, Enum):
    PENDING = "pending"
    PASSED = "passed"
    FAILED = "failed"
    EXPIRED = "expired"

class ApprovalStatus(str, Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"
    EXPIRED = "expired"

class ExecutionStatus(str, Enum):
    PENDING = "pending"          # 已创建，尚未调用 Connector
    RUNNING = "running"
    SUCCEEDED = "succeeded"      # Connector 写入成功并读回匹配
    FAILED = "failed"
    UNKNOWN = "unknown"          # 外部调用超时/中断，必须读回对账
    ROLLED_BACK = "rolled_back"
```

> 状态枚举以迁移落库时的 CHECK 约束为准；对话中的原始 SQL 尚未包含这些完整 CHECK，属于实现前需要补齐的部分。

### 3.2 状态迁移规则

| 对象 | 允许的迁移 | 守卫条件 |
|---|---|---|
| `parameter_proposals.validation_status` | `pending → passed / failed / expired` | 只能由 `VerificationService` 更新；需完整数据集与结果指标 |
| `parameter_proposals.approval_status` | `pending → approved / rejected / expired` | 只有 `Process Engineer` 及以上可审批；校验 `proposal_hash`、过期时间；审批后不可修改候选值 |
| `executions.status` | `pending → running → succeeded / failed / unknown`；`succeeded → rolled_back` | 执行前必须校验审批、一次性令牌、`base_parameter_version`、参数白名单与范围 |
| `incidents.status` | `open → analyzing → diagnosed → waiting_approval → executing → verifying → resolved / escalated` | 建议枚举，具体实现前确认；任何失败/硬件异常可转 `escalated` |

**规则：**

- 状态迁移只允许通过 `domain/state_machine.py` 的守卫函数完成；Service 不得随手赋值状态。
- 非法迁移统一抛 `StateTransitionError`，API 映射为稳定的 409 类业务错误。
- `approval_status = approved` 不等于可执行：还必须 `validation_status = passed`、未过期、版本一致、令牌有效、站点/配置允许执行。
- 审批记录与 `parameter_proposals` 的候选值必须绑定：`proposal_hash = sha256(canonical_json({station_id, base_parameter_version, changes, evidence_ids}))`；任何候选值变化都会导致审批失效。
- 授权执行必须有幂等键；同一 `Idempotency-Key` 重复请求返回同一结果，不重复调用 Connector。

### 3.3 参数与验证相关的纯函数

```python
# domain/parameter_rules.py
def validate_parameter_change(
    parameter: str,
    old_value: Decimal,
    new_value: Decimal,
    limits: Mapping[str, ParameterLimit],
) -> tuple[bool, str]:
    ...

# domain/metrics.py
def compute_quality_metrics(tp: int, tn: int, fp: int, fn: int) -> QualityMetrics:
    """误检率=FP/(FP+TN)，漏检率=FN/(FN+TP)，准确率=(TP+TN)/(TP+TN+FP+FN)"""
    ...

# domain/execution_policy.py
def can_execute(
    proposal: ProposalSnapshot,
    approval: ApprovalSnapshot,
    current: CurrentStationSnapshot,
    token: ConfirmationTokenSnapshot,
    now: datetime,
    station_policy: StationPolicy,
) -> ExecutionDecision:
    """返回 (allowed, reason_code, reasons)；任何条件不满足都拒绝。"""
    ...
```

`can_execute` 是执行前的单一判定入口，REST 与 MCP 都必须经过它；不要在不同路由中复制判断逻辑。

---

## 4. 端口与接口契约

### 4.1 视觉连接器端口（`connectors/base.py`）

```python
class VisionConnector(Protocol):
    async def get_status(self) -> StationStatus: ...
    async def get_recent_results(self, limit: int = 100) -> list[InspectionResult]: ...
    async def get_current_parameters(self) -> ParameterSnapshot: ...
    async def get_alarm_events(self, limit: int = 50) -> list[AlarmEvent]: ...
    async def get_image(self, image_id: str) -> EvidenceImage: ...
    async def validate_parameters(self, values: Mapping[str, Decimal]) -> ValidationResult: ...
    async def apply_parameters(self, values: Mapping[str, Decimal], request_id: str) -> ApplyResult: ...
    async def restore_parameters(self, snapshot_id: str) -> RestoreResult: ...
```

**实现约定：**

- 所有读取方法必须返回统一内部数据模型（Pydantic/dataclass），不把厂商原始字段泄漏到 Service/Agent。
- `apply_parameters` 必须携带 `request_id`（Bridge 生成，即幂等键）；Connector 实现需保证或声明是否支持幂等；不支持幂等的 Connector 默认禁止真实生产写入。
- Connector 只负责读取/写入/读回；参数范围校验、审批、版本比对必须在 Service/domain 完成，不依赖 Connector 自检。
- UI Automation Connector 在 0.1 默认只实现只读能力；写方法返回 `NotSupportedInPilot`，直到测试环境读回验证通过。

### 4.2 模型供应商端口（`providers/base.py`）

```python
class ModelProvider(Protocol):
    async def chat(self, messages: list[Message], tools: list[ToolSpec] | None = None) -> ChatResult: ...
    async def chat_with_vision(self, messages: list[Message], images: list[ImageRef] | None = None) -> ChatResult: ...
    async def health_check(self) -> ProviderHealth: ...
    def capabilities(self) -> ModelCapabilities: ...
```

- Provider 只负责协议转换；结构化输出解析、JSON Schema 校验、重试/超时策略放在 `providers/gateway.py`。
- `ModelCapabilities` 至少包含 `vision`、`tool_calling`、`json_output`、`max_context`；调用前校验能力，不假定所有兼容 API 都支持图像/工具。
- 每次模型调用写 `model_requests`（provider、model、外部 request id、tokens、延迟、状态、错误码）；不得保存 API Key 或原始思维链。

### 4.3 凭证端口（`security/credentials.py`）

```python
class CredentialStore(Protocol):
    async def put(self, ref: str, secret: str) -> None: ...
    async def get(self, ref: str) -> str: ...
    async def delete(self, ref: str) -> None: ...
```

- 生产实现：Windows Credential Manager / DPAPI；`model_providers.credential_ref` 只存引用。
- 测试/开发实现：内存 Fake 或测试专用临时实现；禁止把真实 Key 写入 `.env`、日志、数据库或对话。
- 读取密钥只在调用模型前短期解密，不放入日志上下文；错误信息做脱敏。

---

## 5. 应用服务与关键用例

### 5.1 服务职责

| 服务 | 事务边界 | 主要职责 |
|---|---|---|
| `StationService` | 读为主 | 站点/工站查询、状态汇总、参数快照读取 |
| `IncidentService` | 创建异常、状态更新 | 创建异常、关联证据、查询、状态迁移 |
| `DiagnosisService` | 读 + 写诊断记录 | 调 Connector 取证、调用模型/规则、写 `diagnoses`、审计 |
| `Optimizer` | 无外部副作用 | 在范围内生成候选参数，不直接落审批/执行 |
| `VerificationService` | 单个事务 | Golden Sample 离线验证、写 `verifications`、更新 `validation_status` |
| `ApprovalService` | 单个事务 + 锁 | 审批/拒绝、校验角色与 `proposal_hash`、生成一次性确认令牌的哈希 |
| `ExecutionService` | 状态分段提交 | 执行前校验、创建幂等执行、调用 Connector、读回、记录执行与审计 |
| `AuditService` | 与业务同事务追加 | 写 `audit_events`、查询/导出；禁止更新/删除 |
| `ConversationService` | 单个事务 | 会话/消息/模型请求/工具调用的持久化与查询 |

### 5.2 诊断流程

```text
API/MCP: create_incident / analyze_incident
  → IncidentService 校验租户/工站/异常类型（仅两类）
  → DiagnosisService：
      1) Connector 读取状态、最近结果、报警、当前参数、证据图像
      2) 规则/统计（OpenCV）提取证据（亮度分布、误检趋势等）
      3) 调用 ModelGateway 做结构化诊断（或先规则兜底）
      4) 校验输出 schema、证据引用；证据不足标记 insufficient_evidence
      5) 写 diagnoses + audit_events
```

- 诊断输出是结构化对象（异常类别、可能原因、证据引用、置信度、需人工检查项），不是自由文本。
- 模型不可用/超时时返回明确的 `diagnosis_unavailable`，不伪造诊断；可降级为规则统计结果并标注。
- 审计记录保存用户输入、模型可见最终答复、结构化诊断依据、工具调用；不保存原始思维链。

### 5.3 参数建议与离线验证

```text
ProposalService（或 Optimizer 的用例入口）:
  → 读取当前参数快照 / parameter_version
  → domain.parameter_rules 校验白名单、上下限、max_step、writable
  → 生成 proposal（validation_status=pending, approval_status=pending）
  → AuditService 记录 proposal_created
VerificationService:
  → 校验 proposal 未过期、数据集存在且 hash 匹配、样本覆盖满足最低要求
  → 在 Golden Sample 上计算误检率/漏检率/准确率
  → 任一门槛不满足 → validation_status=failed
  → 全部满足 → validation_status=passed
  → 写 verifications + audit_events
```

- 提案创建不等于授权执行；在 `validation_status != passed` 或 `approval_status != approved` 时，执行入口一律拒绝。
- `proposal_hash` 在创建后不变；审批、执行、令牌绑定都使用该哈希。
- Golden Sample 门槛（阈值、覆盖度、是否允许过期数据集）由站点策略/客户配置；未配置时默认拒绝，不采用隐式默认。

### 5.4 审批流程

```text
ApprovalService.approve(proposal_id, actor, comment):
  → 认证上下文取得 tenant/user；校验角色（Process Engineer/Tenant Admin）
  → 事务内 SELECT ... FOR UPDATE 锁定 proposal
  → 校验 validation_status=passed、approval_status=pending、未过期
  → 写入 approvals(proposal_hash, decision=approved, ...)
  → 生成一次性 confirmation_token：
       原始 token 仅返回一次；DB 存 SHA-256 哈希、过期时间、绑定 proposal_hash/approval_id/station_id
  → 更新 approval_status=approved + 审计
```

- 拒绝也要落审批记录并记录原因。
- 审批角色与执行权限分离；`Service Engineer` 维护 Connector 但默认不能审批生产变更。
- 审批页面必须展示旧值、新值、单位、参数范围、风险提示、Golden Sample 指标、数据集版本、过期时间；不允许只展示“批准”按钮。

### 5.5 执行与回滚流程

**执行前（同一事务/行锁）：**

1. 校验操作者权限与 `Idempotency-Key`（已存在则返回既有结果）。
2. 锁 station 行 / 使用 advisory lock 串行化同站参数变更。
3. 读取 proposal、approval、confirmation_token、当前参数。
4. `domain.execution_policy.can_execute(...)` 检查：审批、验证、哈希、版本、令牌、范围、站点开关。
5. 创建 `executions(status=pending)`，记录 `before_values`；提交事务。

**调用 Connector（事务外，避免长事务持锁）：**

6. 以 `execution_id` 作为 `request_id` 调用 `connector.apply_parameters`。
7. 成功后读回参数；读回不匹配视为失败。
8. 更新 `executions(status=succeeded/failed/unknown)`、写 `after_values` 与 `audit_events`。

**执行后：**

9. 调用 `VerificationService` 对执行后质量数据/样本验证；通过则结束；不通过触发回滚。
10. 回滚：恢复执行前快照 → 读回确认 → 重新验证 → 写 `rollback_events`/审计；回滚失败必须告警并升级人工。
11. 回滚不等于质量恢复；若检测到硬件/机械/产品异常，转 `escalated`，停止继续调参。

**失败处理约定：**

- Connector 超时/中断 → 执行状态置 `unknown`，禁止自动再次 `apply`；先读回当前参数对账，再人工/任务决定回滚或完成。
- 所有执行 API 幂等；重复请求不重复调用 Connector。
- 模拟器/测试环境可配置 allowlist；生产写入默认关闭，通过显式站点策略和部署开关双重启用。

---

## 6. API、MCP 与 DSH 的代码边界

### 6.1 REST API（`api/`）

- 路由函数保持薄：`Depends(get_auth_context)`、`Depends(get_db)`、调用 Service、返回统一 `ApiResponse`。
- 统一 envelope：`{success, request_id, data, error}`；错误对象包含稳定 `code` + 可读 `message` + 可选 `details`（不含秘密/堆栈）。
- 认证上下文 `AuthContext` 至少包含 `tenant_id, user_id, roles, permissions, request_id`；**禁止从请求体接收 `tenant_id` 作为权限依据**。
- 执行/审批类接口挂 `Idempotency-Key` 依赖；缺失直接 400/422。
- Pydantic v2 模型 `extra="forbid"` 用于外部请求；OpenAPI 自动生成，前端类型可从 OpenAPI 生成。

### 6.2 MCP Server（`mcp/`）

- `mcp/tools.py` 中每个工具：`parse args → 解析服务端会话/用户上下文 → 调用 Service → 返回结构化 JSON`。
- 工具不直接调用 Connector、不直接写 DB、不复制权限判断；与 REST 复用相同 Service。
- MCP 调用上下文由 Bridge 根据当前会话/本机认证绑定 `tenant_id/user_id`；模型传入的参数不得包含/覆盖 `tenant_id`。
- `apply_approved_parameters` 与 `rollback_parameters` 必须进入同一 `ExecutionService` / `confirmation_token` 校验；工具描述明确「服务端再次校验」。
- 只读工具按权限过滤 `get_audit_history`；工具调用统一写 `tool_calls` 与 `audit_events`。

### 6.3 DSH 插件（`dsh/`）【待验证】

```text
dsh/dsh-plugin-vision-bridge/
├── package.json
├── index.ts        # 插件注册入口
├── tools.ts        # 将 Bridge MCP 工具/指令暴露给 DSH Agent
├── session.ts      # DSH session id ↔ Bridge conversation id 绑定
└── policy.ts       # 工具调用前的本地策略检查（fail-closed）
```

- 插件只做「注册、会话映射、策略转发」，不实现工业业务逻辑、不直接写 Bridge 数据库。
- 插件通过 Bridge MCP 调用业务工具；DSH 自身会话日志仅作运行记录，业务审计以 Bridge 数据库为准。
- 固定 DSH 版本；插件接入前核对 DSH 的插件 API/MCP Client 配置格式、Session 事件格式；DSH 变化时优先升级插件适配层，不把 DSH 类型泄漏进 `services/domain`。
- 策略检查失败默认拒绝（fail-closed），而不是降级为允许。

### 6.4 前端（`apps/desktop/`）

```text
apps/desktop/
├── src/
│   ├── pages/            # 登录/初始化、工站、异常、AI 工作记录、参数建议、审批、执行/审计、设置
│   ├── components/       # 状态徽标、参数变更表、证据查看、风险提示、确认弹窗
│   ├── api/              # OpenAPI 生成的 client、错误码映射、轮询 hooks
│   ├── stores/           # 仅放认证/会话/UI 局部状态；服务端数据用查询缓存
│   └── styles/
└── src-tauri/            # Tauri 壳：窗口、安装包、更新（后续）、系统集成
```

- 前端只调用 Bridge REST API；不直连 PostgreSQL、不直接操作视觉软件、不保存模型 API Key 明文（Key 由后端凭证库保存）。
- 服务端状态用查询库（如 TanStack Query）缓存；审批/执行后主动 invalidate；执行/验证状态首版用轮询，后续再评估 SSE。
- 审批/执行按钮必须基于后端返回的 `can_execute`/状态显示；前端禁用只是 UX，不替代后端校验。
- 高风险操作（执行、回滚）需要二次确认并显示旧值/新值、参数范围、审批人、令牌有效期和数据摘要。
- 不显示原始思维链；只展示结构化诊断依据、证据引用和模型可见最终答复。

---

## 7. 数据访问、事务、幂等与审计

### 7.1 数据库访问

- SQLAlchemy 2.x + Alembic；ORM 模型集中在 `db/models.py`，复杂查询/行锁放 `db/repositories.py`。
- 所有业务表查询必须带 `tenant_id`（除全局迁移/系统任务）；Repository 方法签名显式接收 `AuthContext` 或 `tenant_id`，不提供「无租户查询」便捷方法。
- 使用 UUID 主键与 `TIMESTAMPTZ`；时间统一 UTC，接口输出 ISO-8601。
- 迁移在部署时显式执行（`alembic upgrade head`），不在应用启动时隐式自动迁移生产库。

### 7.2 事务与并发

- 一个用例一个事务；Service 通过 `async with session.begin()` / 依赖注入管理；外部 Connector/模型调用不放在长时间持锁的 DB 事务内。
- 执行/审批前对 station 行使用 `SELECT ... FOR UPDATE` 或 PostgreSQL advisory lock，串行化同站参数变更；锁顺序统一（station → proposal → approval → execution）避免死锁。
- 乐观校验：`parameter_version` / `proposal_hash` / `expires_at`；冲突返回 409 类型业务错误，不静默覆盖。
- 执行状态采用「先落 pending/running 再调用外部接口 → 后更新结果」；崩溃后启动时对 `running` 记录做读回对账，不自动重复写入。

### 7.3 幂等与令牌【建议，需迁移补齐】

- 新增 `idempotency_keys` 表（或等价机制）：`tenant_id, key, scope, request_hash, execution_id, response_json, created_at`；同一 scope+key 返回原结果，参数不同的同 key 请求返回冲突。
- 审批通过时生成一次性 `confirmation_token`：高熵随机值只返回一次；数据库保存 SHA-256 哈希、`proposal_hash`、`approval_id`、过期时间、已使用时间；消费时原子更新。
- 幂等与令牌校验必须在同一 Service/事务中完成；MCP 与 REST 行为一致。
- 原始迁移 SQL 被截断，`idempotency_keys`、`approval_tokens`、`audit_events` 等待补齐项需在 0001/0002 迁移中明确。

### 7.4 审计

- `AuditService` 提供 `append(actor, action, target_type, target_id, payload, request_id)`；关键状态变更与审计写在同一数据库事务内。
- `audit_events` 只追加；应用层不提供 UPDATE/DELETE API；数据库权限限制普通应用账号的删除。
- 审计 payload 脱敏：不写 API Key、完整系统提示中的敏感内容、原始思维链；图像只存引用/哈希。
- 关键动作至少包括：模型配置变更、异常创建、诊断完成、建议创建、验证结果、审批/拒绝、执行开始/成功/失败/未知、回滚开始/成功/失败、权限/角色变更、导出记录。

---

## 8. 安全、权限与错误处理

### 8.1 认证与权限

- 使用 `AuthContext` 贯穿 API/MCP/Service；角色 → 权限映射集中在 `domain/permissions.py`。
- 权限点建议：`station:read`、`incident:create`、`incident:diagnose`、`proposal:create`、`proposal:validate`、`proposal:approve`、`execution:execute`、`execution:rollback`、`audit:read`、`config:manage`。
- 默认拒绝：未显式授权的角色不能审批/执行；Service Engineer 默认不具备审批权限。
- 所有外部输入（API JSON、MCP 参数、文件/CSV、UI 文本）通过 Pydantic/校验器解析；路径、ID、枚举值严格校验。
- 本地 API 仅监听 `127.0.0.1`；桌面 UI 与本地 API 之间的认证方式在实现前确定（短期会话令牌/本机绑定），不允许局域网未认证访问。

### 8.2 错误处理

```text
DomainError
├── NotFoundError             → 404 / code=not_found
├── ForbiddenError            → 403 / code=forbidden
├── ValidationError           → 422 / code=validation_error
├── ConflictError             → 409 / code=conflict
├── StateTransitionError      → 409 / code=invalid_state_transition
├── UnsafeParameterError      → 422 / code=unsafe_parameter_change
├── ApprovalRequiredError     → 409 / code=approval_required
├── ConnectorError            → 502 / code=connector_error
└── ModelProviderError        → 502 / code=model_provider_error
```

- 统一由 `api/errors.py` 转为 envelope；MCP 工具返回同一错误码与安全消息。
- 错误消息对用户可读，但不泄露密钥、SQL、堆栈、其他租户信息；详细日志用 `request_id` 关联。
- 外部调用（Connector/Model）必须设超时；失败/超时不得伪装成功。

---

## 9. 模型调用与 Agent 代码边界

- **DSH 负责 Agent Loop**（会话、模型调用编排、MCP 工具选择、可选 Computer Use）；**Bridge 不实现第二个自主 Agent**。
- Bridge 的 `diagnosis_service` 可使用 `ModelGateway` 做单次结构化模型调用（固定 prompt + 输出 schema），这是工具内部的一次模型调用，不是自主循环；也可降级为规则分析。
- 模型输出必须经过 JSON Schema/Pydantic 校验；字段缺失、证据引用不存在、数值越界 → 标记无效并要求重试或人工处理，不能直接用于审批/执行。
- 提示词模板放在 `providers/prompts/` 或版本化常量中，记录模板版本；模型/供应商/版本进入 `model_requests` 和审计。
- 所有模型/Agent 的建议都只能生成 `parameter_proposals` 与审批请求，不能直接改状态为 approved/succeeded。
- 禁止把模型输出直接作为 SQL、文件路径、Connector 调用参数使用；必须先经过 domain 校验与类型转换。

---

## 10. 测试架构

| 层 | 工具/方式 | 重点 |
|---|---|---|
| 领域单元测试 | pytest | 参数范围/步长、指标公式、`can_execute`、状态迁移、哈希规范化 |
| Service 集成测试 | pytest + 测试 PostgreSQL | 事务边界、行锁、租户隔离、幂等、审批/执行/回滚状态、审计同事务 |
| API 契约测试 | pytest + httpx/TestClient | envelope、错误码、认证上下文、`Idempotency-Key`、越权 403、过期 409 |
| MCP 契约测试 | MCP 测试客户端 | 工具入参 schema、复用 Service、未审批执行被拒绝、返回错误不泄漏 |
| Connector 契约测试 | 模拟器/文件 Connector | 统一模型、超时、失败、只读限制、读回不一致、幂等声明 |
| 安全/故障测试 | pytest + 注入故障 | 版本冲突、审批后篡改候选值、重复请求、Connector 超时、DB 失败、令牌重放、跨租户 |
| E2E | 模拟视觉软件 + 桌面/CLI | 误检异常 → 诊断 → 建议 → 离线验证 → 审批 → 模拟执行 → 读回/验证 → 审计 |
| 前端 | 组件/端到端测试（按进度） | 审批页信息完整、风险提示、禁用态、错误展示、轮询状态更新 |

**必须优先覆盖的安全用例：**

1. 越界/越步长/非白名单参数被拒绝。
2. 未验证、未审批、审批已过期、版本不一致、令牌重放/跨提案使用均不能执行。
3. 审批后篡改候选值（proposal_hash 变化）执行失败。
4. 同一幂等键重复执行不会重复调用 Connector。
5. Connector 超时后执行进入 `unknown`，不自动重复写入，读回对账正确。
6. 回滚失败可被记录并产生告警；不无限重试。
7. 租户 A 不能读取/审批/执行租户 B 的任何对象。
8. MCP 与 REST 调用同一用例得到相同权限结果。
9. 审计记录覆盖关键动作，且不含明文 API Key/原始思维链。

---

## 11. 配置、构建、部署与可观测性

### 11.1 配置

- `config.py` 使用 Pydantic Settings：环境变量 + 本地配置文件；敏感值只存引用，不落日志。
- 关键开关：
  - `execution.production_write_enabled`（默认 `false`）
  - `execution.allowed_stations` / `execution.allowed_connectors`（测试环境放行）
  - `verification.min_sample_coverage` / 指标门槛（由站点策略配置）
  - `model.provider`、`base_url`、`credential_ref`、timeout
  - `storage.root`、`db.url`、`mcp.bind`、`api.bind=127.0.0.1`
- 站点策略（参数白名单、上下限、max_step、Golden Sample 门槛、是否允许写入）放数据库/配置，不能由 Agent 修改。

### 11.2 构建与工具【建议】

- 后端：Python 3.11+（具体版本实现前确认）、`uv`/`pyproject.toml`、`ruff`、`mypy` 或 `pyright`、pytest。
- 前端：Node/pnpm + TypeScript + Vite/Tauri；API 客户端由 OpenAPI 生成或保持类型同步。
- DSH 插件：独立 TypeScript package，固定 DSH 版本与依赖锁文件。
- 不引入 Nx/Turborepo 等重型 monorepo 工具；各子项目独立脚本 + 根目录简单任务说明即可。

### 11.3 本地部署（Windows）

- 组件：桌面应用、Bridge Core（FastAPI，绑定 `127.0.0.1:8765`）、本地 PostgreSQL、DSH Runtime、本地文件存储目录。
- 安装/升级：明确执行数据库迁移、备份配置、创建数据目录；默认不开机自启或自动更新，首版手动升级更易审计。
- 日志：structlog JSON 本地文件 + 控制台；自动脱敏；不发送遥测。
- 健康检查：`/health` 返回 app/db/connector/dsh 运行状态摘要（不泄露敏感信息）。
- 备份：PostgreSQL 与 evidence 目录一起备份；API Key 不随备份导出明文。

---

## 12. 首个纵向切片的代码实施顺序

1. **P0-1 基础骨架**：`main.py`、`config.py`、`db.py`、`api/health`、统一 envelope、`AuthContext` 占位、`observability`。
2. **P0-2 领域规则**：`domain/parameter_rules.py`、`domain/metrics.py`、`domain/state_machine.py` + 单元测试（先于数据库/接口）。
3. **P0-3 数据库与迁移**：补齐 `0001_initial`（含被截断的 `rollback_events`、`audit_events`、`idempotency_keys`、`approval_tokens` 等）；Repository 租户过滤测试。
4. **P0-4 模拟器与 Connector 接口**：`connectors/base.py`、`simulator.py`、`registry.py`；生成两类异常与参数快照。
5. **P0-5 用例服务**：`IncidentService → DiagnosisService → Optimizer → VerificationService → ApprovalService → ExecutionService`，先以模拟 ModelProvider/规则跑通；接 MCP 工具（与 REST 共用 Service）。
6. **P0-6 桌面最小 UI**：工站/异常/AI 工作记录/建议/审批/审计；执行与高危按钮显示后端判定。
7. **P0-7 安全与审计测试**：第 10 节的 9 类安全用例全部自动化；通过后再接真实 DSH 与真实 Connector。
8. **P0-8 接入 DSH**：固定版本、插件骨架、MCP 配置核对；DSH 仅作为 Runtime，不进入 Bridge 业务核心代码。

---

## 13. 明确禁止的反模式【决策】

- ❌ 在 API 路由或 MCP 工具中直接写 SQL、直接调 Connector、直接改状态。
- ❌ REST 与 MCP 各写一套审批/执行校验。
- ❌ 在 `services` 中直接 `import DeepSeekClient`、`import WindowsUiaConnector` 等具体实现。
- ❌ 把 LLM 输出当 JSON 直接执行，不经过 schema/domain 校验。
- ❌ 把 `approval_status=approved` 直接等同于「可执行」。
- ❌ 在 DB 事务里长时间持有锁等待外部 Connector/模型调用。
- ❌ 执行失败/超时自动重试 `apply_parameters`（可能重复写入）。
- ❌ 在日志、对话、审计中保存 API Key、原始思维链、客户敏感图像内容。
- ❌ 让前端禁用作为唯一权限控制；让 Agent 传入 `tenant_id` 决定数据范围。
- ❌ 首版引入微服务、Kafka/消息总线、通用 BPMN 工作流引擎、多 Agent 调度框架。
- ❌ 为未来多租户 SaaS/多工站提前抽象大量接口；先把单站点闭环做稳。

---

## 14. 待确认事项（编码前）

| 事项 | 建议/状态 |
|---|---|
| 认证方式：本地会话 token / JWT / Windows 集成认证 | 0.1 需定一个最小可用方案，保证租户上下文与 127.0.0.1 绑定 |
| `idempotency_keys`、`approval_tokens` 是否放 0001 迁移 | 建议放 0001/0002，执行前必须存在 |
| 数据库访问：同步还是 async SQLAlchemy | 建议 async（FastAPI + asyncpg）；团队不熟则同步，保持一致 |
| 前端状态/查询库具体选型 | 建议 TanStack Query + 轻量本地状态；避免为 MVP 引入重型状态框架 |
| DSH 固定版本与插件 API | 实现 P0-8 前按版本实测，保留可替换 Runtime 边界 |
| MCP 与 REST 是否同进程 | 首版建议同应用双入口；如 DSH 需要独立进程，再拆为 ASGI 挂载/独立服务 |
| Connector 第一个真实适配器类型 | 先文件 Connector，再 API/SDK；UI Automation 只读后置 |
| 审计防篡改强度 | 首版只追加 + 可选哈希链；签名/外部存证按客户要求后置 |

---

## 15. 一句话总结

**代码架构采用「模块化单体 + 单业务核心 + 确定性执行」：REST 和 MCP 只是薄适配层；AI/DSH 只做诊断与建议；所有参数校验、审批、版本比对、幂等、执行、读回、回滚和审计都收口在 Service/domain 层。** 这样才能在保持 MVP 简单可交付的同时，不牺牲工业场景最需要的安全边界与可追溯性。
