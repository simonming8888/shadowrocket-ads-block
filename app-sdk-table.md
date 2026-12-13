# Swipt skip-chinese-ads：App 对广告 SDK 对照表

来源：`swipt-automation/official-swiplets` 仓库 `skip-chinese-ads/src/rules.ts`，版本 0.2.0，commit `ba62b7b`（2026-12-13），2026-12-13 整理。
注意：源码里只有 bundleId，没有 App 中文名——Swipt 是在设备上读已装 App 的名字来匹配的，所以这里也只列 bundleId。
规则本身是 UI 层面的（跳过按钮类名/图片名），不是域名，不能直接当小火箭规则用；这张表的作用是：知道某个 App 用了哪个广告 SDK，再去找对应 SDK 的广告域名。

统计：跳过规则共 297 个 App；弹窗关闭规则共 287 个 App；两者合计 364 个不同 bundleId。只在弹窗关闭规则里出现、不在跳过规则里的有 67 个，见文末。

## SDK 汇总（按覆盖 App 数）

| SDK | 中文/说明 | 覆盖 App 数 | 跳过按钮类名 |
|---|---|---|---|
| csj | 穿山甲 | 155 | BUDynamicSkipView, BUDynamicSkipWithCountdownsSkipBtnView, BUDynamicSkipWithTimeSkipBtnView, BUSkipButton, CSJDynamicSkipView, CSJDynamicSkipWithCountdownsSkipBtnView, CSJDynamicSkipWithTimeSkipBtnView, CSJSkipButton |
| gdt | 广点通（腾讯广告） | 150 | GDTSplashCustomSkipView, GDTSplashDefaultSkipView, GDTSplashSkipContentView, GDTSplashSkipView |
| kuaishou | 快手 | 73 | KSAdJumpView, KSAdSplashCircleJumpView, KSAdSplashEndJumpView |
| baidu | 百度 | 69 | BaiduMobAdSkipButtonView |
| meishu | 美数聚合 | 56 | /^(?:MS|HR|LH)CircularProgressBar$/, /^(?:MS|HR|LH)(?:SplashScreenView|(?:MS|HR|LH|BU|BD|GDT|KS)NativeSplashView)$/ |
| beizi | 倍孜 AdScope | 50 | BeiZiSkipView |
| sigmob | Sigmob | 34 | SigmobSkipView |
| ubix | UBiX | 28 | UBiXSkipRoundView, UBiXSkipTextView, UBiXSkipView, UbiXMSkipView |
| jd | 京东 | 28 | JADNativeSkipButton |
| tencent | 腾讯 | 23 | GDTSplashCloseAnimateView, TGGDTSplashCloseAnimateNewView, TGGDTSplashCustomSkipView, TGGDTSplashDefaultSkipView, TGGDTSplashSkipView |
| bytedance | 字节跳动 | 20 | BDASplashSkipButton |
| xhLaunchAd | XHLaunchAd | 17 | XHLaunchAdButton |
| tobid | WindMill | 13 | WindMillSDK.SkipButton, WindMillSkipView |
| sdm | SDM | 12 | SDMTSplashCloseView |
| cxh | — | 10 | CXHAdSDKInterstitialSkipView, CXHChannelSplashSkipButton |
| flink | — | 9 | FLinkSkipAdButton |
| pangle | Pangle（穿山甲国际版） | 9 | PAGAppOpenAdSkipButton, PAGSkipButton |
| cjzf | — | 8 | CJZFAdSDKInterstitialSkipView, CJZFChannelSplashSkipButton |
| dcloud | DCloud uni-ad | 8 | DCUniAdSkipButton |
| adgain | AdGain | 6 | AdGainAdCircularSkipButton, AdGainAdSkipButton |
| cxjs | — | 6 | /^(?:(?:YS)?CXJS|ZJJS)SkipView$/ |
| qumeng | 趣盟 | 5 | /^(?:QM|QuMeng)SplashView$/ |
| nad | — | 4 | NADSplashVCRootView |
| oneAd | 优酷 OneAd | 4 | FTAdCountDownView, FTAdSplashCDView, FTAdSplashDountDownView |
| lingye | 领页 | 3 | CJSplashView, LingYeFSplashAdView |
| tanx | 阿里妈妈 Tanx | 3 | TXAdCountDownView |
| menta | Menta | 2 | MentaVL44SkipAdButton, MentaVL48LaunchAdButton |
| octopus | 章鱼聚合 | 2 | OctCountDownView, /^Oct(?:NotificationCard|EnterNowNotifi|GifeNotifi)View$/ |
| taku | Taku | 2 | SDMOfferSplashView |
| bdnc | 百度自有开屏 | 2 | /^BDNC(?:Splash\w*(?:View|Window)|BrandSplash\w*View|APIAdView|NonStandardAdView|SlashCSJ\w*View)$/ |
| jiguang | 极光 | 2 | ADJgAdapterSplashSkipView, JgAdsSplashSkipView, TianmuSplashSkipView |
| dn | — | 1 | DNSplashSkipView, DNSplashNormalSkipView |
| wangmai | 旺脉 XAd | 1 | — |
| mintegral | Mintegral | 1 | MTGSplashCloseView |
| nangua | — | 1 | /^CQSplash(?:Skip|Cover)$/ |

说明：一个 App 常同时接多个 SDK，所以上面各数相加大于 App 总数。

## 弹窗关闭 SDK 汇总

| SDK | 覆盖 App 数 |
|---|---|
| csj | 156 |
| kuaishou | 74 |
| beizi | 54 |
| meishu | 54 |
| qumeng | 37 |
| sdm | 30 |
| umeng | 30 |
| jd | 27 |
| hc | 18 |
| tmead | 9 |
| ubix | 7 |
| adscope | 2 |
| fln | 2 |

## App 对照表（按 bundleId 排序）

| bundleId | 跳过广告 SDK | 弹窗关闭 SDK | 自定义/其他规则 |
|---|---|---|---|
| `app.podcast.cosmos` | — | — | skip类: Podcast.FlashAdSkipButton |
| `caolu.com.cn.SuperDeer` | — | — | 对象规则: class=SDButton; class=SDSplashView |
| `cn.10086.app` | — | — | 对象规则: class=UIButton; class=CMCCStartContentView |
| `cn.12306.rails12306` | beizi（倍孜 AdScope）; meishu（美数聚合） | beizi（倍孜 AdScope） | 对象规则: class=UIImageView; class=UIAdBgView |
| `cn.app.jsepi.jsyfjz` | dcloud（DCloud uni-ad） | — | — |
| `cn.autopai.violationquery` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; kuaishou（快手） | — |
| `cn.damai.iphone` | — | — | 对象规则: class=UIButton; class=DMRinglikeProgressBtn |
| `cn.hsa.app` | dcloud（DCloud uni-ad） | — | — |
| `cn.ishengsheng.xingjiabi` | csj（穿山甲） | csj（穿山甲） | skip类: XHBADModule.XHBAdLaunchSkipButton |
| `cn.mamapocket.ios` | csj（穿山甲） | csj（穿山甲） | — |
| `cn.mucang.ios.jiakaobaodianhuoche` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: MCGLaunchAdvertSkipView |
| `cn.neoclub.uki` | baidu（百度）; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合） | csj（穿山甲）; fln; kuaishou（快手） | skip类: FLNAdSkipView, LYAdxAdUniversalSkipView, SFSkipAdButton |
| `cn.suanya.zhixingHC` | — | umeng | skip类: UMUnionSplashSkipView |
| `cn.widgetisland.theme` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; qumeng（趣盟） | — |
| `com.178.nga` | dn | — | — |
| `com.2345.KingWeather` | gdt（广点通（腾讯广告））; meishu（美数聚合）; qumeng（趣盟） | csj（穿山甲）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | — |
| `com.360buy.jdmobile` | — | — | 对象规则: class=JDAdStartView |
| `com.500wan.rabbit.01` | gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob） | beizi（倍孜 AdScope）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟） | — |
| `com.51job.ios51job` | — | — | skip类: QJNAppOpenAd.AdSkipButton; 图片: launch_skip_detail, launch_skip_third |
| `com.aihuishou.AiHuiShouApp` | — | — | 对象规则: class=UIButton; class=AHSapp.AHSBaseMiddlePopView |
| `com.airchina.CAMobile` | dcloud（DCloud uni-ad） | — | — |
| `com.alihealth.aichat` | — | — | skip类: AHSplashAdSkipButton |
| `com.alipay.iphoneclient` | — | — | skip类: APSplashSkipButton |
| `com.antgroup.aijk.iphone` | — | — | skip类: APSplashSkipButton |
| `com.antgroup.leopard.ios` | — | — | skip类: APSplashSkipButton |
| `com.apalonapps.planesfree` | pangle（Pangle（穿山甲国际版）） | — | — |
| `com.AppStore.NationalFraudCenterHicore` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.autonavi.amap` | — | — | skip类: _NMFSCExpandTouchAreaButton |
| `com.babytree.pregnancy` | adgain（AdGain）; beizi（倍孜 AdScope）; csj（穿山甲）; flink; meishu（美数聚合） | beizi（倍孜 AdScope）; csj（穿山甲） | skip类: FLSkipAdButton |
| `com.baidu.app.aiinquiry` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.baidu.homework` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.baidu.inputMethod` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; nad | — | — |
| `com.baidu.map` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; menta（Menta）; nad; octopus（章鱼聚合）; qumeng（趣盟）; taku（Taku）; ubix（UBiX）; wangmai（旺脉 XAd） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟） | 对象规则: class=UIButton; class=BMADSplashView; class=UIButton; class=BMADSplashWindow |
| `com.baidu.netdisk` | baidu（百度）; bdnc（百度自有开屏）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合）; menta（Menta）; nad; octopus（章鱼聚合）; pangle（Pangle（穿山甲国际版））; qumeng（趣盟）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合）; qumeng（趣盟） | skip类: BDNCNovelForceAdSkipView |
| `com.baidu.tieba` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手） | 对象规则: class=UIButton; class=NADSplashVCRootView |
| `com.baidu.translate` | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合） | 对象规则: class=UIButton; class=UIButton; class=NADSplashVCRootView; class=MSCircularProgressBar |
| `com.baidu.youavideo` | baidu（百度）; bdnc（百度自有开屏）; beizi（倍孜 AdScope）; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东）; meishu（美数聚合）; nad | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; meishu（美数聚合） | — |
| `com.banjixiaoguanjia.app` | csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; ubix（UBiX） | csj（穿山甲）; fln; kuaishou（快手）; meishu（美数聚合）; umeng | skip类: FLNAdSkipView |
| `com.bctec.lijing` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; oneAd（优酷 OneAd） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; qumeng（趣盟）; sdm（SDM） | — |
| `com.bjbdc.jingtong` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.boohee.food` | adgain（AdGain）; beizi（倍孜 AdScope）; csj（穿山甲）; cxjs; gdt（广点通（腾讯广告））; meishu（美数聚合） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合）; sdm（SDM） | — |
| `com.burbn.instagram` | — | — | skip类: IGSundialAdsDelayedSkipAdSwift.IGSundialAdsDelaySkipCountPill, IGSundialAdsInStreamAds.IGSundialAdsInStreamSkipPillView |
| `com.bytedance.ee.lark` | bytedance（字节跳动） | — | — |
| `com.bytedance.LifeServiceMerchant` | bytedance（字节跳动） | — | — |
| `com.cainiao.cnwireless` | csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合）; oneAd（优酷 OneAd）; ubix（UBiX） | csj（穿山甲）; meishu（美数聚合） | 对象规则: class=UIButton |
| `com.cbn.hmjc` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; cxjs; flink; gdt（广点通（腾讯广告））; kuaishou（快手）; sdm（SDM）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; hc; kuaishou（快手）; qumeng（趣盟）; sdm（SDM） | skip类: MHAPIAdSkipButton, QYSplashSkipButton |
| `com.ccb.longjiLife` | — | — | 图片: launch_skip |
| `com.cctv.cctv5ultimate` | — | — | 对象规则: class=UIButton |
| `com.ceair.b2m` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.chelaile.lite` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: CLLSplashSkip |
| `com.chii.idays` | — | — | skip类: CLAdvertisementCloseButton |
| `com.chinaunicom.mobilebusiness` | — | — | 对象规则: class=JumpView |
| `com.chipsea.btWeigh` | adgain（AdGain）; baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | — |
| `com.cib.cibmb` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.ciling.ciling` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sdm（SDM） | csj（穿山甲）; kuaishou（快手）; sdm（SDM） | — |
| `com.citicbank.creditspace` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.cmbchina.MPBBank` | — | — | 对象规则: class=UIButton; class=CMBPBCommonViewKit.PBMarketingImgView |
| `com.cmcc.zhihuiguanjia` | cxjs | — | skip类: DspSkipButton |
| `com.cnpc.iccard.query.app` | csj（穿山甲） | csj（穿山甲） | — |
| `com.coolapk.app` | csj（穿山甲）; gdt（广点通（腾讯广告））; taku（Taku）; tanx（阿里妈妈 Tanx） | — | 对象规则: class=UIButton; class=CoolMarket.CoolapkGMSplashView |
| `com.danlan.xiaolan` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | — | 对象规则: class=UIButton |
| `com.data4sports.app` | gdt（广点通（腾讯广告））; qumeng（趣盟）; sigmob（Sigmob） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; qumeng（趣盟）; sdm（SDM） | skip类: DPro.DPSplashSkipVU |
| `com.didapinche.taxi` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合） | beizi（倍孜 AdScope）; csj（穿山甲）; hc; meishu（美数聚合）; qumeng（趣盟） | — |
| `com.dkplain.proxy` | csj（穿山甲） | csj（穿山甲） | — |
| `com.douban.frodo` | csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东） | csj（穿山甲）; jd（京东） | skip类: DOUSplashSkipButton |
| `com.dragon.read` | bytedance（字节跳动） | — | — |
| `com.drllDrive.www` | csj（穿山甲） | csj（穿山甲） | — |
| `com.duolingo.DuolingoMobile` | csj（穿山甲）; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | — |
| `com.dz.readapp` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; hc | — |
| `com.dzhong.fhjc` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; hc | — |
| `com.easewind.OnTheWay` | — | — | skip类: _TtCV7XingZhe23XZLaunchAdConfiguration10SkipButton, XingZhe.XZLaunchAdConfiguration.SkipButton |
| `com.easyplay.taptap.now` | gdt（广点通（腾讯广告）） | — | — |
| `com.eggflower.read` | bytedance（字节跳动） | — | — |
| `com.erfagao.bizhiwallpaper` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | — |
| `com.eusoft.ting-en` | gdt（广点通（腾讯广告）） | — | skip类: EULaunchScreenSkipButton |
| `com.facebook.Facebook` | — | — | skip类: FBInstreamAdSkipButtonHostingView |
| `com.feng.New.WPForumClient` | baidu（百度）; cjzf; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; jiguang（极光）; kuaishou（快手）; lingye（领页）; mintegral（Mintegral）; nangua; oneAd（优酷 OneAd）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | — | — |
| `com.fish.weather.mm` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.foooooot.xingzong` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.fq.music` | bytedance（字节跳动） | — | — |
| `com.gemd.iting` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; tencent（腾讯） | csj（穿山甲）; jd（京东）; tmead | — |
| `com.giantchina.giant` | csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi（倍孜 AdScope）; csj（穿山甲） | — |
| `com.gkid.crazyrope` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合）; sigmob（Sigmob）; tobid（WindMill） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合） | — |
| `com.google.ios.youtube` | — | — | skip类: YTAdSkipView, YTQTMAdSkipButton; 图片: ad_skip_ad_button_pre_skip, inline_skip_ad_button_icon, mdx_post_skip_ad, mdx_pre_skip_ad |
| `com.gotokeep.keep` | gdt（广点通（腾讯广告）） | hc | skip类: KEPADModule.KEPSplashAdCollectionAdCloseButton |
| `com.gov.ticai` | — | — | 对象规则: class=UIButton; class=TCLaunchAdView |
| `com.helloTalk.helloTalk` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合）; pangle（Pangle（穿山甲国际版））; sdm（SDM） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合）; sdm（SDM） | skip类: MTGSplashCloseView |
| `com.hema.txd.retail.ios` | — | — | skip类: FFAdSkipButton |
| `com.hep.zhihuizhijiao.plus` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.hewei.etranslater` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.hikvision.videogo` | baidu（百度）; csj（穿山甲）; cxjs; dcloud（DCloud uni-ad）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; ubix（UBiX） | — |
| `com.hmctsix.audioBooks` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | — |
| `com.hnair.mobile` | dcloud（DCloud uni-ad） | — | — |
| `com.huaxiaozhu.rider` | gdt（广点通（腾讯广告））; kuaishou（快手） | kuaishou（快手）; qumeng（趣盟） | — |
| `com.hunantv.imgotv` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲） | — |
| `com.hupu.games.pro` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; hc | 对象规则: class=UILabel |
| `com.hupu.shihuo` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.hzjkg.health100` | beizi（倍孜 AdScope）; gdt（广点通（腾讯广告）） | beizi（倍孜 AdScope） | — |
| `com.icbc.iphoneclient` | — | — | 图片: icon_launch_skip |
| `com.iflytek.ultraplot` | — | — | skip类: IFLYAdSkipButton |
| `com.ifmoc.ZhuiShuShenQi` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sdm（SDM）; sigmob（Sigmob）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; qumeng（趣盟）; sdm（SDM）; ubix（UBiX） | — |
| `com.ikang.official` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.intsig.CamScannerLite` | gdt（广点通（腾讯广告）） | — | — |
| `com.ioubo.ienterprise` | xhLaunchAd（XHLaunchAd） | umeng | — |
| `com.ireadercity.weather` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; oneAd（优酷 OneAd） | csj（穿山甲）; kuaishou（快手） | — |
| `com.jd.jinrong` | — | — | 图片: adLaunch_SkipBtn; 对象规则: class=UIButton; class=JRRootWindow |
| `com.jd.reader` | csj（穿山甲）; jd（京东） | csj（穿山甲）; jd（京东） | — |
| `com.jd.waimai` | — | — | skip类: DJALSkipAdView |
| `com.jianke.jiankemall` | — | — | 对象规则: class=UIButton; class=JKCSplashScreenShowView |
| `com.jiaxiao.driveAPP` | adgain（AdGain）; beizi（倍孜 AdScope）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合） | beizi（倍孜 AdScope）; hc; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | skip类: WKSkipAdButton |
| `com.jieruitech1.JINGJIANG-iOS` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi（倍孜 AdScope）; csj（穿山甲） | — |
| `com.jindk.ZipMaster` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; sdm（SDM） | — |
| `com.jingyao.EasyBike` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; sigmob（Sigmob）; tobid（WindMill） | beizi（倍孜 AdScope）; csj（穿山甲） | — |
| `com.jk.fitness` | csj（穿山甲） | csj（穿山甲） | — |
| `com.jnzc.recipebook` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.juanjuan.hanv` | gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | kuaishou（快手） | skip类: MHAPIAdSkipButton |
| `com.julanling.axzgz` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手）; qumeng（趣盟）; umeng | skip类: UMUnionSplashSkipView |
| `com.juqitech.niumowang` | — | — | 对象规则: class=NMWCountDownBtn; class=UIButton |
| `com.juruan.hwbd` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | csj（穿山甲）; kuaishou（快手） | — |
| `com.kaytong.ios.metro.bj` | gdt（广点通（腾讯广告）） | — | — |
| `com.kingsoft.www.office.wpsoffice` | — | — | skip类: KWSplashSkipButton; 图片: Ad_Pop_Banner_Skip, splash_skip |
| `com.knockdream.astronomy` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.koudai.weidian.buyer` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合）; sigmob（Sigmob）; tobid（WindMill） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合） | skip类: WDBSplashSkipView |
| `com.kproduce.weightdiary` | csj（穿山甲）; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | skip类: LYKuTSplashCloseView |
| `com.kt.HzVoluntee` | adgain（AdGain）; beizi（倍孜 AdScope）; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; xhLaunchAd（XHLaunchAd） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | skip类: TianmuSplashSkipView |
| `com.kugou.KGRing` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | skip类: SplashSkipButton |
| `com.kugou.kgyouth` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | 图片: youth_ad_skip |
| `com.kugou.kugou1002` | tencent（腾讯） | — | — |
| `com.kugou.kugouNostalgia` | csj（穿山甲）; kuaishou（快手）; tencent（腾讯） | csj（穿山甲）; kuaishou（快手）; tmead | — |
| `com.kwai.videoeditor` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合）; sigmob（Sigmob）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合）; qumeng（趣盟） | — |
| `com.kylin.readnew` | bytedance（字节跳动） | — | — |
| `com.laichuangjiutian.ayou` | — | — | skip类: DDSplashSkipButton |
| `com.leisu.sports` | adgain（AdGain）; beizi（倍孜 AdScope）; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; meishu（美数聚合）; sdm（SDM）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | — |
| `com.lemon.lv` | bytedance（字节跳动）; csj（穿山甲） | csj（穿山甲） | skip类: LVUniteAd.SelfRenderSplashAdSkipButton |
| `com.leoao.mobileapp` | — | — | 图片: ad_button_skip_icon |
| `com.lepao.lptiyu` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; xhLaunchAd（XHLaunchAd） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手） | — |
| `com.lianjia.beike` | — | — | 对象规则: class=LJHomeContentGuideCloseButton |
| `com.linggan.xiyou` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | — |
| `com.lu.ashionweather` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; tanx（阿里妈妈 Tanx） | csj（穿山甲） | skip类: AShionWeather.AdsLaunchSkipButtonView, WESkipBtnView |
| `com.manwaquick.manyuesk` | csj（穿山甲） | csj（穿山甲） | — |
| `com.maploc.niupaopao` | csj（穿山甲） | csj（穿山甲） | — |
| `com.masseffect.near` | baidu（百度）; beizi（倍孜 AdScope）; cjzf; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东）; meishu（美数聚合）; pangle（Pangle（穿山甲国际版））; sdm（SDM） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | skip类: JYAdxAdUniversalSkipView |
| `com.mcdonalds.gma.cn` | — | umeng | 对象规则: class=UIButton; class=UIImageView |
| `com.meitu.mtxx` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | skip类: MTBSkipButton |
| `com.meitu.myxj` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | skip类: MTBSkipButton |
| `com.meitu.whee` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: MTBSkipButton |
| `com.meitu.wink` | — | — | skip类: MTBSkipButton |
| `com.meituan.imerchantbiz` | — | — | 图片: screen_skip |
| `com.meituan.imovie` | — | — | 对象规则: class=UIButton |
| `com.meta.leyuan` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | beizi（倍孜 AdScope）; csj（穿山甲）; hc; kuaishou（快手） | — |
| `com.metronome.metronome` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.migu.migumobilemusic` | csj（穿山甲） | csj（穿山甲） | — |
| `com.modern.green` | csj（穿山甲） | csj（穿山甲） | — |
| `com.moji.MojiWeather` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东） | csj（穿山甲）; jd（京东） | 图片: suspend_ad_skip |
| `com.motu.motumap` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; umeng | — |
| `com.navigation.ultra` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill） | csj（穿山甲）; kuaishou（快手） | — |
| `com.netease.cloudmusic` | — | — | skip类: NMPVCoverFullAdSkipBarView, NMPVCoverFullAdV2SkipBarView, NMPlayViewImmersiveAdSkipBar |
| `com.netease.godlike` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.netease.mailmaster` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: NEMSkipAdButton |
| `com.netease.moyi` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | — |
| `com.netease.news` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | 图片: ad_skip_thirdapp_right |
| `com.njj.mactivepro` | baidu（百度）; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手）; qumeng（趣盟） | skip类: SFSkipAdButton |
| `com.ohmybead.app` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | csj（穿山甲）; kuaishou（快手） | — |
| `com.openet.gtgj` | csj（穿山甲）; cxjs; gdt（广点通（腾讯广告））; sdm（SDM） | csj（穿山甲）; hc; sdm（SDM） | — |
| `com.oray.sunlogin.controlclient` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合）; sdm（SDM）; sigmob（Sigmob）; tobid（WindMill） | csj（穿山甲）; meishu（美数聚合）; sdm（SDM）; umeng | 图片: ad_skip, ad_skip_btn |
| `com.otb.local` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | — |
| `com.paopao.ailiao` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: DspSkipButton |
| `com.phoenix.video` | bytedance（字节跳动） | — | — |
| `com.pixel.ibeads` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; sdm（SDM） | — |
| `com.psbc.mobilebank` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.qbb6.app.iphone` | csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合） | csj（穿山甲）; meishu（美数聚合） | — |
| `com.qdx.qiuzidao` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | adscope; beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手） | — |
| `com.qiekj.QEUser` | baidu（百度）; csj（穿山甲）; cxh; flink; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; sdm（SDM） | skip类: JgAdsSplashSkipView, SFSkipAdButton |
| `com.qingzhou.sportpro` | cjzf; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; lingye（领页）; meishu（美数聚合） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合） | — |
| `com.qiyi.iphone` | gdt（广点通（腾讯广告）） | — | — |
| `com.quark.browser` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; qumeng（趣盟） | — |
| `com.quark.scanking` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; qumeng（趣盟） | — |
| `com.realtech.xiaocan` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟） | — |
| `com.rrc.zqcf` | gdt（广点通（腾讯广告））; kuaishou（快手） | kuaishou（快手） | skip类: BUAppOpenAdSkipButton, BUDynamicSkipView, BUDynamicSkipWithCountdownsSkipBtnView, BUDynamicSkipWithTimeSkipBtnView, BUSkipButton |
| `com.ruanmei.ithome` | — | — | 对象规则: class=RMUIButton |
| `com.saiku.CoolMatch` | — | — | 对象规则: class=UIButton |
| `com.sdhsie.westeros.weirwood` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi（倍孜 AdScope）; csj（穿山甲） | skip类: TsspTSplashCloseView |
| `com.shangfang.gaoYongLianMeng` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; sdm（SDM） | — |
| `com.shhj.gotvNo` | gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | kuaishou（快手） | skip类: MHAPIAdSkipButton |
| `com.shuqicenter.reader` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; ubix（UBiX） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; ubix（UBiX） | — |
| `com.siji.cn` | gdt（广点通（腾讯广告）） | — | — |
| `com.siling.kqiu4` | — | — | 对象规则: class=UILabel; class=NBallLaunchPageView |
| `com.sina.sinanews` | — | — | skip类: SaxSkipBtView |
| `com.sina.tianqitong` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合） | csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合） | skip类: ADRFMediationAdapterSplashSkipView |
| `com.sina.weibo` | — | — | 对象规则: class=UIButton; class=WBAdSdkFlashAdView |
| `com.sinyee.babybus.recommandApp2` | — | — | skip类: BADInterstitialSkipView, BBNativeGameModule.NGAdvertSkipView, BBSAdvert.BADInAppBaseSkipView, BBSAdvert.BADInAppInterstitialSkipView, BBSAdvert.BADInAppLpSkipView, BBSAdvert.BADInstialImageTextSkipView, BBSAdvert.BADInstialOverseasThirdSkipView, BBSAdvert.BADInterstitialCnCommonSkipView, BBSAdvert.BADNativeSidePasterSkipView, BBSAdvert.BADPasterSkipView, BBSAdvert.BADSkipView, BBSAdvert.BADSplashSkipView |
| `com.sinyee.babybus.story` | — | — | skip类: BADInterstitialSkipView, BBSAdvert.BADInAppBaseSkipView, BBSAdvert.BADInAppInterstitialSkipView, BBSAdvert.BADInAppLpSkipView, BBSAdvert.BADInstialImageTextSkipView, BBSAdvert.BADInstialOverseasThirdSkipView, BBSAdvert.BADInterstitialCnCommonSkipView, BBSAdvert.BADNativeSidePasterSkipView, BBSAdvert.BADPasterSkipView, BBSAdvert.BADSkipView, BBSAdvert.BADSplashOverseasThirdSkipView, BBSAdvert.BADSplashSkipView |
| `com.smallsword.chinesealmanac` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill） | csj（穿山甲）; kuaishou（快手） | — |
| `com.smzdm.client.ios` | jiguang（极光） | csj（穿山甲） | skip类: ZDMAdxSplashSkipBtn; 对象规则: class=UIButton; class=SMFullWindowAdView; class=UIButton; class=ROIPSplashAdView |
| `com.sobeyCloud.wangjie.kaiqiu` | xhLaunchAd（XHLaunchAd） | — | 对象规则: class=UILabel; class=NBallLaunchPageView |
| `com.soda.music` | bytedance（字节跳动） | — | skip类: STAd.SplashAdSkipButton |
| `com.sogou.sogouinput` | tencent（腾讯） | — | 图片: screen_skip |
| `com.solot.GlobalTide` | csj（穿山甲）; flink; gdt（广点通（腾讯广告））; meishu（美数聚合） | csj（穿山甲）; meishu（美数聚合）; sdm（SDM） | skip类: FLSkipAdButton |
| `com.sougu.MyBus` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; tobid（WindMill） | csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合）; umeng | skip类: GYSAdSDKInterstitialSkipView, GYSChannelSplashSkipButton |
| `com.soulapp.cn` | csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东） | csj（穿山甲）; jd（京东） | — |
| `com.ss.ios.auto` | bytedance（字节跳动） | — | skip类: DCDADTopViewSkipButton |
| `com.ss.iphone.article.News` | bytedance（字节跳动） | — | skip类: TTAdTopSkipButton |
| `com.ss.iphone.ugc.Aweme` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.aweme.lite` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.aweme.livepro` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.lifeservices` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.Live.lite` | bytedance（字节跳动） | — | — |
| `com.taobao.fleamarket` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手） | 对象规则: class=UILabel |
| `com.taobao.live` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; hc; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; ubix（UBiX） | — |
| `com.taobao.tmall` | — | hc | skip类: TMFlashSkipButton |
| `com.taobao.travel` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; sdm（SDM） | csj（穿山甲）; sdm（SDM） | — |
| `com.taofang.iphone` | csj（穿山甲） | csj（穿山甲） | — |
| `com.tencent.ied.app.comic` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | — |
| `com.tencent.info` | — | — | skip类: AmsSplashSkipButton, SplashSkipButton, SplashSkipCountdownButton |
| `com.tencent.kairos4iphone` | — | — | 图片: splash_skip |
| `com.tencent.live4iphone` | — | — | skip类: QADSplashSkipButton; 图片: splash_skip |
| `com.tencent.meeting` | tencent（腾讯） | — | — |
| `com.tencent.mqq` | tencent（腾讯） | — | — |
| `com.tencent.mttlite` | tencent（腾讯） | — | — |
| `com.tencent.nbagametime` | — | — | skip类: DCSplashSkipButton |
| `com.tencent.QQKSong` | tencent（腾讯） | tmead | — |
| `com.tencent.qqmail` | tencent（腾讯） | — | — |
| `com.tencent.QQMusic` | tencent（腾讯） | — | 对象规则: class=UIButton; class=FlashWindow; class=UIButton |
| `com.tencent.qqreaderiphone` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | skip类: QRSplashSkipView |
| `com.tencent.sosomap` | tencent（腾讯） | — | — |
| `com.tencent.sportskbs` | gdt（广点通（腾讯广告）） | — | skip类: AmsSplashSkipButton, QADSplashSkipButton, QSSplashSkipButton; 图片: splash_skip |
| `com.tencent.tv.qie` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: DYLaunchCountDownButton |
| `com.tencent.watermarkcamera` | tencent（腾讯） | — | — |
| `com.tencent.weshare` | tencent（腾讯） | — | — |
| `com.tjws.fjbtqc.tsoft` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合） | skip类: LMSplashAdSkipButton |
| `com.tongcheng.iphone` | gdt（广点通（腾讯广告）） | — | — |
| `com.tt.WukongBrowser` | bytedance（字节跳动） | — | skip类: TTAdTopSkipButton |
| `com.tuqiao.easyjob` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; qumeng（趣盟） | skip类: FSUnionAdSDK.SplashCountdownButton |
| `com.ucweb.iphone.lowversion` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟） | skip类: FlashSkipButton |
| `com.universalbeijingresort.app` | dcloud（DCloud uni-ad） | — | — |
| `com.visualmidi.app.perfectpiano.Perfect-Piano` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.vstudio.MIX` | beizi（倍孜 AdScope）; cjzf | beizi（倍孜 AdScope） | skip类: LYKuTSplashCloseView |
| `com.waimaiii.waimai` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | skip类: ADJgAdapterSplashSkipView, JgAdsSplashSkipView, QYSplashSkipButton, TianmuSplashSkipView |
| `com.wanhang.school` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | csj（穿山甲）; jd（京东）; kuaishou（快手） | — |
| `com.wdk.hmxs` | — | — | skip类: FFAdSkipButton |
| `com.weibo.international` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟） | — | 对象规则: class=UIButton; class=WBAdSdkFlashAdView; class=UIButton; class=OSETAPICloseButton |
| `com.wenyu.bodian` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | — |
| `com.wepie.wespy` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.wifi.masterkey.lite` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: FSUnionAdSDK_WK.SplashCountdownButton, WKUnionAdSDK.SplashCountdownButton |
| `com.wis.weatherchina` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合） | — |
| `com.wondertek.hecmccmobile` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.wuba.zhuanzhuan` | — | — | 对象规则: class=UIButton; class=UIView |
| `com.xhey.XCamera` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; sdm（SDM） | skip类: XCameraMixture.XHLaunchSkipButton, XCameraMixture.XHSplashAdSkipButton |
| `com.xiachufang.lanfan` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi（倍孜 AdScope）; csj（穿山甲）; sdm（SDM） | — |
| `com.xiachufang.recipe` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手） | skip类: XCFLaunchScreenViewSkipButton, recipe.XCFLaunchADSkipButton |
| `com.xiaojianke99.jianke` | dcloud（DCloud uni-ad） | — | — |
| `com.xiaojukeji.didi` | — | — | skip类: ORSSplashCountdownButton, ORSSplashSkipButton |
| `com.xiaomi.mishop` | — | — | 图片: splash_skip; 对象规则: class=MSButton; class=MSSplashView; class=UIButton |
| `com.xiaoyaoyixia.kaihei` | baidu（百度）; cjzf; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sdm（SDM）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | — |
| `com.ximalaya.tingLite` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; tencent（腾讯） | csj（穿山甲）; jd（京东）; tmead | — |
| `com.xinchao.XinChaoBrainWave` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; cxjs; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; tobid（WindMill） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; umeng | skip类: DspSkipButton, JYAdxAdUniversalSkipView, ZJFLSkipAdButton, ZJSTAdSDKInterstitialSkipView, ZJSTChannelSplashSkipButton |
| `com.xingin.discover` | — | — | skip类: XYPHSplashAdsSkipButton; 对象规则: class=XYPHSplashCountDownButton |
| `com.xs.fm` | bytedance（字节跳动） | — | — |
| `com.xt.retouch` | bytedance（字节跳动）; csj（穿山甲） | csj（穿山甲） | skip类: LVUniteAd.SelfRenderSplashAdSkipButton |
| `com.xunlei.mvideo` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合）; ubix（UBiX）; umeng | skip类: XCSplashSkipView |
| `com.xxwolo.cc` | beizi（倍孜 AdScope）; gdt（广点通（腾讯广告））; meishu（美数聚合）; sigmob（Sigmob）; ubix（UBiX） | beizi（倍孜 AdScope）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM）; ubix（UBiX） | — |
| `com.yadea.smartmoto` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.yanglei.tally` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: SplashCountdownButton |
| `com.yaymedialabs.putong` | gdt（广点通（腾讯广告））; meishu（美数聚合） | meishu（美数聚合） | — |
| `com.yeelion.kwplayer` | tencent（腾讯） | tmead | 图片: 20_version_launch_skip |
| `com.yikaobang.yixue` | xhLaunchAd（XHLaunchAd） | — | — |
| `com.yingdl.dqlive` | — | — | 对象规则: class=UILabel; class=NBallLaunchPageView |
| `com.yiyou.tt` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合） | — |
| `com.Yongchao.BeijingWaitBus` | gdt（广点通（腾讯广告）） | — | — |
| `com.youku.YouKu` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; meishu（美数聚合）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟） | — |
| `com.youqi.miaomiao` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合） | csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合） | skip类: MMUnifiedSplashSkipView |
| `com.yuan.ios.takuku` | csj（穿山甲）; gdt（广点通（腾讯广告））; meishu（美数聚合） | csj（穿山甲）; meishu（美数聚合）; umeng | — |
| `com.yueyou.cyreader` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; ubix（UBiX） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; ubix（UBiX）; umeng | — |
| `com.yy.kiwi` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | — |
| `com.yytingting.iting` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | skip类: Advertisement.SplashAdSkipButton |
| `com.zerone.hidesktop` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; pangle（Pangle（穿山甲国际版））; sigmob（Sigmob） | beizi（倍孜 AdScope）; csj（穿山甲）; sdm（SDM）; umeng | skip类: MTGSplashCloseView |
| `com.zhang333.dd` | baidu（百度）; beizi（倍孜 AdScope）; cjzf; csj（穿山甲）; flink; gdt（广点通（腾讯广告）） | beizi（倍孜 AdScope）; csj（穿山甲） | skip类: FSUnionAdSDK.SplashCountdownButton, LMBAdTSplashCloseView, LMSplashAdSkipButton, LTMBZLAdxAdUniversalSkipView, LTMBZLCustomSkipOrCloseView, LTMBZLDownSkipView, LYKuTSplashCloseView, SFSkipAdButton |
| `com.zhangyue.zyiReader.iReader` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: ZYADSkipButton |
| `com.zhibo8.tenyears` | csj（穿山甲）; gdt（广点通（腾讯广告））; tanx（阿里妈妈 Tanx） | csj（穿山甲） | skip类: ZBSplashSkipButton |
| `com.zhihu.ios` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: ZHADLaunchSkipView; 对象规则: class=_TtCC7ZHADSDK8LaunchAD16LaunchADSkipView |
| `com.zhihu.vip.ios` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: ZHModuleKMKit.LaunchADSkipView |
| `com.zmzx.college.search` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; hc; kuaishou（快手） | — |
| `CtClient` | — | — | 对象规则: class=UIButton |
| `ctrip.com` | — | — | 图片: main_launchView_skip_ad |
| `eusoft.eudic.ip` | — | — | skip类: EULaunchScreenSkipButton |
| `Letarrow.QTimes` | beizi（倍孜 AdScope）; cjzf; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; kuaishou（快手）; lingye（领页）; meishu（美数聚合）; sdm（SDM） | adscope; beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; sdm（SDM） | — |
| `lolaage.2bulu.zhushou` | beizi（倍孜 AdScope）; cjzf; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; meishu（美数聚合）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; meishu（美数聚合）; sdm（SDM）; umeng | — |
| `m.qidian.QDReaderAppStore` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | — |
| `my.maya.iphone` | bytedance（字节跳动） | — | — |
| `net.colorfulclouds.app` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; sigmob（Sigmob） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟） | skip类: SFSkipAdButton |
| `net.cpwxw.cpfiction` | baidu（百度）; beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; meishu（美数聚合）; sdm（SDM）; sigmob（Sigmob）; ubix（UBiX） | beizi（倍孜 AdScope）; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; sdm（SDM） | — |
| `net.huanci.hsjpro` | beizi（倍孜 AdScope）; gdt（广点通（腾讯广告））; meishu（美数聚合） | beizi（倍孜 AdScope）; meishu（美数聚合） | — |
| `tech.echoing.kuril` | beizi（倍孜 AdScope）; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi（倍孜 AdScope）; csj（穿山甲）; qumeng（趣盟） | — |
| `tv.danmaku.bilianime` | — | — | skip类: BFCEventSplashSkipButton; 对象规则: class=BFCBusinessSplashSwift.BusinessSplashSkipButton |
| `uni.UNI9C779C3` | dcloud（DCloud uni-ad） | — | — |
| `xingxiong.com.lvya` | gdt（广点通（腾讯广告）） | — | — |
| `youdaoPro` | csj（穿山甲） | csj（穿山甲） | 对象规则: class=UIButton |

## 只在弹窗关闭规则里出现的 App

- `cn.10086.mobileClouds`：弹窗关闭 SDK：—
- `cn.1hai.1haiiPhone`：弹窗关闭 SDK：—
- `cn.com.langeasy.LangEasyLexis`：弹窗关闭 SDK：umeng
- `cn.com.zhaopin.zhilianzhaopin`：弹窗关闭 SDK：—
- `cn.samsclub.iphone`：弹窗关闭 SDK：—
- `cn.yonghui.hyd`：弹窗关闭 SDK：—
- `com.aliyun.ios.tongyi`：弹窗关闭 SDK：—
- `com.anjuke.anjuke`：弹窗关闭 SDK：—
- `com.antfortune.wealth`：弹窗关闭 SDK：—
- `com.baidu.BaiduMobile`：弹窗关闭 SDK：—
- `com.baidu.Wenku`：弹窗关闭 SDK：—
- `com.bankabc.iphonerelease`：弹窗关闭 SDK：—
- `com.bankcomm.Bankcomm`：弹窗关闭 SDK：—
- `com.bjlc.luckycoffee`：弹窗关闭 SDK：—
- `com.calai.calmate`：弹窗关闭 SDK：umeng
- `com.cctv.yangshipin.app.iphone`：弹窗关闭 SDK：—
- `com.chaochaoshishi.nosh`：弹窗关闭 SDK：umeng
- `com.cmi.jegotrip`：弹窗关闭 SDK：umeng
- `com.cn.yuwell.cgm`：弹窗关闭 SDK：—
- `com.dianping.dpscope`：弹窗关闭 SDK：—
- `com.dm.metro`：弹窗关闭 SDK：—
- `com.enjiai.sign`：弹窗关闭 SDK：beizi（倍孜 AdScope）; csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）; qumeng（趣盟）; umeng
- `com.freenotes.aimood`：弹窗关闭 SDK：umeng
- `com.futurefleet.PandaHaiNing`：弹窗关闭 SDK：csj（穿山甲）; kuaishou（快手）; meishu（美数聚合）
- `com.google.chrome.ios`：弹窗关闭 SDK：—
- `com.gw.dzhiphone622`：弹窗关闭 SDK：—
- `com.haier.uhome.Uplus`：弹窗关闭 SDK：—
- `com.htg.erasure`：弹窗关闭 SDK：umeng
- `com.hxgy.hxgyapp`：弹窗关闭 SDK：umeng
- `com.iflyrec.tjapp`：弹窗关闭 SDK：umeng
- `com.jc.qualitydev.bj`：弹窗关闭 SDK：meishu（美数聚合）
- `com.jindidata.SkyEyes`：弹窗关闭 SDK：umeng
- `com.kebida.dushu`：弹窗关闭 SDK：umeng
- `com.koolearn.zhenxuan`：弹窗关闭 SDK：—
- `com.laiwang.DingTalk`：弹窗关闭 SDK：—
- `com.max.xiaoheihe`：弹窗关闭 SDK：—
- `com.meituan.imeituan`：弹窗关闭 SDK：—
- `com.meituan.itakeaway`：弹窗关闭 SDK：—
- `com.ottai.tag`：弹窗关闭 SDK：umeng
- `com.pingan.creditcard`：弹窗关闭 SDK：—
- `com.pingan.haochezhu`：弹窗关闭 SDK：—
- `com.quark.clouddrive`：弹窗关闭 SDK：—
- `com.shadow.imoon`：弹窗关闭 SDK：umeng
- `com.siwuai.duapp`：弹窗关闭 SDK：—
- `com.sm.widget`：弹窗关闭 SDK：csj（穿山甲）
- `com.ssreader.ChaoXingStudy`：弹窗关闭 SDK：umeng
- `com.starbuckschina.mystarbucksmoments`：弹窗关闭 SDK：umeng
- `com.szzc.szzc`：弹窗关闭 SDK：—
- `com.taobao.etaocoupon`：弹窗关闭 SDK：—
- `com.taobao.sellerplatform`：弹窗关闭 SDK：—
- `com.taobao.special`：弹窗关闭 SDK：hc
- `com.tencent.gamehelper.pg`：弹窗关闭 SDK：—
- `com.travelsky.umetrip`：弹窗关闭 SDK：—
- `com.unionpay.chsp`：弹窗关闭 SDK：—
- `com.vipshop.iphone`：弹窗关闭 SDK：—
- `com.wepie.ivylove`：弹窗关闭 SDK：umeng
- `com.xdsh.ximaoer`：弹窗关闭 SDK：—
- `com.xiaomi.mihome`：弹窗关闭 SDK：—
- `com.xiaomi.miwatch.pro`：弹窗关闭 SDK：—
- `com.xiwei.ymmshipper`：弹窗关闭 SDK：—
- `com.xstore.sevenFresh`：弹窗关闭 SDK：—
- `com.xtc.callwatch`：弹窗关闭 SDK：—
- `com.yihaodian.onethestore`：弹窗关闭 SDK：—
- `com.yum.kfc.brand`：弹窗关闭 SDK：—
- `com.zhangle.mobile.iphone.licai`：弹窗关闭 SDK：—
- `com.ziroom.ZiroomProject`：弹窗关闭 SDK：—
- `me.ele.ios.eleme`：弹窗关闭 SDK：—

## 下一步怎么用

1. 在表里找到你关心的 App，看它用了哪个 SDK。
2. 按 SDK 去找广告域名（穿山甲、广点通、快手等各有一批请求域名），再写小火箭规则屏蔽。
3. 屏蔽域名不等于点“跳过”，有的 App 拉不到广告会直接进，有的会卡几秒等超时，要逐个实测。
