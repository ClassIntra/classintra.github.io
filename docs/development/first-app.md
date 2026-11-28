---
title: 第一个应用：从独立开发到测试安装
description: 使用独立 devkit 创建、检查和打包 ClassIntra 市场应用，理解真实 SDK 返回值，并在专用测试宿主完成安装验收。
outline: [2, 3]
---

# 第一个应用：从独立开发到测试安装

本教程面向外部市场应用作者，不要求克隆 ClassIntra 主仓。完成后会得到一个可交给市场维护者审核的目录包；在获准的测试宿主安装后，可验证桌面入口、主题、交互和卸载清理。

已有 Vue/React 项目可先看 [存量项目迁入](./migration)；开发内置应用的主仓贡献者请看 [应用架构](/concepts/architecture)。

## 1. 准备独立 devkit

工具兼容 Node.js 18 或以上。从维护者提供的分发源取得已核对的 devkit。以下是离线包安装示例，文件必须先存在于当前目录：

```bash
npm install --global ./classintra-devkit-0.1.0.tgz
classintra-devkit --help
```

不要把这个示例当成 npm 公共注册表已发布的承诺。维护者应提供对应版本的包、指南与校验信息。

## 2. 创建项目并导出类型

```bash
classintra-devkit create app hello-ci --label 你好CI --dir ./work
classintra-devkit sdk types --write ./work/hello-ci/sdk.d.ts
classintra-devkit sdk docs --write ./author-guide.md
```

默认生成位置是当前工作目录的 `work/hello-ci/`，不写入正在使用的市场目录：

```text
work/hello-ci/
  manifest.json
  README.md
  sdk.d.ts                 # 编辑器辅助，打包时自动排除
  frontend/
    entry.js
    style.css
```

全局 CLI 不会自动成为项目的编辑器依赖。上面的导出方式允许 `frontend/entry.js` 通过 `import("../sdk").MarketContext` 获取类型。若开发项目本身安装了 devkit 为开发依赖，也可引用 `classintra-devkit/sdk`。

需要后端时，在创建命令中加 `--with-backend`；生成的 `backend/routes.js`、任务示例和 `cleanup.js` 在安装后的测试宿主运行，不由独立 CLI 执行。

## 3. 核对 manifest

生成的 manifest 已包含最小应用声明。目录名、`manifest.name` 和入口中 `define().name` 必须一致：

```json
{
  "name": "hello-ci",
  "type": "app",
  "label": "你好CI",
  "version": "0.1.0",
  "sdk": "1",
  "category": "desktop",
  "capabilities": ["data.storage", "ui.toast"],
  "frontend": {
    "route": "/hello-ci",
    "entry": "./frontend/entry.js",
    "style": "./frontend/style.css"
  }
}
```

`frontend.entry` 是直出 JavaScript。市场应用不加载 `.vue` 源文件；TS/Vue/React 项目需要自行构建为可分发的 JS/CSS/资源，再按对应运行形态接入。

## 4. 写一个完整页面

下面可以整体替换 `frontend/entry.js`，使用实际的 UI fragment、保存反馈和清理契约：

```js
(function() {
  /** @param {HTMLElement} container @param {import("../sdk").MarketContext} context */
  function mount(container, context) {
    var card = context.ui.card({ title: '你好，ClassIntra' });
    var status = context.ui.el('p', 'hello-status', { role: 'status', 'aria-live': 'polite' });
    var count = Number(context.data.storage.get('count', 0)) || 0;
    status.textContent = '已记 ' + count + ' 次';
    var button = context.ui.button({
      label: '记一次',
      onClick: function() {
        var next = count + 1;
        if (!context.data.storage.set('count', next)) {
          status.textContent = '保存失败，请检查浏览器存储空间';
          return;
        }
        count = next;
        status.textContent = '已保存：' + count;
      }
    });
    card.root.appendChild(status);
    card.root.appendChild(button.root);
    container.appendChild(card.root);
    context.app.onDestroy(function() {
      button.destroy();
      card.destroy();
    });
  }
  window.ClassIntraMarket.define({
    name: 'hello-ci',
    mount: mount,
    unmount: function(container) { container.innerHTML = ''; }
  });
})();
```

`button/card/toast` 返回 `{ root, update, destroy }`，应插入 `.root`；不要把片段对象直接传给 `appendChild`。本例只缓存不含隐私的计数。用户草稿应使用按账号隔离的 `context.data.store`，并在测试宿主安装应用后验证。

## 5. 先检查，再打包

```bash
classintra-devkit check ./work/hello-ci --json
classintra-devkit pack ./work/hello-ci --json
```

`check` 的退出码 0 表示通过，1 表示发现错误；JSON 中有 `ok/errors/warnings/info`。错误会指出字段或文件。它检查包内入口、路径、文件规模和代码约定，不能替代测试宿主上的路由冲突、鉴权、后端运行与真机验证。

`pack --json` 输出文件清单和逐文件哈希，不会自动复制应用文件，也不会把它安装到宿主。

## 6. 交给测试市场源

将整个 `work/hello-ci/` 复制到一个独立测试市场源的 `market/apps/hello-ci/`，再运行：

```bash
classintra-devkit check ./market/apps/hello-ci --json
classintra-devkit pack ./market/apps/hello-ci --write ./market/index.json --json
```

最终结构应是：

```text
market/
  index.json
  apps/hello-ci/
    manifest.json
    frontend/entry.js
    frontend/style.css
    README.md
```

`sdk.d.ts` 即使仍在开发目录内，也不会进入 `files` 载荷。无效包不会改写索引；索引结构损坏时，工具会报错并保留原文件。

由测试宿主的管理员接入这个测试源，再在市场中安装。安装来源、包名、测试账号与目标实例应先明确，不要将试验包写进正在使用的生产市场源。

## 7. 验证真实使用过程

- 打开应用：应看到标题和“记一次”按钮，点击后显示保存结果。
- 返回桌面后重新进入：计数应保留，监听器不会重复执行。
- 模拟存储失败：应提示失败并保留上次计数，不显示虚假的成功。
- 切换主题、调整屏幕、触屏点击：文本、按钮和反馈均可用。
- 禁用、恢复、升级与卸载：入口和资源按宿主生命周期变化；后端自建数据由 cleanup 契约处理。

Chrome 80/X5、HTTPS、相机和麦克风需要实际目标设备验收，CLI 检查成功不代表这些场景已经验证。调试推荐：宿主开启 `CLASSINTRA_DEV_PREVIEW=1` 后用 `classintra-devkit preview ./hello-ci --watch` 免安装挂进真实宿主（改后端自动重挂、改前端刷新即生效），调通后再走安装链路验证。

## 8. 请求与后端

HTTP 地址相对 `/api`：使用 `/hello-ci/items`，避免重复 `/api/api`。旧 `data.get/post/put/patch/delete` 返回 axios 响应；可选的 `data.request<T>()` 返回解包后的业务数据，并统一超时、取消、业务错误和销毁行为。兼容旧宿主时先确认方法存在。

后端生成物在 `market-apps/hello-ci/backend/` 运行；从这里引用宿主认证模块的相对路径为 `../../../server/src/middleware/auth`。插件的 `plugins/<name>/backend/` 也需要向上三级，不能少退或多退一级。

插件作者可使用 `classintra-devkit/backend` 类型入口。它只提供声明，运行时仍使用宿主插件 SDK。完整签名与恢复动作见 [SDK 参考](./sdk)。

## 9. 准备发布

完成测试后递增应用自己的版本号，补充截图、变更记录和最低宿主要求，把目录包交给市场维护者。目录签名、审核与分发按 [市场生命周期](./market-apps) 执行。主仓的签名、同步和诊断脚本属于维护者工具，不是外部作者的前置依赖。

新应用“装得上”只完成一部分验收：升级失败可恢复、现有数据保留、停用生效、卸载清理和终端用户反馈都需要在测试实例确认。

## 常见问题

| 现象 | 排查动作 |
| --- | --- |
| 编辑器找不到类型 | 使用 sdk types 导出，并确认 JSDoc 的相对路径 |
| UI 没显示 | 插入 fragment.root，并确认入口 name 与 manifest 一致 |
| 请求 404 | 核对相对 /api 路径和后端是否安装启用 |
| store 读不到数据 | 区分未安装、未登录、键不存在和网络失败，不能都显示为空 |
| 重进页面多触发一次 | 检查 DOM 监听和定时器是否登记 onDestroy |
| 不能直接运行源码预览 | 按当前流程安装到专用测试宿主，免安装预览尚未提供 |

继续阅读：[SDK 参考](./sdk)、[第三方开发契约](./third-party)、[市场生命周期](./market-apps)、[插件开发](./plugins)。
