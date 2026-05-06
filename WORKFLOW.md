# Data-Agent NL2SQL 工作流程图

## LangGraph Agent 工作时序图

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as FastAPI API
    participant Graph as LangGraph Agent
    participant LLM as LLM服务
    participant Qdrant as Qdrant向量库
    participant ES as Elasticsearch
    participant MetaDB as MySQL元数据库
    participant DW as MySQL数据仓库
    
    User->>API: POST /api/query<br/>{query: "统计去年各地区销售总额"}
    API->>Graph: 初始化 State + Context
    
    Note over Graph: 阶段1: 关键词提取
    Graph->>Graph: extract_keywords<br/>jieba分词提取关键词
    Graph-->>Graph: keywords = ["去年", "地区", "销售总额"]
    
    Note over Graph: 阶段2: 并行召回 (3路并发)
    par 召回字段
        Graph->>Qdrant: recall_column<br/>向量搜索字段信息
        Qdrant-->>Graph: retrieved_columns
    and 召回值
        Graph->>ES: recall_value<br/>全文搜索值信息
        ES-->>Graph: retrieved_values
    and 召回指标
        Graph->>Qdrant: recall_metric<br/>向量搜索指标信息
        Qdrant-->>Graph: retrieved_metrics
    end
    
    Note over Graph: 阶段3: 合并召回结果
    Graph->>Graph: merge_retrieved_info<br/>去重合并三路召回结果
    
    Note over Graph: 阶段4: 并行过滤 (2路并发)
    par 过滤表格
        Graph->>LLM: filter_table<br/>筛选相关表和字段
        LLM-->>Graph: table_infos (JSON)
        Graph->>MetaDB: 查询表结构详情
        MetaDB-->>Graph: 完整表信息
    and 过滤指标
        Graph->>LLM: filter_metric<br/>筛选相关指标
        LLM-->>Graph: metric_infos (JSON)
    end
    
    Note over Graph: 阶段5: 上下文增强
    Graph->>Graph: add_extra_context<br/>添加日期、方言等上下文
    Graph-->>Graph: date_info, db_info
    
    Note over Graph: 阶段6: SQL生成
    Graph->>LLM: generate_sql<br/>生成SQL语句
    LLM-->>Graph: sql = "SELECT ... FROM ..."
    
    Note over Graph: 阶段7: SQL验证与修正循环
    Graph->>DW: validate_sql<br/>EXPLAIN验证语法
    alt 验证成功
        DW-->>Graph: ✅ 验证通过
    else 验证失败
        DW-->>Graph: ❌ 错误信息
        Graph->>LLM: correct_sql<br/>修正SQL
        LLM-->>Graph: corrected_sql
        Graph->>DW: 再次验证
        DW-->>Graph: ✅ 验证通过
    end
    
    Note over Graph: 阶段8: 执行查询
    Graph->>DW: execute_sql<br/>执行SQL查询
    DW-->>Graph: 查询结果集
    
    Graph-->>API: 流式返回结果 (SSE)
    API-->>User: 返回最终结果
```

## 组件交互说明

### 参与组件
- **用户**: 发起自然语言查询请求
- **FastAPI API**: Web 接口层，接收请求并流式返回结果
- **LangGraph Agent**: 核心工作流引擎，编排13个节点
- **LLM服务**: 提供关键词扩展、过滤、SQL生成、修正等能力
- **Qdrant向量库**: 存储字段和指标的向量表示，支持语义搜索
- **Elasticsearch**: 存储字段取值，支持全文搜索
- **MySQL元数据库**: 存储表结构、字段描述等元数据
- **MySQL数据仓库**: 存储实际业务数据，执行最终SQL查询

### 关键交互特点

1. **并行召回** (阶段2)
   - 使用 `par` 块表示三路并发调用
   - Qdrant × 2 (字段 + 指标) + Elasticsearch × 1 (值)
   - 显著减少等待时间

2. **并行过滤** (阶段4)
   - 表过滤和指标过滤同时进行
   - 都需要 LLM 判断相关性

3. **自修正循环** (阶段7)
   - 使用 `alt/else` 表示条件分支
   - SQL 验证失败时自动进入修正流程
   - 形成 ReAct (Reasoning + Acting) 闭环

4. **流式响应**
   - 每个节点通过 SSE (Server-Sent Events) 推送进度
   - 用户可以实时看到处理状态

## 技术亮点

1. **并行执行**: 召回阶段和过滤阶段都采用并行策略，减少等待时间
2. **多路召回**: 结合向量搜索（语义匹配）和全文搜索（精确匹配）
3. **自修正机制**: SQL 验证失败时自动修正，形成 ReAct 循环
4. **流式输出**: 每个节点通过 stream_writer 推送进度，支持实时反馈
5. **状态管理**: 通过 DataAgentState 在节点间传递结构化数据

## 示例查询流程

用户输入: `"统计去年各地区的销售总额"`

```
1. 提取关键词: ["统计", "去年", "地区", "销售总额"]
2. 召回阶段:
   - 字段: order_amount, region_name, date_id...
   - 值: 2023, 2024, 华东, 华南...
   - 指标: GMV, AOV...
3. 合并去重
4. 过滤:
   - 表: fact_order, dim_region, dim_date
   - 指标: GMV
5. 添加上下文: MySQL 方言, 当前日期信息
6. 生成 SQL: SELECT r.region_name, SUM(o.order_amount)...
7. 验证 SQL: ✅ 通过
8. 执行查询: 返回各地区销售总额
```
