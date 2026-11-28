# 真实使用验收清单（第三方应用上线前）

自动化能覆盖的（契约、安装链路、回滚、密封环境生命周期）已经有门禁：
`pnpm test:sdk`、`pnpm --dir server test`、`pnpm test:lifecycle`、`node scripts/probe-market-dev-preview.mjs`。
这份清单列的是**自动化覆盖不了、必须在真实条件里人工确认**的部分。
逐项打勾后，包才算达到「可交给市场维护者」的状态。

## 1. 真机（Android 9 平板 / Chrome 80 / 腾讯 X5）

- [ ] 平板浏览器打开宿主，桌面出现应用图标，点击进入不白屏
- [ ] 前端交互可用：触摸点击、滚动、返回键（AppShell 返回 = 模态关闭）
- [ ] `context.compat.has()` 用到的降级分支真实生效（临时改低 compat 返回值验证一次）
- [ ] 长列表/图片较多时滑动不卡死；`onDestroy` 后回到应用状态正常重建
- [ ] X5 内核（微信/QQ 内嵌打开宿主）下核心流程可用
- [ ] 横竖屏切换、息屏再亮屏后应用状态恢复（onPause/onResume 路径）

## 2. 弱网与不稳定网络

- [ ] 首次加载：慢速网络下有加载态，不白屏、不重复提交
- [ ] 请求失败有可读错误与重试出口（`SdkRequestError.retryable`）
- [ ] 自动化参考：`probe-market-dev-preview.mjs` 已含慢速 3G 模拟段，可作回归
- [ ] 断网恢复后实时订阅自动重连（context.data.realtime / channels）

## 3. 共享账号与多端

- [ ] 同一账号两台设备同时使用，KV 数据表现符合预期（后写覆盖或各自隔离，与应用语义一致）
- [ ] 切换账号后应用数据隔离正确（storage 按 `ci:app:<name>:` 前缀 + 账号缓存区分）
- [ ] 班管暂停应用后，学生端进入被拦截（404 提示），恢复后立即可用
- [ ] 敏感能力（相机/麦克风/剪贴板读取）在未授权时给出可恢复的提示，不静默失败

## 4. 独立第三方作者从零试用（最有价值的验收）

请一位**没有看过本项目代码**的开发者，只给：

1. devkit 包与分发说明；
2. 一台开启 `CLASSINTRA_DEV_PREVIEW=1` 的测试宿主（含班管账号）；
3. [开发指南](./third-party) 与随包 `SDK.md`。

观察并记录：

- [ ] 能否在 30 分钟内完成 `create → check → preview` 并在宿主里看到自己的应用
- [ ] 预览改代码后的反馈循环是否顺畅（前端刷新即生效、后端 `--watch` 自动重挂）
- [ ] 遇到的第一个障碍是什么（文档缺口通常在这里暴露）
- [ ] `install --source local` 测试安装是否一次成功；失败时错误信息是否可自助定位
- [ ] 卸载/重装后作者自己的测试数据表现是否符合 SDK.md 的承诺

## 5. 提交前最后一步

- [ ] `npx classintra-devkit check <目录> --json` 干净通过（零错误零警告）
- [ ] `npx classintra-devkit pack <目录> --write <market>/index.json` 后由维护者在测试实例走一遍安装 → 启停 → 更新 → 卸载
- [ ] 版本号已递增、CHANGELOG 已写、`minHostVersion`（若声明）与真实依赖的宿主能力一致
- [ ] screenshots/ 至少两张（1043×787，深浅主题各一）

## 6. 2.0 宿主发版复核（维护者）

- [ ] `pnpm --dir client test`、`pnpm --dir server test` 全绿
- [ ] `pnpm verify:schema`、`pnpm verify:modules` 通过
- [ ] 构建产物由 `client/dist/` 直接提供；发版后重启服务加载后端路由与 WS 变更
- [ ] 跨班实例确认 `RELAY_SECRET` 与 `xy_peer` 登记，局域网/Tailscale 双地址延迟择优有效
- [ ] 钱包入口调整后，聊天支付卡片与社区集市仍能正常发起红包/转账/收款
- [ ] 新用户默认壁纸为 Unsplash 授权「极光夜」实景图；老用户已保存壁纸不被覆盖
- [ ] 详细结果与变更清单见 [2.0.0 发布说明](/releases/2.0.0)
