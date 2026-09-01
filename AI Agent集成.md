
# Vibe Cook AI Agent 集成深度解析
## Vibe Cook AI Agent 集成深度解析 - 目录

1. [AI Agent 体系概览](#1-ai-agent-体系概览)
2. [Agent 在系统中的角色定位](#2-agent-在系统中的角色定位)
3. [运行环境：EdgeOne Makers](#3-运行环境edgeone-makers)
4. [Agent 与前端应用的通信机制](#4-agent-与前端应用的通信机制)
5. [Agent 开发与部署流程](#5-agent-开发与部署流程)
6. [选菜 Agent 与厨师 Agent 的职责差异](#6-选菜-agent-与厨师-agent-的职责差异)
7. [Prompt 设计思路详解](#7-prompt-设计思路详解)
8. [数据流与执行路径分析](#8-数据流与执行路径分析)
9. [配置与环境变量](#9-配置与环境变量)
10. [总结与最佳实践](#10-总结与最佳实践)  
---
## Vibe Cook AI Agent 集成深度解析 - 1. AI Agent 体系概览

Vibe Cook 是一个将菜谱转化为「跟着一步步做」的沉浸式烹饪应用。其核心亮点之一在于集成了两个 AI Agent（智能体），分别承担「选菜」和「做菜过程中答疑」两项关键任务。这两个 Agent 基于 **EdgeOne Makers** 平台构建，以**同域或分域**两种方式与 Next.js 前端通信。  
```mermaid
flowchart TD
subgraph "用户层"
U[用户] -->|浏览/搜索/提问| F[Next.js 前端]
end

subgraph "EdgeOne Makers 运行时"
subgraph "Agent 层"
A1[选菜 Agent<br/>Recipe Picker]
A2[厨师 Agent<br/>Cooking Assistant]
end
R[Makers Runtime<br/>Agent 运行时环境]
end

subgraph "数据层"
B[后端 API<br/>FastAPI + SQLite]
D[(结构化菜谱数据<br/>JSON + 配图)]
end

U --> F
F -->|同域/分域 HTTP| R
R --> A1
R --> A2
A1 -->|查询菜谱| B
A2 -->|查询步骤/上下文| B
B --> D
F -->|获取菜谱列表/详情| B
B --> D
```  
**核心组件说明：**  
| 组件 | 职责 | 技术选型 |
| --- | --- | --- |
| 选菜 Agent | 根据用户冰箱里的食材推荐今晚吃什么 | EdgeOne Makers + LLM |
| 厨师 Agent | 做菜过程中随时解答火候、替代、步骤理解等问题 | EdgeOne Makers + LLM（带上下文） |
| Makers Runtime | Agent 的运行环境，处理请求路由、上下文管理 | EdgeOne Makers 平台 |
| Next.js 前端 | 提供界面，调用 Agent API | Next.js 16 + TypeScript |
| 后端 API | 提供菜谱数据、Agent 结果透传 | FastAPI + SQLite |  
---

## Vibe Cook AI Agent 集成深度解析 - 2. Agent 在系统中的角色定位

### 2.1 选菜 Agent（Recipe Picker Agent）  
**触发位置**：首页  
**核心价值**：解决「今晚吃什么」的选择困难症。用户只需告诉 Agent 冰箱里有什么食材，Agent 会根据后端菜谱数据智能匹配，推荐合适的菜品。  
**输入**：用户自然语言描述（如「我有鸡胸肉、西兰花、蘑菇」）  
**输出**：推荐菜品的列表/单个菜品，附带理由  
**关键特性**：
- 不依赖用户历史行为（无个性化数据收集）
- 直接对接后端菜谱数据库进行语义匹配
- 返回结果供前端卡片墙渲染  
### 2.2 厨师 Agent（Chef Agent）  
**触发位置**：菜谱详情页、烹饪模式页  
**核心价值**：做菜过程中的「随身 AI 大厨」。当用户对某个步骤有疑问（火候不够清晰、某原料能否替换、某一步骤怎么理解），可以随时向厨师 Agent 提问，Agent 会结合当前菜谱的上下文给出针对性解答。  
**输入**：用户问题 + 当前菜谱上下文（菜名、当前步骤、已完成的步骤）  
**输出**：针对性的解答文本  
**关键特性**：
- **带上下文**：Agent 不仅知道用户问了什么，还知道用户正在做哪道菜、做到哪一步
- **实时性**：在烹饪过程中随时可问，不打断流程
- **多轮对话**：支持追问和连续问答  
### 2.3 角色对比总览  
```mermaid
flowchart LR
subgraph "用户旅程"
A[打开首页] --> B[选菜 Agent<br/>帮我选菜]
B --> C[进入菜谱详情]
C --> D[开始做饭<br/>烹饪模式]
D --> E[厨师 Agent<br/>火候怎么控制?]
E --> F[完成烹饪]
end
```  
---
## Vibe Cook AI Agent 集成深度解析 - 3. 运行环境：EdgeOne Makers

### 3.1 什么是 EdgeOne Makers  
EdgeOne Makers 是腾讯云 EdgeOne 提供的 **AI Agent 开发与运行平台**。它允许开发者：  
- 快速创建和部署 AI Agent
- 将 Agent 与前端应用无缝集成
- 在边缘节点运行，降低延迟
- 内置 LLM 调用、上下文管理、工具调用等能力  
### 3.2 Makers 在 Vibe Cook 中的角色  
```mermaid
flowchart TD
subgraph "EdgeOne Makers 平台"
subgraph "开发阶段"
L[edgeone makers link<br/>链接项目]
D[edgeone makers dev<br/>本地开发]
end

subgraph "部署阶段"
DEP[edgeone makers deploy<br/>部署到边缘]
RUNTIME[运行时环境<br/>接收请求、调用LLM、返回响应]
end

L --> D --> DEP --> RUNTIME
end

subgraph "前端应用"
F[Next.js App]
F -->|HTTP 请求| RUNTIME
RUNTIME -->|Agent 响应| F
end
```  
**关键设计决策**：Agent 的运行环境与前端是**独立部署**的，通过 HTTP 通信解耦。这意味着：  
1. **前端可以独立于 Agent 部署**：即使 Agent 服务不可用，前端核心功能（浏览菜谱、烹饪模式）依然可用
2. **Agent 可以独立扩展**：根据负载需求单独扩容 Agent 服务
3. **技术栈隔离**：前端（Next.js）与 Agent（Makers）互不干扰  
### 3.3 Makers 运行时架构  
```mermaid
flowchart TD
subgraph "Makers Runtime"
REQ[请求入口<br/>HTTP Endpoint] --> ROUTER[路由分发]
ROUTER -->|/api/agent/recipe| A1[选菜 Agent Handler]
ROUTER -->|/api/agent/chef| A2[厨师 Agent Handler]

A1 --> CTX1[上下文管理器<br/>菜谱数据检索]
A2 --> CTX2[上下文管理器<br/>步骤上下文 + 多轮对话]

CTX1 --> LLM1[LLM 调用<br/>推荐决策]
CTX2 --> LLM2[LLM 调用<br/>烹饪问答]

LLM1 --> RESP1[响应格式化]
LLM2 --> RESP2[响应格式化]

RESP1 --> OUT[返回给前端]
RESP2 --> OUT
end
```  
---

## Vibe Cook AI Agent 集成深度解析 - 4. Agent 与前端应用的通信方式

### 4.1 同域部署（默认方式）  
当 `NEXT_PUBLIC_RECIPE_AGENT_URL` **未设置**（留空）时，前端与 Agent 处于**同一域名**下。  
```mermaid
sequenceDiagram
participant F as Next.js 前端
participant R as Makers Runtime

Note over F,R: 同域部署：NEXT_PUBLIC_RECIPE_AGENT_URL 为空

F->>F: 用户点击「AI 选菜」
F->>R: POST /api/agent/recipe-picker
activate R
R->>R: 调用选菜 Agent
R-->>F: 返回推荐菜品 JSON
deactivate R
F->>F: 渲染推荐卡片
```  
**优势**：
- 无跨域问题，无需额外 CORS 配置
- 请求路径更简洁
- 部署简单，一个域名搞定  
### 4.2 分域部署  
当 `NEXT_PUBLIC_RECIPE_AGENT_URL` 设置了独立域名时，前端会向该独立域名发送请求。  
```mermaid
sequenceDiagram
participant F as Next.js 前端
participant R as Makers Runtime (独立域名)

Note over F,R: 分域部署：NEXT_PUBLIC_RECIPE_AGENT_URL=https//agent.example.com

F->>F: 用户点击「AI 选菜」
F->>R: POST https//agent.example.com/api/agent/recipe-picker
activate R
R->>R: 调用选菜 Agent
R-->>F: 返回推荐菜品 JSON
deactivate R
F->>F: 渲染推荐卡片
```  
**适用场景**：
- Agent 需要独立扩展/缩容
- 不同团队分别维护前端和 Agent
- 生产环境需要将 Agent 流量与主站流量隔离  
### 4.3 通信协议设计  
```mermaid
flowchart LR
subgraph "请求格式"
REQ["POST /api/agent/recipe-picker<br/>Content-Type: application/json"]
BODY["{ 'query': '我有鸡胸肉、西兰花', 'sessionId': 'uuid' }"]
end

subgraph "响应格式"
RES["REST Response"]
RESBODY["{ 'recipes': ['宫保鸡丁', '西兰花炒鸡胸肉'], 'reason': '根据你的食材推荐...' }"]
end

REQ --> BODY
RES --> RESBODY
```  
---
## Vibe Cook AI Agent 集成深度解析 - 5. Agent 开发与部署流程

### 5.1 开发流程总览  
```mermaid
flowchart TD
A[开始] --> B[edgeone makers link<br/>链接项目到 Makers]
B --> C[编写 Agent 代码<br/>定义 Prompt 和逻辑]
C --> D[edgeone makers dev<br/>本地开发调试]
D --> E{调试通过?}
E -->|否| C
E -->|是| F[edgeone makers deploy<br/>部署到边缘]
F --> G[验证线上 Agent]
G --> H[完成]
```  
### 5.2 各命令详解  
| 命令 | 作用 | 使用时机 |
| --- | --- | --- |
| `edgeone makers link` | 将本地项目链接到 EdgeOne Makers 项目 | 首次开发前 |
| `edgeone makers dev` | 本地启动开发服务器，同时拉起 Web 和 Agent | 开发调试阶段 |
| `edgeone makers deploy` | 将 Agent 部署到 EdgeOne 边缘节点 | 发布上线时 |  
### 5.3 开发流程时序  
```mermaid
sequenceDiagram
participant Dev as 开发者
participant CLI as EdgeOne CLI
participant Local as 本地环境
participant Cloud as Makers 云端

Dev->>CLI: edgeone makers link
CLI->>Cloud: 建立项目链接
Cloud-->>CLI: 返回项目配置
CLI-->>Dev: 本地配置完成

Dev->>CLI: edgeone makers dev
CLI->>Local: 启动本地 Web 服务器 (3000)
CLI->>Local: 启动本地 Agent 运行时
Local-->>Dev: 开发环境就绪

Note over Dev,Local: 开发调试中...

Dev->>CLI: edgeone makers deploy
CLI->>Cloud: 上传 Agent 代码
Cloud->>Cloud: 构建 + 部署到边缘节点
Cloud-->>CLI: 返回部署 URL
CLI-->>Dev: 部署成功
```  
### 5.4 与 `npm run dev` 的区别  
> **重要警告**：只运行 `npm run dev` 不会启动 Makers 运行时！  
```mermaid
flowchart LR
subgraph "npm run dev"
A[Next.js Web 服务器] --> B[前端页面可用]
B --> C[Agent 功能不可用 ❌]
end

subgraph "edgeone makers dev"
D[Next.js Web 服务器] --> E[前端页面可用]
F[Makers Agent 运行时] --> G[Agent 功能可用 ✅]
end
```  
这意味着在本地开发时，必须使用 `edgeone makers dev` 才能完整测试 Agent 功能。  
---

## Vibe Cook AI Agent 集成深度解析 - 6. 选菜 Agent 与厨师 Agent 的职责差异

### 6.1 职责对比矩阵  
| 维度 | 选菜 Agent | 厨师 Agent |
| --- | --- | --- |
| **触发位置** | 首页 | 详情页 / 烹饪模式页 |
| **核心任务** | 根据食材推荐菜品 | 解答烹饪过程中的问题 |
| **输入** | 用户食材描述 | 用户问题 + 当前菜谱上下文 |
| **输出** | 推荐菜品列表 + 理由 | 针对性解答文本 |
| **上下文需求** | 低（仅需用户输入） | 高（需要菜谱步骤、进度） |
| **对话轮次** | 单轮为主 | 支持多轮追问 |
| **数据依赖** | 菜谱数据库（名称、食材） | 菜谱详情（步骤、食材、工具） |
| **Prompt 设计重点** | 食材匹配、推荐合理性 | 烹饪知识、上下文理解 |  
### 6.2 系统角色差异  
```mermaid
flowchart TD
subgraph "选菜 Agent 上下文"
A1[用户输入的食材列表] --> B1[菜谱数据库检索]
B1 --> C1[食材匹配算法]
C1 --> D1[推荐排序]
D1 --> E1[生成推荐理由]
end

subgraph "厨师 Agent 上下文"
A2[用户问题] --> B2[当前菜谱信息]
B2 --> C2[当前步骤/进度]
C2 --> D2[烹饪知识库]
D2 --> E2[生成解答]
end
```  
### 6.3 交互模式差异  
**选菜 Agent 交互模式**：  
```mermaid
sequenceDiagram
participant U as 用户
participant F as 首页
participant A as 选菜 Agent

U->>F: "冰箱里有鸡胸肉、西兰花、蘑菇"
F->>A: 发送食材描述
activate A
A->>A: 检索匹配菜谱
A-->>F: 推荐：宫保鸡丁、西兰花炒蘑菇...
deactivate A
F-->>U: 展示推荐卡片 + 理由
```  
**厨师 Agent 交互模式**：  
```mermaid
sequenceDiagram
participant U as 用户
participant F as 烹饪模式页
participant A as 厨师 Agent

Note over U,A: 用户正在做「宫保鸡丁」第3步（炒鸡丁）

U->>F: "鸡丁炒到什么程度算熟？"
F->>A: 发送问题 + 菜谱上下文 + 当前步骤
activate A
A->>A: 结合步骤上下文推理
A-->>F: "鸡丁表面金黄，用筷子戳无血水渗出..."
deactivate A
F-->>U: 展示解答

U->>F: "可以用鸭肉代替吗？"
F->>A: 发送追问（多轮）
activate A
A->>A: 结合上文继续推理
A-->>F: "可以，鸭肉需要多炒2分钟..."
deactivate A
F-->>U: 展示解答
```  
---

## Vibe Cook AI Agent 集成深度解析 - 7. Prompt 设计思路详解

### 7.1 Prompt 设计的基本原则  
在 Vibe Cook 的 Agent 设计中，Prompt 需要满足以下原则：  
1. **角色明确**：让 LLM 明确自己扮演的角色
2. **上下文充分**：提供足够的背景信息
3. **输出结构化**：约束输出格式，便于前端解析
4. **边界清晰**：明确 Agent 的能力边界，避免幻觉  
### 7.2 选菜 Agent 的 Prompt 设计  
**设计目标**：根据用户提供的食材，推荐合适的菜品。  
**核心设计思路**：  
```mermaid
flowchart LR
subgraph "选菜 Agent Prompt 结构"
P1[角色设定<br/>你是资深美食推荐专家] --> P2[输入理解<br/>解析用户食材列表]
P2 --> P3[检索策略<br/>如何匹配菜谱数据库]
P3 --> P4[推荐逻辑<br/>排序和理由生成]
P4 --> P5[输出格式<br/>JSON 结构化输出]
end
```  
**Prompt 模板示例**：  
```markdown
你是一位资深的美食推荐专家，擅长根据用户冰箱里的食材推荐合适的菜品。

用户提供的食材：{user_input}

可选菜谱列表：{recipe_list}

请根据以下规则推荐：
1. 优先推荐能完全覆盖用户主要食材的菜谱
2. 如果无法完全覆盖，推荐需要最少额外采购的菜谱
3. 考虑烹饪难度和时间的合理性
4. 每次推荐 2-3 道菜

## Vibe Cook AI Agent 集成深度解析 - 9. 配置与环境变量

### 9.1 环境变量清单  
| 变量名 | 用途 | 是否必填 | 示例值 |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | 后端 API 地址 | 是 | `http://localhost:8000/api/v1` |
| `NEXT_PUBLIC_USE_MOCK` | 是否启用 mock 模式 | 否 | `true` |
| `NEXT_PUBLIC_RECIPE_AGENT_URL` | Agent 分域地址，同域留空 | 否 | `https://agent.example.com` |
| `AI_GATEWAY_*` | EdgeOne Makers 网关配置 | 仅 Makers 使用 | - |  
> **关键注意**：`AI_GATEWAY_*` 变量**不要**加 `NEXT_PUBLIC_` 前缀，因为它们是服务端环境变量，不应暴露给浏览器端。  
### 9.2 部署模式配置  
```mermaid
flowchart LR
subgraph "同域模式"
A1[NEXT_PUBLIC_RECIPE_AGENT_URL 留空]
B1[前端请求 /api/agent/*]
end

subgraph "分域模式"
A2[NEXT_PUBLIC_RECIPE_AGENT_URL=https://agent.example.com]
B2[前端请求 https://agent.example.com/api/agent/*]
end

A1 --> B1
A2 --> B2
```  
### 9.3 本地开发配置示例  
```bash
# .env.local
# 对接本地后端
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1

# 没有后端时打开 mock
# NEXT_PUBLIC_USE_MOCK=true

# Agent 同域部署时留空
# NEXT_PUBLIC_RECIPE_AGENT_URL=

# Agent 分域部署时填写
# NEXT_PUBLIC_RECIPE_AGENT_URL=http://localhost:8787
```  
---
## Vibe Cook AI Agent 集成深度解析 - 10. 总结与最佳实践

### 10.1 核心要点回顾  
1. **双 Agent 架构**：Vibe Cook 通过「选菜 Agent」解决「吃什么」的决策问题，通过「厨师 Agent」解决「怎么做」的执行问题，覆盖了用户从决策到执行的完整链路。  
2. **EdgeOne Makers 平台**：提供了 Agent 的开发、调试、部署的一体化方案，让 Agent 与前端应用解耦，各司其职。  
3. **灵活的通信方式**：同域部署适合简单场景，分域部署适合生产环境的独立扩展需求。  
4. **上下文管理是关键**：厨师 Agent 的核心竞争力在于「带上下文」，通过注入当前菜谱和步骤信息，使回答更精准、更有针对性。  
5. **结构化输出**：选菜 Agent 采用 JSON 输出，便于前端渲染；厨师 Agent 采用自然语言输出，更贴近对话体验。  
### 10.2 架构决策总结  
```mermaid
flowchart TD
subgraph "架构决策"
A[为什么用 EdgeOne Makers?] --> A1[边缘部署低延迟]
A --> A2[内置 LLM 能力]
A --> A3[与前端解耦]

B[为什么两个 Agent 分开?] --> B1[职责单一]
B --> B2[上下文隔离]
B --> B3[独立扩展]

C[为什么同域/分域可选?] --> C1[灵活适配不同场景]
C --> C2[本地开发简化]
C --> C3[生产环境灵活部署]
end
```  
### 10.3 最佳实践建议  
1. **Agent 降级策略**：当 Agent 服务不可用时，前端应优雅降级（如隐藏 AI 功能入口），不影响核心浏览和烹饪功能。  
2. **Prompt 版本管理**：Prompt 是 Agent 的核心逻辑，建议将 Prompt 模板纳入版本控制，便于追踪变更。  
3. **上下文清理**：厨师 Agent 的多轮对话需要合理的上下文窗口管理，避免对话过长导致 Token 消耗过大。  
4. **缓存策略**：选菜 Agent 的结果可以短期缓存（如同一食材组合的推荐），降低 LLM 调用成本。  
5. **监控与日志**：记录 Agent 的请求量、响应时间、失败率，以及用户的提问类型分布，用于持续优化 Prompt。  
### 10.4 后续优化方向  
- **个性化推荐**：引入用户历史行为数据，让选菜 Agent 更懂用户口味
- **多模态支持**：支持用户拍照识别食材，进一步降低使用门槛
- **语音交互**：在烹饪模式下支持语音提问，解放双手
- **离线支持**：预置常用问答缓存，在网络不佳时也能使用基础功能  
---

## Vibe Cook AI Agent 集成深度解析 - 参考源文件

- [README.md](https://github.com/zkeq/vibe-cook) - 项目概述、环境变量、Agent 使用说明
- [.env.example](https://github.com/zkeq/vibe-cook/blob/main/.env.example) - 环境变量配置示例
- [vibe-cook-backend](https://github.com/zkeq/vibe-cook-backend) - 后端 API 与数据集仓库
- [vibe-cook-backend dataset 分支](https://github.com/zkeq/vibe-cook-backend/tree/dataset) - 结构化菜谱数据与配图
- [HowToCook](https://github.com/Anduin2017/HowToCook) - 原始菜谱来源（程序员做饭指南）  
---  
> 📌 **文档说明**：本文档基于 Vibe Cook 项目的 README 和相关配置生成的 AI Agent 集成方案分析。具体实现细节（如 Prompt 模板、API 路由定义）需要结合项目源码进一步验证，文中提供的 Prompt 模板为设计思路示例。