# Shadowrocket 开屏广告屏蔽规则

一份给小火箭（Shadowrocket）用的域名拦截规则集，用来屏蔽中文 App 的开屏广告。共 **145 条**域名，格式 `DOMAIN-SUFFIX,<域名>,REJECT`。

## 这是什么、怎么来的

- 起点是 [Swipt](https://swipt.io) 官方 Swiplets 里的 `skip-chinese-ads`（[swipt-automation/official-swiplets](https://github.com/swipt-automation/official-swiplets)，`skip-chinese-ads/src/rules.ts`，版本 0.2.0，commit `ba62b7b`，2026-12-13 同步）。它统计了 297 个 App 的开屏广告各用了哪个广告 SDK，共 35 个 SDK，App 与 SDK 的对照见本仓库 [`app-sdk-table.md`](app-sdk-table.md)。
- Swipt 是在屏幕上点「跳过」（UI 层，且需要 iOS 27）；本规则是在网络层拦广告请求域名，iOS 26 的小火箭就能用。两者不是一回事：**拦域名 ≠ 点跳过**，有的 App 拉不到广告直接进主界面，有的会卡几秒等超时，有的可能白屏/重试，效果逐个 App 实测。
- `rules.ts` 里只有 UI 类名、没有域名，所以域名是按 SDK 对照表，另行从公开规则库和官方文档核对出来的，每个域名都有来源，没有凭空编的。

## 域名来源

- CatherineLorraine/QuantumultX-AdBlock-CN-backup，`tools/data/splash_sdk.conf`（开屏 SDK 域名精选清单）
- blackmatrix7/ios_rule_script，`rule/Shadowrocket/Advertising/Advertising.list`（注：其中 `kepler.jd.com`、`bdsp.x.jd.com`、`keplerapi.jd.com`、`mapi.m.jd.com` 原为 DOMAIN-KEYWORD 条目，本规则转写为 DOMAIN-SUFFIX，匹配面更窄）
- ConnersHua/RuleGo，`Surge/Ruleset/Extra/Reject/Advertising.list`
- privacy-protection-tools/anti-AD，`anti-ad.net/surge.txt`
- AdGuard 过滤器 / 2Gardon SMAdHosts / TG-Twilight AWAvenue-Ads-Rule hosts（含 issue #48 的京东广告 SDK 域名）
- 官方文档（Sigmob 竞价接口、友盟、TopOn 等）
- 深挖轮次另查官方插件文档（pub.dev）、Taku 帮助中心与 GitHub 代码搜索
- 另有少量域名经实测请求日志核对出现过；已被后缀覆盖的子域不重复成行（如 `sdk.e.qq.com` 被 `e.qq.com` 覆盖）。

## 覆盖情况（32 / 35 个 SDK）

| SDK | 覆盖 App 数 | 域名条数 | 说明 |
|---|---|---|---|
| csj 穿山甲 | 155 | 25 | 含 snssdk/toutiao 配置上报域、bytecdn.cn、tosv.byted.org（见风险） |
| gdt 广点通 | 150 | 11 | 含 beacon/btrace/l.qq.com |
| kuaishou 快手 | 73 | 14 | 含 js-ad.a.yximgs.com |
| baidu 百度百青藤 | 69 | 14 | 含 hm.baidu.com、afd/ada.baidu.com |
| meishu 美数聚合 | 56 | 3 | 1rtb.net/.com/.cn；聚合平台，下游穿山甲/广点通等靠各组覆盖 |
| beizi 倍孜 AdScope | 50 | 1 | 聚合平台，拦 beizi.biz 只断聚合配置；卡顿先删这一条 |
| sigmob Sigmob | 34 | 2 | 官方接口 adservice.sigmob.cn 已被 sigmob.cn 后缀覆盖 |
| ubix UBiX | 28 | 1 | ubixioe.com 与 UBiX 的关联仅见于通用去广告列表，无官方证据 |
| jd 京东 JAD | 28 | 20 | 含 kepler 等，见风险 |
| tencent 腾讯 | 23 | 与 gdt 共用 | 靠 gdt 组覆盖 |
| bytedance 字节 BDA | 20 | 与 csj 共用 | 靠 csj 间接覆盖 |
| tobid TopOn / WindMill | 13 | 2 | 聚合平台，同 beizi |
| pangle 穿山甲国际版 | 9 | 已在 csj 组 | pangle.io / pangle.cn / pangleglobal.com |
| adgain AdGain | 6 | 1 | 两个通用列表一致收录，无官方文档 |
| flink FLink/Funlink | 9 | 1 | adfunlink.com 多库收录，身份对应为推断 |
| dcloud DCloud uni-ad | 8 | 1 | dcad01.com 广告业务域；开屏渠道靠 csj/gdt/快手/百度等各组覆盖 |
| qumeng 趣盟 | 5 | 3 | api.jietuhb.com、api.qttunion.com、aiclk.com |
| oneAd 优酷 OneAd | 4 | 4 | 优酷广告专用子域，未证实开屏请求必走此域，属候选覆盖 |
| lingye 领页 | 3 | 2 | api/bid.shanghailingye.cn |
| tanx 阿里妈妈 Tanx | 3 | 1 | tanx.com 广告交易专用域，媒体后台一并被拦 |
| jiguang 极光/天目 | 2 | 2 | 天目 admobile.top、tianmu.mobi；极光本体请求域未覆盖，jiguang.cn/jpush.cn 为推送共享域绝不整拦 |
| menta 芒拓 | 2 | 2 | mentamob.com、advlion.com |
| octopus 章鱼聚合 | 2 | 2 | adintl.cn、zhangyuyidong.cn |
| taku Taku | 2 | 1 | 主请求域 anythinktech.com 已在 tobid 组，另补 toponadss.com |
| mintegral | 1 | 3 | mintegral.net/.com、rayjump.com |
| wangmai 旺脉 XAd | 1 | 1 | adwangmai.com |
| adscope 倍孜（弹窗关闭组） | 2 | 6 | 与 beizi 同源的品牌直属域 |
| umeng 友盟（弹窗关闭组） | 30 | 3 | 主要是统计/推送 |
| tmead（弹窗关闭组） | 9 | 3 | 未经开屏场景单独验证 |
| hc（弹窗关闭组，候选） | 18 | 1 | hc-ssp.sm.cn 神马 SSP，四库收录，与 hc 标识对应未确认 |
| sdm 酷盈 Smartdigimkt | 12 | 2 | adx-strategy-api-cn/da.statisticslinks.com，AWAvenue 收录（单源）；根域为官网/隐私站不整拦 |
| cxh CXHAdSDK | 10 | 2 | ad.bwton.com，公开去广告规则收录（如 fmz200/wool_scripts），BWT 广告 SDK 域名；adimage.bwton.com 疑似 cxh/极准家族素材域（候选）；bwton.com 根域为官网不整拦 |
| cjzf（候选） | 8 | 1 | admin.hzjizhun.cn 极准家族默认请求域（官方文档出处），cjzf 身份为家族推断 |
| nad 百度内部广告 SDK | 4 | 10 | wangmeng/eclick.baidu.com、baidustatic 广告素材子域、点击/日志上报子域、百度通用广告域补条；开屏主请求走百度组 |
| bdnc 百度自有开屏 | 2 | 与百度组共用 | 无可分离专属域，靠百度组+穿山甲等联盟域覆盖 |
| dn NGA 聚合层 | 1 | 靠下游覆盖 | com.donews.admediation 聚合层，被聚合 SDK 均已覆盖，本身无自有请求域 |
| fln（弹窗关闭组，候选） | 2 | 已在 flink 组 | 推断为 Funlink 泛连，ads/adtracker.adfunlink.com 已被 adfunlink.com 后缀覆盖 |

合计 145 条。覆盖计数口径：bytedance 与 csj 同属字节域名家族、tencent 与 gdt 共用、pangle 已在 csj 组，故计覆盖；dcloud 为聚合框架，开屏靠渠道组覆盖、另有 dcad01.com 业务域，故计覆盖。其中 oneAd/cjzf/fln 为候选覆盖、jiguang 仅覆盖天目、meishu/qumeng/octopus 等聚合类只断自有广告与聚合配置，下游靠各组覆盖；bdnc 靠百度组、dn 靠被聚合 SDK 覆盖。共享正文裸域（toutiao.com、qq.com、baidu.com、jd.com、snssdk.com、pstatp.com、youku.com、jiguang.cn/jpush.cn 等）一律未拦，只拦专用子域/专用域。

### 未覆盖的 SDK（3 个，深挖后仍无可证域名）

2026-12-13 深挖剩余未覆盖 SDK（先认身份：类名/隐私政策/Pod 名反查，再查官方文档、GitHub、社区、公开库）：sdm 认出酷盈、cxh 认出 CXHAdSDK（疑极准家族）、nad 认出百度内部广告 SDK、dn 认出 NGA 聚合层、fln 推断 Funlink，均已补域或确认靠现有组覆盖（见上表）。仍未覆盖：

- **xhLaunchAd（17 个 App）**：开源开屏 UI 组件（CoderZhuXH/XHLaunchAd），素材 URL/本地图片由宿主 App 下发，无 SDK 服务器域名可拦，靠宿主广告渠道组覆盖。与 dn/bdnc 不同：宿主可自有服务器下发广告，无确定渠道可拦，故计未覆盖。
- **cxjs（6 个 App）**：类名 `(?:YS)?CXJS|ZJJS SkipView` 全网零命中，6 个 App 第三方 SDK 清单交集无法建立（唯一小众线索 Ubix 已单独覆盖），无可证广告请求域，需抓包定性。
- **nangua（1 个 App，威锋）**：类名 `CQSplashSkip/Cover` 零命中，威锋无公开第三方 SDK 清单，无可证广告请求域，需抓包定性。

这 3 个的 App 多数同时接已覆盖 SDK，开屏实际仍可能被拦；cxjs/nangua 要补只能抓包找域。

## 用法（Shadowrocket）

**一键安装模块（最省事）**：iPhone 上点这个链接，自动跳小火箭安装并启用：
[点我安装去广告模块](shadowrocket://install?module=https://cdn.jsdelivr.net/gh/simonming8888/shadowrocket-ads-block@main/shadowrocket-ads-block.sgmodule)
（链接打不开就复制到 Safari 打开；模块文件是 `shadowrocket-ads-block.sgmodule`，内含全部 145 条规则。）

**手动加规则集**：

1. 小火箭 → 配置 → ⓘ → 规则 → 右上角 + → 添加规则集。
2. 类型选 **RULE-SET**，粘贴规则文件的 URL，策略选 **REJECT**。两个链接二选一，可直接复制粘贴：
   - GitHub raw：https://raw.githubusercontent.com/simonming8888/shadowrocket-ads-block/main/shadowrocket-ads-block.list
   - jsDelivr（国内更稳）：https://cdn.jsdelivr.net/gh/simonming8888/shadowrocket-ads-block@main/shadowrocket-ads-block.list
3. `.list` 是规则集文件、没有 `[Rule]` 头，不是 `.conf`，不能当配置导入；本地导入走「本地规则集」，不要写 `RULE-SET,<本地路径>`。
4. REJECT 集放在 DIRECT 白名单例外**之后**，否则白名单不生效（Shadowrocket 按顺序、命中第一条即停）。
5. 更新：域名会过期/新增，某 App 开屏复燃时，先看小火箭请求日志里该 App 启动时在请求哪个广告域，再补。

## 实测结论

- 作者自 **2026-11-08** 起长期实测：开屏广告基本消失；**收益类（激励视频）广告仍在，属正常**，那是用户主动点的、走另外的接口，不在开屏这套域名里。
- 最初规则分两组：默认组 57 条 + 待验证组 38 条（共享/配置/上报/通用 API 域）。待验证组长期实测可行后，**2026-12-13 整合为一份 95 条**；同日同步上游 0.2.0（297 App / 35 SDK），新增 35 条至 130 条，同日深挖未覆盖 SDK 再新增 15 条至 **145 条**，新增域名未经作者长期实测，逐条来源见规则注释。
- 早期曾以为启用待验证组导致手机发烫，后确认是充电原因，与规则无关；两组同开长期使用无发烫问题。

## 风险

- 拦域名后个别 App 可能卡几秒、白屏或重试，只能逐个实测；某 App 异常，先在小火箭请求日志里看它被拦了哪个域，删对应行。
- `kepler.jd.com` 是京东开普勒开放平台，承接第三方 App 内嵌京东购物入口（如手机百度「京东特供」入口），拦了会断这类购物入口，介意者自行删该行。
- `bytecdn.cn`、`tosv.byted.org` 是字节通用素材 CDN/对象存储，广告素材与正文素材共用，拦了可能断正文图片/视频；`img-x.jd.com`、`dgstatic.jd.com` 分别是京东图片 CDN 与静态资源域，拦了可能商品图/页面样式异常。这些警告注释在规则文件里逐条保留。
- `tanx.com`、`mintegral.com`、`adscope.*` 等专用裸域会连带拦掉对应平台的媒体后台/官网，介意者删对应行。
- 部分 SDK 域名可能已变更，公开库更新有滞后。

## 验证

同步上游 0.2.0 并深挖未覆盖 SDK 时用程序校验（2026-12-13）：145 条、去重无重复、格式全合法，且原 144 条是新集合的子集（一条未删），本轮新增 1 条，覆盖表条数求和 145。

```
rule_lines=145 unique=145 bad_format=[] duplicates=0
original_144_subset_of_new=True new_domains=1
readme_table_domain_sum=145
ALL CHECKS PASSED
```

## License

GPL-3.0，见 [`LICENSE`](LICENSE)。上游 official-swiplets 为 GPLv3，本规则基于其 App-SDK 对照数据，保持一致。
