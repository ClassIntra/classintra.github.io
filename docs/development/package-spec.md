---
title: 应用包格式开放规范
description: ClassIntra 应用/插件/主题包格式开放规范 v1.0。定义三形态应用（微前端/静态站/独立端口服务）、插件、主题的包结构、manifest 契约、entry/overlay/cleanup 运行时契约、宿主生命周期保证与完整性信任链，供任意宿主实现互通。
outline: [2, 3]
---

# 应用包格式开放规范

> **这是一份开放规范**：描述 ClassIntra 生态的应用/插件/主题包格式与运行时契约。
> 任何系统（其他班级/学校的自建 WebOS、教育平台）都可以按本规范实现宿主或产出包，
> 实现 ClassIntra 市场生态的互通。规范遵循语义化版本；宿主以 manifest 的 `sdk` 字段
> 协商主版本。ClassIntra 宿主的参考实现位于主仓库
> `server/src/core/market-service.js`（服务端）与
> `client/src/core/market-registry.js`、`client/src/core/market-sdk.js`（客户端），
> 可作为实现兼容性验证时的对照。

::: tip 只想写一个应用？
本页是**规范全文**，面向宿主实现者与生态工具作者。从零上手写应用请读
[第三方应用开发](/development/third-party)（教程主线）与
[SDK 参考](/development/sdk)；存量项目迁入走
[存量项目迁入指南](/development/migration)。
:::

## 1. 包类型与分发单元

| type | 形态 | 必需内容 | 运行方式 |
|---|---|---|---|
| `app` | 应用 | manifest + 前端（entry.js 微前端 / static 静态站）+ 可选后端 | 路由容器/iframe/进程托管 |
| `plugin` | 插件 | manifest + backend（express router） | 纯后端热挂载 |
| `theme` | 主题 | manifest + tokens.json（纯数据） | 令牌注入，零脚本执行 |

市场源 = Git 仓库，根目录 `index.json` 列出全部包（apps/plugins/themes 三段），
每段条目含 `name/label/version/files[]/hashes{}`（逐文件 sha256）等字段。

## 2. manifest（app）

```json
{
  "name": "kebab-case", "type": "app", "version": "semver", "label": "显示名",
  "sdk": "1",
  "capabilities": ["data.storage", "data.http", "ui.overlay"],
  "category": "desktop | system | hidden",
  "visibleRoles": ["classAdmin", "admin", "officer", "student"],
  "frontend": {
    "route": "/app-route",
    "entry": "./frontend/entry.js",
    "static": "./frontend/index.html",
    "style": "./frontend/style.css",
    "overlay": "./frontend/overlay.js",
    "widgets": [ { "id": "kebab", "name": "名", "defaultSize": { "w": 2, "h": 2 } } ]
  },
  "backend": {
    "mountPath": "/api/app-name",
    "entry": "./backend/routes.js",
    "process": { "entry": "./backend/server.js", "port": 41234 },
    "rateLimit": { "max": 120, "windowMs": 60000 }
  },
  "config": [ { "key": "API_KEY", "label": "密钥", "type": "secret", "required": true } ]
}
```

硬约束：`name` 与目录一致且 kebab-case；`route` 唯一且 `/` 开头；`mountPath` 唯一且 `/api/` 开头；
`sdk` 主版本 ≤ 宿主；`capabilities` 为披露式声明（宿主可配置受限清单拒装）。

字段级说明与逐字段默认值见 [第三方应用开发 § manifest.json](/development/third-party#manifest-json)
与 [Manifest 清单](/concepts/manifest)。

## 3. 前端契约

### 3.1 微前端（entry.js）

IIFE + 全局注册，宿主在路由容器内加载：

```js
window.ClassIntraMarket.define({
  name: NAME,
  mount: function(container, context) {},   // 必需
  unmount: function(container) {},
  widgets: { id: { mount(el, config, ctx), unmount(el) } },  // 小组件渲染入口
  onBack: function() { return false; }      // 可选：拦截返回
});
```

`context` 七命名空间：`ui`（预制 DOM 片段）、`data`（api/realtime/storage——存储强制
`ci:app:<name>:` 前缀）、`system`（user/theme/router/toast/modal/eventBus）、`device`
（info/filePicker/camera/recordAudio/recordVideo/vibrate/network/screen）、`theme`
（current/getToken/subscribe）、`app`（name/version/manifest/config/log/onDestroy）、
`compat`（chromeVersion/isX5/has）。
全部签名见 [SDK 参考 § 运行时 context](/development/sdk#运行时-context)。

### 3.2 悬浮层（overlay.js）

同 define 结构（`defineOverlay`），宿主挂载于全屏 `pointer-events:none` 容器（z-index 9400），
应用根元素需自带 `pointer-events:auto`。随安装/启停/更新自动挂摘。
交互细节见 [第三方应用开发 § 全局悬浮层](/development/third-party#全局悬浮层-overlay)。

### 3.3 静态站（frontend.static）

宿主以同源 iframe 加载 `/market-static/<name>/<static>`。无脚本契约。

## 4. 后端契约

- **express 形态**：导出 Router，挂载于 `mountPath`，请求期启停闸门即时生效。
- **进程形态**（`backend.process`）：宿主 spawn 子进程，注入 `PORT/CI_APP_NAME/CI_APP_DIR`；
  崩溃线性退避重启（≤5 次，间隔 3s × 次数）；`mountPath` 反代到 `127.0.0.1:port`（仅 HTTP）；
  停用/卸载终止进程树；安装期端口冲突检测。
- **清理钩子**（`backend/cleanup.js`）：`module.exports = function(ctx){}`，卸载时先于删目录执行，
  失败中止卸载。应用应在此 DROP 自建表/清理数据；`ctx.appData.usage()` 可查应用级存储占用，
  `ctx.appData.purge()` 可清空 KV 与文件（默认卸载不删数据，留给用户重装）。
- **定时任务**（`backend.jobs`）：数组，每项 `{ name, every | daily, handler }`。
  `every` 最小 60 秒；`daily` 为 `HH:MM`（服务器本地时区，错过当天会补跑一次）；
  `handler` 必须是包内相对路径，导出 `function(ctx)`，`ctx` 含 `appName/jobName/log()`。
  同一任务不重叠，执行结果写入 `app_jobs`（管理端 `GET /api/market/app-jobs` 可查）。
  停用应用即撤掉任务；卸载会清掉该应用的进程内事件订阅。

## 5. 生命周期保证（宿主义务）

1. **卸载即无痕**：cleanup 钩子 → app_control/app_config 清除 → 目录删除 → 客户端
   `ci:app:<name>:` 存储/脚本/登记表清除。
2. **资源治理**：审计器记录应用创建的计时器/监听器；挂起/卸载自动回收；超阈（默认
   timers>120 / listeners>80）自动挂起。
3. **错误归因**：挂载异常隔离；运行期定时器/事件订阅错误按应用归因输出。
4. **订阅治理**：context.eventBus 订阅强制归属 `market:<name>`，context 销毁整批退订。

安装、启停、更新、卸载的完整用户侧行为见 [市场应用生命周期](/development/market-apps)。

## 6. 完整性与信任

- **逐文件哈希**：index.json 条目 `hashes`（sha256），安装期逐文件比对，不匹配拒装。
- **目录签名**（可选启用）：ed25519 对 index.json 原始字节签名（index.json.sig），
  宿主配置公钥后 http 源验签失败拒绝拉取；本地源按文件系统信任。
- **能力拦截**（可选启用）：宿主配置受限能力清单，声明受限能力的包拒装。

发布端的操作步骤（生成 index.json、签名、推送）见 [市场应用生命周期 § 发布到市场源](/development/market-apps#发布到市场源)。

## 7. 主题包（theme）

纯数据 JSON，零脚本：`{ id, name, type: "light"|"dark", tokens: "./tokens.json" }`；
`id` 不得为 light/dark；宿主合成 pack.json 一次取全注册进主题引擎，卸载时使用中用户回退默认。
令牌结构与主题体系的完整说明见 [主题开发](/development/themes)。

---

**变更记录**：v1.0（2026-10）首次发布。包含：三形态应用、四类模块、生命周期保证四条、
完整性双层、进程托管契约。

## 相关文档

- [第三方应用开发](/development/third-party) — 教程主线：从零写一个市场应用
- [存量项目迁入指南](/development/migration) — 已有独立项目的四条迁入路径
- [市场应用生命周期](/development/market-apps) — 安装、管控、发布与完整性链路
- [插件开发](/development/plugins) — plugin 包的通信契约
- [SDK 参考](/development/sdk) — `context.*` 全部 API 签名
