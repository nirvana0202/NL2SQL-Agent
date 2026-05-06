# NL2SQL-Agent - 智能 Text-to-SQL 数据查询代理

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.135+-green.svg)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1.1+-orange.svg)](https://langchain-ai.github.io/langgraph/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📖 项目简介

NL2SQL-Agent 是一个基于 **LangGraph** 的智能 Text-to-SQL 数据查询代理系统，采用**多路召回 + 自修正闭环**架构，能够将自然语言问题自动转换为可执行的 SQL 查询语句。

**核心特点**：
- 🎯 **精准意图理解**：关键词提取 + 多路召回（Qdrant + Elasticsearch）
- 🔍 **智能元数据过滤**：LLM 驱动的表/字段/指标筛选
- ✅ **SQL 自修正**：验证-执行-修正闭环，确保 SQL 可执行
- 📊 **分层工程架构**：清晰的 Repository-Service-Agent 分层设计
- ⚡ **高性能异步**：FastAPI + 异步客户端，支持高并发查询

---

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                    FastAPI API Layer                         │
│              /api/v1/query (POST)                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              LangGraph Agent Workflow                        │
│                                                              │
│  用户提问 → 关键词提取 → 多路召回 → 元数据过滤               │
│       ↓                                                      │
│  SQL 生成 → SQL 验证 → 执行查询 → (失败则修正) → 返回结果   │
└──────────────────────┬──────────────────────────────────────┘
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
┌──────────────┐ ┌──────────┐ ┌──────────┐
│  Qdrant      │ │ Elastic- │ │  MySQL   │
│  向量检索     │ │ search   │ │  业务库  │
│  (字段/指标)  │ │ 值检索    │ │          │
└──────────────┘ └──────────┘ └──────────┘
```

---

## ✨ 核心功能

### 1️⃣ 多路召回策略

| 召回路径 | 技术 | 用途 |
|---------|------|------|
| **字段召回** | Qdrant 向量检索 | 根据问题语义召回相关字段 |
| **指标召回** | Qdrant 向量检索 | 召回相关的业务指标定义 |
| **值召回** | Elasticsearch | 召回具体的枚举值或示例数据 |

### 2️⃣ LLM 驱动的智能过滤

- **表过滤**：从召回的字段中识别出涉及的数据库表
- **指标过滤**：筛选出与问题相关的业务指标
- **上下文增强**：将过滤后的元数据注入到 SQL 生成 Prompt

### 3️⃣ SQL 生成与自修正

```
生成 SQL → 语法验证 → 执行测试 → (失败) → LLM 修正 → 重新执行
```

- **语法验证**：检查 SQL 语法正确性
- **执行验证**：在小样本数据上试运行
- **自动修正**：根据错误信息让 LLM 重新生成

---

## 🛠️ 技术栈

| 类别 | 技术选型 | 说明 |
|------|---------|------|
| **Web 框架** | FastAPI + Uvicorn | 高性能异步 API |
| **工作流编排** | LangGraph | 状态机驱动的 Agent 工作流 |
| **向量数据库** | Qdrant | 字段和指标的向量检索 |
| **搜索引擎** | Elasticsearch | 具体值的全文检索 |
| **业务数据库** | MySQL | 实际数据存储和查询执行 |
| **向量模型** | BGE/BCE | 中文语义向量化 |
| **LLM** | OpenAI/DeepSeek | SQL 生成和修正 |
| **ORM** | SQLAlchemy | 数据库访问层 |
| **包管理** | uv | 现代 Python 包管理器 |

---

## 🚀 快速开始

### 前置要求

- **Python 3.11+**
- **uv**：现代 Python 包管理器
  ```bash
  # macOS/Linux
  curl -LsSf https://astral.sh/uv/install.sh | sh
  
  # Windows (PowerShell)
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```
- **基础设施服务**：
  - MySQL 8.0+
  - Qdrant 1.7+
  - Elasticsearch 8.x

### 安装步骤

```bash
# 1. 克隆项目
git clone <repository-url>
cd NL2SQL-Agent

# 2. 使用 uv 创建虚拟环境并安装依赖
uv venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# 3. 同步依赖
uv sync

# 4. 配置环境变量
cp .env.example .env
# 编辑 .env 文件，填写数据库连接、LLM API Key 等配置
```

### 构建元数据知识库

在首次使用前，需要构建元数据知识库：

```bash
python -m app.scripts.build_meta_knowledge
```

这会将 MySQL 中的表结构、字段信息、业务指标等同步到 Qdrant 和 Elasticsearch。

### 启动服务

```bash
# 启动服务 (默认 Port 8000)
python main.py
```

### 访问 API 文档

- **Swagger UI**：http://localhost:8000/docs
- **ReDoc**：http://localhost:8000/redoc

### 示例请求

```bash
curl -X POST "http://localhost:8000/api/v1/query" \
  -H "Content-Type: application/json" \
  -d '{
    "question": "上个月北京地区的销售额是多少？",
    "session_id": "test-session-001"
  }'
```

---

## 📁 项目结构

```
NL2SQL-Agent/
├── app/
│   ├── agent/                # LangGraph Agent 核心
│   │   ├── nodes/            # 工作流节点
│   │   │   ├── extract_keywords.py      # 关键词提取
│   │   │   ├── recall_column.py         # 字段召回
│   │   │   ├── recall_metric.py         # 指标召回
│   │   │   ├── recall_value.py          # 值召回
│   │   │   ├── filter_table.py          # 表过滤
│   │   │   ├── filter_metric.py         # 指标过滤
│   │   │   ├── generate_sql.py          # SQL 生成
│   │   │   ├── validate_sql.py          # SQL 验证
│   │   │   ├── execute_sql.py           # SQL 执行
│   │   │   └── correct_sql.py           # SQL 修正
│   │   ├── graph.py            # 工作流定义
│   │   ├── state.py            # 状态定义
│   │   └── llm.py              # LLM 封装
│   ├── api/                  # FastAPI API 层
│   │   ├── routers/          # 路由
│   │   ├── schemas/          # 数据模型
│   │   └── dependencies.py   # 依赖注入
│   ├── clients/              # 外部服务客户端
│   │   ├── mysql_client_manager.py
│   │   ├── qdrant_client_manager.py
│   │   ├── es_client_manager.py
│   │   └── embedding_client_manager.py
│   ├── repositories/         # 数据访问层
│   │   ├── mysql/            # MySQL 仓库
│   │   ├── qdrant/           # Qdrant 仓库
│   │   └── es/               # Elasticsearch 仓库
│   ├── services/             # 业务逻辑层
│   │   ├── meta_knowledge_service.py  # 元数据服务
│   │   └── query_service.py          # 查询服务
│   ├── models/               # SQLAlchemy 模型
│   ├── entities/             # 业务实体
│   ├── conf/                 # 配置管理
│   ├── prompt/               # Prompt 管理
│   ├── scripts/              # 工具脚本
│   └── core/                 # 核心工具
│       ├── log.py            # 日志配置
│       └── lifespan.py       # 应用生命周期
├── conf/                     # 配置文件
│   ├── app_config.yaml       # 应用配置
│   └── meta_config.yaml      # 元数据配置
├── prompts/                  # Prompt 模板
├── main.py                   # 应用入口
├── pyproject.toml            # 项目配置
└── README.md                 # 项目说明
```

---

## 📊 工作流程详解

### LangGraph 工作流节点

1. **extract_keywords**：从用户问题中提取关键实体和意图
2. **recall_column/metric/value**：三路并行召回相关元数据
3. **merge_retrieved_info**：合并召回结果
4. **filter_table**：LLM 识别涉及的数据库表
5. **filter_metric**：LLM 筛选相关业务指标
6. **add_extra_context**：注入额外的上下文信息
7. **generate_sql**：基于元数据和问题生成 SQL
8. **validate_sql**：验证 SQL 语法和语义
9. **execute_sql**：在 MySQL 上执行查询
10. **correct_sql**：如果执行失败，LLM 修正 SQL

### 状态流转

```
START → extract_keywords → recall_* → merge → filter_table 
  → filter_metric → add_context → generate_sql → validate_sql 
  → execute_sql → END
                      ↓ (验证失败)
                  correct_sql → validate_sql → ...
```

---

## 🎯 应用场景

- ✅ **BI 自助分析**：业务人员通过自然语言查询数据
- ✅ **数据探索**：快速了解数据结构和分布
- ✅ **报表生成**：自动生成复杂的多表关联查询
- ✅ **智能客服**：回答用户关于业务数据的疑问

---

## 📝 相关文档

- [工作流程图](WORKFLOW.md) - 详细的时序图和架构说明

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- [LangChain](https://github.com/langchain-ai/langchain) - LLM 应用开发框架
- [LangGraph](https://github.com/langchain-ai/langgraph) - 工作流编排
- [Qdrant](https://github.com/qdrant/qdrant) - 向量数据库
- [Elasticsearch](https://github.com/elastic/elasticsearch) - 搜索引擎
- [FastAPI](https://github.com/tiangolo/fastapi) - 高性能 Web 框架

---

## 📧 联系方式

如有问题或建议，请提交 Issue 或联系项目维护者。

---

**⭐ 如果这个项目对你有帮助，请给个 Star！**
