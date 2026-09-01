
# 🤖 Vibe Cook 双 Agent 工作流程详解
## 🤖 Vibe Cook 双 Agent 工作流程详解 - 目录

1. [系统概览](#1-系统概览)
2. [选菜 Agent 完整工作流程](#2-选菜-agent-完整工作流程)
3. [厨师 Agent 完整工作流程](#3-厨师-agent-完整工作流程)
4. [上下文管理与多轮对话状态维护](#4-上下文管理与多轮对话状态维护)
5. [超时与错误处理机制](#5-超时与错误处理机制)
6. [前端对话界面展示](#6-前端对话界面展示)
7. [总结](#7-总结)  
---
## 🤖 Vibe Cook 双 Agent 工作流程详解 - 1. 系统概览

Vibe Cook 包含两个独立的 AI Agent，均基于 **EdgeOne Makers** 平台部署，通过 Server-Sent Events（SSE）流式协议与前端通信：  
| Agent | 路由 | 核心功能 | 使用场景 |
| :--- | :--- | :--- | :--- |
| **选菜 Agent** | `/recipe-finder` | 根据用户输入的食材推荐菜谱 | 首页「AI 选菜」 |
| **厨师 Agent** | `/recipe-chef` | 结合当前菜谱上下文回答烹饪问题 | 详情页 / 烹饪模式 |  
```mermaid
flowchart TD
subgraph "前端 (Next.js)"
FinderUI["选菜Agent组件<br/>recipe-finder-agent.tsx"]
ChefUI["厨师Agent组件<br/>recipe-agent.tsx"]
end

subgraph "Agent运行时层 (EdgeOne Makers)"
FinderAgent["选菜Agent服务端<br/>agents/recipe-finder/index.ts"]
ChefAgent["厨师Agent服务端<br/>agents/recipe-chef/index.ts"]
end

subgraph "外部依赖"
LLM["AI Gateway LLM<br/>@makers/deepseek-v4-flash"]
RecipeAPI["菜谱后端API<br/>RECIPE_API_BASE_URL"]
end

FinderUI -->|"POST /recipe-finder<br/>SSE流式响应"| FinderAgent
ChefUI -->|"POST /recipe-chef<br/>SSE流式响应"| ChefAgent

FinderAgent -->|"1. 规划调用"| LLM
FinderAgent -->|"2. 检索真实菜谱"| RecipeAPI
FinderAgent -->|"3. 推荐生成调用"| LLM

ChefAgent -->|"结合菜谱上下文调用"| LLM
```  
### 技术架构分层  
```mermaid
flowchart TD
subgraph "表现层 (前端组件)"
C1["RecipeFinderAgent<br/>首页选菜弹窗"]
C2["RecipeAgent<br/>详情/烹饪弹窗"]
C3["RecipeCard<br/>推荐结果卡片"]
C4["AgentExecutionTrace<br/>执行轨迹展示"]
C5["AgentHistorySidebar<br/>历史会话侧边栏"]
end

subgraph "客户端服务层 (lib)"
S1["recipe-finder-agent.ts<br/>SSE客户端"]
S2["recipe-agent.ts<br/>SSE客户端"]
end

subgraph "状态管理层 (Zustand Store)"
ST1["recipe-finder-agent-store<br/>选菜会话持久化"]
ST2["recipe-agent-history-store<br/>厨师会话持久化"]
ST3["user-settings-store<br/>AI tips存储"]
end

subgraph "服务端Agent层"
A1["agents/recipe-finder/index.ts"]
A2["agents/recipe-chef/index.ts"]
end

C1 --> S1
C2 --> S2
S1 --> ST1
S2 --> ST2
S2 --> ST3
S1 --> A1
S2 --> A2
```  
---
## 🤖 Vibe Cook 双 Agent 工作流程详解 - 2. 选菜 Agent 完整工作流程

选菜 Agent 是一个**两阶段**的 Agent 系统：先用**规划器**理解用户意图，再用**检索器**查询真实菜谱库，最后用**推荐器**生成自然语言推荐。  
### 2.1 工作流程总览  
```mermaid
sequenceDiagram
participant "User" as 用户
participant "FinderUI" as 选菜Agent组件
participant "FinderClient" as recipe-finder-agent.ts
participant "FinderAgent" as 选菜Agent服务端
participant "PlannerLLM" as 规划LLM
participant "RecipeAPI" as 菜谱后端API
participant "FinalLLM" as 推荐LLM

User->>FinderUI: 输入食材/需求
FinderUI->>FinderClient: askRecipeFinderAgent(messages, conversationId)
FinderClient->>FinderAgent: POST /recipe-finder (SSE)

Note over FinderAgent: 阶段一 意图规划
FinderAgent->>PlannerLLM: 调用规划Prompt (temperature=0.2)
PlannerLLM-->>FinderAgent: 返回JSON检索计划
FinderAgent->>FinderAgent: 解析SearchPlan (action/ingredients/query)

alt action == "search"
Note over FinderAgent: 阶段二 工具调用
FinderAgent->>RecipeAPI: searchRecipes(plan) 多食材并行搜索
RecipeAPI-->>FinderAgent: 返回匹配的RecipeSummary[]
FinderAgent->>RecipeAPI: 获取每条菜谱详情
RecipeAPI-->>FinderAgent: 返回完整Recipe
FinderAgent->>FinderAgent: 按食材匹配率/难度/耗时排序

Note over FinderAgent: 阶段三 推荐生成
FinderAgent->>FinalLLM: 注入候选+finalPrompt (temperature=0.7, stream)
FinalLLM-->>FinderAgent: SSE流式输出Markdown+推荐JSON
FinderAgent-->>FinderClient: SSE trace/delta/complete事件
FinderClient-->>FinderUI: 流式更新UI (文本+轨迹+卡片)
else action == "clarify"
FinderAgent->>FinalLLM: 注入追问指令
FinalLLM-->>FinderAgent: 输出追问问题
FinderAgent-->>FinderClient: SSE delta事件
end
```  
### 2.2 阶段一：意图规划（Planner）  
服务端收到用户消息后，首先调用**规划 LLM**，使用专门的 `plannerPrompt` 将完整对话转换成一次结构化检索计划。  
**核心代码**：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L400-L412)  
```typescript
const plannerPrompt = `你是 Vibe Cook 的菜谱检索规划器。你只负责把完整对话转换成一次检索计划，不回答用户，不调用任何工具，不输出 DSML 或 XML。

只输出一个合法 JSON 对象，不使用 Markdown：
{"action":"search","query":"","ingredients":[],"category":"","maxDifficulty":3,"maxMinutes":60,"limit":8,"question":""}

J --> K["并行获取完整菜谱详情"]
K --> L["计算评分"]
L --> M["排序+截取limit"]
M --> N["返回RecipeToolResult[]"]
```  
**关键实现**：`searchRecipes()` 函数执行以下步骤：  
1. **多食材并行搜索**：对每个食材调用 `/recipes/search?q={term}` API，使用 `Promise.all` 并行发起请求，然后通过 `Map` 按 `recipe.id` 去重合并。参考：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L209-L221)  
2. **过滤条件**：按分类、难度、耗时三个维度过滤，最多保留 40 条候选。参考：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L231-L243)  
3. **获取完整详情**：并行获取每条候选的完整 `Recipe`（包含 `ingredients`、`tools` 等），用于后续食材匹配评分。参考：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L245-L253)  
4. **评分排序**：计算综合评分 `score = 食材匹配率×10 + 难度分 + 耗时分`，确保推荐结果最优。参考：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L256-L274)  
5. **降级策略**：如果新手搜索（`maxDifficulty: 2`）无结果，自动放宽到 `maxDifficulty: 3` 再次搜索。参考：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L517-L523)  
### 2.4 阶段三：推荐生成（Final LLM）  
检索完成后，Agent 将**候选菜谱列表注入系统消息**，调用最终 LLM 生成自然语言的推荐回复。  
**核心代码**：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L414-L427)  
```typescript
const finalPrompt = `你是 Vibe Cook 首页的选菜主厨。服务端已经替你完成了菜谱检索，你不能调用工具，也绝对不能输出 DSML、tool_calls、invoke 标签或内部参数。

工作规则：
- 如果收到"菜谱数据库候选"，正文可以重点比较最合适的 3–4 道，但末尾 JSON 必须包含全部候选，每个候选恰好一次，只能使用候选中的 recipeId。
- 优先选择用户已有食材覆盖率高、难度低、耗时短的菜...

最终回复协议：
1. 先输出自然、清楚的 Markdown 回复。
2. 末尾单独输出一行 @@VIBE_COOK_RECOMMENDATIONS@@
3. 随后输出 JSON 数组，不使用代码块：
[{"recipeId":"候选中的 ID","reason":"推荐原因","matchedIngredients":["已匹配食材"]}]
4. 追问时数组输出 []。`;
```  
最终调用使用 `temperature: 0.7` 并启用 `stream: true`，实现**流式输出**。Agent 服务端实时处理上游 SSE 流，执行以下关键操作：  
- **过滤 DSML 标签**：检测并移除 LLM 可能误输出的 `<invoke>`、`<call_tool>` 等工具调用标签
- **提取推荐标记**：当遇到 `@@VIBE_COOK_RECOMMENDATIONS@@` 标记后，将后续内容捕获到推荐缓冲区
- **转发 Markdown 正文**：通过 `delta` 事件实时转发给前端  
参考：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L600-L654)  
### 2.5 响应解析与推荐提取  
Agent 完成流式输出后，通过 `extractRecommendations()` 函数解析推荐 JSON：  
```mermaid
flowchart TD
A["推荐缓冲区内容"] --> B["正则匹配JSON数组"]
B --> C{"JSON解析成功?"}
C -->|"Yes"| D["遍历RecommendationSpec"]
C -->|"No"| E["空数组"]

D --> F{"recipeId在catalog中?"}
F -->|"Yes"| G["添加推荐+reason"]
F -->|"No"| H["跳过"]

E --> I["兜底: 遍历catalog全部添加"]
G --> I
H --> I

I --> J["去重 by recipe.id"]
J --> K["返回FinderRecommendation[]"]
```  
**兜底策略**：即使 LLM 输出的 JSON 无法解析，`extractRecommendations()` 也会将 catalog 中所有候选菜谱全部返回（附默认推荐理由），保证前端始终能展示推荐卡片。参考：[agents/recipe-finder/index.ts](agents/recipe-finder/index.ts#L297-L346)  
---
## 🤖 Vibe Cook 双 Agent 工作流程详解 - 3. 厨师 Agent 完整工作流程

厨师 Agent 是**单阶段**系统：直接将当前菜谱完整信息和对话历史注入 Prompt，调用 LLM 流式生成回答。  
### 3.1 工作流程总览  
```mermaid
sequenceDiagram
participant "User" as 用户
participant "ChefUI" as 厨师Agent组件
participant "ChefClient" as recipe-agent.ts
participant "ChefAgent" as 厨师Agent服务端
participant "LLM" as AI Gateway LLM

User->>ChefUI: 提问（火候/替代/步骤理解）
ChefUI->>ChefClient: askRecipeAgent(recipe, messages, conversationId, currentStepIndex)
ChefClient->>ChefAgent: POST /recipe-chef (SSE)

Note over ChefAgent: 构建systemPrompt (注入完整菜谱上下文)
ChefAgent->>LLM: 调用chat/completions (stream true, temperature 0.7)

loop SSE流式处理
LLM-->>ChefAgent: delta内容 (SSE)
ChefAgent->>ChefAgent: processProtocolText() 检测SUGGESTIONS_MARKER
ChefAgent-->>ChefClient: SSE delta事件 (转发Markdown正文)
end

LLM-->>ChefAgent: 流结束
ChefAgent->>ChefAgent: extractSuggestions() 解析步骤建议
ChefAgent-->>ChefClient: SSE complete事件 (suggestions)

classDef activeStyle color:#000,background:#ECECFF
活跃会话:::activeStyle
```  
**数据模型**：[src/store/recipe-finder-agent-store.ts](src/store/recipe-finder-agent-store.ts#L22-L28)  
```typescript
export interface RecipeFinderConversation {
id: string;            // 会话ID (pick_xxx格式)
title: string;         // 会话标题（自动截取首条消息前24字符）
createdAt: string;     // 创建时间
updatedAt: string;     // 最后更新时间
messages: StoredRecipeFinderMessage[];  // 消息列表
}
```  
**关键操作**：
- `upsertConversation()`：新建或更新会话，同时将 `activeConversationId` 指向该会话
- `removeConversation()`：删除会话，自动切换到剩余会话中最新的一个
- `setActiveConversation()`：切换活跃会话  
**持久化**：使用 `persist` 中间件，存储 key 为 `vibe-cook-recipe-finder-agent`（localStorage）。  
#### 厨师 Agent 状态管理  
厨师 Agent 的状态管理**按菜谱维度**隔离，同一用户在不同菜谱页有不同的对话历史。  
**数据模型**：[src/store/recipe-agent-history-store.ts](src/store/recipe-agent-history-store.ts#L12-L20)  
```typescript
export interface RecipeAgentConversation {
id: string;              // 会话ID (cook_xxx格式)
recipeId: string;        // 关联的菜谱ID
recipeTitle: string;     // 菜谱标题
title: string;           // 会话标题
createdAt: string;
updatedAt: string;
messages: StoredRecipeAgentMessage[];  // 消息+建议
}

## 🤖 Vibe Cook 双 Agent 工作流程详解 - 6. 前端对话界面展示

### 6.1 选菜 Agent 界面结构  
```mermaid
flowchart TD
subgraph "选菜Agent弹窗"
Header["头部: 标题+历史/收起/关闭"]
Content["内容区"]
Footer["底部: 输入框+发送按钮"]
end

subgraph "Content区"
Sidebar["历史侧边栏<br/>AgentHistorySidebar"]
ChatArea["对话区域"]
end

subgraph "ChatArea"
Trace["Agent执行轨迹面板<br/>（可折叠）"]
Bubble["消息气泡<br/>Markdown渲染"]
Cards["推荐菜谱卡片横滑"]
Error["错误提示"]
end

Sidebar --> Header
ChatArea --> Trace
ChatArea --> Bubble
ChatArea --> Cards
ChatArea --> Error
```  
#### 执行轨迹可视化  
选菜 Agent 独有的 **AgentExecutionTrace** 组件，实时展示 Agent 执行过程：  
| 轨迹节点 | 类型 | 描述 |
| :--- | :--- | :--- |
| `intent` | agent | 理解用户需求，提取食材/口味/时间要求 |
| `search` | tool | 调用菜谱检索工具查询真实菜谱库 |
| `rank` | rule | 按食材匹配、难度和耗时排序 |
| `answer` | agent | 主厨组织推荐并生成推荐理由 |  
每个节点有 `running / complete / error` 三种状态，前端用旋转图标/对勾/错误标记实时渲染。  
参考：[src/components/home/recipe-finder-agent.tsx](src/components/home/recipe-finder-agent.tsx#L47-L165)  
### 6.2 厨师 Agent 界面结构  
```mermaid
flowchart TD
subgraph "厨师Agent弹窗"
Header["头部: 菜谱名+当前步骤+清空AI标记"]
Content["内容区"]
Footer["底部: 输入框+发送按钮"]
end

subgraph "Content区"
Sidebar["历史侧边栏<br/>按菜谱过滤"]
ChatArea["对话区域"]
end

subgraph "ChatArea"
Bubble["消息气泡<br/>Markdown渲染"]
SuggestionCards["建议卡片"]
Loading["加载指示"]
Error["错误提示"]
end

SuggestionCards --> Button["添加到此步骤"]
Button --> Store["user-settings-store"]
```  
#### 建议卡片交互  
厨师 Agent 的回答中若包含 `suggestions`，前端会在消息下方渲染**建议卡片**：  
```mermaid
sequenceDiagram
participant "ChefUI" as 厨师Agent组件
participant "SuggestCard" as 建议卡片
participant "UserStore" as user-settings-store
participant "RecipeSteps" as RecipeSteps组件

ChefUI->>SuggestCard: 渲染建议 (stepIndex, reason, tips)
User->>SuggestCard: 点击"添加到此步骤"
SuggestCard->>UserStore: addRecipeTips(recipeId, stepIndex, tips)
UserStore-->>SuggestCard: 更新addedTips状态
SuggestCard-->>User: 显示"已添加到此步骤"

Note over UserStore,RecipeSteps: 详情页/烹饪模式实时读取
UserStore-->>RecipeSteps: recipeTipAdditions 更新
RecipeSteps->>RecipeSteps: 在对应步骤显示AI tips (Sparkles图标+AI标签)
```  
参考：[src/components/recipe-agent.tsx](src/components/recipe-agent.tsx#L499-L550)、[src/components/recipe-detail/recipe-steps.tsx](src/components/recipe-detail/recipe-steps.tsx#L155-L166)  
### 6.3 快速提问  
两个 Agent 都内置了**快速提问**功能，帮助用户快速开始对话：  
**选菜 Agent**：
```typescript
const QUICK_QUESTIONS = [
"我是新手，推荐几道不容易翻车的菜",
"我有鸡蛋、西红柿和土豆，能做什么？",
"想做一道 20 分钟以内的下饭菜",
];
```  
**厨师 Agent**：
```typescript
const QUICK_QUESTIONS = [
"我想让这道菜多一点汤汁，应该怎么调整？",
"怎么做能更嫩、更入味？",
"有哪些容易失败的地方？",
];
```  
---

## 🤖 Vibe Cook 双 Agent 工作流程详解 - 7. 总结

### 关键要点  
1. **双阶段 Agent 架构**：选菜 Agent 采用「规划 → 检索 → 推荐」三段式架构，先让 LLM 理解意图，再通过工具调用真实菜谱 API 获取数据，最后用 LLM 生成推荐。厨师 Agent 则是单阶段架构，直接将完整菜谱注入 Prompt 后调用 LLM。  
2. **真实数据驱动的推荐**：选菜 Agent 的推荐**不依赖 LLM 的记忆**，而是通过真实的菜谱 API 检索结果，保证推荐结果的准确性和可操作性。  
3. **完整的上下文管理**：两个 Agent 都通过 System Prompt 注入上下文（菜谱数据/当前进度），前端通过 Zustand + localStorage 持久化多轮对话，实现跨会话恢复。  
4. **流式体验**：两个 Agent 都实现了 SSE 流式协议，支持 `delta`（增量文本）、`trace`（执行轨迹）、`complete`（最终结果）和 `error` 事件，提供流畅的 AI 交互体验。  
5. **丰富的错误处理**：从客户端到服务端形成了完整的错误处理链路，包括 HTTP 状态码错误、SSE 流中断、API 超时、用户取消等场景，并提供前端降级策略。  
### 架构设计亮点  
- **提示词工程**：通过 `@@VIBE_COOK_RECOMMENDATIONS@@` 和 `@@VIBE_COOK_SUGGESTIONS@@` 标记协议，让 LLM 输出可被程序可靠解析的结构化数据
- **DSML 过滤**：自动移除 LLM 可能误输出的工具调用标签，保证输出纯净
- **降级策略**：LLM 输出解析失败时，自动回退到 catalog 中所有候选菜谱
- **状态隔离**：厨师 Agent 按菜谱维度隔离对话历史，避免不同菜谱间的状态串扰
- **AI Tips 应用闭环**：从「提问 → 建议 → 一键添加 → 步骤展示」形成完整的 AI 辅助烹饪体验  
### 参考文件  
**服务端 Agent 代码**：
- [agents/recipe-finder/index.ts](agents/recipe-finder/index.ts) — 选菜 Agent 服务端实现
- [agents/recipe-chef/index.ts](agents/recipe-chef/index.ts) — 厨师 Agent 服务端实现  
**前端客户端库**：
- [src/lib/recipe-finder-agent.ts](src/lib/recipe-finder-agent.ts) — 选菜 Agent SSE 客户端
- [src/lib/recipe-agent.ts](src/lib/recipe-agent.ts) — 厨师 Agent SSE 客户端  
**前端 UI 组件**：
- [src/components/home/recipe-finder-agent.tsx](src/components/home/recipe-finder-agent.tsx) — 选菜 Agent 弹窗组件
- [src/components/recipe-agent.tsx](src/components/recipe-agent.tsx) — 厨师 Agent 弹窗组件
- [src/components/agent-history-sidebar.tsx](src/components/agent-history-sidebar.tsx) — 历史会话侧边栏
- [src/components/recipe-detail/recipe-steps.tsx](src/components/recipe-detail/recipe-steps.tsx) — 步骤展示（含 AI tips）
- [src/app/recipe/[id]/cook/cook-client.tsx](src/app/recipe/[id]/cook/cook-client.tsx) — 烹饪模式（集成厨师 Agent）  
**状态管理**：
- [src/store/recipe-finder-agent-store.ts](src/store/recipe-finder-agent-store.ts) — 选菜会话状态
- [src/store/recipe-agent-history-store.ts](src/store/recipe-agent-history-store.ts) — 厨师会话状态
- [src/store/user-settings-store.ts](src/store/user-settings-store.ts) — AI tips 存储  
**配置与类型**：
- [edgeone.json](edgeone.json) — Agent 运行时配置
- [src/lib/types.ts](src/lib/types.ts) — 数据契约定义