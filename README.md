## MicroAI Hub 架构决策记录

### 一、六个服务职责

| 服务 | 职责 | 持有数据 | 状态 |
|------|------|----------|------|
| 鉴权服务 | 登录、验证Token、功能权限判断、数据权限判断、字段级过滤 | 用户、角色、权限规则、Token | 有状态 |
| Tools清单 | 纯黄页，存Tool元数据 | Tool schema | 有状态 |
| Tools服务 | 按能力域分组，实际执行业务 | 各自业务数据（含时序库） | 有状态 |
| 调度服务 | LLM意图识别、三层调度、Pipeline编排、SSE推送 | 对话历史、提示词模板、Pipeline模板、任务状态 | 有状态 |
| UI生成 | 数据+模板→HTML | 无 | 无状态 |
| 数据中心 | 数据黄页 + 聚合查询报表 | 数据目录 | 有状态 |

### 二、调度服务三层架构

- **L1 单Tool直调**（主力）：LLM识别意图→Function Calling选Tool→提取参数→直接调→返回
- **L2 Pipeline**（月<10次）：LLM判断走L2→提取pipelineKey→代码匹配模板→按图执行（支持并行+汇聚+回调）
- **L3 Agent循环**（未来）

### 三、鉴权

- **登录方式**：用户名+密码，自建账户体系
- **凭证类型**：JWT（Web端，短期）+ API Key（系统集成，长期，每次回查）
- **双层权限**：
  - 功能权限：角色→能用哪些Tool（调度调Tool前查）
  - 数据权限：角色+Tool+字段→read/write/hidden（Tool执行前查）
- **权限集中**：Tool不做任何权限判断，把{用户+Tool+操作+字段}丢给鉴权，鉴权返回false或过滤后字段清单
- **字段权限规则基于Tools清单的schema**，同一份

### 四、UI生成

- 纯渲染层，输入结构化数据+模板标识，输出HTML
- 无AI能力，复杂建站需求封装成黑箱Tool
- 后续扩展用策略模式

### 五、数据中心

- 不存实际业务数据
- 数据黄页：知道各服务有什么数据、去哪查，可做查询代理
- 分析层：聚合查询、报表，挂了不影响核心链路

### 六、通信协议

| 场景 | 方式 |
|------|------|
| 客户端→调度 | HTTP POST，返回任务ID |
| 调度→客户端 | SSE推送（每步Tool名称、参数、结果） |
| 调度→Tool（秒级） | HTTP同步 |
| 调度→Tool（分钟级） | HTTP发任务+Tool回调 |
| 其他服务间 | HTTP |

### 七、LLM

- DeepSeek API，OpenAI兼容格式
- L1用Function Calling选Tool+提取参数
- L1/L2判断+Pipeline匹配先用代码逻辑，后续迭代

### 八、SSE推送消息类型

| type | 含义 |
|------|------|
| step_start | 开始执行某步 |
| step_pending | 已提交，等回调 |
| step_partial | 并行中某个Tool完成 |
| step_done | 某步全部完成 |
| task_done | 整个任务完成 |

### 九、Tool Schema

```
code, name, description, category, service, endpoint, mode(sync/callback), status,
params[{name, type, desc}],
returns[{name, type, desc}]
```

### 十、技术选型

| 项 | 选型 |
|---|------|
| 语言 | C#（鉴权/清单/UI生成/数据中心/部分Tool）+ Python（调度服务） |
| 框架 | ASP.NET Core / FastAPI + LangChain |
| 数据库 | MySQL（框架层），Tool业务数据各Tool自选（含时序库） |
| 通信 | HTTP + SSE + 回调 |
| LLM | DeepSeek API |
| 部署 | Docker Compose |
| 不引入 | 消息队列、Redis、K8s |

---
