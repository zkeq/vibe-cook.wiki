
# 🚀 EdgeOne Makers 完整配置指南
## 🚀 EdgeOne Makers 完整配置指南 - 目录

1. [概述](#1-概述)
2. [环境要求：CLI 工具安装](#2-环境要求cli-工具安装)
3. [项目关联：edgeone makers link](#3-项目关联edgeone-makers-link)
4. [本地开发：edgeone makers dev](#4-本地开发edgeone-makers-dev)
5. [部署：edgeone makers deploy](#5-部署edgeone-makers-deploy)
6. [makers dev 与 npm run dev 的区别](#6-makers-dev-与-npm-run-dev-的区别)
7. [环境变量配置](#7-环境变量配置)
8. [常见问题排查](#8-常见问题排查)  
---
## 🚀 EdgeOne Makers 完整配置指南 - 1. 概述

EdgeOne Makers 是 Vibe Cook 项目中 **AI Agent（选菜 Agent 与厨师 Agent）** 的运行时与部署平台。它提供了从**本地开发**到**云端部署**的一体化工作流，让开发者可以在本地同时调试 **Next.js Web 应用**与 **AI Agent**，并通过一条命令完成云端发布。  
本文档面向 **Vibe Cook 的开发者**，完整覆盖 Makers 的安装、关联、开发、部署与环境变量配置。  
### 1.1 Makers 在 Vibe Cook 中的角色  
```mermaid
flowchart LR
subgraph "本地开发环境"
A[Web 应用<br/>Next.js 16] -->|HTTP 请求| B["Agent 运行时<br/>(EdgeOne Makers)"]
B -->|AI 响应| A
end

subgraph "云端部署环境"
C[Web 应用<br/>静态/Node] -->|请求| D["Agent 服务<br/>(Makers 部署)"]
D -->|AI 响应| C
end

E["后端 API<br/>FastAPI + SQLite"] -->|菜谱数据| A
E -->|菜谱数据| C
```  
> 📌 **核心价值**：Makers 让 AI Agent 与 Web 应用**共享同一套开发环境**，避免"本地 Web + 远端 Agent"的割裂调试体验。  
---
## 🚀 EdgeOne Makers 完整配置指南 - 2. 环境要求：CLI 工具安装

### 2.1 前置条件  
| 依赖项 | 版本要求 | 说明 |
| :--- | :--- | :--- |
| Node.js | ≥ 18 | Next.js 16 要求 |
| npm / pnpm / yarn | 任意 | 包管理器 |
| EdgeOne Makers CLI | 最新版 | 通过 `npx` 调用，无需全局安装 |  
### 2.2 安装方式  
Makers CLI 通过 `npx` 按需调用，**无需全局安装**：  
```bash
# 直接使用（推荐，自动拉取最新版）
npx edgeone makers --help
```  
如需固定版本，可在 `package.json` 中添加依赖：  
```bash
npm install -D edgeone-makers-cli
```  
安装完成后验证：  
```bash
npx edgeone makers --version
```  
> ⚠️ **提示**：首次运行 `npx` 会提示确认安装，输入 `y` 即可。  
---
## 🚀 EdgeOne Makers 完整配置指南 - 3. 项目关联：edgeone makers link

### 3.1 作用  
`edgeone makers link` 将本地项目与 **EdgeOne Makers 云端项目**建立关联，生成关联标识（Project ID），供后续 `dev` 与 `deploy` 命令使用。  
### 3.2 执行流程  
```bash
# 在项目根目录执行
npx edgeone makers link
```  
执行后：  
1. 检测当前目录是否为 Next.js 项目（存在 `package.json` 与 `next.config.*`）
2. 引导登录 EdgeOne 账号（若未登录）
3. 选择或新建 Makers 项目
4. 生成 `.makers` 配置文件（含项目 ID）  
### 3.3 关联结果  
关联成功后，项目根目录将出现：  
```
.makers/
└── config.json        # 包含 projectId、环境标识等
```  
### 3.4 时序图  
```mermaid
sequenceDiagram
participant "Dev"
participant "CLI"
participant "EdgeOne-Cloud"

"Dev"->>CLI: npx edgeone makers link
activate CLI
CLI->>CLI: 检测 Next.js 项目结构
CLI->>EdgeOne-Cloud: 请求登录（OAuth/Token）
EdgeOne-Cloud-->>CLI: 返回凭证
CLI->>EdgeOne-Cloud: 创建/选择 Makers 项目
EdgeOne-Cloud-->>CLI: 返回 projectId
CLI->>Dev: 写入 .makers/config.json
deactivate CLI
```  
---

## 🚀 EdgeOne Makers 完整配置指南 - 4. 本地开发：edgeone makers dev

### 4.1 作用  
**同时拉起 Web 应用与 Agent 运行时**，提供完整的本地开发环境。  
### 4.2 启动命令  
```bash
# 项目根目录
npx edgeone makers dev
```  
### 4.3 启动后的架构  
```mermaid
flowchart TD
subgraph "makers dev 启动的完整环境"
A["Next.js Dev Server<br/>localhost:3000"]
B["Makers Agent 运行时<br/>本地端口（内部）"]

A -->|请求 /api/agents/*| B
B -->|AI 推理结果| A
end

C["后端 API<br/>localhost:8000"] -->|菜谱数据| A
```  
| 组件 | 地址 | 说明 |
| :--- | :--- | :--- |
| Web 应用 | `http://localhost:3000` | Next.js Dev Server，支持 HMR |
| Agent 运行时 | 内部端口 | 处理 AI 选菜 / 厨师问答请求 |  
> ✅ **最佳实践**：先启动后端（`http://localhost:8000`），再运行 `makers dev`，确保 AI 功能可访问真实菜谱数据。  
---
## 🚀 EdgeOne Makers 完整配置指南 - 5. 部署：edgeone makers deploy

### 5.1 部署流程  
```bash
# 1. 构建生产版本
npm run build

# 2. 部署到 Makers
npx edgeone makers deploy
```  
### 5.2 部署架构  
```mermaid
flowchart LR
subgraph "EdgeOne Makers Cloud"
A["静态资源<br/>(HTML/CSS/JS)"]
B["Agent 服务<br/>(无服务器函数)"]
end

subgraph "本地仓库"
C["Next.js 构建产物"]
D["Agent 代码"]
end

C -->|上传| A
D -->|上传| B

E["用户浏览器"] -->|访问| A
E -->|AI 请求| B
```  
| 步骤 | 命令 | 说明 |
| :--- | :--- | :--- |
| 1 | `npm run build` | 生成 Next.js 生产构建 |
| 2 | `npx edgeone makers deploy` | 将 Web 与 Agent 一并部署到云端 |  
> ⚠️ **提示**：部署前确保已执行 `edgeone makers link` 完成项目关联。  
---
## 🚀 EdgeOne Makers 完整配置指南 - 6. makers dev 与 npm run dev 的区别

这是配置中最容易混淆的部分，下表明确区分：  
| 对比项 | `npm run dev` | `npx edgeone makers dev` |
| :--- | :--- | :--- |
| **Web 应用** | ✅ 启动 | ✅ 启动 |
| **Agent 运行时** | ❌ 不启动 | ✅ 启动 |
| **AI 功能**（选菜/厨师） | ❌ 不可用 | ✅ 可用 |
| **适用场景** | 纯前端 UI 调试 | 全功能开发（含 AI） |
| **HMR 热更新** | ✅ | ✅ |  
### 6.1 只运行 `npm run dev` 时的情况  
当只执行 `npm run dev` 时：  
- **Web 页面**正常渲染
- **AI Agent 功能**（首页选菜 Agent、详情/烹饪页厨师 Agent）**不可用**，相关接口将返回错误或降级提示  
```mermaid
stateDiagram-v2
[*] --> 运行npm: 执行 npm run dev
运行npm --> Web可用: 页面正常渲染
运行npm --> AI不可用: 无Agent运行时
Web可用 --> [*]
AI不可用 --> [*]

[*] --> 运行makers: 执行 npx edgeone makers dev
运行makers --> Web可用: 页面正常渲染
运行makers --> AI可用: Agent运行时已启动
Web可用 --> [*]
AI可用 --> [*]
```  
> 💡 **建议**：日常开发请使用 `npx edgeone makers dev`，避免"页面看着正常但 AI 功能失效"的困惑。  
---

## 🚀 EdgeOne Makers 完整配置指南 - 7. 环境变量配置

### 7.1 变量总览  
| 变量名 | 前缀 | 作用域 | 说明 |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | `NEXT_PUBLIC_` | 浏览器 + 服务端 | 后端 API 地址 |
| `NEXT_PUBLIC_USE_MOCK` | `NEXT_PUBLIC_` | 浏览器 + 服务端 | 是否走内置 mock 数据 |
| `NEXT_PUBLIC_RECIPE_AGENT_URL` | `NEXT_PUBLIC_` | 浏览器 + 服务端 | Agent 分域部署时的 URL |
| `AI_GATEWAY_*` | `AI_GATEWAY_` | **仅服务端** | Makers Agent 网关配置 |  
### 7.2 AI_GATEWAY_* 配置（仅 EdgeOne Makers 使用）  
**关键规则**：`AI_GATEWAY_*` 系列变量**禁止**添加 `NEXT_PUBLIC_` 前缀。  
```bash
# .env.local（示例）

# 后端 API
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1

# 无后端时启用 mock
# NEXT_PUBLIC_USE_MOCK=true

# Agent 网关（仅服务端，不要加 NEXT_PUBLIC_）
AI_GATEWAY_BASE_URL=https://your-gateway.example.com
AI_GATEWAY_API_KEY=your-secret-key
```  
| 变量 | 用途 | 是否可加 `NEXT_PUBLIC_` |
| :--- | :--- | :---: |
| `AI_GATEWAY_BASE_URL` | Agent 网关地址 | ❌ 禁止 |
| `AI_GATEWAY_API_KEY` | 网关鉴权密钥 | ❌ 禁止 |
| 其他 `AI_GATEWAY_*` 变体 | 按 Makers 文档扩展 | ❌ 禁止 |  
> 🔒 **安全原因**：`AI_GATEWAY_*` 包含敏感凭证（如 API Key），若添加 `NEXT_PUBLIC_` 前缀会被**打包进浏览器端 JS**，造成密钥泄露。  
### 7.3 NEXT_PUBLIC_RECIPE_AGENT_URL 的设置  
该变量用于 **Agent 分域部署**场景：  
- **同域部署**（默认）：Agent 与 Web 在同一个域下，**留空即可**
- **分域部署**：Agent 部署在不同子域，需显式填写  
```bash
# 同域部署（留空）
NEXT_PUBLIC_RECIPE_AGENT_URL=

# 分域部署（示例）
NEXT_PUBLIC_RECIPE_AGENT_URL=https://agents.corerevive.cn
```  
```mermaid
flowchart LR
subgraph "同域部署"
A["Web 应用<br/>cook.corerevive.cn"] -->|同域| B["Agent<br/>cook.corerevive.cn/agents"]
end

subgraph "分域部署"
C["Web 应用<br/>cook.corerevive.cn"] -->|跨域| D["Agent<br/>agents.corerevive.cn"]
E["NEXT_PUBLIC_RECIPE_AGENT_URL<br/>= https://agents.corerevive.cn"]
end
```  
### 7.4 完整 .env.local 配置示例  
```bash
# ========== 基础配置 ==========
# 后端 API（本地开发指向本地后端）
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1

# 无后端时启用 mock
# NEXT_PUBLIC_USE_MOCK=true

# ========== Agent 配置 ==========
# 同域部署留空；分域部署填写完整 URL
NEXT_PUBLIC_RECIPE_AGENT_URL=

# Agent 网关（仅服务端，禁止加 NEXT_PUBLIC_）
AI_GATEWAY_BASE_URL=https://makers-gateway.example.com
AI_GATEWAY_API_KEY=your-secret-key-here
```  
### 7.5 配置加载优先级  
```mermaid
flowchart TD
A[.env.local] --> B{存在 NEXT_PUBLIC_API_URL?}
B -->|是| C[使用 .env.local 值]
B -->|否| D[使用 .env.example 默认值]
C --> E[应用启动]
D --> E
```  
---
## 🚀 EdgeOne Makers 完整配置指南 - 8. 常见问题排查

### 8.1 AI 功能不可用  
| 症状 | 可能原因 | 解决方案 |
| :--- | :--- | :--- |
| 页面正常但选菜/厨师无响应 | 只运行了 `npm run dev` | 改用 `npx edgeone makers dev` |
| Agent 请求 404 | 未执行 `edgeone makers link` | 先关联项目 |
| 云端 AI 失效 | 未配置 `AI_GATEWAY_*` | 检查 `.env.local`，确认无 `NEXT_PUBLIC_` 前缀 |  
### 8.2 部署失败  
| 症状 | 可能原因 | 解决方案 |
| :--- | :--- | :--- |
| `deploy` 提示未关联 | 缺少 `.makers/config.json` | 执行 `npx edgeone makers link` |
| 构建失败 | Node 版本过低 | 升级至 Node 18+ |  
### 8.3 调试建议  
```bash
# 查看 Agent 运行时日志（makers dev 模式下）
npx edgeone makers dev --verbose

# 验证环境变量是否生效（服务端）
npx edgeone makers env
```  
---

## 🚀 EdgeOne Makers 完整配置指南 - 9. 总结

| 命令/变量 | 关键要点 |
| :--- | :--- |
| `npx edgeone makers link` | 首次必须执行，建立云端项目关联 |
| `npx edgeone makers dev` | **完整开发环境**，同时拉起 Web + Agent |
| `npm run dev` | 仅 Web，**无 AI 功能** |
| `npx edgeone makers deploy` | 先 `npm run build`，再部署 |
| `AI_GATEWAY_*` | **禁止**加 `NEXT_PUBLIC_`，避免密钥泄露 |
| `NEXT_PUBLIC_RECIPE_AGENT_URL` | 同域留空，分域填写 Agent URL |  
**下一步建议**：
1. 首次开发前先执行 `npx edgeone makers link` 完成关联
2. 日常开发统一使用 `npx edgeone makers dev`
3. 部署前检查 `.env.local` 中 `AI_GATEWAY_*` 是否正确配置  
---
## 🚀 EdgeOne Makers 完整配置指南 - 参考源文件

- [README.md](../../README.md) — 项目说明文档，包含 Makers 相关命令与环境变量说明
- [package.json](../../package.json) — 项目依赖与脚本定义
- [.env.example](../../.env.example) — 环境变量模板