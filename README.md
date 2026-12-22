![Python 与电商运营 · 购物车、订单包裹、销售增长与商品展示](./commerce.png)

### 你好，我是 ApanCode 👋

我用 Python 做电商运营工具。写代码时，我喜欢从一个问题开始：今天反复做的哪一步，明天可以交给程序？

### [电商运营助手 ↗](https://github.com/ApanCode/ecommerce-operation-assistant)

`ecommerce-operation-assistant` 是我正在做的项目。想了解它的结构，可以从 [Web 界面](https://github.com/ApanCode/ecommerce-operation-assistant/tree/wyp/web) 或 [API 服务](https://github.com/ApanCode/ecommerce-operation-assistant/tree/wyp/api) 开始。

[浏览全部仓库 →](https://github.com/ApanCode?tab=repositories)

### 电商运营助手 · 技术栈

**前端界面**　`Next.js 16`　`React 19`　`TypeScript`　`Tailwind CSS 4`

**后端服务**　`Python 3.12+`　`FastAPI`　`SQLAlchemy`　`MySQL 8.4`

**异步任务**　`Celery`　`Redis 7`

**容器部署**　`Docker Compose`

#### AI Agent 技术栈 · [查看源码 ↗](https://github.com/ApanCode/ecommerce-operation-assistant/tree/wyp/api/app/agents)

| 环节 | 核心技术 | 在电商运营助手中的用途 |
| --- | --- | --- |
| 多智能体编排 | `LangGraph` · `StateGraph` | 串联商品诊断、创意策划和质检，根据质检结果决定是否返工 |
| 模型接入 | `HTTPX` · `Chat Completions` | 调用大模型，获取 JSON 格式的运营建议 |
| 结构化输出 | `Pydantic` | 校验商品诊断和创意方案的字段与类型 |
| 工具调用 | `ToolGateway`（自研） | 按用户角色和风险等级检查工具调用权限 |
| 人工审核 | `interrupt` · `Command(resume=…)` | 暂停工作流，收到人工审核结果后继续执行 |
| 状态持久化 | `PostgresSaver` · `PostgreSQL 16` | 保存 LangGraph 检查点，支持从断点恢复 |
| 追踪与评测 | `OpenTelemetry` · `pytest` | 追踪各节点执行过程，用固定用例验证工作流 |
