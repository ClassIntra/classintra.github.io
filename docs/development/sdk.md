---
title: SDK 参考
description: ClassIntra SDK 参考文档。含市场应用运行时 context.* API（app / data / ui / system / device / theme / router）、前端核心 API（ServiceRegistry、ThemeEngine、EventBus、Realtime、HotkeyManager、SearchRegistry、PersistenceStore）、后端 API 与集成 API。
---

# SDK 参考

本页按读者区分市场应用运行时接口与平台内部接口。准确签名以独立 devkit 的声明和目标宿主版本为准：

- **市场应用运行时 API（`context.*`）** —— 第三方开发者主要用这一部分，见 [运行时 context](#运行时-context)。
- **前端核心 API** —— 官方内置应用使用（`getServiceRegistry()` 等），见 [前端核心 API](#前端核心-api)。

所有 API 均符合 [代码风格约定](./#代码风格约定)（`var` / `function` / Options API）。

---

## 运行时 context

市场应用的 `mount(container, context)` 第二个参数是 `context`，包含 `ui/data/system/device/theme/app/compat` 七个命名空间。manifest 的 `capabilities` 用于披露用途，不是对同页面代码的访问拦截。

```javascript
window.ClassIntraMarket.define({
  name: 'my-app',
  mount: function (container, context) { /* ... */ },
  unmount: function (container) { /* ... */ }
});
```

::: warning UI 工厂返回片段对象
`context.ui.button/card/list/toast` 等返回 `{ root, update, destroy }`，挂载时使用 `container.appendChild(fragment.root)`。`sheet` 返回 `{ root, open, close, destroy }`；`el(tag, className, attrs)` 才直接返回 DOM 节点。UI 工厂不返回 Vue 组件，也不会自动把片段插入页面。
:::

### TypeScript 类型声明（sdk.d.ts）

独立 `classintra-devkit` 分发权威类型，不需要克隆主仓。开发项目安装团队提供的 devkit 后，使用类型入口：

```typescript
// 方式一：类型导入（推荐）
import type { MarketContext, SdkRequestError } from 'classintra-devkit/sdk';
```

```bash
# 仅有全局 CLI 或需要离线引用时，导出到自己的项目
classintra-devkit sdk types --write ./sdk.d.ts
classintra-devkit sdk docs --write ./author-guide.md
```

纯 JS 项目也可以用 JSDoc 取得同等提示：

```javascript
/** @param {HTMLElement} container @param {import('../sdk').MarketContext} context */
function mount(container, context) {
  var button = context.ui.button({ label: '继续' });
  container.appendChild(button.root);
  context.app.onDestroy(button.destroy);
}
```

::: tip 仅是开发期辅助
`.d.ts` 不参与运行时；SDK 由宿主注入。全局安装 CLI 不会自动让编辑器解析 `classintra-devkit/sdk`，此时请使用导出后的相对路径。导出默认保护已有文件，明确覆盖时加 `--force`。旧 `plugins/_sdk/sdk.d.ts` 路径仅供已有主仓引用兼容。
:::

插件后端类型入口为 `classintra-devkit/backend`，描述宿主的错误、短时票据、媒体中转和出站请求。运行时仍引用宿主 `plugins/_sdk/backend/`，不能把类型入口当成可执行包；票据 `verify()` 在有效期内可重复校验，不会消费票据。

### `context.app`

| 成员 | 签名 | 说明 |
|---|---|---|
| `name` / `version` | `string` | 应用名和应用版本；顶层 `context.appName` 仍可用 |
| `manifest` / `config` | 运行时声明 | 当前应用 manifest 和其中的配置声明；不要把配置 schema 当成已保存的秘密值 |
| `onDestroy` | `(fn) => stop` | 注册卸载回调，按注册逆序执行；stop 只撤销登记 |
| `onPause` / `onResume` | `(fn) => stop` | 浏览器页面进入后台/返回前台，不等同于每一次同页路由切换 |
| `onShare` | `(fn) => stop` | 接收目标应用的 `{ title, text, url, from }` |
| `assetUrl` | `(relativePath) => string` | 包内资源地址，编码文件名并拒绝目录穿越和外部 URL |
| `log` / `warn` / `error` | `(...args) => void` | 统一应用前缀日志 |

```javascript
var off = context.app.onDestroy(function () {
  // 这里回收资源
});
```

`onDestroy` 是**唯一的回收入口**。宿主不保证在其他时机清理你的资源。

当前接口没有 `app.getConfig/setConfig`。需要跟账号保存业务配置时使用 `data.store`；管理员安装配置使用市场的配置管理流程。

### `context.data`

| 成员 | 签名 | 说明 |
|---|---|---|
| `request<T>` | `(options) => Promise<T>` | 新的可选入口，解包 `{ code: 200, data }`，统一错误、超时、取消和销毁处理 |
| `get` | `(url, config?) => Promise<response>` | 原始 axios 响应，查询参数放 `config.params` |
| `post/put/patch` | `(url, body?, config?) => Promise<response>` | 保留原始 HTTP 返回值 |
| `delete` | `(url, config?) => Promise<response>` | 保留原始 HTTP 返回值 |
| `realtime` | `object` | 实时通道，见下 |
| `storage` | `object` | 命名空间存储，见下 |
| `store` | `object` | 按应用和当前账号保存的服务端 KV 与文件 |
| `channels` | `object` | 多人房间的加入、订阅和定向发布 |

HTTP 地址相对 `/api`，例如 `/my-app/items`，不要重复写成 `/api/my-app/items`。旧方法的业务数据通常位于 `response.data.data`；`request/store/channels` 已解包。`request` 是 SDK v1 的后续追加能力，兼容旧宿主时先检查方法是否存在。 宿主版本与逐方法探测用 `context.host`：`version`（宿主 semver）/ `atLeast(min)`（未知宿主恒 false）/ `supports('data.request')`（方法存在性）。整包声明最低宿主用 manifest 可选字段 `minHostVersion`（semver，宿主过低时安装/预览直接拒绝）。逐方法引入版本矩阵见 devkit 包内 `COMPAT.md`。

`request({ url, method, data, params, timeout, signal })` 默认超时 10000 毫秒。错误含 `code/status/message/details/retryable/retryAfterMs`。`code` 优先保留服务端 `error_code`；取消、销毁、切换账号分别返回 `SDK_CANCELLED/SDK_DISPOSED/SDK_ACCOUNT_CHANGED`。`retryable` 只是恢复提示，SDK 不会据此循环重发业务写入。取消无法撤销服务端已经完成的操作。

#### `context.data.realtime`

::: danger 禁止直接使用 `new WebSocket(...)`
腾讯 X5/TBS 与旧版 Android WebView 的长连接会静默断开且不触发 `close`。ClassIntra 已将实时事件统一封装为 `context.data.realtime`：内部复用核心 WS 连接（WebSocket 优先），在 X5/TBS/不支持时自动降级为 HTTP 长轮询。**必须**通过此通道收实时事件，请勿自行建立 WebSocket。
:::

| 方法 | 签名 | 说明 |
|---|---|---|
| `subscribe` | `(event, handler) => function` | 订阅事件，返回取消函数 |
| `publish` | `(event, payload, appName) => Promise` | 发布扩展事件 |
| `isReady` | `() => boolean` | 连接状态 |

连接由宿主管理，应用负责自己的订阅；不要为关闭应用而断开共享连接。SDK 会在当前 context 销毁时释放其订阅，同一应用的小组件与页面各自清理。

```javascript
var stop = context.data.realtime.subscribe('my-app.updated', function (payload) {
  console.log('收到:', payload);
});

context.data.realtime.publish('my-app.updated', { id: 1 }, context.appName);
stop();
```

事件名限制：最多 80 字符，只允许字母、数字、`.`、`_`、`:`、`-`。

扩展事件负载结构：

```json
{
  "app_name": "my-app",
  "event": "my-app.updated",
  "payload": { "id": 1 },
  "sender_id": "999999",
  "created_at": 1757483344000
}
```

#### `context.data.storage`

命名空间化的持久存储。**比裸 `localStorage` 更推荐**——卸载时会被运行时自动清理。

| 方法 | 签名 | 说明 |
|---|---|---|
| `get` | `(key, fallback?) => any` | 读取 |
| `set` | `(key, value) => boolean` | 写入；失败时返回 false，不能显示成保存成功 |
| `remove` | `(key) => boolean` | 删除 |
| `keys` | `() => string[]` | 列出本应用全部键 |
| `clear` | `() => number` | 清空本应用键，返回处理数量 |

```javascript
context.data.storage.set('settings', { theme: 'auto' });
var cfg = context.data.storage.get('settings', {});
```

若必须直接用 `localStorage`，键名前缀**必须**是 `ci:app:<name>:`。

本机缓存不自动按用户隔离，敏感草稿应使用 `data.store`，或显式在缓存键中包含账号。`store.get` 只在键不存在时返回 null；未安装、停用、响应损坏和网络错误会 reject。`store.keys()` 返回 `{ key, updatedAt }[]`。文件 URL 用 `getBlobUrl` 获取，用完可 `releaseBlobUrl`，销毁时自动兜底释放。

`channels.join/leave/publish/subscribe/members/nameOf` 面向房间。房间名限 1–40 位字母、数字、`_ . : -`，非法名称不会被静默清洗成另一个房间；`members` 返回 `{ channel, count }`。服务重启或连接恢复后应重新 join。

### `context.ui`

常用工厂返回 UI 片段，只有 `.root` 可以插入 DOM。`destroy()` 解绑片段监听器并移除根节点。

| 方法 | 签名 | 说明 |
|---|---|---|
| `button/card/list/badge` 等 | `(options) => fragment` | `{ root, update, destroy }` |
| `toast` | `({ text, variant? }) => fragment` | 提示片段，需挂入应用 DOM，不会自动显示或消失 |
| `navbar` | `(options) => fragment` | 应用内部导航栏，update 回调处理标题/副标题 |
| `sheet` | `(options) => sheet` | `{ root, open, close, destroy }`，调用 open 显示 |
| `el` | `(tag, className?, attrs?) => HTMLElement` | 底层 DOM 创建 |
| `hostNavbar` | `setTitle/setStatus/setActions/clear` | 注入宿主导航栏，custom 导航模式下不可见 |

```javascript
var feedback = context.ui.toast({ text: '已保存', variant: 'success' });
container.appendChild(feedback.root);
context.app.onDestroy(feedback.destroy);

// 需要确认结果时使用系统模态接口，返回 Promise<boolean>。
context.system.toast.confirm({ title: '确认删除', message: '删除后不可恢复。' });
```

当前没有 `context.ui.modal`。抽屉动作使用 `variant: 'plain' | 'destructive'`，不要把其他模态框的属性复制到 UI fragment。

样式已由 AppShell 注入的令牌控制，**不要**给返回的元素覆盖颜色或圆角。

### `context.system`

| 方法 | 签名 | 能力 |
|---|---|---|
| `notify` | `(title, body) => Promise` | `system.notification` |
| `clipboard.write` | `(text) => Promise` | `system.clipboard` |
| `clipboard.read` | `() => Promise<{ text, method }>` | `system.clipboard.read` |
| `share` | `(data) => Promise` | `system.share` |
| `navigate` | `(location) => Promise` | `system.navigate` |

`clipboard.read` 在部分浏览器需要用户手势触发，可能被拒绝。

### `context.device`

| 方法 | 签名 | 能力 | 说明 |
|---|---|---|---|
| `info` | `() => object` | `device.info` | 返回 `{ platform, viewport, dpr, ua }` |
| `filePicker` | `(options?) => Promise<File[]>` | `device.filePicker` | 文件选择 |
| `camera` | `(options?) => Promise<Blob>` | `device.camera` | 拍照 |
| `recordAudio` | `(options?) => Promise<{ blob, duration, mimeType }>` | `device.microphone` | duration 为毫秒 |
| `recordVideo` | `(options?) => Promise<{ blob, duration, mimeType, hasAudio }>` | 相机及可选麦克风 | 自带录制界面 |

`filePicker` 的 `options.accept` 为 MIME 或扩展名列表。
取消或 context 销毁时文件选择 resolve 空数组；媒体操作取消、拒绝或销毁时 reject，并释放 SDK 获得的采集资源。真机与 HTTPS 权限仍需实际验收。

### `context.theme`

| 成员 | 签名 | 说明 |
|---|---|---|
| `current` | `string` | 当前主题 id（`light` / `dark` / 扩展主题） |
| `getToken` | `(name) => string` | 读取令牌值（如 `'color-primary'`，不带 `--ci-` 前缀） |
| `subscribe` | `(fn) => function` | 订阅主题变化，返回取消函数 |

```javascript
var stop = context.theme.subscribe(function (themeId) {
  console.log('主题切换为', themeId);
});
```

### `context.router`

| 方法 | 签名 | 说明 |
|---|---|---|
| `push` | `(path) => void` | 跳转并压入历史 |
| `replace` | `(path) => void` | 替换当前历史项 |
| `back` | `() => void` | 返回 |

跨应用跳转请用 `context.router` 而非直接改 `location.href`——后者会整页重载，丢失所有应用状态。

### 完整回收示例

```javascript
window.ClassIntraMarket.define({
  name: 'my-app',
  mount: function (container, context) {
    var root = document.createElement('div');
    container.appendChild(root);

    var timer = setInterval(tick, 1000);
    var onResize = function () { layout(); };
    window.addEventListener('resize', onResize);

    var stopRealtime = context.data.realtime.subscribe('my-app.updated', render);
    var stopTheme = context.theme.subscribe(applyTheme);

    function tick() { /* ... */ }
    function layout() { /* ... */ }
    function render(p) { /* ... */ }
    function applyTheme() { /* ... */ }

    /* 逆序回收，全部资源 */
    context.app.onDestroy(function () { stopTheme(); });
    context.app.onDestroy(function () { stopRealtime(); });
    context.app.onDestroy(function () { window.removeEventListener('resize', onResize); });
    context.app.onDestroy(function () { clearInterval(timer); });
    context.app.onDestroy(function () {
      if (root.parentNode) root.parentNode.removeChild(root);
    });
  },
  unmount: function (container) {
    container.innerHTML = '';
  }
});
```

---

## 前端核心 API

前端核心服务位于 `client/src/core/`，采用单例模式，通过 `getServiceRegistry()` 统一获取。

### ServiceRegistry

服务注册中心，懒创建 + 单例缓存。位于 [client/src/core/service-registry.js](https://github.com/ClassIntra/ClassIntra/blob/main/client/src/core/service-registry.js)。

#### API

| 方法 | 签名 | 说明 |
|------|------|------|
| `register` | `(name, factory, options?) => void` | 注册服务工厂 |
| `resolve` | `(name) => instance` | 同步解析服务（懒创建） |
| `resolveAsync` | `(name) => Promise<instance>` | 异步解析服务（factory 返回 Promise） |
| `unregister` | `(name) => void` | 移除服务 |
| `shutdown` | `() => void` | 销毁所有服务（逆序调用 destroy） |

#### 用法

```javascript
import { getServiceRegistry } from '@/core/service-registry';

var registry = getServiceRegistry();

// 简单注册
registry.register('myService', function() {
  return { hello: function() { return 'world'; } };
});

// 带销毁函数
registry.register('dbConnection', function() {
  var conn = openConnection();
  return {
    instance: conn,
    destroy: function() {
      conn.close();
    }
  };
});

// 在组件中使用
var myService = registry.resolve('myService');
myService.hello();  // 'world'

// 通过 Vue 实例访问（已挂到 Vue.prototype）
// this.$services.resolve('myService')
```

::: tip 单例 vs 多例
默认 `singleton: true`，首次 resolve 时创建并缓存。设为 `false` 时每次 resolve 都创建新实例：
```javascript
registry.register('tempService', factory, { singleton: false });
```
:::

### ThemeEngine

主题引擎，管理内置主题与扩展主题。位于 [client/src/core/theme-engine.js](https://github.com/ClassIntra/ClassIntra/blob/main/client/src/core/theme-engine.js)。

#### API

| 方法 | 签名 | 说明 |
|------|------|------|
| `registerTheme` | `(id, options) => void` | 注册主题 |
| `setTheme` | `(id) => void` | 切换当前主题 |
| `getTheme` | `(id) => object` | 获取主题信息 |
| `getCurrentTheme` | `() => string` | 获取当前主题 id |
| `listThemes` | `() => array` | 列出所有已注册主题 |
| `subscribe` | `(callback) => function` | 订阅主题变化，返回取消订阅 |
| `setMotionEnabled` | `(enabled) => void` | 启用/禁用动画 |
| `isMotionEnabled` | `() => boolean` | 动画是否启用 |
| `setDynamicColor` | `(seedColor) => void` | 动态色注入（扩展主题） |
| `loadExternalTheme` | `(url) => Promise` | 加载远程主题包 |

#### 用法

```javascript
import { getThemeEngine } from '@/core/theme-engine';

var themeEngine = getThemeEngine();

// 订阅主题变化
var unsubscribe = themeEngine.subscribe(function(themeId, themeData) {
  console.log('主题切换:', themeId);
});

// 切换主题
themeEngine.setTheme('dark');

// 注册自定义主题
themeEngine.registerTheme('my-theme', {
  name: '我的主题',
  type: 'light',
  tokens: {
    'color-primary': '#FF9500',
    'color-bg': '#FFFFFF'
  }
});

// 启用/禁用动画
themeEngine.setMotionEnabled(false);

// 取消订阅
unsubscribe();
```

### EventBus

事件总线，发布订阅模式。位于 [client/src/core/event-bus.js](https://github.com/ClassIntra/ClassIntra/blob/main/client/src/core/event-bus.js)。

#### API

| 方法 | 签名 | 说明 |
|------|------|------|
| `on` | `(eventName, handler) => function` | 订阅事件，返回取消订阅函数 |
| `once` | `(eventName, handler) => function` | 订阅一次（触发后自动移除） |
| `off` | `(eventName, handler) => void` | 显式取消订阅 |
| `emit` | `(eventName, ...args) => void` | 触发事件 |

#### 用法

```javascript
import { getEventBus } from '@/core/event-bus';

var bus = getEventBus();

// 订阅
var unsubscribe = bus.on('user:login', function(user) {
  console.log('用户登录:', user.name);
});

// 一次性订阅
bus.once('app:ready', function() {
  console.log('应用初始化完成');
});

// 触发
bus.emit('user:login', { id: '25010001', name: '张三' });

// 取消订阅
unsubscribe();
// 或
bus.off('user:login', handler);
```

::: tip 异常隔离
单个 handler 抛错不会影响其他 handler，错误通过 `error:handler` 事件报告。可以订阅 `error:handler` 进行统一错误处理。
:::

### Realtime

第三方应用通过 `context.realtime` 使用全局实时事件：内部复用核心 WS 连接（WebSocket 优先），不依赖 Chat 应用；在腾讯 X5、TBS 和旧版 Android WebView 等 WS 不可靠的环境会自动降级为 HTTP 长轮询。因此第三方**无需也不应**自行建立 WebSocket。

| 方法 | 签名 | 说明 |
|------|------|------|
| `connect` | `() => void` | 注册当前用户的实时通道 |
| `on` / `off` | `(event, handler)` | 监听或取消底层事件 |
| `subscribe` | `(event, handler) => function` | 按事件名订阅并返回取消函数 |
| `publish` | `(event, payload, appName) => Promise` | 发布扩展事件 |
| `disconnect` | `() => void` | 注销实时通道 |
| `isReady` | `() => boolean` | 检查连接状态 |

```javascript
var stop = context.realtime.subscribe('my-app.updated', function(payload) {
  console.log('收到扩展事件:', payload);
});

context.realtime.publish('my-app.updated', { id: 1 }, context.appName);
stop();
```

事件名最多 80 个字符，只允许字母、数字、`.`、`_`、`:` 和 `-`。扩展事件包含 `app_name`、`event`、`payload`、`sender_id` 和 `created_at`。

#### 内置事件名

| 事件名 | 触发时机 | 参数 |
|--------|---------|------|
| `user:login` | 用户登录成功 | `{ id, name, role }` |
| `user:logout` | 用户登出 | — |
| `theme:change` | 主题切换 | `(themeId, themeData)` |
| `app:ready` | 应用初始化完成 | — |
| `network:online` | 网络恢复 | — |
| `network:offline` | 网络断开 | — |
| `ws:open` | WebSocket 连接 | — |
| `ws:close` | WebSocket 断开 | `{ code, reason }` |

### HotkeyManager

快捷键管理器，支持组合键注册。位于 [client/src/core/hotkey-manager.js](https://github.com/ClassIntra/ClassIntra/blob/main/client/src/core/hotkey-manager.js)。

#### API

| 方法 | 签名 | 说明 |
|------|------|------|
| `register` | `(combo, handler, options?) => function` | 注册快捷键，返回取消注册函数 |
| `unregister` | `(combo, handler) => void` | 显式取消注册 |
| `enable` | `() => void` | 启用快捷键监听 |
| `disable` | `() => void` | 暂停快捷键监听 |
| `isEnabled` | `() => boolean` | 当前是否启用 |

#### 组合键格式

```
[modifier+]+key
```

| 修饰键 | 接受名 |
|--------|--------|
| `ctrl` | `ctrl` / `control` |
| `cmd` | `cmd` / `meta` / `command` |
| `alt` | `alt` / `option` |
| `shift` | `shift` |

| key | 接受名 |
|-----|--------|
| 字母 | `a` ~ `z` |
| 数字 | `0` ~ `9` |
| 特殊 | `esc`、`del`、`space`、`up`、`down`、`left`、`right`、`enter`、`tab`、`f1`~`f12` |

#### 用法

```javascript
import { getHotkeyManager } from '@/core/hotkey-manager';

var hotkeys = getHotkeyManager();

// 注册
var unregister = hotkeys.register('ctrl+k', function(e) {
  e.preventDefault();
  console.log('Ctrl+K 触发');
});

// 全局快捷键（在输入框中也触发）
hotkeys.register('ctrl+shift+p', function() {
  // ...
}, { global: true });

// 取消注册
unregister();
```

::: warning 输入框过滤
默认情况下，当焦点在 `input` / `textarea` / `contenteditable` 元素时，快捷键不触发。如需在输入框中也响应，传 `{ global: true }`。
:::

### SearchRegistry

全局搜索注册表，统一管理搜索源。位于 [client/src/core/search-registry.js](https://github.com/ClassIntra/ClassIntra/blob/main/client/src/core/search-registry.js)。

#### API

| 方法 | 签名 | 说明 |
|------|------|------|
| `registerProvider` | `(provider) => function` | 注册搜索源，返回取消注册 |
| `unregisterProvider` | `(id) => void` | 移除搜索源 |
| `registerCommand` | `(command) => function` | 注册命令（如「跳转设置」） |
| `search` | `(query) => Promise<results>` | 执行搜索，返回所有源结果 |
| `recordRecent` | `(query) => void` | 记录最近搜索 |
| `getRecent` | `() => array` | 获取最近搜索历史 |

#### Provider 结构

```javascript
{
  id: 'my-app-search',
  category: '我的应用',
  search: function(query) {
    // 返回 result[] 或 Promise<result[]>
    return [
      {
        id: 'item-1',
        title: '相关条目',
        description: '描述...',
        icon: '/icon.svg',
        category: '我的应用',
        action: function() {
          // 点击后执行
          router.push('/my-app/1');
        }
      }
    ];
  }
}
```

#### 用法

```javascript
import { getSearchRegistry } from '@/core/search-registry';

var search = getSearchRegistry();

// 注册搜索源（以社区帖子搜索为例：GET /api/community/search?q= 返回 data.posts）
var unregister = search.registerProvider({
  id: 'community-search',
  category: '社区',
  search: function(query) {
    return fetch('/api/community/search?q=' + encodeURIComponent(query))
      .then(function(r) { return r.json(); })
      .then(function(res) {
        return res.data.posts.map(function(post) {
          return {
            id: 'post-' + post.id,
            title: post.title,
            description: post.content,
            icon: '/resources/public/icons/Community.svg',
            category: '社区',
            action: function() {
              // 跳转到社区应用；是否深链到具体帖子取决于应用自身路由
              window.location.hash = '#/community';
            }
          };
        });
      });
  }
});

// 注册命令
search.registerCommand({
  id: 'cmd-open-community',
  title: '打开社区',
  description: '跳转到社区应用',
  icon: '/resources/public/icons/Community.svg',
  keywords: ['社区', '帖子', 'community'],
  action: function() {
    window.location.hash = '#/community';
  }
});

// 取消注册
unregister();
```

### PersistenceStore

持久化存储，localStorage 优先 + memory 降级。位于 [client/src/core/persistence-store.js](https://github.com/ClassIntra/ClassIntra/blob/main/client/src/core/persistence-store.js)。

#### API

| 方法 | 签名 | 说明 |
|------|------|------|
| `get` | `(key, defaultValue?) => any` | 读取值（自动 JSON 反序列化） |
| `set` | `(key, value) => void` | 写入值（自动 JSON 序列化） |
| `remove` | `(key) => void` | 删除值 |
| `clear` | `() => void` | 清空所有键 |
| `onChange` | `(key, handler) => function` | 订阅 key 变化 |
| `migrate` | `(steps) => void` | 执行数据迁移 |

#### 用法

```javascript
import { getDefaultStore } from '@/core/persistence-store';

var store = getDefaultStore();

// 读写
store.set('user-preference', { theme: 'dark', lang: 'zh' });
var pref = store.get('user-preference', { theme: 'light', lang: 'zh' });

// 订阅变化
var unsubscribe = store.onChange('user-preference', function(newValue, oldValue) {
  console.log('偏好更新:', newValue);
});

// 删除
store.remove('user-preference');

// 带迁移的存储
var userStore = new PersistenceStore('my-app:', {
  migrations: [
    {
      version: 1,
      migrate: function(store) {
        // v0 → v1：迁移旧数据
        var oldName = store.get('name');
        if (oldName) {
          store.set('profile', { name: oldName });
          store.remove('name');
        }
      }
    }
  ]
});
```

::: tip key 前缀
所有 key 自动添加 `classintra:` 前缀，避免与其他应用冲突。自定义前缀：`new PersistenceStore('my-app:')`。
:::

## 后端 API

后端 Express 应用，路由由 `server/src/core/route-aggregator.js` 自动聚合。

### 路由挂载

应用后端通过 `manifest.json` 自动挂载：

```json
{
  "backend": {
    "mountPath": "/api/my-app",
    "entry": "./backend/routes.js"
  }
}
```

启动日志：

```
[route-aggregator] 挂载应用路由: my-app -> /api/my-app
```

### 路由文件模板

```javascript
// apps/my-app/backend/routes.js
var express = require('express');
var router = express.Router();

var auth = require('../../../server/src/middleware/auth');
var db = require('../../../server/src/utils/db');

// 公开接口（不需登录）
router.get('/public', function(req, res) {
  res.json({ code: 200, data: { message: 'hello' } });
});

// 需要登录
router.get('/me', auth.requireAuth, function(req, res) {
  res.json({ code: 200, data: { user_id: req.user.user_id } });
});

// 仅班管
router.post('/admin', auth.requireAdmin, function(req, res) {
  res.json({ code: 200, data: { ok: true } });
});

module.exports = router;
```

### 中间件

ClassIntra 内置中间件位于 `server/src/middleware/`：

| 中间件 | 文件 | 用途 |
|--------|------|------|
| `auth.requireAuth` | `auth.js` | 要求 JWT 登录 |
| `auth.requireAdmin` | `auth.js` | 要求班管权限 |
| `rate-limit` | `rate-limit.js` | 限流（在 manifest 中声明） |

```javascript
var auth = require('../../../server/src/middleware/auth');

router.get('/secret', auth.requireAuth, function(req, res) {
  // req.user 已解析，包含 user_id、name、role
  res.json({ code: 200, data: { user: req.user } });
});
```

::: tip 限流声明
在 `manifest.json` 的 `backend.rateLimit` 中声明，聚合器自动包装路由：
```json
{
  "rateLimit": {
    "max": 100,
    "windowMs": 60000,
    "message": "请求过于频繁，请稍后再试"
  }
}
```
:::

### 数据库操作

通过 `server/src/utils/db.js` 访问 better-sqlite3 实例：

```javascript
var db = require('../../../server/src/utils/db');

// 同步 API（better-sqlite3 特性）

// 查询多行
var rows = db.prepare('SELECT * FROM users LIMIT 10').all();

// 查询单行
var user = db.prepare('SELECT * FROM users WHERE user_id = ?').get(userId);

// 插入
var info = db.prepare(
  'INSERT INTO posts (title, content, user_id) VALUES (?, ?, ?)'
).run(title, content, userId);
var newId = info.lastInsertRowid;

// 更新
var updated = db.prepare(
  'UPDATE posts SET title = ? WHERE id = ? AND user_id = ?'
).run(title, postId, userId);

// 删除
db.prepare('DELETE FROM posts WHERE id = ? AND user_id = ?').run(postId, userId);

// 事务
var tx = db.transaction(function() {
  var info1 = db.prepare('INSERT INTO ...').run(...);
  db.prepare('UPDATE ... SET parent_id = ?').run(info1.lastInsertRowid);
});
tx();  // 全成功或全回滚
```

::: warning SQL 注入防护
**所有用户输入必须使用参数化查询**（`?` 占位符），禁止字符串拼接。better-sqlite3 会自动转义。
:::

### 数据库迁移

迁移文件位于 `server/src/migrations/`，按版本号顺序执行：

```javascript
// server/src/migrations/002_add_index.js
module.exports = {
  version: 2,
  name: 'add-posts-index',
  up: function(db) {
    db.exec(`
      CREATE INDEX IF NOT EXISTS idx_posts_user ON posts(user_id);
      CREATE INDEX IF NOT EXISTS idx_posts_created ON posts(created_at DESC);
    `);
  },
  down: function(db) {
    db.exec('DROP INDEX IF EXISTS idx_posts_user; DROP INDEX IF EXISTS idx_posts_created;');
  }
};
```

::: tip 迁移执行时机
服务启动时由 `migration-runner.js` 自动执行。已执行的迁移记录在 `migrations` 表中，不会重复执行。
:::

## 集成 API

### postMessage Bridge

#### 向 ClassIntra 发送消息

```javascript
window.parent.postMessage({
  source: 'external-app',
  event: 'navigate',
  data: { path: '/my-app' }
}, '*');  // 生产环境替换为具体 origin
```

#### 监听 ClassIntra 事件

```javascript
window.addEventListener('message', function(event) {
  // 校验 origin（生产环境必做）
  if (event.origin !== 'https://classintra.example.edu') return;

  var msg = event.data;
  if (!msg || msg.source !== 'classintra') return;

  switch (msg.event) {
    case 'auth':
      // 接收登录态
      localStorage.setItem('token', msg.data.token);
      break;
    case 'theme-change':
      // 主题变化
      document.documentElement.setAttribute('data-theme', msg.data.theme);
      break;
    case 'navigate':
      // 路由跳转
      router.push(msg.data.path);
      break;
  }
});
```

### Webhook 收发

#### 接收 Webhook（外部 → ClassIntra）

```bash
POST /api/integrations/webhook
Headers:
  X-ClassIntra-Token: <token>
  X-ClassIntra-Signature: <HMAC-SHA256(timestamp + body, secret)>
  X-ClassIntra-Timestamp: <unix-ms>
  X-ClassIntra-Event: custom.event
Body: { ...任意 JSON... }
```

响应：

```json
{
  "code": 200,
  "message": "webhook 接收成功",
  "data": {
    "event": "custom.event",
    "receivedAt": "2025-08-21T08:00:00.000Z"
  }
}
```

#### Node.js 发送 Webhook 示例

```javascript
var crypto = require('crypto');
var http = require('http');

function sendWebhook(options) {
  var body = JSON.stringify(options.payload);
  var timestamp = Date.now().toString();

  var signature = crypto
    .createHmac('sha256', options.secret)
    .update(timestamp + body)
    .digest('hex');

  var req = http.request({
    hostname: options.host,
    port: options.port || 9001,
    path: '/api/integrations/webhook',
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Content-Length': Buffer.byteLength(body),
      'X-ClassIntra-Token': options.token,
      'X-ClassIntra-Signature': signature,
      'X-ClassIntra-Timestamp': timestamp,
      'X-ClassIntra-Event': options.event || 'custom.event'
    }
  }, function(res) {
    var chunks = [];
    res.on('data', function(c) { chunks.push(c); });
    res.on('end', function() {
      var result = Buffer.concat(chunks).toString();
      console.log('Webhook 响应:', res.statusCode, result);
    });
  });

  req.on('error', function(e) {
    console.error('Webhook 发送失败:', e.message);
  });

  req.write(body);
  req.end();
}

// 使用
sendWebhook({
  host: 'localhost',
  port: 9001,
  token: 'integration-token',
  secret: 'integration-secret',
  event: 'notice.publish',
  payload: {
    title: '重要通知',
    content: '明天放假'
  }
});
```

::: warning 签名算法
HMAC-SHA256，输入为 `timestamp + rawBody`（**不是** JSON.parse 后的对象）。`timestamp` 是字符串形式的毫秒时间戳，必须与 header 中的 `X-ClassIntra-Timestamp` 完全一致。
:::

## 代码示例汇总

### 应用入口模板

```javascript
// apps/my-app/frontend/store.js
import api from '@/utils/api';
import { getEventBus } from '@/core/event-bus';
import { getDefaultStore } from '@/core/persistence-store';

var bus = getEventBus();
var store = getDefaultStore();

export default {
  namespaced: true,
  state: {
    items: []
  },
  mutations: {
    SET_ITEMS: function(state, items) {
      state.items = items;
      store.set('my-app:items', items);
    }
  },
  actions: {
    load: function(context) {
      var cached = store.get('my-app:items', []);
      if (cached.length) context.commit('SET_ITEMS', cached);

      return api.get('/my-app/items').then(function(res) {
        if (res.data.code === 200) {
          context.commit('SET_ITEMS', res.data.data.items);
          bus.emit('my-app:loaded', res.data.data.items);
        }
      });
    }
  }
};
```

### 后端服务模板

```javascript
// apps/my-app/backend/routes.js
var express = require('express');
var router = express.Router();

var auth = require('../../../server/src/middleware/auth');
var db = require('../../../server/src/utils/db');

// 列表
router.get('/items', auth.requireAuth, function(req, res) {
  var rows = db.prepare(
    'SELECT * FROM my_items WHERE user_id = ? ORDER BY created_at DESC'
  ).all(req.user.user_id);
  res.json({ code: 200, data: { items: rows } });
});

// 创建
router.post('/items', auth.requireAuth, function(req, res) {
  var title = req.body.title;
  if (!title || title.length > 200) {
    return res.status(400).json({ code: 400, message: 'title 不合法' });
  }
  var info = db.prepare(
    'INSERT INTO my_items (title, user_id, created_at) VALUES (?, ?, ?)'
  ).run(title, req.user.user_id, Date.now());
  res.json({ code: 200, data: { id: info.lastInsertRowid } });
});

module.exports = router;
```

## 进阶方法速查（宿主 1.8.0+）

> 以下方法都来自 `devkit/SDK.md` 与 `types/sdk.d.ts`。用 `context.host.supports('method.name')`（或 `typeof context.xxx.method === 'function'`）探测旧宿主，不支持时给出降级路径。

### `data.request` 与统一错误

新代码推荐 `context.data.request({ url, method, data, params, timeout, signal })`：成功直接解包 `{ code: 200, data }`，失败返回 `SdkRequestError`。URL 相对 `/api`，**不要**重复写 `/api`；`timeout: 0` 关闭默认 10 秒超时。

| 字段 | 说明 |
|---|---|
| `code` | 服务端 `error_code` 优先，否则 SDK 稳定错误码 |
| `status` | HTTP/业务状态码，无响应为 0 |
| `message` | 可直接展示给用户的说明 |
| `details` | 服务端业务错误数据，缺省 null |
| `retryable` | 临时故障提示；**不会自动重试**，也不代表写操作可安全重发 |
| `retryAfterMs` | 服务端 `Retry-After` 对应毫秒，未知为 null |

常见码：`SDK_NETWORK_ERROR` / `SDK_TIMEOUT` / `SDK_HTTP_ERROR` / `SDK_INVALID_RESPONSE` / `SDK_CANCELLED` / `SDK_DISPOSED` / `SDK_ACCOUNT_CHANGED` / `SDK_UNAVAILABLE`；参数类错误为 `SDK_INVALID_URL` / `SDK_INVALID_METHOD` / `SDK_INVALID_OPTIONS`。

请求在应用销毁或 signal 取消时立即 reject；底层支持 AbortController 会真正中止传输，否则丢弃迟到响应。切换账号后旧请求结果不会交给新账号。**取消请求不能撤销已完成的写入**，重复提交要靠后端幂等。

```js
context.data.request({ url: '/notes-demo/items', timeout: 8000 })
  .then(function (data) { context.app.log('条目', data.items); })
  .catch(function (error) {
    if (error.code === 'SDK_CANCELLED' || error.code === 'SDK_DISPOSED') return;
    context.app.warn('读取失败，请保留内容并提供重试入口', error.message);
  });
```

### 存储：缓存与用户私有数据

- `data.storage` 是本机缓存，键带 `ci:app:<name>:` 前缀，**不自动按账号隔离**；敏感草稿改用 `data.store` 或在键里带账号 ID。`set()` 返回 `false` 表示保存失败。
- `data.store` 按应用 + 当前用户存服务端数据，要求已安装、启用、已登录。`get()` 仅在键不存在时返回 `null`；未安装、停用、配额和网络错误会 reject，不能当空态。
- `keys()` → `{ key, updatedAt }[]`，`all()` → 键值对象；默认每应用每人 **500 键 / 单值 64KB / 50 文件 / 单文件 5MB**。
- `getBlobUrl()` 返回当前 context 拥有的 object URL，用 `releaseBlobUrl(url)` 释放；销毁时宿主兜底，迟到响应会被拒绝。
- UI 要先等 `store.set()` 成功再显示「已保存」；reject 时保留输入。卸载后账户数据是否保留取决于宿主清理策略与应用 `cleanup.js`，**不能用重装代替备份**。

### 实时与生命周期补充

`data.realtime.subscribe(event, handler)` 收全局事件；`data.channels` 管房间事件，房间名自动补为 `app:<name>:<room>`。订阅返回退订函数，`join()` 后才能 `publish()`；连接恢复或重启后要重新 join。房间名限 1–40 位字母、数字与 `_ . : -`。

`onDestroy/onPause/onResume/onShare` 都返回注销函数。`onPause` 对应页面进入后台，**不保证**同页路由切换触发；最终释放靠 `onDestroy`。`onShare()` 收到 `{ title, text, url, from }`，退订后不再回调。`system.share()` 返回实际 channel：`share/app/clipboard/none/cancelled`，取消不能显示成功。

### 导航三选一（`manifest.layout.navbar`）

| 取值 | 宿主行为 | 应用要做的事 |
|---|---|---|
| `provided`（缺省） | 显示宿主导航栏（返回 + 标题） | 只填内容；需要标题/状态/动作时用 `ui.hostNavbar` |
| `custom` | 隐藏宿主导航栏 | 自绘 `ui.navbar()`，返回按钮自己接 `system.goDesktop()` |
| `none` | 完全不显示导航栏 | 全屏沉浸，必须自行提供可见的返回/退出入口 |

`ui.hostNavbar` 仅在 `provided` 下生效，`setTitle/setStatus/setActions` 返回布尔值；可用 `ui.hostNavbar.isAvailable()` 判断。卸载时宿主自动清理注入内容。`custom`/`none` 下应用加载失败时，宿主错误页仍有「返回桌面」兜底。

`app.assetUrl('frontend/images/my icon.png')` 生成包内资源地址并编码文件名，拒绝外部 URL 与目录穿越；资源必须进入最终包。

### 表单、反馈与图像组件（1.8.0+）

| 方法 | 要点 |
|---|---|
| `ui.input` | `value()` / `focus()`；`type` 支持 text/password/number/email/tel，`multiline` 切 textarea |
| `ui.progress` | 不传 `value`（或 NaN）为不确定动画；`update({ value })` 推进 |
| `ui.skeleton` | `{ lines, title }` 加载骨架 |
| `ui.avatar` | 无 `src` 或加载失败时按名字稳定取色回退首字块 |
| `ui.banner` | 变体 `info/success/warning/danger`，可带一个动作按钮 |

图片上传标准链路：`device.imageInfo(file)` 预检 → `device.compressImage(file, { maxWidth: 1280, quality: 0.8 })` 压缩 → `data.store.uploadBlob(key, blob)` 上传。`compressImage` 永不放大；PNG 源缺省保持 PNG，其余缺省 JPEG，可指定 `mimeType: 'image/webp'`；解码失败 reject，不支持时原样返回。

`device.onResize(handler)` / `device.onNetworkChange(handler)` 返回退订函数并随 context 自动清理；`device.keepAwake()` 返回 `{ release() }`，不支持时 resolve `null`，切后台后需回前台重新申请。`system.fullscreen.enter()` 必须在用户手势里调用，返回 `Promise<boolean>`，被拒时 `false` 而非 reject。

### 应用卡片：分享到聊天/社区

`context.system.shareCard()` 按应用名自动取图标/名称/路由渲染卡片，不需要为每个应用改聊天或社区代码：

```js
context.system.shareCard({
  title: '房间码 ' + roomCode,      // 必填，≤80 字
  subtitle: '林晞 邀请你加入对局',   // 可选，≤120 字
  badge: '对局邀请',                // 可选角标，≤24 字
  actionLabel: '加入对局',          // 可选动作文案，≤16 字
  params: { roomCode: roomCode }   // 点击时拼到应用路由：/my-app?roomCode=...
});
```

- 默认 `target: 'chat'`：用户选会话后发出卡片；`target: 'community'`：打开发帖框并预填卡片标记。
- `app` 由宿主固定为当前应用；`action`（可选）必须是本应用路由下的站内路径，否则 reject。
- 接收方未安装/停用该应用时卡片仍展示但不可点击。
- 底层是 `msg_type: 'app_card'` + JSON content；历史 `gomoku_invite/chess_invite/weiqi_invite` 兼容，但新应用不要新增自定义消息类型。

### 能力探测与降级

`context.compat.has(feature)` 只做特性探测；`capabilities` 是披露清单，**不是沙箱**，同页面代码仍可直接访问浏览器接口。相机/麦克风/通知/剪贴板读取经 SDK 会先走宿主授权，再受浏览器权限限制；授权期间切换账号会中止操作。请用专用测试账号与测试宿主开发。

## 下一步

- [第三方应用开发](./third-party) - 完整应用开发流程与兼容红线
- [市场应用生命周期](./market-apps) - 安装、更新、卸载、班级管控
- [调试技巧](./debugging) - 前后端调试方法
- [CLI 工具](./cli) - 命令行参考
- [API 参考](/api/) - 服务端 REST API 文档
- [核心概念](/concepts/) - 整体架构与设计
