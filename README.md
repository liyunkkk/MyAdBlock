# MyAdBlock · 自用 Surge 去广告合集

集中维护自己手机上各 App 的去广告规则与脚本。所有脚本都存在本仓库里，**改完推到同一个文件，在 Surge 里对脚本点「更新」即可生效**，不需要换 URL 或重装模块。

## 包含内容

| 文件 | 说明 |
|---|---|
| `MyAdBlock.sgmodule` | 主模块：广告 SDK 域名拦截 + 起点读书 / 中国移动小程序 / 携程小程序 / 养基宝去广告 |
| `scripts/qidian_ad_silent.js` | 起点读书去广告（静默版，去掉了原版失败时的弹窗通知） |
| `scripts/chinamobile.ads.js` | 中国移动小程序去广告（镜像自 ddgksf2013） |
| `scripts/ctripAds.js` | 携程小程序去广告（镜像自 ddgksf2013） |
| `modules/ChinaMobile-fixed.sgmodule` | 中国移动 App 净化模块修版（放行登录风控 `yxfk.market.chinamobile.com` 与极光推送，避免登录报「数据异常」） |
| `notes/sources.md` | 第三方规则/脚本来源与上游说明 |

另外 Surge 里还启用了两个第三方大模块，不在这里重复存放：`Advertising`（blackmatrix7，739 条 URL Rewrite + 698 MITM host）和 `中国移动`（本仓库 `modules/ChinaMobile-fixed.sgmodule` 的线上版本）。

## 安装 / 更新

1. Surge → 模块 → ＋ → 从 URL 安装：
   `https://raw.githubusercontent.com/liyunkkk/MyAdBlock/main/MyAdBlock.sgmodule`
2. 安装后确认模块已启用（如未启用，在模块页勾选；用 MCP 时执行 `set_modules_enabled`）。
3. 以后修改脚本：推到本仓库对应文件 → Surge → 外部资源 / 脚本里点「更新」（或用 Minis 让我直接调 `update_external_resource`）。模块地址不用变。

## 新增一个 App 的去广告

1. 抓包看它请求哪些广告接口 / SDK 域名（Surge 抓包或 `list_requests`）。
2. 能直接拦域名的，在 `MyAdBlock.sgmodule` 的 `[Rule]` 加 `DOMAIN(-SUFFIX),xxx,REJECT`，并在 `[MITM]` 里按需要 `%APPEND%` 补主机名。
3. 需要改返回 JSON 的，在 `scripts/` 新增脚本，在 `[Script]` 加一行指向 `https://raw.githubusercontent.com/liyunkkk/MyAdBlock/main/scripts/xxx.js`；脚本里建议用 `console.log` 而不是 `$notification.post`，避免接口变动时反复弹窗。
4. 若该 App 的 MITM 证书需要，在主配置 `[MITM]` 的 `hostname` 里加域名。**不要把 `ca-p12` / `ca-passphrase` 放进这个公开仓库。**

## 注意

- 本仓库是 public，Surge 才能免鉴权从 raw 地址拉取；请勿提交 Cookie、Token、MITM 私钥等敏感内容。
- 全局拦广告 SDK 可能顺带拦掉某些 App「看广告领奖励」的功能，遇到时把对应域名改为 DIRECT。
