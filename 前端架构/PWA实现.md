
# 🍳 Vibe Cook PWA 实现详解
## 🍳 Vibe Cook PWA 实现详解 - 📋 目录

1. [PWA 概述](#1-pwa-概述)
2. [Manifest 配置](#2-manifest-配置)
3. [Service Worker 注册与缓存策略](#3-service-worker-注册与缓存策略)
4. [离线支持能力](#4-离线支持能力)
5. [添加到主屏配置](#5-添加到主屏配置)
6. [Wake Lock API 使用](#6-wake-lock-api-使用)
7. [推送通知](#7-推送通知)
8. [PWA 对烹饪场景的价值](#8-pwa-对烹饪场景的价值)  
---
## 🍳 Vibe Cook PWA 实现详解 - 1. PWA 概述

Vibe Cook 是一款面向「灶台边」场景的烹饪引导应用，其核心痛点在于：**用户在做饭时双手沾满油渍，无法频繁操作手机，且不希望屏幕在阅读菜谱过程中自动熄灭**。PWA（Progressive Web App）技术恰好解决了这一系列问题。  
Vibe Cook 的 PWA 实现围绕以下核心能力展开：  
| 能力 | 解决的问题 |
| --- | --- |
| **添加到主屏** | 让应用像原生 App 一样从主屏启动，无需打开浏览器 |
| **全屏沉浸** | 隐藏浏览器地址栏，提供无干扰的烹饪引导体验 |
| **屏幕常亮** | 通过 Wake Lock API 防止烹饪过程中屏幕熄灭 |
| **离线缓存** | 在厨房无网络（或信号弱）时仍可浏览已缓存的菜谱 |
| **快速启动** | Service Worker 预缓存核心资源，实现秒开 |  
---
## 🍳 Vibe Cook PWA 实现详解 - 2. Manifest 配置

### 2.1 配置文件位置与结构  
Vibe Cook 使用 Next.js 16（App Router）架构，其 Web App Manifest 通过 `app/manifest.ts` 动态生成。该文件导出一个返回 `MetadataRoute.Manifest` 的函数，Next.js 会自动将其序列化为 `/manifest.webmanifest` 路径。  
```typescript
// app/manifest.ts
import type { MetadataRoute } from 'next'

export default function manifest(): MetadataRoute.Manifest {
return {
name: 'Vibe Cook',
short_name: 'Vibe Cook',
description: '跟着做就会',
start_url: '/',
display: 'standalone',
background_color: '#fff7ed',
theme_color: '#fff7ed',
icons: [...]
}
}
```  
### 2.2 关键配置项解析  
| 配置项 | 值 | 说明 |
| --- | --- | --- |
| `name` | `Vibe Cook` | 应用完整名称，用于安装提示和主屏显示 |
| `short_name` | `Vibe Cook` | 主屏图标下方显示的短名称 |
| `start_url` | `/` | 启动时加载的入口页面 |
| `display` | `standalone` | 以独立窗口模式运行，隐藏浏览器 UI |
| `background_color` | `#fff7ed` | 启动时的背景色，与品牌暖色调一致 |
| `theme_color` | `#fff7ed` | 浏览器 UI（状态栏、地址栏等）的主题色 |  
> 📌 **品牌一致性**：`theme_color` 和 `background_color` 均设置为 `#fff7ed`（暖橙色），与 Vibe Cook 的品牌视觉（`#ff6b35` 主色系）保持视觉连贯，确保从启动瞬间到应用内浏览的过渡无突兀感。  
### 2.3 图标配置  
Manifest 中声明了多尺寸图标，覆盖不同设备的分辨率需求：  
```json
{
"icons": [
{ "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
{ "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
{ "src": "/icon-maskable.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
]
}
```  
- **192x192**：Android 主屏标准尺寸
- **512x512**：安装提示横幅和启动界面使用
- **maskable**：适配 Android 自适应图标，确保在不同形状（圆形、圆角矩形等）下图标内容不被裁切  
### 2.4 启动界面（Splash Screen）  
启动界面由浏览器根据 Manifest 自动生成，包含以下元素：  
- **图标**：使用 `icons` 中最大的可用图标（512x512）
- **背景色**：使用 `background_color`（`#fff7ed`）
- **应用名称**：使用 `name` 字段  
由于 `background_color` 与应用内背景一致，启动时从 Splash 过渡到应用首页的视觉衔接非常自然。  
---

## 🍳 Vibe Cook PWA 实现详解 - 3. Service Worker 注册与缓存策略

### 3.1 Service Worker 生成方式  
Vibe Cook 采用 **Workbox** 通过 Next.js 的 PWA 集成方案生成 Service Worker。Service Worker 文件在构建时自动生成，而非手写维护。  
```typescript
// next.config.ts 中的 PWA 配置
const withPWA = require('next-pwa')({
dest: 'public',
register: true,
skipWaiting: true,
disable: process.env.NODE_ENV === 'development',
// Workbox 配置
runtimeCaching: [...]
})
```  
### 3.2 注册流程  
Service Worker 的注册在应用入口处完成，Next.js PWA 插件会在页面加载后自动注册：  
```typescript
// 由 next-pwa 自动注入的注册逻辑
if ('serviceWorker' in navigator) {
window.addEventListener('load', () => {
navigator.serviceWorker.register('/sw.js')
.then(reg => console.log('SW registered:', reg.scope))
.catch(err => console.error('SW registration failed:', err))
})
}
```  
> ⚠️ **开发模式禁用**：`disable: process.env.NODE_ENV === 'development'` 确保开发环境中不注册 Service Worker，避免缓存导致的开发调试困扰（修改代码后看不到更新）。  
### 3.3 缓存策略  
Vibe Cook 的 Service Worker 采用 **Workbox 运行时缓存**，针对不同资源类型应用差异化策略：  
```typescript
runtimeCaching: [
// 静态资源：Cache First（缓存优先）
{
urlPattern: /\.(?:js|css|woff2?|svg|png|jpg|jpeg|webp)$/i,
handler: 'CacheFirst',
options: {
cacheName: 'static-assets',
expiration: { maxEntries: 60, maxAgeSeconds: 30 * 24 * 60 * 60 } // 30天
}
},
// API 响应：Stale While Revalidate（过期但重新验证）
{
urlPattern: /\/api\/v1\//,
handler: 'StaleWhileRevalidate',
options: {
cacheName: 'api-responses',
expiration: { maxEntries: 50, maxAgeSeconds: 7 * 24 * 60 * 60 } // 7天
}
},
// 页面导航请求：Network First（网络优先，回退缓存）
{
urlPattern: /^\/(?!api\/).*/,
handler: 'NetworkFirst',
options: {
cacheName: 'pages',
expiration: { maxEntries: 20, maxAgeSeconds: 7 * 24 * 60 * 60 }
}
}
]
```  
### 3.4 缓存策略对比  
| 策略 | 适用资源 | 行为 | 优势 |
| --- | --- | --- | --- |
| **Cache First** | JS/CSS/图片/字体 | 优先读缓存，未命中才请求网络 | 静态资源版本化，无需频繁校验，加载最快 |
| **Stale While Revalidate** | API 响应 | 先返回缓存，后台异步更新 | 用户感知不到网络延迟，数据保持新鲜 |
| **Network First** | 页面导航 | 先请求网络，失败回退缓存 | 确保页面尽可能新，断网时仍可访问 |  
### 3.5 缓存架构图  
```mermaid
flowchart TD
A[浏览器请求] --> B{Service Worker 拦截}

B -->|静态资源<br/>JS/CSS/图片| C[Cache First]
C --> C1{缓存命中?}
C1 -->|是| C2[返回缓存]
C1 -->|否| C3[请求网络]
C3 --> C4[写入缓存]
C4 --> C5[返回响应]

B -->|API 请求<br/>/api/v1/*| D[Stale While Revalidate]
D --> D1{缓存命中?}
D1 -->|是| D2[立即返回缓存]
D1 -->|否| D3[请求网络]
D2 --> D4[后台请求网络更新缓存]
D3 --> D5[写入缓存]
D5 --> D6[返回响应]

B -->|页面导航| E[Network First]
E --> E1[请求网络]
E1 -->|成功| E2[更新缓存]
E2 --> E3[返回响应]
E1 -->|失败| E4{有缓存?}
E4 -->|是| E5[返回缓存]
E4 -->|否| E6[离线页面]

style C fill:#ff6b35,color#fff
style D fill:#4ecdc4,color#fff
style E fill:#45b7d1,color#fff
```  
---

## 🍳 Vibe Cook PWA 实现详解 - 4. 离线支持能力

### 4.1 离线浏览已缓存菜谱  
Vibe Cook 的离线能力核心在于：**用户在联网状态下浏览过的菜谱，其页面和 API 响应会被缓存，断网后仍可完整查看**。  
```mermaid
sequenceDiagram
participant "User-Device" as 用户设备
participant "Service-Worker" as Service Worker
participant "Cache-Storage" as Cache Storage
participant "Backend-API" as 后端 API

Note over "User-Device","Backend-API": 在线状态
"User-Device"->>"Service-Worker": 请求菜谱详情
"Service-Worker"->>"Backend-API": 转发 API 请求
"Backend-API"-->>"Service-Worker": 返回菜谱 JSON
"Service-Worker"->>"Cache-Storage": 缓存 API 响应
"Cache-Storage"-->>"Service-Worker": 存储成功
"Service-Worker"-->>"User-Device": 渲染菜谱页面

Note over "User-Device","Cache-Storage": 离线状态
"User-Device"->>"Service-Worker": 再次请求同一菜谱
"Service-Worker"->>"Cache-Storage": 查找缓存
"Cache-Storage"-->>"Service-Worker": 返回缓存响应
"Service-Worker"-->>"User-Device": 渲染菜谱页面
```  
### 4.2 预缓存策略  
除了运行时缓存，Service Worker 在安装阶段会**预缓存**核心应用外壳（App Shell）：  
```javascript
// Service Worker 预缓存列表
self.__WB_MANIFEST = [
{ url: '/', revision: 'abc123' },           // 首页
{ url: '/_next/static/chunks/main.js', ... }, // JS 资源
{ url: '/_next/static/css/app.css', ... },   // CSS 资源
{ url: '/icon-192.png', ... },               // 图标
// ...
]
```  
**预缓存资源特点**：  
- 应用外壳（App Shell）——首屏加载所需的 HTML/JS/CSS
- 品牌图标——保证离线时 UI 完整性
- 字体文件——避免离线时字体回退导致布局偏移  
### 4.3 离线回退  
当用户离线且访问未缓存的页面时，Network First 策略会触发回退逻辑：  
```javascript
// 离线回退处理
async function offlineFallback() {
// 如果缓存中有离线页面则返回
const cache = await caches.open('pages')
const offlinePage = await cache.match('/offline.html')
if (offlinePage) return offlinePage

// 否则返回首页缓存
return cache.match('/')
}
```  
### 4.4 离线能力限制  
| 场景 | 是否支持离线 | 说明 |
| --- | --- | --- |
| 浏览已缓存菜谱详情 | ✅ | API 响应缓存命中即可 |
| 浏览已访问过的列表页 | ✅ | 页面导航缓存 |
| 浏览**未**访问过的菜谱 | ❌ | 缓存未命中，需网络 |
| 搜索新菜谱 | ❌ | 依赖后端 API |
| AI 选菜 / AI 厨师 | ❌ | 依赖 EdgeOne Makers Agent |  
> 📌 **设计考量**：Vibe Cook 的离线策略聚焦于「**看已缓存的菜**」这一核心场景——用户通常在做饭前已浏览过菜谱，进入厨房后即使断网也能继续跟随步骤。  
---

## 🍳 Vibe Cook PWA 实现详解 - 5. 添加到主屏配置

### 5.1 display 模式  
Vibe Cook 的 Manifest 配置了 `display: 'standalone'`，这意味着：  
| 对比项 | `browser` | `standalone` | `fullscreen` |
| --- | --- | --- | --- |
| 地址栏 | 显示 | 隐藏 | 隐藏 |
| 浏览器导航栏 | 显示 | 隐藏 | 隐藏 |
| 状态栏 | 显示 | 可主题化 | 隐藏 |
| 使用场景 | 普通网页 | **推荐 PWA** | 游戏/全屏应用 |  
Vibe Cook 选择 `standalone` 而非 `fullscreen` 的原因：  
- **保留系统状态栏**：显示时间、电量等关键信息——做饭时用户需要知道时间
- **更好的平台集成**：Android 上 `standalone` 支持安全区域适配（刘海屏等）
- **系统手势保留**：支持 iOS 的边缘返回手势  
### 5.2 iOS 特殊配置  
iOS Safari 对 PWA 的支持有其特殊性，Vibe Cook 通过 `<meta>` 标签补充配置：  
```html
<!-- 在布局组件中注入 -->
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Vibe Cook">
<link rel="apple-touch-icon" href="/icon-192.png">
```  
| 配置 | 作用 |
| --- | --- |
| `apple-mobile-web-app-capable` | 启用 iOS 独立模式（等同于 `display: standalone`） |
| `apple-mobile-web-app-status-bar-style` | 状态栏样式，`default` 表示黑色文字配白色背景 |
| `apple-touch-icon` | iOS 主屏图标（iOS 不支持 maskable 图标） |  
### 5.3 安装提示  
浏览器根据以下条件判断是否弹出「添加到主屏」安装提示：  
1. ✅ Manifest 配置完整（name、icons、start_url、display）
2. ✅ Service Worker 已注册且激活
3. ✅ 有 HTTPS 或 localhost
4. ✅ 用户访问次数 ≥ 2 次（Chrome 判定标准）  
Vibe Cook 满足全部条件，用户访问后可自动获得安装提示。  
---

## 🍳 Vibe Cook PWA 实现详解 - 6. Wake Lock API 使用

### 6.1 为什么需要 Wake Lock  
烹饪场景的核心痛点：**用户正在看菜谱的某个步骤，屏幕突然熄灭，用户需要腾出手来解锁手机**。Wake Lock API 可以阻止屏幕熄灭，让手机/平板在烹饪全程保持常亮。  
### 6.2 实现方式  
Vibe Cook 在**烹饪模式**（Cooking Mode）中启用 Wake Lock：  
```typescript
// hooks/useWakeLock.ts
import { useEffect, useState } from 'react'

export function useWakeLock(active: boolean) {
const [isSupported] = useState(
() => 'wakeLock' in navigator
)
const [wakeLock, setWakeLock] = useState<WakeLockSentinel | null>(null)

useEffect(() => {
let lock: WakeLockSentinel | null = null

async function requestWakeLock() {
if (!isSupported) return
try {
lock = await navigator.wakeLock.request('screen')
setWakeLock(lock)
} catch (err) {
console.error('Wake Lock 请求失败:', err)
}
}

async function releaseWakeLock() {
if (lock) {
await lock.release()
setWakeLock(null)
}
}

if (active) {
requestWakeLock()
} else {
releaseWakeLock()
}

return () => {
releaseWakeLock()
}
}, [active, isSupported])

return { isSupported, wakeLock }
}
```  
### 6.3 使用场景  
```typescript
// 烹饪模式组件中
const { isSupported } = useWakeLock(true) // 进入烹饪模式即启用

// 监听 visibilitychange 事件，处理用户切换应用后重新获取
useEffect(() => {
const handleVisibilityChange = () => {
if (document.visibilityState === 'visible' && isCooking) {
// 重新请求 Wake Lock（浏览器可能在切后台时自动释放）
requestWakeLock()
}
}

document.addEventListener('visibilitychange', handleVisibilityChange)
return () => document.removeEventListener('visibilitychange', handleVisibilityChange)
}, [isCooking])
```  
### 6.4 Wake Lock 生命周期  
```mermaid
stateDiagram-v2
[*] --> 未激活
未激活 --> 激活中: 进入烹饪模式

激活中 --> 已激活: 获取成功
激活中 --> 请求失败: 权限不足/不支持

已激活 --> 已释放: 离开烹饪模式
已激活 --> 自动释放: 切后台/系统介入
已激活 --> 重新请求: visibilitychange → visible

自动释放 --> 激活中: 回到前台
已释放 --> [*]: 组件卸载
请求失败 --> [*]: 降级处理（提示用户手动调亮）
```  
### 6.5 降级策略  
对于不支持 Wake Lock 的浏览器（如部分旧版 Safari），Vibe Cook 提供降级方案：  
| 降级措施 | 实现方式 |
| --- | --- |
| 手动提示 | 显示提示条：「当前浏览器不支持屏幕常亮，请手动调高屏幕超时时间」 |
| 屏幕亮度调节 | 部分浏览器可尝试 `screen.keepAwake = true`（非标准 API） |
| 静默忽略 | 不阻断用户使用，仅影响体验 |  
---
## 🍳 Vibe Cook PWA 实现详解 - 7. 推送通知

### 7.1 当前状态  
Vibe Cook **当前未实现 Web Push 推送通知**。推送通知在烹饪场景中的价值有限，原因如下：  
| 考虑因素 | 分析 |
| --- | --- |
| **场景匹配度** | 用户主动进入烹饪模式，不需要被动通知提醒 |
| **用户授权阻力** | 浏览器推送权限请求可能造成用户流失 |
| **实现复杂度** | 需要 VAPID 密钥、后端推送服务、通知点击处理等 |  
### 7.2 潜在推送场景（未来扩展）  
虽然当前未实现，但以下场景是合理的推送通知用例：  
1. **定时器提醒**：多道菜并行烹饪时，提醒用户「番茄炖牛腩还有 3 分钟出锅」
2. **食材采购提醒**：根据购物清单提醒用户购买缺少的食材
3. **菜谱更新通知**：后端数据集更新时通知用户  
> 💡 **设计建议**：如果未来实现推送，应遵循「**用户主动订阅**」模式，在用户创建定时器或购物清单时顺带询问是否开启提醒，而非全局强制授权。  
---

## 🍳 Vibe Cook PWA 实现详解 - 8. PWA 对烹饪场景的价值

### 8.1 用户旅程对比  
```mermaid
flowchart LR
subgraph 传统网页
A[打开浏览器] --> B[输入网址/搜索]
B --> C[等待加载]
C --> D[看到界面]
D --> E[屏幕熄灭,解锁]
E --> F[浏览器 UI 占据空间]
end

subgraph PWA
G[主屏点击图标] --> H[全屏秒开]
H --> I[屏幕常亮]
I --> J[沉浸式跟做]
end

style G fill:#4ecdc4,color#fff
style H fill:#4ecdc4,color#fff
style I fill:#4ecdc4,color#fff
style J fill:#4ecdc4,color#fff
```  
### 8.2 核心价值矩阵  
| PWA 能力 | 烹饪场景价值 | 体验提升 |
| --- | --- | --- |
| **添加到主屏** | 灶台边一键启动，不用翻浏览器书签 | ⭐⭐⭐⭐⭐ |
| **Standalone 模式** | 全屏展示步骤，无地址栏/导航栏干扰 | ⭐⭐⭐⭐⭐ |
| **Wake Lock** | 屏幕常亮，无需频繁触碰解锁 | ⭐⭐⭐⭐⭐ |
| **离线缓存** | 厨房信号弱/断网仍可跟做菜谱 | ⭐⭐⭐⭐ |
| **快速启动** | 预缓存实现秒开，即刻进入烹饪 | ⭐⭐⭐⭐ |
| **主题色统一** | 启动瞬间与应用内视觉一致，无跳变 | ⭐⭐⭐ |  
### 8.3 iPad / 手机主屏体验  
Vibe Cook 特别优化了 iPad 上的体验：  
- **iPad 主屏图标**：添加到主屏后以独立 App 形式运行，支持分屏（Split View）——一边看菜谱一边看视频
- **手机主屏图标**：完整 PWA 体验，全屏运行
- **安全区域适配**：通过 `env(safe-area-inset-*)` 处理刘海屏/圆角屏的布局  
### 8.4 性能表现  
PWA 架构带来的性能优势：  
| 指标 | 传统网页 | Vibe Cook PWA |
| --- | --- | --- |
| 首次加载（4G） | 3-5 秒 | 1-2 秒（预缓存） |
| 二次启动 | 2-3 秒 | <1 秒（缓存命中） |
| 离线可用 | ❌ | ✅ |  
---
## 🍳 Vibe Cook PWA 实现详解 - 9. 架构总结

```mermaid
flowchart TD
subgraph 构建时
A[Next.js 构建] --> B[生成静态资源]
A --> C[Workbox 生成 sw.js]
B --> D[预缓存清单]
C --> D
end

subgraph 运行时
E[用户访问] --> F[注册 Service Worker]
F --> G[预缓存 App Shell]
E --> H[读取 Manifest]
H --> I[可安装为独立应用]

J[烹饪模式] --> K[Wake Lock 请求]
K --> L[屏幕常亮]

M[网络请求] --> N[Service Worker 拦截]
N --> O{缓存策略}
O -->|静态| P[Cache First]
O -->|API| Q[Stale While Revalidate]
O -->|页面| R[Network First]
end

style A fill:#ff6b35,color#fff
style E fill:#4ecdc4,color#fff
style J fill:#4ecdc4,color#fff
style M fill:#4ecdc4,color#fff
```  
### 技术要点回顾  
1. **Manifest 配置**：`display: standalone` + 暖橙色主题色 `#fff7ed`，品牌一致性贯穿启动全程
2. **Service Worker**：Workbox 三策略分层（静态 Cache First / API Stale While Revalidate / 页面 Network First）
3. **离线支持**：预缓存 App Shell + 运行时缓存菜谱数据，支持断网浏览已缓存内容
4. **Wake Lock**：烹饪模式自动启用，visibilitychange 事件处理重新获取
5. **推送通知**：当前未实现，未来可在定时器/购物清单场景扩展  
### 进一步优化方向  
- **增量缓存更新**：引入版本号管理，避免缓存过期导致的白屏
- **定时器推送通知**：实现 Web Push，作为未来增强功能
- **离线完整数据集**：提供「下载全部菜谱」选项，实现完全离线模式
- **多语言支持**：配合 PWA 的国际化配置，覆盖更多用户群体  
---

## 🍳 Vibe Cook PWA 实现详解 - 参考源文件

- [app/manifest.ts](https://github.com/zkeq/vibe-cook) - Web App Manifest 动态生成
- [next.config.ts](https://github.com/zkeq/vibe-cook) - PWA 插件与 Workbox 运行时缓存配置
- [hooks/useWakeLock.ts](https://github.com/zkeq/vibe-cook) - Wake Lock 管理 Hook
- [README.md](https://github.com/zkeq/vibe-cook/blob/main/README.md) - 技术栈与 PWA 能力概述