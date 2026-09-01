
# 🤖 Vibe Cook — AI Agent 配置完全指南
## 🤖 Vibe Cook — AI Agent 配置完全指南 - 📋 文档概览

| 项目 | 说明 |
|------|------|
| **文档目的** | 详细说明 Vibe Cook 中 AI Agent 相关的环境变量配置、安全注意事项与降级行为 |
| **适用读者** | 前端开发者、部署运维人员、EdgeOne Makers 平台用户 |
| **涉及 Agent** | 🥗 **AI 选菜**（Recipe Finder）、👨🍳 **AI 厨师**（Recipe Chef） |
| **运行平台** | EdgeOne Makers（可选）、本地开发（可选） |  
---
## 🤖 Vibe Cook — AI Agent 配置完全指南 - 目录

- [一、AI Agent 架构总览](#一ai-agent-架构总览)
- [二、环境变量配置详解](#二环境变量配置详解)
- [三、`NEXT_PUBLIC_RECIPE_AGENT_URL` 详解](#三next_public_recipe_agent_url-详解)
- [四、`AI_GATEWAY_*` 变量与安全注意事项](#四ai_gateway_-变量与安全注意事项)
- [五、AI Agent 启用条件](#五ai-agent-启用条件)
- [六、配置不正确时的降级行为](#六配置不正确时的降级行为)
- [七、故障排查指南](#七故障排查指南)
- [八、架构图与依赖关系](#八架构图与依赖关系)  
---
## 🤖 Vibe Cook — AI Agent 配置完全指南 - 一、AI Agent 架构总览

Vibe Cook 内置**两个 AI Agent**，均由 EdgeOne Makers 平台承载：  
### 1.1 Agent 类型  
| Agent | 功能 | 前端入口 | Agent 文件 | 默认端点 |
|-------|------|---------|-----------|---------|
| 🥗 **选菜 Agent**（Recipe Finder） | 根据食材、口味、厨艺推荐菜谱 | 首页「帮我选菜」 | [`agents/recipe-finder/index.ts`](agents/recipe-finder/index.ts) | `/recipe-finder` |
| 👨🍳 **厨师 Agent**（Recipe Chef） | 做菜过程中解答火候、替代等问题 | 详情页/烹饪页「问主厨 Agent」 | [`agents/recipe-chef/index.ts`](agents/recipe-chef/index.ts) | `/recipe-chef` |  
### 1.2 架构流程  
```mermaid
flowchart TD
subgraph "Browser (Next.js 前端)"
A["首页 - 选菜 Agent<br/>src/components/home/recipe-finder-agent.tsx"] --> C["askRecipeFinderAgent()<br/>src/lib/recipe-finder-agent.ts"]
B["详情/烹饪页 - 厨师 Agent<br/>src/components/recipe-agent.tsx"] --> D["askRecipeAgent()<br/>src/lib/recipe-agent.ts"]
end

subgraph "环境变量层"
E["NEXT_PUBLIC_RECIPE_AGENT_URL<br/>（可选，分域部署时填写）"]
F["NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL<br/>（可选，分域部署时填写）"]
end

subgraph "EdgeOne Makers (服务端)"
G["Agent 入口 /recipe-chef<br/>agents/recipe-chef/index.ts"]
H["Agent 入口 /recipe-finder<br/>agents/recipe-finder/index.ts"]
I["AI_GATEWAY_*<br/>模型网关配置<br/>AI_GATEWAY_API_KEY<br/>AI_GATEWAY_BASE_URL<br/>AI_GATEWAY_MODEL"]
J["RECIPE_API_BASE_URL<br/>菜谱后端 API"]
end

C -->|"fetch() 获取端点"| E
D -->|"fetch() 获取端点"| F
C -->|"POST /recipe-finder"| H
D -->|"POST /recipe-chef"| G
G -->|"调用 LLM"| I
H -->|"调用 LLM"| I
H -->|"查询真实菜谱"| J

style E fill:#f9f,stroke#333
style F fill:#f9f,stroke#333
style I fill:#bbf,stroke#333
style J fill:#bfb,stroke#333
```  
### 1.3 前后端通信协议  
两个 Agent 均通过 **POST** 请求，支持 **SSE（Server-Sent Events）** 流式响应：  
| 事件类型 | 说明 |
|---------|------|
| `delta` | 流式文本增量 |
| `complete` | 完成事件（携带建议/推荐数据） |
| `error` | 错误事件 |
| `trace` | Agent 执行轨迹（仅选菜 Agent） |  
---

## 🤖 Vibe Cook — AI Agent 配置完全指南 - 二、环境变量配置详解

### 2.1 环境变量总表  
| 变量 | 用途 | 前缀 | 是否暴露到客户端 | 示例值 |
|------|------|------|-----------------|--------|
| `NEXT_PUBLIC_API_URL` | 后端 API 地址 | `NEXT_PUBLIC_` | ✅ 是 | `http://localhost:8000/api/v1` |
| `NEXT_PUBLIC_USE_MOCK` | 是否使用 Mock 数据 | `NEXT_PUBLIC_` | ✅ 是 | `true` / `false` |
| `NEXT_PUBLIC_RECIPE_AGENT_URL` | **厨师 Agent** 服务地址 | `NEXT_PUBLIC_` | ✅ 是 | `https://agent.example.com/recipe-chef` |
| `NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL` | **选菜 Agent** 服务地址 | `NEXT_PUBLIC_` | ✅ 是 | `https://agent.example.com/recipe-finder` |
| `AI_GATEWAY_BASE_URL` | 模型网关基础 URL | 无前缀 | ❌ 否 | `https://ai-gateway.edgeone.link/v1` |
| `AI_GATEWAY_API_KEY` | 模型网关 API 密钥 | 无前缀 | ❌ 否 | `（自动签发）` |
| `AI_GATEWAY_MODEL` | 模型名称 | 无前缀 | ❌ 否 | `@makers/deepseek-v4-flash` |
| `RECIPE_API_BASE_URL` | 菜谱后端 API（Agent 使用） | 无前缀 | ❌ 否 | `http://cook-api.corerevive.cn/api/v1` |  
### 2.2 环境变量文件参考  
```bash
# .env.local 完整示例
# API 配置
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1

# 是否使用 mock 数据（true/false）
# 如果设置为 true 或者 NEXT_PUBLIC_API_URL 未设置，将使用 mock 数据
NEXT_PUBLIC_USE_MOCK=false

# 环境标识
NODE_ENV=development

# EdgeOne Makers 菜谱 Agent（同域部署时留空，默认请求 /recipe-chef）
# 分离部署时填写 Agent 的稳定域名及路由，例如 https://agent.example.com/recipe-chef
NEXT_PUBLIC_RECIPE_AGENT_URL=

# EdgeOne Makers 选菜 Agent（同域部署时留空，默认请求 /recipe-finder）
# 分离部署时填写 Agent 的稳定域名及路由
NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL=

# Makers Agents 会根据这些服务端变量声明自动签发内置模型凭据。
# 不需要在 Functions 页面手动配置，也禁止添加 NEXT_PUBLIC_ 前缀。
AI_GATEWAY_BASE_URL=https://ai-gateway.edgeone.link/v1
AI_GATEWAY_API_KEY=
AI_GATEWAY_MODEL=@makers/deepseek-v4-flash
RECIPE_API_BASE_URL=http://cook-api.corerevive.cn/api/v1
```  
> 📌 **注意**：`NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL` 在 `.env.example` 中未列出，但代码 [`src/lib/recipe-finder-agent.ts`](src/lib/recipe-finder-agent.ts#L29-L32) 已支持该变量，建议在部署时一并配置。  
---

## 🤖 Vibe Cook — AI Agent 配置完全指南 - 三、`NEXT_PUBLIC_RECIPE_AGENT_URL` 详解

### 3.1 用途  
`NEXT_PUBLIC_RECIPE_AGENT_URL` 用于**指定厨师 Agent 的服务地址**。该变量是 **前端可访问** 的公共变量（带 `NEXT_PUBLIC_` 前缀），由浏览器端 `fetch` 直接请求。  
### 3.2 端点解析逻辑  
**厨师 Agent**（`src/lib/recipe-agent.ts`）:  
```typescript
// src/lib/recipe-agent.ts (第 18-25 行)
function getAgentEndpoint(): string {
const configuredEndpoint = process.env.NEXT_PUBLIC_RECIPE_AGENT_URL?.replace(/\/$/, "");
if (configuredEndpoint) return configuredEndpoint;

// Makers serves the Web app and agents/* from one public origin. Do not
// address its internal Next.js, observability, or worker ports directly.
return "/recipe-chef";
}
```  
**选菜 Agent**（`src/lib/recipe-finder-agent.ts`）:  
```typescript
// src/lib/recipe-finder-agent.ts (第 29-32 行)
function getAgentEndpoint(): string {
const configuredEndpoint = process.env.NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL?.replace(/\/$/, "");
return configuredEndpoint || "/recipe-finder";
}
```  
### 3.3 同域 vs 分域部署  
| 部署方式 | 配置 | 行为 |
|---------|------|------|
| **同域部署**（推荐） | 留空 | 请求相对路径 `/recipe-chef` 或 `/recipe-finder`，由 Makers 统一路由 |
| **分域部署** | 填写完整 URL | 请求独立域名，例如 `https://agent.example.com/recipe-chef` |  
```mermaid
flowchart LR
subgraph "同域部署（留空）"
A["浏览器"] -->|"POST /recipe-chef"| B["Makers 同域入口"]
B --> C["Agent Handler"]
end

subgraph "分域部署（填写 URL）"
D["浏览器"] -->|"POST https://agent.example.com/recipe-chef"| E["独立 Agent 域名"]
E --> F["Agent Handler"]
end

style B fill:#bbf,stroke#333
style E fill:#bfb,stroke#333
```  
### 3.4 重要注意事项  
- **尾部斜杠处理**：代码会自动移除 URL 末尾的 `/`（`.replace(/\/$/, "")`），避免路径拼接错误
- **不要指向内部端口**：Makers 同时服务 Web 应用和 `agents/*`，**不要**直接寻址其内部 Next.js、可观测性或 Worker 端口（见 `src/lib/recipe-agent.ts` 第 22-23 行注释）
- **请求头**：Agent 请求携带 `Makers-Conversation-Id` 头用于会话管理  
---

## 🤖 Vibe Cook — AI Agent 配置完全指南 - 四、`AI_GATEWAY_*` 变量与安全注意事项

### 4.1 变量用途  
`AI_GATEWAY_*` 变量用于配置 **EdgeOne Makers 的模型网关（AI Gateway）**，是 Agent 服务端调用 LLM 所需的凭据与模型配置。这些变量 **仅在服务端（Agent 代码）读取**，不参与前端渲染。  
| 变量 | 默认值 | 说明 |
|------|-------|------|
| `AI_GATEWAY_BASE_URL` | `https://ai-gateway.edgeone.link/v1` | 模型网关 API 基础 URL |
| `AI_GATEWAY_API_KEY` | 自动签发 | 模型网关 API 密钥 |
| `AI_GATEWAY_MODEL` | `@makers/deepseek-v4-flash` | 使用的 LLM 模型名称 |  
### 4.2 ⚠️ 安全注意事项  
> 🔒 **核心安全原则**：`AI_GATEWAY_*` 变量 **绝对不能** 加 `NEXT_PUBLIC_` 前缀！  
```mermaid
flowchart TD
A["AI_GATEWAY_API_KEY"] --> B{前缀判断}
B -->|"加 NEXT_PUBLIC_ 前缀"| C["❌ 危险！密钥暴露到客户端<br/>任何用户都能在浏览器 DevTools 中看到"]
B -->|"不加前缀（正确）"| D["✅ 安全！仅服务端可读取<br/>Agent 代码在 EdgeOne Makers 运行时执行"]

style C fill:#fdd,stroke#f00
style D fill:#dfd,stroke#0a0
```  
**为什么不能加 `NEXT_PUBLIC_` 前缀？**  
- Next.js 中，带 `NEXT_PUBLIC_` 前缀的变量会被**内联到客户端 JavaScript 包**中，任何人查看页面源代码即可获取
- `AI_GATEWAY_API_KEY` 是调用 LLM 的凭据，一旦暴露会被恶意使用造成**费用损失**
- 正确做法：`AI_GATEWAY_*` 变量由 **EdgeOne Makers 自动签发**，无需手动填写  
### 4.3 使用位置  
在 Agent 代码中，通过 `context.env` 读取：  
```typescript
// agents/recipe-chef/index.ts (第 109-111 行)
const apiKey = context.env.AI_GATEWAY_API_KEY;
const baseUrl = (context.env.AI_GATEWAY_BASE_URL || "https://ai-gateway.edgeone.link/v1").replace(/\/$/, "");
const model = context.env.AI_GATEWAY_MODEL || "@makers/deepseek-v4-flash";
```  
```typescript
// agents/recipe-finder/index.ts (第 374-379 行)
const apiKey = context.env.AI_GATEWAY_API_KEY;
const modelBase = (context.env.AI_GATEWAY_BASE_URL || "https://ai-gateway.edgeone.link/v1").replace(/\/$/, "");
const model = context.env.AI_GATEWAY_MODEL || "@makers/deepseek-v4-flash";
```  
### 4.4 凭据签发机制  
根据 `.env.example` 第 15-19 行说明：  
> "Makers Agents 会根据这些服务端变量声明自动签发内置模型凭据。不需要在 Functions 页面手动配置，也禁止添加 `NEXT_PUBLIC_` 前缀。"  
这意味着：
1. 使用 **新版 EdgeOne CLI** 关联 Agents 项目后，`AI_GATEWAY_API_KEY` 会**自动签发**
2. 无需在 Functions 页面手动填写密钥
3. 只有更换为**原生/自定义模型厂商**时，才需要替换这三项配置  
---

## 🤖 Vibe Cook — AI Agent 配置完全指南 - 五、AI Agent 启用条件

### 5.1 启用 AI 选菜功能  
| 条件 | 说明 |
|------|------|
| **Agent 代码部署** | `agents/recipe-finder/index.ts` 已在 EdgeOne Makers 上运行 |
| **AI_GATEWAY_API_KEY** | 可用（自动签发或手动配置） |
| **菜谱后端可达** | `RECIPE_API_BASE_URL` 指向可访问的菜谱 API |
| **前端端点正确** | `NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL` 留空（同域）或指向正确地址 |  
### 5.2 启用 AI 厨师功能  
| 条件 | 说明 |
|------|------|
| **Agent 代码部署** | `agents/recipe-chef/index.ts` 已在 EdgeOne Makers 上运行 |
| **AI_GATEWAY_API_KEY** | 可用（自动签发或手动配置） |
| **前端端点正确** | `NEXT_PUBLIC_RECIPE_AGENT_URL` 留空（同域）或指向正确地址 |  
### 5.3 启动流程  
```mermaid
flowchart TD
A["启动项目"] --> B{"使用 Makers 运行?"}
B -->|"否"| C["npm run dev<br/>❌ 无 Agent 运行时<br/>AI 功能不可用"]
B -->|"是"| D["edgeone makers link<br/>关联 Agents 项目"]
D --> E["edgeone makers dev<br/>同时拉起 Web + Agent"]
E --> F{"AI_GATEWAY_API_KEY 可用?"}
F -->|"否"| G["❌ Agent 返回 503 错误<br/>提示缺少模型凭据"]
F -->|"是"| H["✅ Agent 正常运行<br/>AI 选菜 + AI 厨师可用"]
```  
### 5.4 检查清单  
```bash
# 1. 确认 Makers 已链接
edgeone makers link

# 2. 启动开发环境（包含 Agent 运行时）
edgeone makers dev

# 3. 验证 Agent 端点可达
curl -X OPTIONS http://localhost:3000/recipe-chef
# 应返回 204

# 4. 验证 AI_GATEWAY 配置
# 在 Agent 代码中检查 context.env.AI_GATEWAY_API_KEY 是否非空
```  
---

## 🤖 Vibe Cook — AI Agent 配置完全指南 - 七、故障排查指南

### 7.1 常见问题速查表  
| 症状 | 可能原因 | 解决方案 |
|------|---------|---------|
| AI 对话显示 "Agent 尚未启动" | Agent 未部署或未运行 | 执行 `edgeone makers dev` 或 `edgeone makers deploy` |
| Agent 返回 503 "缺少模型凭据" | `AI_GATEWAY_API_KEY` 未配置 | 使用新版 CLI 关联 Agents 项目自动签发 |
| Agent 返回 500 | Agent 代码执行异常 | 查看 `errors.log`，检查请求数据格式 |
| 流式回复中断 | 模型超时或连接断开 | 检查网络，确认 Makers 运行时正常 |
| 选菜 Agent 返回 "菜谱查询失败" | `RECIPE_API_BASE_URL` 不可达 | 确认菜谱后端 API 正常运行 |
| AI 功能可用但核心功能异常 | 配置了错误的 `NEXT_PUBLIC_API_URL` | 检查后端 API 配置 |  
### 7.2 配置验证步骤  
```bash
# 1. 检查环境变量
cat .env.local | grep -E "NEXT_PUBLIC_RECIPE|AI_GATEWAY"

# 2. 检查 Agent 端点（同域部署）
curl -X OPTIONS http://localhost:3000/recipe-chef -i
# 期望：204 No Content

# 3. 检查 Agent 是否注册到 Makers
edgeone makers list

# 4. 检查菜谱后端
curl http://localhost:8000/api/v1/recipes?page=1&limit=1
```  
### 7.3 Agent 验证请求示例  
```bash
# 验证厨师 Agent（POST /recipe-chef）
curl -X POST http://localhost:3000/recipe-chef \
-H "Content-Type: application/json" \
-H "Makers-Conversation-Id: test-conversation" \
-d '{
"recipe": {
"id": "gongbao-jiding",
"title": "宫保鸡丁",
"summary": "经典川菜",
"ingredients": [],
"tools": [],
"steps": [
{"title": "切鸡丁", "instruction": "将鸡胸肉切成丁"},
{"title": "炒制", "instruction": "热锅下油炒熟"}
]
},
"messages": [
{"role": "user", "content": "这道菜怎么更嫩？"}
],
"currentStepIndex": 0
}'
```  
---

## 🤖 Vibe Cook — AI Agent 配置完全指南 - 参考源文件

| 文件 | 说明 |
|------|------|
| [agents/recipe-chef/index.ts](agents/recipe-chef/index.ts) | 厨师 Agent 服务端实现（AI_GATEWAY_* 读取） |
| [agents/recipe-finder/index.ts](agents/recipe-finder/index.ts) | 选菜 Agent 服务端实现（AI_GATEWAY_* + RECIPE_API_BASE_URL） |
| [src/lib/recipe-agent.ts](src/lib/recipe-agent.ts) | 前端厨师 Agent 请求封装（NEXT_PUBLIC_RECIPE_AGENT_URL 解析） |
| [src/lib/recipe-finder-agent.ts](src/lib/recipe-finder-agent.ts) | 前端选菜 Agent 请求封装（NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL 解析） |
| [src/components/recipe-agent.tsx](src/components/recipe-agent.tsx) | 厨师 Agent 前端组件（详情/烹饪页） |
| [src/components/home/recipe-finder-agent.tsx](src/components/home/recipe-finder-agent.tsx) | 选菜 Agent 前端组件（首页） |
| [src/services/api-config.ts](src/services/api-config.ts) | API 基础配置 |
| [edgeone.json](edgeone.json) | EdgeOne Makers 配置（agents 目录声明） |
| [.env.example](.env.example) | 环境变量参考文件 |
| [README.md](README.md) | 项目 README（AI Agent 章节） |  
---
## 🤖 Vibe Cook — AI Agent 配置完全指南 - 总结与最佳实践

### 核心要点  
1. **`NEXT_PUBLIC_RECIPE_AGENT_URL`** 用于指定厨师 Agent 的地址，同域部署时**留空**使用相对路径 `/recipe-chef`
2. **`NEXT_PUBLIC_RECIPE_FINDER_AGENT_URL`** 用于指定选菜 Agent 的地址，同域部署时**留空**使用相对路径 `/recipe-finder`
3. **`AI_GATEWAY_*`** 变量是服务端专属配置，**禁止**添加 `NEXT_PUBLIC_` 前缀，否则密钥会暴露到客户端
4. AI Agent 配置不正确时，**核心功能（菜谱浏览、烹饪模式等）不受影响**，AI 功能单独降级
5. 使用 `edgeone makers dev` 可以同时拉起 Web 和 Agent 运行时，**仅 `npm run dev` 没有 Agent 运行时**  
### 推荐配置组合  
| 部署场景 | 推荐配置 |
|---------|---------|
| **本地开发（无 Agent）** | 不配置 `NEXT_PUBLIC_RECIPE_AGENT_URL`，AI 功能不可用但核心功能正常 |
| **本地开发（有 Makers）** | `edgeone makers dev`，`NEXT_PUBLIC_RECIPE_AGENT_URL` 留空 |
| **生产部署（同域）** | `NEXT_PUBLIC_RECIPE_AGENT_URL` 留空，Agent 由 Makers 统一路由 |
| **生产部署（分域）** | `NEXT_PUBLIC_RECIPE_AGENT_URL=https://agent.example.com/recipe-chef` |