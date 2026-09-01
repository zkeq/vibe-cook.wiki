
# EdgeOne Makers 部署指南
## EdgeOne Makers 部署指南 - 📋 目录

1. [概述](#概述)
2. [部署前置条件](#部署前置条件)
3. [Makers 部署流程](#makers-部署流程)
- [3.1 仓库连接到 Makers 项目](#31-仓库连接到-makers-项目)
- [3.2 配置 AI_GATEWAY_* 环境变量](#32-配置-ai_gateway-环境变量)
- [3.3 执行部署命令](#33-执行部署命令)
- [3.4 验证部署结果](#34-验证部署结果)
4. [Makers 部署与标准 Node 部署的区别](#makers-部署与标准-node-部署的区别)
5. [域名分配](#域名分配)
6. [环境变量管理方式](#环境变量管理方式)
7. [部署后验证步骤](#部署后验证步骤)
8. [常见问题排查](#常见问题排查)
9. [总结](#总结)  
---
## EdgeOne Makers 部署指南 - 概述

**EdgeOne Makers** 是腾讯云 EdgeOne 提供的全栈应用部署平台，支持将 Next.js 应用与 AI Agent 运行时一起部署。对于 Vibe Cook 项目，Makers 部署不仅承载 Web 前端，还承载了两个 AI Agent（选菜 Agent 和厨师 Agent），因此 Makers 部署是生产环境的标准方式。  
本文档详细说明 Vibe Cook 项目在 EdgeOne Makers 上的完整部署流程，包括仓库连接、环境变量配置、部署命令执行、结果验证、常见问题排查等环节。  
---
## EdgeOne Makers 部署指南 - 部署前置条件

在开始部署之前，需要确保以下条件已满足：  
| 前置条件 | 说明 |
| --- | --- |
| **EdgeOne Makers 账号** | 需要在腾讯云 EdgeOne Makers 平台注册并登录 |
| **CLI 工具** | 已安装 `edgeone makers` 命令行工具，支持 `link`、`dev`、`deploy` 等子命令 |
| **Git 仓库** | Vibe Cook 代码仓库已推送到 Git 平台（GitHub 等） |
| **后端服务** | 后端服务（vibe-cook-backend）已部署并可通过公网访问 |
| **Node.js 环境** | 本地开发环境已安装 Node.js（建议 v18+） |  
---

## EdgeOne Makers 部署指南 - Makers 部署流程

### 3.1 仓库连接到 Makers 项目  
第一步是将 Vibe Cook 的 Git 仓库连接到 EdgeOne Makers 平台的项目中。  
**操作步骤：**  
1. 在 EdgeOne Makers 控制台中创建一个新项目（或选择已有项目）；
2. 在项目设置中选择「关联 Git 仓库」，授权访问 Vibe Cook 的代码仓库；
3. 指定需要部署的分支（通常为 `main` 或 `master`）。  
**使用 CLI 连接：**  
```bash
# 进入项目目录
cd vibe-cook

# 将当前目录关联到 Makers 项目
edgeone makers link
```  
执行 `edgeone makers link` 后，CLI 会引导你完成项目选择或创建，并在本地生成 Makers 项目配置文件（通常为 `makers.json` 或 `.makersrc`）。  
**验证连接：**  
```bash
# 查看当前关联的项目信息
edgeone makers status
```  
连接成功后，本地代码与 Makers 项目建立了映射关系，后续的 `dev` 和 `deploy` 命令都会基于此关联执行。  
---  
### 3.2 配置 AI_GATEWAY_* 环境变量  
Vibe Cook 中的 AI Agent（选菜 Agent 和厨师 Agent）通过 EdgeOne Makers 的 AI Gateway 与 LLM 模型通信。需要在 Makers 项目中配置 `AI_GATEWAY_*` 系列环境变量。  
**关键环境变量：**  
| 变量名 | 说明 | 示例值 |
| --- | --- | --- |
| `AI_GATEWAY_API_KEY` | AI Gateway 的 API 密钥，用于身份认证 | `your-api-key-here` |
| `AI_GATEWAY_BASE_URL` | AI Gateway 的服务地址 | `https://ai-gateway.example.com` |
| `AI_GATEWAY_MODEL` | 使用的模型名称 | `gpt-4o-mini` 或 `deepseek-chat` |
| `AI_GATEWAY_PROVIDER` | 模型提供商 | `openai`、`anthropic`、`deepseek` 等 |  
> ⚠️ **重要警告**：`AI_GATEWAY_*` 变量**不要**添加 `NEXT_PUBLIC_` 前缀。这些变量仅在 Makers 的 Agent 运行时（服务端）中使用，不会暴露到浏览器端。带有 `NEXT_PUBLIC_` 前缀的变量会被 Next.js 内联到客户端 bundle 中，导致 API 密钥泄露。  
**配置方式（控制台）：**  
1. 在 Makers 项目控制台的「环境变量」页面；
2. 添加上述环境变量及其值；
3. 保存后，环境变量会自动注入到部署的 Agent 运行时中。  
**配置方式（CLI）：**  
```bash
# 通过 CLI 设置环境变量
edgeone makers env set AI_GATEWAY_API_KEY your-api-key-here
edgeone makers env set AI_GATEWAY_BASE_URL https://ai-gateway.example.com
edgeone makers env set AI_GATEWAY_MODEL gpt-4o-mini
edgeone makers env set AI_GATEWAY_PROVIDER openai
```  
---  
### 3.3 执行部署命令  
配置完成后，执行部署命令将代码推送到 Makers 平台。  
**部署命令：**  
```bash
# 在项目根目录执行
edgeone makers deploy
```  
**部署流程：**  
1. CLI 会先进行本地构建检查（读取 `package.json` 中的构建脚本）；
2. 将代码推送到 Makers 平台；
3. Makers 平台执行远程构建（安装依赖、执行 `npm run build`）；
4. 构建成功后，将产物部署到 EdgeOne 边缘节点；
5. 同时启动 Agent 运行时，注入 `AI_GATEWAY_*` 环境变量。  
**部署选项：**  
```bash
# 指定环境
edgeone makers deploy --env production

# 指定分支
edgeone makers deploy --branch main

# 跳过构建（如果已在本地构建）
edgeone makers deploy --skip-build
```  
> 💡 **提示**：`edgeone makers deploy` 会同时拉起 Web 应用和 Agent 运行时。只跑 `npm run dev` 不会启动 Makers 运行时。  
---  
### 3.4 验证部署结果  
部署完成后，验证部署是否成功。  
**验证步骤：**  
1. **检查部署状态：**  
```bash
edgeone makers status
```  
该命令会显示部署状态、部署版本、分配域名等信息。  
2. **访问分配的应用域名：**  
Makers 部署完成后，会为应用分配一个默认域名（如 `https://xxx.makers.edgeone.app`），在浏览器中访问该域名。  
3. **验证首页加载：**  
首页应正常显示食谱墙，且能正常加载菜谱数据（需后端服务可用）。  
4. **验证 AI 功能：**  
进入 AI 选菜页面或详情页的 AI 厨师对话，测试 Agent 是否正常响应。  
---

## EdgeOne Makers 部署指南 - Makers 部署与标准 Node 部署的区别

| 对比维度 | Makers 部署 | 标准 Node 部署 |
| --- | --- | --- |
| **Agent 运行时** | ✅ 内置 Agent 运行时，支持选菜 Agent 和厨师 Agent | ❌ 仅部署 Web 应用，无 Agent 运行时 |
| **AI Gateway** | ✅ 内置 AI Gateway，自动连接 LLM 模型 | ❌ 无 AI Gateway 支持 |
| **部署方式** | `edgeone makers deploy` | `npm run build` + 部署到 Node 服务器 |
| **构建环境** | Makers 平台远程构建 | 本地或 CI/CD 构建 |
| **域名分配** | Makers 自动分配 `.makers.edgeone.app` 域名 | 需自行配置域名和 DNS |
| **边缘计算** | ✅ 部署到 EdgeOne 边缘节点，全球加速 | ❌ 通常部署在单一地域 |
| **环境变量** | 在 Makers 控制台/CLI 管理，自动注入 | 在服务器环境或 `.env` 文件管理 |
| **AI Agent 配置** | 需配置 `AI_GATEWAY_*` 变量 | 无 Agent，无需配置 |
| **回滚** | Makers 控制台支持版本回滚 | 需手动回滚代码 |  
```mermaid
flowchart TD
subgraph "Makers 部署"
A["edgeone makers deploy"] --> B["远程构建<br/>(npm run build)"]
B --> C["部署 Web 应用<br/>到边缘节点"]
B --> D["启动 Agent 运行时<br/>(选菜/厨师 Agent)"]
C --> E["分配域名<br/>xxx.makers.edgeone.app"]
D --> F["注入 AI_GATEWAY_*<br/>环境变量"]
E --> G["用户访问 Web"]
F --> H["Agent 连接 LLM"]
end

subgraph "标准 Node 部署"
I["npm run build"] --> J["部署到 Node 服务器"]
J --> K["配置服务器环境"]
K --> L["用户访问 Web"]
end

G --> M["前端调用 API<br/>获取菜谱数据"]
H --> N["Agent 提供<br/>选菜/厨师服务"]
```  
**文字说明：**  
- **Makers 部署**：一条命令 `edgeone makers deploy` 完成 Web 应用和 Agent 运行时的双重重部署。Web 应用部署到 EdgeOne 边缘节点实现全球加速，Agent 运行时注入 `AI_GATEWAY_*` 环境变量后自动连接 LLM 模型。部署完成后自动分配域名。
- **标准 Node 部署**：仅部署 Web 应用本身。需要手动执行 `npm run build`，然后自行部署到 Node.js 服务器，自行配置域名、环境变量和反向代理。AI Agent 功能无法使用。  
---
## EdgeOne Makers 部署指南 - 域名分配

### Makers 自动分配的域名  
Makers 部署完成后，会自动为应用分配一个域名，格式通常为：  
```
https://<project-name>-<environment>.makers.edgeone.app
```  
例如：  
```
https://vibe-cook-production.makers.edgeone.app
```  
### 自定义域名  
如果需要使用自定义域名，可以在 Makers 控制台的「域名管理」中配置：  
1. 添加自定义域名（如 `cook.corerevive.cn`）；
2. 按照提示在域名服务商处配置 CNAME 解析，指向 Makers 提供的目标地址；
3. 等待 DNS 生效（通常几分钟）；
4. 配置 HTTPS 证书（Makers 支持自动申请和续期证书）。  
```mermaid
sequenceDiagram
participant "User" as 用户
participant "DNS" as DNS服务器
participant "EdgeOne" as EdgeOne Makers
participant "Agent-Runtime" as Agent运行时

"User"->>"DNS": 请求 cook.corerevive.cn
"DNS"-->>"EdgeOne": CNAME 解析到 makers 域名
"EdgeOne"-->>"User": 返回 Web 应用页面
"User"->>"EdgeOne": 请求 AI 功能（选菜/厨师）
"EdgeOne"->>"Agent-Runtime": 转发 Agent 请求
"Agent-Runtime"->>"Agent-Runtime": 注入 AI_GATEWAY_* 配置
"Agent-Runtime"-->>"EdgeOne": 返回 Agent 响应
"EdgeOne"-->>"User": 返回 AI 结果
```  
**文字说明：**  
1. 用户访问自定义域名（如 `cook.corerevive.cn`）；
2. DNS 服务器通过 CNAME 记录将请求解析到 Makers 分配的域名；
3. EdgeOne 边缘节点接收请求并返回 Web 应用页面；
4. 用户触发 AI 功能时，请求被转发到 Makers 的 Agent 运行时；
5. Agent 运行时使用 `AI_GATEWAY_*` 环境变量配置连接 LLM 模型；
6. Agent 响应经过 EdgeOne 返回给用户。  
---

## EdgeOne Makers 部署指南 - 环境变量管理方式

### 变量分类  
Vibe Cook 项目的环境变量分为两类：  
| 类别 | 前缀 | 作用域 | 示例 |
| --- | --- | --- | --- |
| **前端变量** | `NEXT_PUBLIC_` | 浏览器端（客户端） | `NEXT_PUBLIC_API_URL`、`NEXT_PUBLIC_USE_MOCK`、`NEXT_PUBLIC_RECIPE_AGENT_URL` |
| **Agent 变量** | `AI_GATEWAY_*` | 服务端（Agent 运行时） | `AI_GATEWAY_API_KEY`、`AI_GATEWAY_BASE_URL`、`AI_GATEWAY_MODEL`、`AI_GATEWAY_PROVIDER` |  
### 管理方式  
**1. 本地开发（`.env.local`）：**  
```bash
# 前端变量 - 会被 Next.js 内联到客户端
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_USE_MOCK=true
NEXT_PUBLIC_RECIPE_AGENT_URL=  # 同域留空

# AI_GATEWAY_* 变量 - 仅 Makers 使用
# AI_GATEWAY_API_KEY=your-key
# AI_GATEWAY_BASE_URL=your-base-url
```  
**2. Makers 项目（控制台/CLI）：**  
在 Makers 控制台的「环境变量」页面或通过 CLI 设置：  
```bash
# 设置 Agent 变量
edgeone makers env set AI_GATEWAY_API_KEY your-api-key-here
edgeone makers env set AI_GATEWAY_BASE_URL https://ai-gateway.example.com
edgeone makers env set AI_GATEWAY_MODEL gpt-4o-mini
edgeone makers env set AI_GATEWAY_PROVIDER openai

# 查看已设置的变量
edgeone makers env list

# 删除变量
edgeone makers env unset AI_GATEWAY_MODEL
```  
> ⚠️ **重要警告**：`AI_GATEWAY_*` 变量**不要**加 `NEXT_PUBLIC_` 前缀。带有 `NEXT_PUBLIC_` 前缀的变量会被 Next.js 内联到客户端 bundle 中，导致 API 密钥泄露到浏览器端。  
### 变量优先级  
```
Makers 控制台/CLI 设置的变量  >  .env.production  >  .env.local  >  默认值
```  
---
## EdgeOne Makers 部署指南 - 部署后验证步骤

### 5.1 Web 应用验证  
| 验证项 | 预期结果 | 操作方式 |
| --- | --- | --- |
| **首页加载** | 食谱墙正常显示，封面、难度、时长、分类可见 | 访问分配的域名 |
| **搜索功能** | 顶部搜索框可正常搜索菜谱 | 输入菜名关键词 |
| **全解图** | 菜谱详情页显示原料、工具、步骤总览 | 点击任意菜谱卡片 |
| **烹饪模式** | 全屏单步引导、计时器、完成打勾正常 | 点击「开始做饭」 |
| **购物清单** | 按菜生成购物清单，份量可缩放 | 进入购物清单页面 |
| **数据加载** | 菜谱数据从后端 API 正常加载 | 检查网络请求 |  
### 5.2 AI 功能验证  
**选菜 Agent：**  
1. 进入首页的「AI 选菜」入口；
2. 输入冰箱里有的食材，如「鸡蛋、番茄、洋葱」；
3. 预期结果：Agent 返回推荐的菜谱列表。  
**厨师 Agent：**  
1. 进入菜谱详情页或烹饪模式页面；
2. 打开 AI 厨师对话；
3. 提问如「火候怎么控制？」「没有生抽可以替代吗？」；
4. 预期结果：Agent 结合当前菜谱上下文给出合理的回答。  
```mermaid
flowchart TD
A[部署完成] --> B{验证 Web 应用}
B -->|正常| C{验证 AI 功能}
B -->|异常| D[排查问题]
C -->|正常| E["✅ 部署成功"]
C -->|异常| F["排查 AI 配置"]
D --> G["查看部署日志<br/>检查环境变量<br/>检查后端连接"]
F --> H["检查 AI_GATEWAY_* 变量<br/>检查 Agent 运行时状态"]
```  
**文字说明：**  
部署后验证分两条路径：Web 应用验证和 AI 功能验证。Web 应用异常时排查部署日志、环境变量和后端连接；AI 功能异常时重点检查 `AI_GATEWAY_*` 变量配置和 Agent 运行时状态。  
---

## EdgeOne Makers 部署指南 - 常见问题排查

### 问题 1：部署失败，构建报错  
**现象：** `edgeone makers deploy` 执行后，远程构建失败。  
**排查步骤：**  
| 检查项 | 操作 |
| --- | --- |
| 本地构建 | 执行 `npm run build` 确认本地构建通过 |
| Node 版本 | 确认 Makers 平台 Node 版本与本地一致（建议 Node 18+） |
| 依赖安装 | 确认 `package-lock.json` 已提交到仓库 |
| 构建日志 | 在 Makers 控制台查看构建日志，定位具体错误 |  
**解决方案：**  
```bash
# 确保 lock 文件已提交
git add package-lock.json
git commit -m "chore: add package-lock.json"

# 重新部署
edgeone makers deploy
```  
### 问题 2：AI 功能无响应或报错  
**现象：** AI 选菜/厨师 Agent 无响应、超时或返回错误。  
**排查步骤：**  
| 检查项 | 操作 |
| --- | --- |
| `AI_GATEWAY_*` 变量 | 执行 `edgeone makers env list` 确认变量已设置 |
| API 密钥有效性 | 确认 `AI_GATEWAY_API_KEY` 有效且未过期 |
| 模型可用性 | 确认 `AI_GATEWAY_MODEL` 指定的模型在提供商处可用 |
| Agent 运行时 | 执行 `edgeone makers status` 确认 Agent 运行时正常运行 |
| 后端连接 | 确认 `NEXT_PUBLIC_API_URL` 指向的后端服务可访问 |  
**解决方案：**  
```bash
# 重新设置环境变量
edgeone makers env set AI_GATEWAY_API_KEY new-key
edgeone makers env set AI_GATEWAY_MODEL gpt-4o-mini

# 重新部署使配置生效
edgeone makers deploy
```  
### 问题 3：API 密钥泄露到浏览器  
**现象：** 在浏览器 DevTools 的 Network 面板中能看到 API 密钥。  
**原因：** `AI_GATEWAY_*` 变量被错误添加了 `NEXT_PUBLIC_` 前缀，Next.js 将其内联到了客户端 bundle。  
**解决方案：**  
1. 检查 `.env.local` 文件，移除 `NEXT_PUBLIC_AI_GATEWAY_*` 变量；
2. 在 Makers 控制台重新设置不带前缀的 `AI_GATEWAY_*` 变量；
3. 重新部署。  
### 问题 4：访问域名返回 404 或 502  
**现象：** 访问分配的域名返回 404 Not Found 或 502 Bad Gateway。  
**排查步骤：**  
| 检查项 | 操作 |
| --- | --- |
| 部署状态 | 执行 `edgeone makers status` 确认部署成功 |
| 路由配置 | 确认 Next.js App Router 的页面路径正确 |
| 后端连接 | 确认后端服务 CORS 配置允许前端域名访问 |
| 自定义域名 | 确认 DNS 解析已生效（如配置了自定义域名） |  
### 问题 5：本地开发时 AI 功能不可用  
**现象：** `npm run dev` 启动后，AI 功能不可用。  
**原因：** 本地 `npm run dev` 不会启动 Makers 运行时。AI Agent 需要 Makers 运行时才能工作。  
**解决方案：**  
```bash
# 使用 makers dev 同时拉起 Web 和 Agent
edgeone makers dev
```  
### 问题 6：环境变量修改后未生效  
**现象：** 修改 `AI_GATEWAY_*` 变量后，AI 功能仍使用旧配置。  
**原因：** 环境变量修改后需要重新部署才能生效。  
**解决方案：**  
```bash
# 修改环境变量后重新部署
edgeone makers env set AI_GATEWAY_MODEL gpt-4o-mini
edgeone makers deploy
```  
---

## EdgeOne Makers 部署指南 - 总结

### 关键要点  
| 要点 | 说明 |
| --- | --- |
| **部署命令** | `edgeone makers link` → 配置 `AI_GATEWAY_*` → `edgeone makers deploy` |
| **核心区别** | Makers 部署包含 Agent 运行时，标准 Node 部署仅 Web 应用 |
| **域名分配** | Makers 自动分配 `.makers.edgeone.app` 域名，支持自定义域名 |
| **环境变量** | `NEXT_PUBLIC_*` 走客户端，`AI_GATEWAY_*` 走服务端（不加前缀） |
| **验证方式** | Web 应用验证 + AI 功能验证（选菜/厨师 Agent） |  
### 部署流程图  
```mermaid
flowchart TD
subgraph "部署准备"
A["git clone vibe-cook"] --> B["cp .env.example .env.local"]
B --> C["配置 NEXT_PUBLIC_API_URL<br/>指向已部署的后端"]
end

subgraph "Makers 部署"
D["edgeone makers link<br/>(连接仓库)"] --> E["配置 AI_GATEWAY_* 变量"]
E --> F["edgeone makers deploy"]
F --> G["自动分配域名<br/>xxx.makers.edgeone.app"]
end

subgraph "部署后验证"
H["访问域名"] --> I["验证 Web 页面"]
I --> J["验证 AI 选菜 Agent"]
J --> K["验证 AI 厨师 Agent"]
end

C --> D
G --> H
```  
**文字说明：**  
部署流程分为三个阶段：**部署准备**（配置本地环境和后端连接）→ **Makers 部署**（连接仓库、配置 Agent 变量、执行部署命令、自动分配域名）→ **部署后验证**（验证 Web 页面、选菜 Agent 和厨师 Agent 功能）。  
### 参考源文件  
```
项目 README：
- [README.md](https://github.com/zkeq/vibe-cook/blob/main/README.md)

部署相关章节（README.md 中的原始内容）：
- [README.md#L65-L90](https://github.com/zkeq/vibe-cook/blob/main/README.md#L65-L90) - 本地开发和环境变量说明
- [README.md#L91-L104](https://github.com/zkeq/vibe-cook/blob/main/README.md#L91-L104) - AI Agent 说明
- [README.md#L105-L116](https://github.com/zkeq/vibe-cook/blob/main/README.md#L105-L116) - 部署说明和许可信息
```  
### 后续建议  
1. **配置 CI/CD 流水线**：将 `edgeone makers deploy` 集成到 CI/CD 中，实现代码推送后自动部署；
2. **配置自定义域名**：为生产环境配置正式域名（如 `cook.corerevive.cn`），提升用户体验；
3. **监控 AI 功能**：为 AI Agent 增加日志和监控，便于及时发现和排查问题；
4. **回滚机制**：熟悉 Makers 控制台的版本回滚功能，确保发布异常时可快速回退；
5. **多环境管理**：为开发、测试、生产环境配置不同的 Makers 项目和 `AI_GATEWAY_*` 变量。