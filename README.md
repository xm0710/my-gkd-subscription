# 我的 GKD 整合订阅

个人维护的 GKD 规则订阅，以较新的整合订阅为底包，并参考 AIsouler 旧订阅进行去重和同源核对。

## 订阅地址

在 GKD 中添加以下 Raw 地址：

```text
https://raw.githubusercontent.com/xm0710/my-gkd-subscription/main/dist/gkd.json5
```

如果 GitHub Raw 访问不稳定，可使用 jsDelivr 镜像：

```text
https://fastly.jsdelivr.net/gh/xm0710/my-gkd-subscription@main/dist/gkd.json5
```

版本检查文件：

```text
https://raw.githubusercontent.com/xm0710/my-gkd-subscription/main/dist/gkd.version.json5
```

## 当前内容

- 1110 个应用
- 3946 个应用规则组
- 10 个全局规则组
- 16 个规则分类

## 合并原则

- 不机械叠加两份订阅中的同名规则，避免同一界面出现重复点击或步骤竞争。
- 旧订阅中的规则组与新包进行了包名、名称、选择器、Activity、快照链接和 `preKeys` 引用核对。
- 新包已经包含旧包的全部应用；未同名匹配的旧规则组多数为改名、合并或步骤扩展。
- 规则是否适配当前 App 版本，仍需在手机上实际验证。

## 更新

`gkd.json5` 中使用独立订阅 ID，并将更新地址指向本仓库。更新时重新生成 `dist/gkd.json5` 与 `dist/gkd.version.json5`，提交到 `main` 分支即可。

## 来源

- AIsouler GKD Subscription：`https://github.com/AIsouler/GKD_subscription`
- GKD 整合订阅：`https://github.com/yf9571341941-cmd/My-GKD-Subscription`

规则版权归原作者所有；本仓库仅用于个人整合备份和使用。
