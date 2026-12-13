# Shadowrocket 开屏广告屏蔽规则

一份给小火箭（Shadowrocket）用的域名拦截规则集，用来屏蔽中文 App 的开屏广告。共 **95 条**域名，格式 `DOMAIN-SUFFIX,<域名>,REJECT`。

## 这是什么、怎么来的

- 起点是 [Swipt](https://swipt.io) 官方 Swiplets 里的 `skip-chinese-ads`（[swipt-automation/official-swiplets](https://github.com/swipt-automation/official-swiplets)，`skip-chinese-ads/src/rules.ts`，commit `c15eefc38bced2c3414cb584903328bd2bac5b19`）。它统计了 234 个 App 的开屏广告各用了哪个广告 SDK，共 19 个 SDK，App 与 SDK 的对照见本仓库 [`app-sdk-table.md`](app-sdk-table.md)。
- Swipt 是在屏幕上点「跳过」（UI 层，且需要 iOS 27）；本规则是在网络层拦广告请求域名，iOS 26 的小火箭就能用。两者不是一回事：**拦域名 ≠ 点跳过**，有的 App 拉不到广告直接进主界面，有的会卡几秒等超时，有的可能白屏/重试，效果逐个 App 实测。
- `rules.ts` 里只有 UI 类名、没有域名，所以域名是按 SDK 对照表，另行从公开规则库和官方文档核对出来的，每个域名都有来源，没有凭空编的。

## 域名来源

- CatherineLorraine/QuantumultX-AdBlock-CN-backup，`tools/data/splash_sdk.conf`（开屏 SDK 域名精选清单）
- blackmatrix7/ios_rule_script，`rule/Shadowrocket/Advertising/Advertising.list`（注：其中 `kepler.jd.com`、`bdsp.x.jd.com`、`keplerapi.jd.com`、`mapi.m.jd.com` 原为 DOMAIN-KEYWORD 条目，本规则转写为 DOMAIN-SUFFIX，匹配面更窄）
- ConnersHua/RuleGo，`Surge/Ruleset/Extra/Reject/Advertising.list`
- privacy-protection-tools/anti-AD，`anti-ad.net/surge.txt`
- AdGuard 过滤器 / 2Gardon SMAdHosts / TG-Twilight AWAvenue-Ads-Rule hosts（含 issue #48 的京东广告 SDK 域名）
- 官方文档（Sigmob 竞价接口、友盟、TopOn 等）
- 另有少量域名经实测请求日志核对出现过；已被后缀覆盖的子域不重复成行（如 `sdk.e.qq.com` 被 `e.qq.com` 覆盖）。

## 覆盖情况（13 / 19 个 SDK）

| SDK | 覆盖 App 数 | 域名条数（整合版） | 说明 |
|---|---|---|---|
| csj 穿山甲 | 117 | 13 + 12 | 含 snssdk/toutiao 配置上报域、bytecdn.cn、tosv.byted.org（见风险） |
| gdt 广点通 | 110 | 8 + 3 | 含 beacon/btrace/l.qq.com |
| tencent 腾讯 | 23 | 与 gdt 共用 | 靠 gdt 组覆盖 |
| baidu 百度百青藤 | 53 | 11 + 1 | 含 hm.baidu.com |
| kuaishou 快手 | 51 | 13 + 1 | 含 js-ad.a.yximgs.com |
| beizi 倍孜 AdScope | 40 | 1 | 聚合平台，拦 beizi.biz 只断聚合配置，底层广告仍走 csj/gdt 等；卡顿先删这一条 |
| ubix UBiX | 27 | 1 | ubixioe.com 与 UBiX 的关联仅见于通用去广告列表，无官方证据 |
| sigmob Sigmob | 24 | 2 | 官方接口 adservice.sigmob.cn 已被 sigmob.cn 后缀覆盖 |
| jd 京东 JAD | 22 | 5 + 15 | 含 kepler 等，见风险 |
| tobid TopOn / WindMill | 12 | 2 | 聚合平台，同 beizi |
| adgain AdGain | 6 | 1 | 两个通用列表一致收录，无官方文档 |
| bytedance 字节 BDA | 20 | 与 csj 共用 | 靠 csj 间接覆盖 |
| pangle 穿山甲国际版 | 8 | 已在 csj 组 | pangle.io / pangle.cn / pangleglobal.com |
| umeng 友盟（弹窗关闭组） | — | 3 | 主要是统计/推送 |
| tmead（弹窗关闭组） | — | 3 | 未经开屏场景单独验证 |

合计 95 条。覆盖计数口径：bytedance 与 csj 同属字节域名家族、tencent 与 gdt 共用，故计覆盖；dcloud 聚合第三方 SDK、无自有广告域，故计未覆盖（见下）。共享正文裸域（toutiao.com、qq.com、baidu.com、jd.com、snssdk.com、pstatp.com 等）一律未拦，只拦专用子域。

### 未覆盖的 SDK（未找到可靠专用域名，不猜）

- **cjzf（5 个 App）、cxh（9）、flink（7）、sdm（11）、xhLaunchAd（15）**：无可靠专用域名。
- **dcloud（7）**：uni-ad 是聚合框架，无自有广告域，靠它聚合的 csj/gdt/kuaishou/baidu/sigmob 间接覆盖。
- **meishu、qumeng、fln、hc（弹窗关闭组，hc 有 17 个 App）**：无可靠专用域名，广告实际走其聚合的各平台域名。

这些 SDK 的 App 开屏广告仍可能出现，需要抓包找域名或等公开库更新。

## 用法（Shadowrocket）

1. 小火箭 → 配置 → ⓘ → 规则 → 右上角 + → 添加规则集。
2. 类型选 **RULE-SET**，粘贴规则文件的 URL（本仓库 `shadowrocket-ads-block.list` 的 raw 链接，或 jsDelivr 链接），策略选 **REJECT**。两个链接二选一，可直接复制粘贴：
   - GitHub raw：https://raw.githubusercontent.com/simonming8888/shadowrocket-ads-block/main/shadowrocket-ads-block.list
   - jsDelivr（国内更稳）：https://cdn.jsdelivr.net/gh/simonming8888/shadowrocket-ads-block@main/shadowrocket-ads-block.list
3. `.list` 是规则集文件、没有 `[Rule]` 头，不是 `.conf`，不能当配置导入；本地导入走「本地规则集」，不要写 `RULE-SET,<本地路径>`。
4. REJECT 集放在 DIRECT 白名单例外**之后**，否则白名单不生效（Shadowrocket 按顺序、命中第一条即停）。
5. 更新：域名会过期/新增，某 App 开屏复燃时，先看小火箭请求日志里该 App 启动时在请求哪个广告域，再补。

## 实测结论

- 作者自 **2026-11-08** 起长期实测：开屏广告基本消失；**收益类（激励视频）广告仍在，属正常**，那是用户主动点的、走另外的接口，不在开屏这套域名里。
- 最初规则分两组：默认组 57 条 + 待验证组 38 条（共享/配置/上报/通用 API 域）。待验证组长期实测可行后，**2026-12-13 整合为一份 95 条**，即本文件。
- 早期启用待验证组时曾出现手机发烫；作者长期使用后确认两组同开可行，未再报告发烫。如实说明：不保证所有设备、所有 App 都无发烫，SDK 重试行为因 App 而异，异常时按下方风险逐条排查。

## 风险

- 拦域名后个别 App 可能卡几秒、白屏或重试，只能逐个实测；某 App 异常，先在小火箭请求日志里看它被拦了哪个域，删对应行。
- `kepler.jd.com` 是京东开普勒开放平台，承接第三方 App 内嵌京东购物入口（如手机百度「京东特供」入口），拦了会断这类购物入口，介意者自行删该行。
- `bytecdn.cn`、`tosv.byted.org` 是字节通用素材 CDN/对象存储，广告素材与正文素材共用，拦了可能断正文图片/视频；`img-x.jd.com`、`dgstatic.jd.com` 分别是京东图片 CDN 与静态资源域，拦了可能商品图/页面样式异常。这些警告注释在规则文件里逐条保留。
- 部分 SDK 域名可能已变更，公开库更新有滞后。

## 验证

整合时用程序校验（2026-12-13）：整合版 95 条、去重无重复、格式全合法，且域名集合与整合前两文件（57 + 38）完全一致，不丢不增。

```
merged rule_lines=95 unique=95 bad_format=[] duplicates=[]
set_equal_to_original_57_plus_38=True
ALL CHECKS PASSED
```

## License

GPL-3.0，见 [`LICENSE`](LICENSE)。上游 official-swiplets 为 GPLv3，本规则基于其 App-SDK 对照数据，保持一致。
