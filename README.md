# Data Agent

基于 LLM 的 Text-to-SQL 智能数据查询 Agent，能够将自然语言查询转换为 SQL 语句并执行，支持流式返回查询结果和生成 Excel 报表。

## 架构概览

```
用户查询（自然语言）
        │
        ▼
┌─────────────────────────────────────────┐
│           LangGraph Agent                │
│                                         │
│  extract_keywords ──► keyword list      │
│         │                               │
│         ├──► recall_column (Qdrant)     │
│         ├──► recall_value  (ES)         │
│         └──► recall_metric (Qdrant)     │
│                     │                   │
│                     ▼                   │
│            merge_retrieved_info         │
│                     │                   │
│            ┌────────┴────────┐          │
│            ▼                 ▼          │
│       filter_table      filter_metric   │
│            │                 │          │
│            └────────┬────────┘          │
│                     ▼                   │
│           add_extra_context             │
│                     │                   │
│                     ▼                   │
│            generate_sql (LLM)           │
│                     │                   │
│                     ▼                   │
│             validate_sql                │
│              ┌──────┴──────┐            │
│              ▼             ▼            │
│         correct_sql    execute_sql      │
│              │             │            │
│              └──────┬──────┘            │
│                     ▼                   │
└─────────────────────────────────────────┘
        │
        ▼
  查询结果 / Excel 报表
```

## 技术栈

| 组件 | 技术 | 用途 |
|------|------|------|
| Web 框架 | FastAPI | 提供 REST API 接口 |
| Agent 框架 | LangGraph | 编排 Agent 工作流状态机 |
| LLM 集成 | LangChain | 调用大语言模型生成 SQL |
| 关系型数据库 | MySQL 8.0 | 元数据存储 & 数据仓库 |
| 向量数据库 | Qdrant | 字段/指标的语义检索 |
| 全文搜索引擎 | Elasticsearch | 字段取值的关键词召回 |
| Embedding 模型 | BGE-Large-ZH-v1.5 | 中文文本向量嵌入 |
| LLM 可观测性 | Langfuse | 链路追踪与日志（可选） |

## 项目结构

```
data-agent/
├── app/
│   ├── agent/                  # LangGraph Agent 核心定义
│   │   ├── nodes/              # Agent 工作流各节点
│   │   │   ├── extract_keywords.py
│   │   │   ├── recall_column.py
│   │   │   ├── recall_value.py
│   │   │   ├── recall_metric.py
│   │   │   ├── merge_retrieved_info.py
│   │   │   ├── filter_table.py
│   │   │   ├── filter_metric.py
│   │   │   ├── add_extra_context.py
│   │   │   ├── generate_sql.py
│   │   │   ├── validate_sql.py
│   │   │   ├── correct_sql.py
│   │   │   └── execute_sql.py
│   │   ├── graph.py            # StateGraph 定义与编译
│   │   ├── state.py            # Agent 状态定义
│   │   ├── context.py          # Agent 上下文
│   │   └── llm.py              # LLM 客户端
│   ├── api/                    # REST API 层
│   │   ├── routers/            # 路由定义
│   │   └── schemas/            # 请求/响应模型
│   ├── clients/                # 各中间件客户端管理
│   ├── conf/                   # 配置管理
│   ├── core/                   # 核心基础设施
│   ├── entities/               # 领域实体定义
│   ├── models/                 # ORM 模型
│   ├── prompt/                 # Prompt 加载器
│   ├── repositories/           # 数据访问层
│   │   ├── mysql/
│   │   ├── qdrant/
│   │   └── es/
│   ├── scripts/                # 运维脚本
│   └── services/                # 业务服务层
├── docker/                     # Docker 部署配置
│   ├── docker-compose.yaml
│   ├── elasticsearch/          # 含 IK 中文分词插件
│   ├── mysql/                  # 数据库初始化脚本
│   └── embedding/               # BGE 模型文件
├── prompts/                    # LLM Prompt 模板
├── conf/                       # 运行时配置
├── main.py                     # FastAPI 入口
└── pyproject.toml              # 项目依赖定义
```

## 快速开始

### 环境要求

- Python >= 3.12
- Docker & Docker Compose
- uv（推荐的 Python 包管理器）

### 1. 启动基础服务

```bash
cd docker
docker compose up -d
```

将启动以下容器：
- **MySQL 8.0**：元数据库和数据仓库（初始化 `meta.sql` 和 `dw.sql`）
- **Elasticsearch 8.19**：含 IK 中文分词插件
- **Kibana**：ES 可视化
- **Qdrant v1.16**：向量数据库
- **Embedding**：基于 TEI 的 BGE-Large-ZH-v1.5 推理服务

### 2. 安装 Python 依赖

```bash
# 使用 uv（推荐）
uv sync

# 或使用 pip
pip install -e .
```

### 3. 配置应用

```bash
cp conf/app_config.example.yaml conf/app_config.yaml
```

编辑 `conf/app_config.yaml`，填写 LLM 的 `api_key` 和 `base_url`：

```yaml
llm_zhipu:
  model_name: your-model-name
  api_key: your-api-key
  base_url: https://your-llm-endpoint/v1
```

### 4. 构建元数据知识库

编辑 `conf/meta_config.yaml` 定义你的数据仓库表结构和业务指标，然后运行：

```bash
uv run python -m app.scripts.build_meta_knowledge
```

该脚本会：
1. 将表/字段信息存入 MySQL 元数据库
2. 为字段名称、描述、别名生成向量并存入 Qdrant
3. 为需要同步的字段取值建立 ES 全文索引
4. 将指标定义存入 MySQL 和 Qdrant

### 5. 启动应用

```bash
uv run python main.py
```

服务默认监听 `http://0.0.0.0:8000`。

## API 接口

### 自然语言查询（流式）

```http
POST /api/query
Content-Type: application/json

{
  "query": "统计去年各地区的销售总额"
}
```

响应为 **SSE（Server-Sent Events）** 流式返回，逐步输出 Agent 各节点的执行过程和最终 SQL 结果。

### 生成 Excel 报表

```http
POST /api/report
Content-Type: application/json

{
  "query": "按月份和品类统计销售额趋势"
}
```

返回 `.xlsx` 文件下载。

### 获取报表数据（JSON）

```http
POST /api/report/data
Content-Type: application/json

{
  "query": "各地区客户数量统计"
}
```

返回 JSON 格式的查询结果，便于前端展示。

## Agent 工作流详解

| 节点 | 职责 | 说明 |
|------|------|------|
| `extract_keywords` | 从用户查询中提取关键词 | 调用 LLM 进行意图拆解 |
| `recall_column` | 召回相关字段 | Qdrant 向量相似度搜索 |
| `recall_value` | 召回相关字段取值 | Elasticsearch 全文检索 |
| `recall_metric` | 召回相关业务指标 | Qdrant 向量相似度搜索 |
| `merge_retrieved_info` | 合并三路召回结果 | 去重、关联表信息 |
| `filter_table` | 筛选最终需要的表 | LLM 判断哪些表与查询相关 |
| `filter_metric` | 筛选最终需要的指标 | LLM 判断哪些指标与查询相关 |
| `add_extra_context` | 补充数据库方言、日期等信息 | 增强 SQL 生成的上下文 |
| `generate_sql` | 生成 SQL 语句 | LLM 根据完整上下文输出 SQL |
| `validate_sql` | 语法校验与安全性检查 | 禁止 DDL/DML，只允许 SELECT |
| `correct_sql` | 自动修正语法错误 | 校验失败时调用 LLM 修正 |
| `execute_sql` | 执行 SQL 并返回结果 | 连接 DW MySQL 执行查询 |

## 自定义业务指标

在 `conf/meta_config.yaml` 中定义你的业务指标：

```yaml
metrics:
  - name: GMV
    description: 全称 Gross Merchandise Value，表示所有订单的成交金额总和。
    relevant_columns:
      - fact_order.order_amount
    alias: [成交总额, 订单总额]
```

指标定义会被 Agent 的 `generate_sql` 节点使用，确保生成的 SQL 严格遵循业务口径。

## License

MIT