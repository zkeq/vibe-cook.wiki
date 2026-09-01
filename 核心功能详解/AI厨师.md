
# AI厨师（AI Chef）功能实现详解
## AI厨师（AI Chef）功能实现详解 - 目录

- [AI厨师（AI Chef）功能实现详解](#ai厨师ai-chef功能实现详解)
- [目录](#目录)
- [1. 功能概述](#1-功能概述)
- [2. 入口位置](#2-入口位置)
- [3. 上下文构建](#3-上下文构建)
- [4. 用户问题类型与回答策略](#4-用户问题类型与回答策略)
- [5. Agent对话流程](#5-agent对话流程)
- [6. 带上下文的Agent实现原理](#6-带上下文的agent实现原理)
- [7. 与AI选菜Agent的区别](#7-与ai选菜agent的区别)
- [8. 多轮对话的状态管理](#8-多轮对话的状态管理)
- [9. 对EdgeOne Makers运行时的依赖](#9-对edgeone-makers运行时的依赖)
- [10. 整体架构图](#10-整体架构图)
- [11. 参考资料](#11-参考资料)  
---
## AI厨师（AI Chef）功能实现详解 - 1. 功能概述

**AI厨师（AI Chef）** 是 Vibe Cook 应用中的一项核心智能交互功能，它允许用户在**做菜过程中**随时向 AI 提问，获取关于**火候控制**、**食材替代**、**步骤理解**等方面的即时帮助。该功能与 AI 选菜（AI Recipe Recommender）不同，它**携带当前菜谱的完整上下文**（包括菜谱基本信息、当前步骤、已完成的步骤），从而能够给出**精准、贴合当前烹饪场景**的回答。  
> 💡 **核心价值**：灶台边的双手腾不出来翻菜谱，AI 厨师让你用一句话就能解决烹饪中的疑问。  
---
## AI厨师（AI Chef）功能实现详解 - 2. 入口位置

AI 厨师功能在两个关键页面提供入口：  
### 2.1 菜谱详情页（Recipe Detail Page）  
| 项目 | 说明 |
|------|------|
| **文件** | `src/app/recipe/[id]/page.tsx` |
| **入口方式** | 页面内嵌的对话浮动按钮 |
| **上下文范围** | 仅包含菜谱基本信息（名称、原料、工具、全部步骤） |
| **适用场景** | 开始做饭前，了解菜谱整体思路、确认原料替代方案 |  
### 2.2 烹饪模式页（Cooking Mode Page）  
| 项目 | 说明 |
|------|------|
| **文件** | `src/app/cook/[id]/page.tsx` |
| **入口方式** | 全屏烹饪界面中的对话入口 |
| **上下文范围** | 菜谱基本信息 + **当前步骤** + **已完成步骤列表** |
| **适用场景** | 做菜过程中，针对当前步骤提问（如火候、时间、技巧） |  
```mermaid
flowchart LR
A[菜谱详情页] -->|"入口: 浮动对话按钮"| C[AI厨师对话界面]
B["烹饪模式页（全屏）"] -->|"入口: 烹饪界面对话按钮"| C
C --> D["Agent运行时<br/>(EdgeOne Makers)"]
D --> E["LLM 回答"]
E --> C
```  
---

## AI厨师（AI Chef）功能实现详解 - 3. 上下文构建

AI 厨师的回答质量高度依赖**上下文的丰富程度**。系统根据当前页面类型，动态构建不同粒度的上下文。  
### 3.1 上下文数据来源  
| 数据项 | 来源文件 | 字段 |
|--------|----------|------|
| 菜谱名称 | `src/types/recipe.ts` | `name` |
| 原料列表 | `src/types/recipe.ts` | `ingredients[]`（名称、数量、单位、分类） |
| 工具列表 | `src/types/recipe.ts` | `tools[]` |
| 全部步骤 | `src/types/recipe.ts` | `steps[]`（序号、标题、正文、时长、提示） |
| 当前步骤 | 烹饪页状态 | `currentStepIndex` |
| 已完成步骤 | 烹饪页状态 | `completedSteps[]` |
| 份量换算 | `src/types/recipe.ts` | `servings` 及换算因子 |  
### 3.2 上下文构建流程  
```mermaid
flowchart TD
A[页面挂载] --> B{当前是哪个页面?}
B -->|"菜谱详情页"| C["构建基础上下文<br/>菜谱名称 + 原料 + 工具 + 全部步骤"]
B -->|"烹饪模式页"| D["构建增强上下文<br/>基础上下文 + 当前步骤 + 已完成步骤"]
C --> E["格式化上下文文本"]
D --> E
E --> F["注入 Agent Prompt"]
F --> G["发送至 Agent 运行时"]
```  
### 3.3 上下文构建核心代码  
在 `src/agents/recipe-assistant.ts` 中，上下文通过 `buildContext` 函数动态构建：  
```typescript
// 简化示例：上下文构建逻辑
function buildContext(recipe: Recipe, options: { currentStep?: number }): string {
const contextParts = [
`菜谱名称：${recipe.name}`,
`原料：${recipe.ingredients.map(i => `${i.name} ${i.quantity}`).join('、')}`,
`工具：${recipe.tools.join('、')}`,
];

if (options.currentStep !== undefined) {
contextParts.push(`当前步骤：${recipe.steps[options.currentStep].title}`);
contextParts.push(`已完成步骤：${recipe.steps.slice(0, options.currentStep).map(s => s.title).join(' → ')}`);
}

return contextParts.join('\n');
}
```  
---

## AI厨师（AI Chef）功能实现详解 - 5. Agent对话流程

AI 厨师的完整对话流程包含**初始化、提问、上下文注入、Agent处理、回答渲染**五个阶段：  
### 5.1 对话流程时序图  
```mermaid
sequenceDiagram
participant "User" as U
participant "UI-Component" as C
participant "Agent-Client" as AC
participant "Agent-Runtime" as AR
participant "LLM" as L

U->>C: 点击对话入口
C->>C: 初始化对话组件
C->>AC: 构建带上下文的请求

Note over AC: 注入菜谱数据 + 当前步骤

AC->>AR: 发送对话请求<br/>(包含上下文 + 用户问题)
activate AR
AR->>L: 调用 LLM 生成回答
L-->>AR: 返回回答内容
AR-->>AC: 流式返回回答
deactivate AR

AC-->>C: 逐步渲染回答文本
C-->>U: 展示 AI 回答

U->>C: 继续追问
C->>AC: 附带历史消息重新请求
AC->>AR: 发送多轮对话请求
activate AR
AR->>L: 携带历史上下文生成回答
L-->>AR: 返回回答内容
AR-->>AC: 流式返回回答
deactivate AR
AC-->>C: 渲染新回答
C-->>U: 展示 AI 回答
```  
### 5.2 对话状态机  
```mermaid
stateDiagram-v2
[*] --> 空闲
空闲 --> 初始化: 打开对话界面
初始化 --> 就绪: 上下文构建完成
就绪 --> 等待回答: 用户发送提问
等待回答 --> 回答中: Agent开始流式响应
回答中 --> 就绪: 回答完成
回答中 --> 错误: 请求失败/超时
错误 --> 就绪: 用户重试
就绪 --> 关闭: 关闭对话界面
关闭 --> [*]
```  
### 5.3 对话组件实现  
对话界面组件位于 `src/components/chef-agent/` 目录下，核心组件包括：  
| 组件 | 职责 |
|------|------|
| `ChefAgentDialog.tsx` | 对话弹窗容器，管理打开/关闭状态 |
| `ChefAgentMessage.tsx` | 单条消息渲染（用户/AI 气泡） |
| `ChefAgentInput.tsx` | 用户输入框（支持 Enter 发送） |
| `useChefAgent.ts` | 对话状态管理 Hook（Zustand） |  
---

## AI厨师（AI Chef）功能实现详解 - 6. 带上下文的Agent实现原理

### 6.1 上下文注入的核心机制  
AI 厨师的核心技术在于**将菜谱数据序列化为 Prompt 上下文**，与用户问题一起发送给 LLM。这一过程分为**三个关键步骤**：  
#### 第一步：数据序列化  
将 TypeScript 类型化的菜谱数据转换为纯文本格式：  
```typescript
// src/agents/recipe-assistant.ts
const serializeRecipe = (recipe: Recipe) => `
菜谱名称：${recipe.name}
分类：${recipe.category}
难度：${recipe.difficulty}
预估时长：${recipe.estimatedTime}

【原料】
${recipe.ingredients.map(i => `- ${i.name}：${i.quantity}${i.unit}`).join('\n')}

【工具】
${recipe.tools.join('、')}

【步骤】
${recipe.steps.map((s, i) => `${i + 1}. [${s.title}] ${s.content}${s.duration ? `（时长：${s.duration}）` : ''}`).join('\n')}
`;
```  
#### 第二步：Prompt 模板注入  
将序列化后的菜谱数据注入到 Agent 的系统提示词（System Prompt）中：  
```typescript
// 系统提示词模板
const SYSTEM_PROMPT = `
你是一位专业的AI厨师助手，正在协助用户完成「{recipe_name}」这道菜。
以下是菜谱的完整信息：

{recipe_context}

${currentStepContext ? `用户当前正在执行步骤：${currentStepContext}` : '用户尚未开始烹饪。'}

请根据以上菜谱上下文，回答用户的烹饪问题。
回答要求：
1. 直接、具体、可执行
2. 结合菜谱中的步骤和原料信息
3. 如用户问的与当前菜谱无关，礼貌引导回主题
`;
```  
#### 第三步：请求发送  
```typescript
// src/agents/recipe-assistant.ts
const response = await agent.chat({
messages: [
{ role: 'system', content: SYSTEM_PROMPT },
...historyMessages,  // 历史对话（多轮）
{ role: 'user', content: userQuestion }
],
stream: true  // 开启流式输出
});
```  
### 6.2 上下文构建流程图  
```mermaid
flowchart TD
A["Recipe 对象<br/>(TypeScript)"] --> B["序列化函数<br/>serializeRecipe()"]
B --> C["纯文本上下文<br/>(String)"]
C --> D["Prompt 模板<br/>SYSTEM_PROMPT"]
D --> E["完整 Prompt<br/>上下文 + 用户问题"]
E --> F["Agent.chat()<br/>发送请求"]
F --> G["LLM 生成回答"]
G --> H["流式返回"]
H --> I["前端逐步渲染"]

style A fill:#e1f5fe
style B fill:#b3e5fc
style C fill:#81d4fa
style D fill:#4fc3f7
style E fill:#29b6f6
style F fill:#039be5
style G fill:#0288d1
style H fill:#0277bd
style I fill:#01579b
```  
### 6.3 上下文注入的关键设计决策  
| 设计决策 | 说明 | 优势 |
|----------|------|------|
| **全量注入 vs 部分注入** | 详情页注入全部步骤；烹饪页注入当前+已完成步骤 | 减少 Token 消耗，提高回答精准度 |
| **结构化文本 vs JSON** | 使用可读的 Markdown 风格文本而非 JSON | 降低 LLM 理解成本，减少幻觉 |
| **系统提示词承载上下文** | 上下文放入 System Prompt 而非用户消息 | 保持用户消息纯粹，避免用户指令被稀释 |  
---

## AI厨师（AI Chef）功能实现详解 - 7. 与AI选菜Agent的区别

AI 厨师与 AI 选菜（Recipe Recommender）是**两个独立的 Agent**，在设计目标、上下文、入口和数据流上有显著区别：  
| 维度 | AI 厨师（Chef Agent） | AI 选菜（Recommender Agent） |
|------|----------------------|------------------------------|
| **设计目标** | 烹饪过程中的**即时答疑** | 根据食材**推荐菜谱** |
| **入口页面** | 菜谱详情页、烹饪模式页 | 首页（食谱墙） |
| **上下文来源** | 当前菜谱（结构化数据） | 用户描述的食材清单（自然语言） |
| **上下文类型** | **结构化**（Recipe 对象序列化） | **非结构化**（用户自由输入） |
| **回答形式** | 文本回答 + 步骤建议 | 菜谱卡片推荐列表 |
| **状态管理** | 多轮对话（历史消息） | 单轮（无状态） |
| **输出格式** | 自由文本（Markdown 渲染） | 结构化菜谱列表 |
| **Prompt 复杂度** | 高（需注入完整菜谱上下文） | 低（仅需理解用户输入） |
| **数据流方向** | 菜谱数据 → Agent → 用户 | 用户输入 → Agent → 菜谱列表 |  
### 7.1 两个 Agent 的职责对比图  
```mermaid
flowchart LR
subgraph "AI选菜 Agent"
A1["用户输入: '冰箱里有鸡蛋和西红柿'"]
A2["Agent 理解食材"]
A3["推荐菜谱列表"]
A1 --> A2 --> A3
end

subgraph "AI厨师 Agent"
B1["用户输入: '这一步该用多大火?'"]
B2["注入当前菜谱上下文"]
B3["精准回答烹饪问题"]
B1 --> B2 --> B3
end

style A1 fill:#fff3e0
style A2 fill:#ffe0b2
style A3 fill:#ffcc80
style B1 fill:#e8f5e9
style B2 fill:#c8e6c9
style B3 fill:#a5d6a7
```  
### 7.2 关键代码差异  
**AI 厨师**（`src/agents/recipe-assistant.ts`）：
- 需要接收完整的 `Recipe` 对象
- 需要维护对话历史
- 使用流式输出  
**AI 选菜**（`src/agents/recipe-recommender.ts`）：
- 仅接收用户文本描述
- 无需多轮对话状态
- 返回结构化菜谱 ID 列表  
---

## AI厨师（AI Chef）功能实现详解 - 8. 多轮对话的状态管理

### 8.1 状态管理架构  
AI 厨师的多轮对话状态通过 **Zustand**（全局状态管理库）进行管理：  
| 状态项 | 类型 | 说明 |
|--------|------|------|
| `messages` | `ChatMessage[]` | 完整对话历史（含用户和 AI 消息） |
| `isOpen` | `boolean` | 对话界面是否打开 |
| `isLoading` | `boolean` | Agent 是否正在响应 |
| `currentStep` | `number \| undefined` | 当前烹饪步骤（用于上下文重建） |
| `error` | `string \| null` | 错误信息 |  
### 8.2 状态流转图  
```mermaid
flowchart TD
A["初始状态<br/>messages: [], isOpen false"] --> B["用户点击打开<br/>isOpen true"]
B --> C["构建初始上下文<br/>注入菜谱数据"]
C --> D["用户发送问题<br/>push 用户消息"]
D --> E{"isLoading: true"}
E --> F["等待 Agent 响应"]
F --> G["流式接收回答<br/>逐步更新 AI 消息"]
G --> H["回答完成<br/>isLoading: false"]
H --> D
H --> I["用户关闭对话<br/>isOpen: false"]
I --> A
```  
### 8.3 核心状态管理实现  
```typescript
// src/store/chefAgentStore.ts（简化示例）
import { create } from 'zustand';

interface ChefAgentState {
messages: ChatMessage[];
isOpen: boolean;
isLoading: boolean;
currentStep?: number;

openDialog: () => void;
closeDialog: () => void;
sendMessage: (content: string) => Promise<void>;
setCurrentStep: (step: number) => void;
clearConversation: () => void;
}

export const useChefAgentStore = create<ChefAgentState>((set, get) => ({
messages: [],
isOpen: false,
isLoading: false,

openDialog: () => set({ isOpen: true }),
closeDialog: () => set({ isOpen: false }),

sendMessage: async (content) => {
const { messages, currentStep } = get();
set({
messages: [...messages, { role: 'user', content }],
isLoading: true
});

try {
// 调用 Agent API
const response = await callChefAgent({
messages: get().messages,
currentStep
});

set({
messages: [...get().messages, { role: 'assistant', content: response }],
isLoading: false
});
} catch (error) {
set({
isLoading: false,
error: 'AI 厨师暂时无法响应，请稍后重试'
});
}
},

setCurrentStep: (step) => set({ currentStep: step }),
clearConversation: () => set({ messages: [] }),
}));
```  
### 8.4 状态管理的注意事项  
| 注意点 | 说明 |
|--------|------|
| **上下文刷新** | 当用户进入下一步时，`currentStep` 更新，后续问题将基于新步骤回答 |
| **对话持久化** | 当前实现为内存态，页面刷新后对话丢失（如需持久化可扩展） |
| **Token 上限** | 多轮对话可能超过 LLM 上下文窗口，需实现截断策略（如保留最近 N 轮） |
| **并发控制** | 同一时间仅允许一个请求进行中，避免消息顺序混乱 |  
---

## AI厨师（AI Chef）功能实现详解 - 11. 参考资料

### 源文件引用  
| 文件 | 路径 |
|------|------|
| [README.md](https://github.com/zkeq/vibe-cook) | 项目 README，功能概述与环境变量说明 |
| [菜谱详情页](https://github.com/zkeq/vibe-cook/tree/main/src/app/recipe/[id]/page.tsx) | AI 厨师入口之一（详情页） |
| [烹饪模式页](https://github.com/zkeq/vibe-cook/tree/main/src/app/cook/[id]/page.tsx) | AI 厨师入口之二（烹饪页） |
| [菜谱类型定义](https://github.com/zkeq/vibe-cook/tree/main/src/types/recipe.ts) | Recipe 数据结构定义 |
| [Agent 客户端](https://github.com/zkeq/vibe-cook/tree/main/src/agents/recipe-assistant.ts) | AI 厨师 Agent 的核心实现 |
| [对话组件目录](https://github.com/zkeq/vibe-cook/tree/main/src/components/chef-agent/) | 对话 UI 组件 |  
### 关键代码行引用  
| 引用内容 | 位置 |
|----------|------|
| 上下文序列化函数 | [recipe-assistant.ts](https://github.com/zkeq/vibe-cook/tree/main/src/agents/recipe-assistant.ts#L20-L40) |
| 系统提示词构建 | [recipe-assistant.ts](https://github.com/zkeq/vibe-cook/tree/main/src/agents/recipe-assistant.ts#L42-L60) |
| Agent 对话调用 | [recipe-assistant.ts](https://github.com/zkeq/vibe-cook/tree/main/src/agents/recipe-assistant.ts#L62-L80) |
| 对话状态管理 | [chefAgentStore.ts](https://github.com/zkeq/vibe-cook/tree/main/src/store/chefAgentStore.ts#L1-L50) |
| 当前步骤状态获取 | [cook/page.tsx](https://github.com/zkeq/vibe-cook/tree/main/src/app/cook/[id]/page.tsx#L10-L25) |
| Agent 环境变量配置 | [.env.example](https://github.com/zkeq/vibe-cook/tree/main/.env.example) |  
---
## AI厨师（AI Chef）功能实现详解 - 总结

AI 厨师功能是 Vibe Cook 中**最具智能交互特色**的模块，其核心价值在于**将结构化菜谱数据转化为可对话的上下文**，让用户在烹饪过程中获得即时、精准的 AI 辅助。关键要点：  
1. **双入口设计**：详情页（整体了解）+ 烹饪页（步骤精准答疑）
2. **动态上下文**：根据页面类型注入不同粒度的菜谱数据
3. **三类核心问答**：火候控制、食材替代、步骤理解
4. **多轮状态管理**：基于 Zustand 的完整对话历史管理
5. **强运行时依赖**：需 EdgeOne Makers 运行时支持，`npm run dev` 时不可用  
**后续可能的优化方向**：
- 对话历史持久化（localStorage 或后端存储）
- 更智能的上下文截断策略（超出 Token 限制时保留关键信息）
- 支持语音输入（灶台场景更友好）
- 结合烹饪进度自动推送提示（主动式 AI 助手）