# Shadowrocket 规则集

<p align="center">
  <a href="https://github.com/jingcaifeng666-prog/shadowrocket-rules"><img src="https://img.shields.io/github/stars/jingcaifeng666-prog/shadowrocket-rules?style=flat-square" alt="GitHub stars"></a>
  <a href="https://github.com/jingcaifeng666-prog/shadowrocket-rules/blob/main/LICENSE"><img src="https://img.shields.io/github/license/jingcaifeng666-prog/shadowrocket-rules?style=flat-square" alt="License: MIT"></a>
  <img src="https://img.shields.io/github/last-commit/jingcaifeng666-prog/shadowrocket-rules?style=flat-square" alt="Last commit">
  <img src="https://img.shields.io/badge/Shadowrocket-RULE--SET-blue?style=flat-square" alt="Shadowrocket RULE-SET">
  <img src="https://img.shields.io/badge/平台-iOS-000000?style=flat-square" alt="Platform: iOS">
</p>

<p align="center"><b>Shadowrocket（小火箭）分流规则集：币圈、Muse、Apple Intelligence、Airalo、Roblox，外加一份开箱即用的完整配置。</b></p>

<p align="center">复制一条链接，粘进小火箭，就能让对应的流量固定走你指定的节点。<br>不用再一条一条手写域名，不用再怕更新配置时把自己加的规则弄丢。</p>

> 仓库地址：https://github.com/jingcaifeng666-prog/shadowrocket-rules
>
> Siri AI 和 Muse 已经各有单独仓库，后续更新以新仓库为准：
> [siri-ai-shadowrocket-rules](https://github.com/jingcaifeng666-prog/siri-ai-shadowrocket-rules) ·
> [muse-shadowrocket-rules](https://github.com/jingcaifeng666-prog/muse-shadowrocket-rules)。
> 这个仓库继续保留 Crypto、Airalo、Roblox 和完整配置。

---

## 目录

- [这个仓库解决什么问题](#这个仓库解决什么问题)
- [规则一览](#规则一览)
- [快速开始（3 步）](#快速开始3-步)
- [规则详解](#规则详解)
  - [Crypto.list —— 币圈（237 条）](#cryptolist--币圈237-条)
  - [Muse.list —— Muse（20 条）](#muselist--muse20-条)
  - [AppleIntelligence.list —— Apple Intelligence / Siri AI（26 条）](#appleintelligencelist--apple-intelligence--siri-ai26-条)
  - [Airalo.list —— Airalo（1 条）](#airalolist--airalo1-条)
  - [Roblox.list —— Roblox（214 条全开）](#robloxlist--roblox214-条全开)
- [完整配置 Feng-Shadowrocket.conf](#完整配置-feng-shadowrocketconf)
- [顺序：规则放错位置等于没加](#顺序规则放错位置等于没加)
- [常见问题 FAQ](#常见问题-faq)
- [更新日志](#更新日志)
- [来源与致谢](#来源与致谢)
- [贡献与反馈](#贡献与反馈)
- [免责声明](#免责声明)
- [许可](#许可)

---

## 这个仓库解决什么问题

用小火箭时间一长，都会遇到这几件事：

1. **某个 App 总走错节点。** 比如币安一走美国节点就提示地区限制，Muse 一走香港节点语音通话就打不开——问题不在节点本身，在于没有一条规则把这个 App 的域名钉死在对的节点上。
2. **网上找不到现成的规则集。** 币圈就没有一个官方的、完整的规则集；Muse 的域名散落在各家 AI 规则表里，东拼西凑还容易把 Facebook、Instagram 一起拉进来“连坐”。
3. **规则写在配置里，更新一次丢一次。** 用上游链接直接覆盖配置，自己加的规则全没了。规则集（RULE-SET）就是为了解决这个：规则单独放一个链接，配置更新了，规则还在。

这个仓库就是把上面这些已经整理好、核实过的规则，一条链接一个文件地放出来。你只需要在配置里加一行 `RULE-SET`，剩下的事小火箭自己做。

**适合谁：**

- 用 Shadowrocket 的 iOS 用户；
- 玩币安、OKX、Bybit 等交易所，需要把币圈流量固定走日本 / 台湾节点的用户；
- 用 Muse，需要把 Muse 的流量固定走美国节点的用户（实时语音通话目前只放开美国、加拿大）；
- 想用 Apple Intelligence，又不想让它的流量落在苹果服务直连规则里的用户；
- 用 Airalo 买 eSIM，想让它稳定走代理或直连的用户；
- 玩 Roblox，老是「有时候能进游戏、有时候进不去」，想把域名流量钉死、顺带把 UDP 那段理顺的用户。

**不适合谁：** 不用 Shadowrocket 的用户（Clash / Surge / Loon 的规则格式不一样，这些 `.list` 文件不能直接拿去用）；以及只想“全局代理一把梭”的用户——这个仓库是给想精细化分流的人准备的。

---

## 规则一览

| 文件 | 条数 | 覆盖内容 | 建议策略 | 直链 |
| --- | --- | --- | --- | --- |
| `Crypto.list` | 237 | 币圈：交易所、钱包、行情数据、DeFi、NFT、链上浏览器、论坛资讯 | 币安节点（日本 + 台湾）\* | [Crypto.list](https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Crypto.list) |
| `Muse.list` | 20 | Muse：主站、个人虚拟机网关、Meta AI 后端、分享内容 | 美国节点 | [Muse.list](https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Muse.list) |
| `AppleIntelligence.list` | 26 | Apple Intelligence / Siri AI：中继、Siri 搜索、Private Cloud Compute mask | 美国节点（或等同美国节点的 AI 组） | [AppleIntelligence.list](https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/AppleIntelligence.list) |
| `Airalo.list` | 1 | Airalo 消费版 App 全站 | PROXY / DIRECT，按需 | [Airalo.list](https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Airalo.list) |
| `Roblox.list` | 214 | Roblox 全部域名：主域名、已知子域名明细、人机验证、中国区、关键词兜底，疑似相关的一并收 | DIRECT，或固定低延迟支持 UDP 的节点（不要自动切换组） | [Roblox.list](https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Roblox.list) |

\* **币安节点不是机场自带的组，是你配置里自己建的一个组**：一个 `url-test` 组，把台湾节点和日本节点的正则用 `|` 合并，自动在日台节点里挑延迟最低的。没有日台节点时这个组会是空的，规则也就落不到节点上——先确认你的订阅里有日本、台湾节点。

---

## 快速开始（3 步）

### 第 1 步：确认你的策略组里有节点

- **美国节点组**：里面要有美国节点，组类型是 `url-test`，会自动挑延迟最低的。
- **币安节点组**：里面要有日本、台湾节点，同样是 `url-test`。节点名里要带 `JP` / `TW` / `日本` / `台湾` 这些字，否则正则认不出来，组会是空的。
- 每个组点进去做一次延迟测试，确认不是全灰、全超时。

### 第 2 步：加规则

**方法一：规则页图形界面（推荐新手）**

1. 打开 Shadowrocket →「配置」→ 点进你正在用的配置 →「规则」→ 右上角 `+`。
2. 类型选 `RULE-SET`，粘贴下面对应文件的链接，策略选上表里的组，保存。
3. 加完确认规则数涨了：比如只加 Crypto 这一条，规则数应该 +1；加 Muse 这一条，同样 +1。

**方法二：编辑纯文本（推荐一次加多条）**

在配置的 `[Rule]` 开头、FINAL 之前粘贴下面这几行（策略按上表选，不用的那行删掉）：

```
RULE-SET,https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Crypto.list,币安节点
RULE-SET,https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Muse.list,美国节点
RULE-SET,https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/AppleIntelligence.list,美国节点
RULE-SET,https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Airalo.list,PROXY
RULE-SET,https://raw.githubusercontent.com/jingcaifeng666-prog/shadowrocket-rules/main/Roblox.list,DIRECT
```

### 第 3 步：验证

1. 回到小火箭首页，确认全局路由是「配置」，不是「全局代理」也不是「直连」。
2. 打开对应的 App 试一次：币安能打开、不提示地区限制；Muse 能正常聊天；Apple Intelligence 能正常触发；Airalo 能正常加载。
3. 不行先看 [常见问题 FAQ](#常见问题-faq)，不要先把策略改成别的组硬试——先分清是规则没命中、组里没节点，还是节点本身的地区问题。

---

## 规则详解

### Crypto.list —— 币圈（237 条）

**一句话：** 把币圈几乎所有常用域名一次性钉在日台节点上，币安不再误走美国节点。

**构成：**

| 部分 | 条数 | 说明 |
| --- | --- | --- |
| 黑矩阵原版 | 200 | blackmatrix7/ios_rule_script 的 Crypto.list，1 DOMAIN + 4 DOMAIN-KEYWORD + 195 DOMAIN-SUFFIX，原样保留 |
| 本仓库补全 | 37 | 补上原版缺的 Bitget、OKX、HTX、Gate、KuCoin、MEXC、Coinbase、Hyperliquid、crypto.com、Deribit 等 |

**覆盖类别：** 交易所、钱包、行情数据、DeFi、NFT、链上浏览器、论坛资讯。

**为什么是 237 条不是“全部”：** GitHub 上没有官方的、单一完整的“所有币圈域名”规则集。最全的现成就是黑矩阵这 200 条，而且最后更新是 2024-02-03，已经旧了，缺 Bitget 等新交易所。本仓库是在它基础上补的，补的域名来自 alexsuen/openclash-rules 的 crypto.yaml（只含 9 家主流交易所）和各家官方主域名。**没有真机抓包核实每个 App 的接口都全**，如果某个小众交易所的 App 还是打不开，大概率是它的接口域名不在这 237 条里，把域名发出来就能补。

**策略为什么是日台不是美国：** 交易所对节点地区有风控。币安不能走美国节点，OKX 等也一样，美国节点可能触发地区限制。遇到“地区限制”提示，先改走台湾或日本节点，不要硬用美国节点交易。**一个请求同一时间只能走一个节点**，不可能同时走日本和台湾两个——“币安节点”组的做法是把日台节点装进一个池子，`url-test` 每 600 秒测一次延迟，自动挑最低的，挂了自动换。

**一个提醒：** 这个规则集是整表走一个策略的，不只是币安——其他币圈 App 也会跟着走日台节点。如果你以后想让别的币圈 App 仍走美国节点，需要把币安单独的规则拆出来，放在 Crypto 规则集之前。

### Muse.list —— Muse（20 条）

**一句话：** 把 Muse App 的流量钉在美国节点上，语音通话、登录、虚拟机连接都不再因为节点地区出问题。

**构成（分三档）：**

| 档 | 条数 | 域名 | 说明 |
| --- | --- | --- | --- |
| 核心（最稳） | 4 | `muse.ai`、`metaaivm.com`、`metaaiusercontent.com`、`meta.ai` | 专门给 Muse 做的规则仓库核实过的 4 个域 |
| 扩展 | 8 | `museai.com`、`ecto1.ai`、`ecto1usercontent.com`、`meta-agents-apps.workers.dev`、`production.museai.com`、`meta-ohttp-config-prod.fastly-edge.com`、`meta-ohttp-relay-prod.fastly-edge.com`、`imagine.meta.com` | 来自 Ai.list 与社区抓包列表 |
| 2026-12-15 新增 | 8 | `hatch.club`、`node.hatch.one`、`genai-hatch-realtime.facebook.com`、`meta-ai-realtime.facebook.com`、`shortwave.facebook.com`、`ar-genai.graph.meta.com`、`ai.meta.com`、`aidemos.meta.com` | Synlence AI.list（2026-12-15 版）、Muse 扩展权限、社区逆向端点 |

**每条是干嘛的：**

- `muse.ai`：主站和 App 接口，登录、会话都在这上面，含 `platform.muse.ai`、`www.muse.ai`。
- `metaaivm.com`：你的个人虚拟机网关，App 通过 `wss://hatch.metaaivm.com` 连你的专属虚拟机，每台虚拟机还有单独的 `<vm>.metaaivm.com` 域名传文件。
- `metaaiusercontent.com`：分享出去的对话内容、附件存在这个域名下。
- `meta.ai`：Meta AI 后端，含 `agent.meta.ai`、`hatch-api.meta.ai`、`dev.meta.ai`。
- 其余 16 条是 Muse 相关的扩展域名，来自第三方整理的 Ai.list、Synlence AI.list、Muse 扩展权限与社区逆向端点，不是核心 4 域那种“专门给 Muse 做”的来源，但都是具体的主机名或后缀，加进来没有坏处。其中 `genai-hatch-realtime.facebook.com`、`meta-ai-realtime.facebook.com` 是实时语音相关，`shortwave.facebook.com` 是语音听写 ASR 端点，`ai.meta.com`、`aidemos.meta.com` 在 meta.com 下面，`meta.ai` 后缀盖不住，所以单独列。

**默认不加的 7 条鉴权域：**

`auth.meta.com`、`accountscenter.meta.com`、`meta.graph.meta.com`、`ar.graph.meta.com`、`graph.facebook.com`、`b-graph.facebook.com`、`www.facebook.com`。这 7 条在 `Muse.list` 文件里是注释掉的。平时不要放开——放开会把登录鉴权流量也拉过来。**只有登录、重登、Token 过期重登失败时**，再去掉行首的 `#` 放开，登完可以再注释回去。

**千万不要加的：** `meta.com`、`facebook.com`、`facebook.net`、`fb.com`、`fbcdn.net` 整域不要加。加了会把 Instagram、Quest、Facebook 全拉到美国节点去，连坐，浪费流量还可能影响别的 App。

**一个诚实说明：** 实时语音通话的媒体流可能还走另外的 Meta 媒体服务器，公开资料里没列出来。如果这 20 条都走美国节点、语音还是不行，下一步是在小火箭的「连接记录」里看 Muse App 实际还连了哪些域名，再补进去，不要凭空猜。

### AppleIntelligence.list —— Apple Intelligence / Siri AI（26 条）

**一句话：** 让 Apple Intelligence 和 Siri AI 的流量走美国节点，而不是落在苹果服务直连规则里。

**26 条域名（2026-12-15 合并全开版，iPhone 真机实测可用）：**

```
DOMAIN,apple-relay.apple.com
DOMAIN,apple-relay.cloudflare.com
DOMAIN,apple-relay.fastly-edge.com
DOMAIN,apple-relay.mask.apple-dns.net
DOMAIN-SUFFIX,apple-relay.akamaized.net
DOMAIN,cp4.cloudflare.com
DOMAIN,gspe1-ssl.ls.apple.com
DOMAIN,guzzoni.apple.com
DOMAIN-SUFFIX,smoot.apple.com
DOMAIN,mask-api.fe.apple-dns.net
DOMAIN,mask-api.icloud.com
DOMAIN,mask-t.apple-dns.net
DOMAIN,mask.apple-dns.net
DOMAIN-WILDCARD,*mask*.apple-dns.net
DOMAIN-WILDCARD,*mask*.icloud.com
DOMAIN-WILDCARD,*siri*.apple.com
DOMAIN-KEYWORD,siri
DOMAIN,guzzoni-apple-com.v.aaplimg.com
DOMAIN-SUFFIX,mask-h2.icloud.com
DOMAIN-SUFFIX,mask.icloud.com
DOMAIN-SUFFIX,gateway.icloud.com
DOMAIN,weatherkit.apple.com
DOMAIN-SUFFIX,ls.apple.com
DOMAIN,amp-api.apps.apple.com
DOMAIN,sf-api-token-service.itunes.apple.com
DOMAIN-SUFFIX,apps.mzstatic.com
```

**构成：** 前 13 条是核心版（核心中继 7 条、Siri / 搜索 2 条、Private Cloud Compute 的 mask 接口 4 条），后 13 条是扩展版（mask / siri 通配与关键词、iCloud gateway、天气、位置、App Store 令牌等）。

**来源：** 2026-12-15 逐个抓取 6 处原文核对后去重合并：SynlenceLab/SynlenceRule（6 条）、iab0x00/ProxyRules（10 条）、SukkaW/Surge（5 条）、rules.aapls.com 的 Ai.list（Apple Intelligence 节 8 条）、LingJingMaster/Shadowrocket-Rules（Apple 节 12 条）、RonZhu/apple-intelligence-china-mac 的 Mac 片段（约 22 条）与 dler-io/Rules。去重后共 24 个唯一主机名加 3 个通配 / 关键词模式，本文件 26 条全部启用。

**为什么全开：** 2026-12-15 iPhone 真机实测，只启用核心 13 条时配置模式 Siri AI 报错（全局代理能用、规则已排最上面），26 条全启用后配置模式可用，说明缺的域名在后 13 条里，具体哪几条未逐条排查。取舍是通配、关键词和 `ls.apple.com`、`apps.mzstatic.com` 大后缀会把天气、App Store 令牌等少量苹果服务也拉到美国节点。`api-siri-prod.apple.com` 在 Mac 片段里是直连（skip-proxy），不是走代理，未收录。仓库里的 `AppleIntelligence-Full.list` 是同一份 26 条的测试版文件，与正式版内容一致。

**用法要点（只解决分流，不保证能用 Apple Intelligence）：**

- 这是规则集，不是模块，**不要加入 HTTPS 解密**。
- 策略走美国节点，或者走等同美国节点的 AI 组（如果你的 AI 组走的全是美国节点，选 AI 也一样）。
- **必须放在苹果服务规则（`Apple/Apple.list`，策略苹果服务）之前**，否则会被苹果服务规则先命中，直接直连了。
- 不要把它加到 Host 里，也不要加到 HTTPS 解密域名里——Host 是改 DNS 解析，不是分流。
- 能不能用还取决于系统语言 / 地区、Siri 语言、App Store 账号地区等，规则只管分流。

### Airalo.list —— Airalo（1 条）

**一句话：** 一条规则就够了，Airalo 消费版 App 全站都走这条。

```
DOMAIN-SUFFIX,airalo.com
```

**为什么一条就够（2026-12-08 实测结论）：** Airalo 消费版 App 没有单独的 API 域名，`api.airalo.com` 根本不存在，接口就在 `www.airalo.com/api/…` 上。一条 `DOMAIN-SUFFIX,airalo.com` 就覆盖了网站、API（`www.airalo.com`）、图片（`cdn-revamp.airalo.com`、`cdn.airalo.com`）、深链（`app.airalo.com`）、功能开关（`feature-flags.airalo.com`）等全部第一方域名。

**不要加的：** `partners-api.airalo.com` 是合作伙伴 / 分销商专用接口，不要加进消费版规则。第三方（支付、登录、统计、推送）的域名也没有列进来——那条规则的目标是“让 App 能正常用”，不是“把 App 的所有流量都路由过去”。

### Roblox.list —— Roblox（214 条全开）

**一句话：** Roblox 相关域名全网统计合并，214 条全开，疑似的、备用的、各国的都收进来了，一条不漏；「有时候能进、有时候进不去」多半不是域名漏了，是进游戏那段 UDP 的问题，这节一起说清。

**统计口径：** 2026-12-27 全网核对后合并去重——Roblox 官方教育网络域名清单、社区 Roblox API 域名整理、DNS 过滤服务常用的 Roblox 服务域名表、社区维护的 Roblox 主域名清单。登录（`auth.roblox.com`）、接口（`apis.roblox.com`、`games.roblox.com`）、进游戏（`gamejoin.roblox.com`、`assetgame.roblox.com`）、客户端配置（`clientsettings.roblox.com`、`clientsettingscdn.roblox.com`）、素材（`assetdelivery.roblox.com`、`setup.rbxcdn.com`）这些核心子域名一条不少，下面还逐条列了明细。

**214 条构成（默认全开）：**

| 部分 | 条数 | 说明 |
| --- | --- | --- |
| 全部主域名 | 79 | `DOMAIN-SUFFIX` 后缀匹配：核心 `roblox.com`、`rbxcdn.com`、`rbxcdn.net`、`robloxcdn.com`，基础设施 `rbxinfra.com/.net`，短域名 `blox.com`、`rbx.com`、`rblx.co`，中国区 `roblox.cn`、`rbx.cn`、`robloxdev.cn`、`luobu.*`，各国域名 `roblox.jp`、`roblox.kr`、`roblox.de` 等，以及 `goblox.com`、`roblocks.com` 这类疑似备用域名，全部收 |
| roblox.com 子域名明细 | 104 | 官方清单 + 社区 API 整理的已知子域名逐条列出：登录、接口、进游戏、聊天、素材、遥测全在。后缀本来就盖住，逐条列是防漏、防以后改名 |
| rbxcdn.com 子域名明细 | 24 | 素材 / 更新 CDN 的已知子域名（`setup`、`js`、`static`、`fts`、`c0`–`c7`、`t0`–`t7` 等） |
| 第三方 / 疑似相关 | 5 | 人机验证 `cdn.arkoselabs.com`、`roblox-api.arkoselabs.com`，企业登录 `rbx.okta.com`，中国区入口 `roblox.qq.com`，`ro.blox.com`。另外 `arkoselabs.com` 整域也在主域名表里全开，代价是别的网站用 Arkose 验证时也会跟着走同一策略 |
| 关键词兜底 | 2 | `DOMAIN-KEYWORD,roblox`、`DOMAIN-KEYWORD,rbxcdn`：域名里带这两个词的全收，疑似的也不漏。代价是名字里带 roblox 的第三方站点也会连坐，不想要可关这两条 |

不想要哪部分，下载后改本地规则、行首加 `#` 关掉即可。核心的 `roblox.com`、`rbxcdn.com` 两条别关。

**策略怎么选：**

- 人在能直连 Roblox 的地区：选 **DIRECT**。游戏对延迟最敏感，能直连就别绕节点，这是最稳的。
- 必须走代理：选一个**固定、低延迟、支持 UDP 转发**的节点。不要选 `url-test` 自动切换的组——游戏途中它一测速换了节点，你的出口 IP 就变了，轻则掉线，重则进不去。订阅设置里的「UDP 转发」要保持开启。

**真正卡住进游戏的，往往是 UDP 那段：**

点进游戏之后，游戏本体走的是 **UDP 49152–65535**，直连游戏服务器的 IP，不走域名。所以域名规则写得再全，也管不着这一段。「有时候能进、有时候进不去」最常见的就是这里出问题：

1. **节点不支持 UDP 转发。** 懒人配置里有一行 `udp-policy-not-supported-behaviour = REJECT`，意思是 UDP 流量匹配到不支持 UDP 的节点时直接拒绝。自动组这轮挑的节点支持 UDP 就能进，下一轮挑到不支持的就进不去——症状正好是时好时坏。能直连的话，把这行改成 `DIRECT`，UDP 就直连出去，不再被拒；必须走代理的话，换支持 UDP 的节点。
2. **自动切换组中途换节点。** 同上，固定一个节点玩。
3. **启动游戏本身不支持代理。** Roblox 官方网络说明里写了，点 Play 启动游戏这一步目前不支持代理，`assetgame.roblox.com` 要能直接到达。这也是能直连就 DIRECT 的原因之一。

**一个诚实说明：** 这份清单是公开资料整理（Roblox 官方教育网络域名清单、社区 API 域名整理、各家 DNS 过滤的 Roblox 服务域名表），没有真机抓包逐条核实。域名部分基本不会漏，漏的只会是游戏服务器那段 IP 流量——那段本来就没有域名可写，靠上面 UDP 三条解决。

---

## 完整配置 Feng-Shadowrocket.conf

如果你不想一条一条加规则，直接用这份现成的完整配置也行。

**它是什么：** 基于 lazy_group.conf（2026-12-01 版）做的定制版，现为 v5（2026-12-15）。相对原版只改了这些：

| 改动 | 说明 |
| --- | --- |
| YouTube、Netflix 分组默认选择 | 从 PROXY 改成「美国节点」 |
| 新增「币安节点」组 | `url-test`，台湾 + 日本节点正则用 `\|` 合并，自动挑延迟最低的 |
| `[Rule]` 开头加 Crypto 规则集 | 走币安节点 |
| `[Rule]` 开头加 Siri AI 26 条 | 走新仓库 siri-ai-shadowrocket-rules 的 RULE-SET 链接，策略 AI（美国节点），排最上面 |
| `[Rule]` 开头加 Muse 32 条全开 | 走新仓库 muse-shadowrocket-rules 的 RULE-SET 链接，策略 AI（美国节点） |

**其余全部原样：** 国内 App（抖音 / 小红书 / 微信 / 哔哩哔哩等）直连、GEOIP CN 直连、FINAL 走代理、游戏平台与 AI 分组都在、`ipv6=true / prefer-ipv6=false`、`block-quic=all-proxy`、DNS 用 doh.pub + 阿里。

**导入方法：**

1. Shadowrocket「配置」页添加为本地配置并选中使用。
2. 首页全局路由确认是「配置」。
3. 延迟测试方法选 CONNECT，做一次连通性测试，挑可用节点。

**两个不要：**

- 不要用上游链接直接覆盖它，否则上面这些改动和你自己加的规则会丢。以后要更新懒人配置时，先拿新版再按上面这张表重改一遍。
- 自加规则请加在 `[Rule]` 开头带“# 我的规则”标记的那几行，不要混进原版规则里。

---

## 顺序：规则放错位置等于没加

Shadowrocket 的规则是按顺序匹配的，第一条命中的就生效，后面的不再看。所以：

1. **Muse、Apple Intelligence、Crypto 这些规则，要放在通用 AI、Facebook、Global 规则上面，FINAL 前面。** 放下面会被通用规则先命中，等于白加。
2. **Apple Intelligence 那条，必须放在苹果服务规则（`Apple/Apple.list`）之前。**
3. **Crypto 那条，放 FINAL 之前就行**，它和 Muse 的域名不重叠，互相不抢。
4. 加完之后看一眼规则数：只加 Crypto 这一条，规则数 +1；只加 Muse 这一条，规则数 +1。如果没涨，说明没加上。

---

## 常见问题 FAQ

**Q1：币安 App 打不开 / 提示地区限制，怎么办？**

先分清三种可能：① 规则没命中（Crypto 那条是不是在 FINAL 前面、策略是不是币安节点）；② 币安节点组是空的（订阅里没有日台节点，或者节点名不带 JP / TW / 日本 / 台湾这些字，正则认不出来）；③ 节点 IP 本身被风控。先按这个顺序查，不要直接改走美国节点——币安不能走美国节点，改了更不行。单台湾、单日本都试一下，再决定。

**Q2：Muse 还是走香港 / 别的节点，怎么办？**

先确认 Muse.list 那条在不在、策略是不是美国节点、顺序是不是在通用 AI 规则上面。再确认美国节点组里有节点、延迟测试能通。如果都对了还是不对，看小火箭的连接记录，找 Muse App 实际连的域名有没有漏网的，补进来。语音通话的媒体流可能走另外的 Meta 媒体服务器，公开资料里没有，先看记录再补，不要猜。

**Q3：Muse 登录不上 / Token 过期重登失败，怎么办？**

把 `Muse.list` 里注释掉的 7 条鉴权域放开（去掉行首 `#`），登录完成后再注释回去。不要把 `facebook.com` 整域加上。

**Q4：Apple Intelligence 加了规则还是用不了，怎么办？**

先确认两点：规则在苹果服务规则之前，策略是美国节点或等同美国节点的 AI 组。这条规则只解决分流，不保证能用 Apple Intelligence——能不能用还取决于账号、地区、机型这些规则管不着的事。

**Q5：规则加了，规则数没涨，是怎么回事？**

RULE-SET 那行本身只算 1 条规则，里面的 237 条是远程拉取的，不会全算进本地规则数。看规则集 URL 的计数涨没涨（比如 36/36 变成 37/37），那个才是加上了的证据。

**Q6：更新懒人配置会不会把这些规则弄丢？**

会——如果你用上游链接直接覆盖配置。所以规则要走 RULE-SET 链接（规则在仓库里，不在配置里），自加规则放 `[Rule]` 开头的“# 我的规则”处，更新时只保留那几行。或者直接用本仓库的 `Feng-Shadowrocket.conf`，它已经把这些都写进去了。

**Q7：Crypto.list 里的 237 条，多久更新一次？**

上游黑矩阵那份最后更新是 2024-02-03，已经旧了，本仓库补的 37 条是 2026-12-09 补的。以后有新的交易所、或者发现某个 App 的接口域名不在表里，就补进来发新版。不会为了更新而更新——没新域名就不发版。

**Q8：这些规则在 Clash / Surge / Loon 里能用吗？**

不能直接用。`.list` 是 Shadowrocket 的 RULE-SET 格式，Clash 用的是 YAML，Surge / Loon 各有自己的格式。虽然域名本身是一样的，但格式要转换，不要直接把文件后缀一改就粘过去。

**Q9：Roblox 加了规则还是有时候进不去游戏，怎么办？**

先别怀疑域名漏了。进游戏之后走的是 UDP 49152–65535 直连服务器 IP，域名规则管不着。按顺序查：① 策略是不是 DIRECT，或者固定低延迟支持 UDP 的节点（自动切换组先换掉）；② 订阅的「UDP 转发」开着没有；③ 配置里 `udp-policy-not-supported-behaviour` 是不是 `REJECT`，能直连就改 `DIRECT`。三样都对了还进不去，再看小火箭连接记录里 Roblox 实际连了什么。

**Q10：HTTPS 解密要不要开？要不要加 `*.apple.com`？**

只连美国节点看 YouTube / Netflix 4K，HTTPS 解密本身可以不开，代理照样走。只有去广告、改写这类要看 HTTPS 内容的模块才需要解密。`*.apple.com`、`*.icloud.com` 不要加进解密域名——加了 App Store、iCloud 同步、Apple ID 登录、iMessage / FaceTime 大概率出问题，苹果有证书锁定。

---

## 更新日志

| 日期 | 版本 | 改动 |
| --- | --- | --- |
| 2026-12-27 | — | 新增 Roblox.list（214 条全开）：全网统计合并主域名 + 子域名明细 + 疑似相关 + 关键词兜底，附 UDP 进不去游戏的排查（节点 UDP 支持、自动切换组、启动不支持代理） |
| 2026-12-15 | — | AppleIntelligence.list 更新为 26 条合并全开版：6 处来源去重（24 个唯一主机名），iPhone 真机实测核心 13 条配置模式报错、26 条全开可用 |
| 2026-12-15 | v5 | 完整配置更新 v5：Siri AI 26 条 + Muse 32 条全开改走两个新仓库链接；Muse.list 说明同步 32 条全开 |
| 2026-12-15 | — | Muse.list 更新为 20 条：全网复核新增 hatch.club、node.hatch.one、实时语音与听写端点、ai.meta.com 等 8 条 |
| 2026-12-15 | — | AppleIntelligence.list 更新为 13 条合并版：6 处来源去重（24 个唯一主机名），启用核心中继 7 条、Siri / 搜索 2 条、mask 4 条，宽松通配与 Mac 专用条目注释保留 |
| 2026-12-11 | v1.0 | 首版发布：Crypto.list（237 条）、Muse.list（12 条）、AppleIntelligence.list（6 条）、Airalo.list（1 条）、Feng-Shadowrocket.conf（完整配置 v4） |
| 2026-12-09 | — | Crypto.list 补全：黑矩阵 200 条原样保留，补 37 条（Bitget、OKX、HTX 等） |
| 2026-12-08 | — | Airalo 域名实测：确认消费版无单独 API 域名，一条后缀规则足够 |
| 2026-12-07 | — | AppleIntelligence.list 核实：6 条中继域名，确认用法与顺序 |
| 2026-12-05 | — | Feng-Shadowrocket.conf 起点：基于 lazy_group.conf 2026-12-01 版，YouTube / Netflix 改走美国节点 |

---

## 来源与致谢

- **Crypto.list**：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 的 Crypto.list（200 条）原样保留；补全参考 [alexsuen/openclash-rules](https://github.com/alexsuen/openclash-rules) 的 crypto.yaml 与各家官方主域名。
- **Muse.list**：核心 4 域来自 [qq2292228620-svg/Muse.Loon.rule](https://github.com/qq2292228620-svg/Muse.Loon.rule) 的 Muse.list；扩展参考 [rules.aapls.com 的 Ai.list](https://rules.aapls.com/RuleSet/Ai.list)（Meta / Muse AI 节）、[SynlenceLab/SynlenceRule 的 AI.list](https://github.com/SynlenceLab/SynlenceRule)（2026-12-15 版）、[nullgen-inc/ai-blocklist](https://github.com/nullgen-inc/ai-blocklist) 的 Muse 域名表、Muse Chrome 扩展权限与社区逆向端点，2026-12-15 全网复核后扩到 20 条。
- **AppleIntelligence.list**：2026-12-15 合并 6 处来源——[SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule)、[iab0x00/ProxyRules](https://github.com/iab0x00/ProxyRules)、[SukkaW/Surge](https://github.com/SukkaW/Surge)、[rules.aapls.com 的 Ai.list](https://rules.aapls.com/RuleSet/Ai.list)、[LingJingMaster/Shadowrocket-Rules](https://github.com/LingJingMaster/Shadowrocket-Rules)、[RonZhu/apple-intelligence-china-mac](https://github.com/RonZhu/apple-intelligence-china-mac) 与 dler-io/Rules，逐个抓取原文核对、去重后 26 条全部启用（真机实测核心 13 条不够）。
- **Airalo.list**：2026-12-08 实测整理，详见本仓库的整理结论（消费版无单独 API 域名）。
- **Roblox.list**：2026-12-27 整理，参考 Roblox 官方教育网络域名清单（14 个主机名 + UDP 49152–65535 + 启动不支持代理）、社区 Roblox API 域名整理与 DNS 过滤服务常用的 Roblox 域名表，合并成 214 条全开规则。
- **Feng-Shadowrocket.conf**：基于 [lazy_group.conf](https://lowertop.github.io/Shadowrocket/lazy_group.conf)（2026-12-01 版）定制。
- 感谢以上上游作者。规则本身是公开信息的整理，版权归各自原作者所有。

---

## 贡献与反馈

- 发现某个 App 的域名不在表里：把域名发出来（小火箭连接记录里能看到），或者直接提 Issue / Pull Request，附上域名和它是哪个 App 的。
- 发现某条规则失效、某个交易所改了域名：同样提 Issue，写清楚 App、时间、现象。
- 不要提“能不能加个 XX 功能”这种和规则无关的需求——这个仓库只做分流规则。

---

## 免责声明

- 本仓库的规则只做**分流**，不保证任何 App、任何服务一定能用。能不能用还取决于账号、地区、节点质量、服务商风控，这些规则管不着。
- 交易所相关规则仅用于分流，不构成任何投资建议。交易有风险，节点地区、风控策略随时会变，遇到限制提示请以交易所官方提示为准，不要硬换节点交易。
- 规则里的域名来自公开资料整理与实测，未逐条做真机抓包核实；小众 App 的接口域名可能不在表里，欢迎补。
- 使用本仓库即代表你理解：分流规则只是把流量指到某个节点，节点本身的质量、速度、稳定性由你的机场 / 订阅负责。

---

## 许可

MIT License，见 [LICENSE](LICENSE)。
