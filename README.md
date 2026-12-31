# 我的 GKD 整合订阅

个人维护的 GKD 规则订阅，以较新的整合订阅为底包，并参考 AIsouler 旧订阅进行去重和同源核对。

## 订阅地址

国内网络优先使用 jsDelivr 地址：

```text
https://fastly.jsdelivr.net/gh/xm0710/my-gkd-subscription@main/dist/gkd.json5
```

GitHub Raw 备用地址：

```text
https://raw.githubusercontent.com/xm0710/my-gkd-subscription/main/dist/gkd.json5
```

版本检查文件：

```text
https://fastly.jsdelivr.net/gh/xm0710/my-gkd-subscription@main/dist/gkd.version.json5
```

## 当前内容

- 1110 个应用
- 3946 个新版活动应用规则组
- 10 个新版活动全局规则组
- 1527 个 AIsouler 旧版归档应用规则组（默认关闭）
- 3 个 AIsouler 旧版归档全局规则组（默认关闭）
- 16 个规则分类

## 合并原则

- 新版《GKD整合订阅》作为活动底包，保留其选择器扩展、Activity 补全和步骤合并。
- AIsouler 中未与新版完全一致的规则不会被删除，统一以 `旧版归档｜` 前缀保留，但默认关闭，避免与新版同场景规则重复点击。
- 需要旧规则时，在 GKD 中搜索“旧版归档”或原规则名，手动启用；同一界面不要同时启用新旧两个竞争规则组。
- 规则是否适配当前 App 版本，仍需在手机上实际验证。

## 更新

`gkd.json5` 中使用独立订阅 ID，并将更新地址指向本仓库。更新时重新生成 `dist/gkd.json5` 与 `dist/gkd.version.json5`，提交到 `main` 分支即可。

## 来源

- AIsouler GKD Subscription：`https://github.com/AIsouler/GKD_subscription`
- GKD 整合订阅：`https://github.com/yf9571341941-cmd/My-GKD-Subscription`

规则版权归原作者所有；本仓库仅用于个人整合备份和使用。
