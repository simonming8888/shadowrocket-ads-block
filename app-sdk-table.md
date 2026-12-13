# Swipt skip-chinese-ads：App 对广告 SDK 对照表

来源：`swipt-automation/official-swiplets` 仓库 `skip-chinese-ads/src/rules.ts`，commit `c15eefc38bced2c3414cb584903328bd2bac5b19`（2026-11-06），2026-11-08 整理。
注意：源码里只有 bundleId，没有 App 中文名——Swipt 是在设备上读已装 App 的名字来匹配的，所以这里也只列 bundleId。
规则本身是 UI 层面的（跳过按钮类名/图片名），不是域名，不能直接当小火箭规则用；这张表的作用是：知道某个 App 用了哪个广告 SDK，再去找对应 SDK 的广告域名。

统计：跳过规则共 234 个 App；弹窗关闭规则共 235 个 App；两者合计 300 个不同 bundleId。只在弹窗关闭规则里出现、不在跳过规则里的有 66 个，见文末。

## SDK 汇总（按覆盖 App 数）

| SDK | 中文/说明 | 覆盖 App 数 | 跳过按钮类名 |
|---|---|---|---|
| csj | 穿山甲 | 117 | CSJDynamicSkipView, CSJDynamicSkipWithCountdownsSkipBtnView, CSJDynamicSkipWithTimeSkipBtnView, CSJSkipButton |
| gdt | 广点通（腾讯广告） | 110 | GDTSplashCustomSkipView, GDTSplashDefaultSkipView, GDTSplashSkipContentView, GDTSplashSkipView |
| baidu | 百度 | 53 | BaiduMobAdSkipButtonView |
| kuaishou | 快手 | 51 | KSAdJumpView, KSAdSplashCircleJumpView, KSAdSplashEndJumpView |
| beizi | — | 40 | BeiZiSkipView |
| ubix | UBiX | 27 | UBiXSkipRoundView, UBiXSkipTextView, UBiXSkipView, UbiXMSkipView |
| sigmob | Sigmob | 24 | SigmobSkipView |
| tencent | 腾讯 | 23 | TGGDTSplashCustomSkipView, TGGDTSplashDefaultSkipView, TGGDTSplashSkipView |
| jd | 京东 | 22 | JADNativeSkipButton |
| bytedance | 字节跳动 | 20 | BDASplashSkipButton |
| xhLaunchAd | — | 15 | XHLaunchAdButton |
| tobid | WindMill | 12 | WindMillSDK.SkipButton |
| sdm | — | 11 | SDMTSplashCloseView |
| cxh | — | 9 | CXHAdSDKInterstitialSkipView, CXHChannelSplashSkipButton |
| pangle | Pangle（穿山甲国际版） | 8 | PAGAppOpenAdSkipButton, PAGSkipButton |
| dcloud | DCloud | 7 | DCUniAdSkipButton |
| flink | — | 7 | FLinkSkipAdButton |
| adgain | AdGain | 6 | AdGainAdCircularSkipButton, AdGainAdSkipButton |
| cjzf | — | 5 | CJZFAdSDKInterstitialSkipView, CJZFChannelSplashSkipButton |

说明：一个 App 常同时接多个 SDK，所以上面各数相加大于 App 总数。

## App 对照表（按 bundleId 排序）

| bundleId | 跳过广告 SDK | 弹窗关闭 SDK | 自定义/其他规则 |
|---|---|---|---|
| `app.podcast.cosmos` | — | — | skip类: Podcast.FlashAdSkipButton |
| `cn.10086.app` | — | — | 对象规则: class=UIButton; label=common close |
| `cn.12306.rails12306` | beizi | beizi | 对象规则: class=UIImageView; class=UIAdBgView |
| `cn.app.jsepi.jsyfjz` | dcloud（DCloud） | — | — |
| `cn.autopai.violationquery` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `cn.damai.iphone` | — | — | 对象规则: class=UIButton; class=DMRinglikeProgressBtn |
| `cn.hsa.app` | dcloud（DCloud） | — | — |
| `cn.ishengsheng.xingjiabi` | csj（穿山甲） | csj（穿山甲） | skip类: XHBADModule.XHBAdLaunchSkipButton |
| `cn.mucang.ios.jiakaobaodianhuoche` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: MCGLaunchAdvertSkipView; 图片: icon_ad_skip |
| `cn.neoclub.uki` | baidu（百度）; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; fln; kuaishou（快手） | skip类: FLNAdSkipView, LYAdxAdUniversalSkipView, SFSkipAdButton; 图片: icon_ad_skip, lm_ad_skip_button |
| `cn.suanya.zhixingHC` | — | umeng | skip类: UMUnionSplashSkipView |
| `com.360buy.jdmobile` | — | — | skip类: JDStartVideoJumpView |
| `com.51job.ios51job` | — | — | skip类: QJNAppOpenAd.AdSkipButton; 图片: launch_skip_detail, launch_skip_third |
| `com.AppStore.NationalFraudCenterHicore` | xhLaunchAd | — | — |
| `com.Yongchao.BeijingWaitBus` | gdt（广点通（腾讯广告）） | — | — |
| `com.aihuishou.AiHuiShouApp` | — | — | 对象规则: class=UIButton; class=AHSapp.AHSBaseMiddlePopView; label=scene window close |
| `com.airchina.CAMobile` | dcloud（DCloud） | — | — |
| `com.alihealth.aichat` | — | — | skip类: AHSplashAdSkipButton |
| `com.alipay.iphoneclient` | — | — | skip类: APSplashSkipButton |
| `com.antgroup.aijk.iphone` | — | — | skip类: APSplashSkipButton |
| `com.antgroup.leopard.ios` | — | — | skip类: APSplashSkipButton |
| `com.apalonapps.planesfree` | pangle（Pangle（穿山甲国际版）） | — | — |
| `com.babytree.pregnancy` | adgain（AdGain）; beizi; csj（穿山甲）; flink | beizi; csj（穿山甲） | skip类: FLSkipAdButton; 图片: lm_ad_skip_button |
| `com.baidu.app.aiinquiry` | xhLaunchAd | — | — |
| `com.baidu.homework` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.baidu.map` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; meishu; qumeng | — |
| `com.baidu.netdisk` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; pangle（Pangle（穿山甲国际版））; ubix（UBiX） | beizi; csj（穿山甲）; meishu; qumeng | skip类: BDNCNovelForceAdSkipView, MentaVL44SkipAdButton |
| `com.baidu.tieba` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `com.baidu.youavideo` | baidu（百度）; beizi; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东） | beizi; csj（穿山甲）; jd（京东）; meishu | — |
| `com.banjixiaoguanjia.app` | csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; kuaishou（快手）; ubix（UBiX） | csj（穿山甲）; fln; kuaishou（快手）; meishu; umeng | skip类: FLNAdSkipView; 图片: icon_ad_skip |
| `com.bjbdc.jingtong` | xhLaunchAd | — | — |
| `com.boohee.food` | adgain（AdGain）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi; csj（穿山甲）; meishu; sdm | skip类: CXJSSkipView |
| `com.burbn.instagram` | — | — | skip类: IGSundialAdsDelayedSkipAdSwift.IGSundialAdsDelaySkipCountPill, IGSundialAdsInStreamAds.IGSundialAdsInStreamSkipPillView |
| `com.bytedance.LifeServiceMerchant` | bytedance（字节跳动） | — | — |
| `com.bytedance.ee.lark` | bytedance（字节跳动） | — | — |
| `com.cainiao.cnwireless` | csj（穿山甲）; gdt（广点通（腾讯广告））; ubix（UBiX） | csj（穿山甲）; meishu | — |
| `com.cbn.hmjc` | baidu（百度）; beizi; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; kuaishou（快手）; sdm; ubix（UBiX） | beizi; csj（穿山甲）; hc; kuaishou（快手）; qumeng; sdm | skip类: MHAPIAdSkipButton, QYSplashSkipButton, YSCXJSSkipView; 图片: icon_ad_skip, lm_ad_skip_button |
| `com.ccb.longjiLife` | — | — | 图片: launch_skip |
| `com.ceair.b2m` | xhLaunchAd | — | — |
| `com.chelaile.lite` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: CLLSplashSkip |
| `com.chii.idays` | — | — | skip类: CLAdvertisementCloseButton |
| `com.chinaunicom.mobilebusiness` | — | — | 对象规则: class=JumpView |
| `com.chipsea.btWeigh` | adgain（AdGain）; baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | beizi; csj（穿山甲）; kuaishou（快手）; meishu; qumeng; sdm | 图片: icon_ad_skip |
| `com.cib.cibmb` | xhLaunchAd | — | — |
| `com.ciling.ciling` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sdm | csj（穿山甲）; kuaishou（快手）; sdm | 图片: icon_ad_skip |
| `com.citicbank.creditspace` | xhLaunchAd | — | — |
| `com.cmbchina.MPBBank` | — | — | 对象规则: class=UIButton; class=CMBPBCommonViewKit.PBMarketingImgView |
| `com.cmcc.zhihuiguanjia` | — | — | skip类: CXJSSkipView, DspSkipButton |
| `com.cnpc.iccard.query.app` | csj（穿山甲） | csj（穿山甲） | — |
| `com.didapinche.taxi` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi; csj（穿山甲）; hc; meishu; qumeng | — |
| `com.douban.frodo` | csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东） | csj（穿山甲）; jd（京东） | skip类: DOUSplashSkipButton |
| `com.dragon.read` | bytedance（字节跳动） | — | — |
| `com.drllDrive.www` | csj（穿山甲） | csj（穿山甲） | — |
| `com.duolingo.DuolingoMobile` | csj（穿山甲）; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | — |
| `com.dz.readapp` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; hc | — |
| `com.dzhong.fhjc` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; hc | — |
| `com.easyplay.taptap.now` | gdt（广点通（腾讯广告）） | — | — |
| `com.eggflower.read` | bytedance（字节跳动） | — | — |
| `com.eusoft.ting-en` | gdt（广点通（腾讯广告）） | — | skip类: EULaunchScreenSkipButton |
| `com.facebook.Facebook` | — | — | skip类: FBInstreamAdSkipButtonHostingView |
| `com.fq.music` | bytedance（字节跳动） | — | — |
| `com.gemd.iting` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; tencent（腾讯） | csj（穿山甲）; jd（京东）; tmead | — |
| `com.gkid.crazyrope` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; sigmob（Sigmob）; tobid（WindMill） | beizi; csj（穿山甲）; meishu | — |
| `com.google.ios.youtube` | — | — | skip类: YTAdSkipView, YTQTMAdSkipButton; 图片: ad_skip_ad_button_pre_skip, inline_skip_ad_button_icon, mdx_post_skip_ad, mdx_pre_skip_ad |
| `com.gotokeep.keep` | gdt（广点通（腾讯广告）） | hc | skip类: KEPADModule.KEPSplashAdCollectionAdCloseButton |
| `com.helloTalk.helloTalk` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; pangle（Pangle（穿山甲国际版））; sdm | beizi; csj（穿山甲）; meishu; sdm | skip类: MTGSplashCloseView |
| `com.hema.txd.retail.ios` | — | — | skip类: FFAdSkipButton |
| `com.hep.zhihuizhijiao.plus` | xhLaunchAd | — | — |
| `com.hikvision.videogo` | baidu（百度）; csj（穿山甲）; dcloud（DCloud）; gdt（广点通（腾讯广告））; kuaishou（快手）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; meishu; qumeng; ubix（UBiX） | skip类: CXJSSkipView; 图片: icon_ad_skip |
| `com.hmctsix.audioBooks` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `com.hnair.mobile` | dcloud（DCloud） | — | — |
| `com.huaxiaozhu.rider` | gdt（广点通（腾讯广告））; kuaishou（快手） | kuaishou（快手）; qumeng | 图片: icon_ad_skip |
| `com.hunantv.imgotv` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; ubix（UBiX） | beizi; csj（穿山甲） | — |
| `com.hupu.shihuo` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.hzjkg.health100` | beizi; gdt（广点通（腾讯广告）） | beizi | — |
| `com.icbc.iphoneclient` | — | — | 图片: icon_launch_skip |
| `com.ifmoc.ZhuiShuShenQi` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sdm; sigmob（Sigmob）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; qumeng; sdm; ubix（UBiX） | 图片: icon_ad_skip |
| `com.ikang.official` | xhLaunchAd | — | — |
| `com.intsig.CamScannerLite` | gdt（广点通（腾讯广告）） | — | — |
| `com.ioubo.ienterprise` | xhLaunchAd | umeng | — |
| `com.jd.jinrong` | — | — | 图片: adLaunch_SkipBtn |
| `com.jd.reader` | csj（穿山甲）; jd（京东） | csj（穿山甲）; jd（京东） | — |
| `com.jd.waimai` | — | — | skip类: DJALSkipAdView |
| `com.jianke.jiankemall` | — | — | 对象规则: class=UIButton; class=JKCSplashScreenShowView |
| `com.jiaxiao.driveAPP` | adgain（AdGain）; beizi; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | beizi; hc; jd（京东）; kuaishou（快手）; meishu; qumeng; sdm | skip类: WKSkipAdButton; 图片: icon_ad_skip |
| `com.jieruitech1.JINGJIANG-iOS` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi; csj（穿山甲） | — |
| `com.jindk.ZipMaster` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手）; meishu; sdm | 图片: icon_ad_skip |
| `com.jingyao.EasyBike` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; sigmob（Sigmob）; tobid（WindMill） | beizi; csj（穿山甲） | — |
| `com.jk.fitness` | csj（穿山甲） | csj（穿山甲） | — |
| `com.jnzc.recipebook` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.juanjuan.hanv` | gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | kuaishou（快手） | skip类: MHAPIAdSkipButton; 图片: icon_ad_skip |
| `com.julanling.axzgz` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; sigmob（Sigmob）; ubix（UBiX） | beizi; csj（穿山甲）; jd（京东）; kuaishou（快手）; qumeng; umeng | skip类: UMUnionSplashSkipView; 图片: icon_ad_skip |
| `com.juqitech.niumowang` | — | — | 对象规则: class=NMWCountDownBtn; class=UIButton; label=home close |
| `com.kaytong.ios.metro.bj` | gdt（广点通（腾讯广告）） | — | — |
| `com.kingsoft.www.office.wpsoffice` | — | — | skip类: KWSplashSkipButton; 图片: Ad_Pop_Banner_Skip, splash_skip |
| `com.koudai.weidian.buyer` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; sigmob（Sigmob）; tobid（WindMill） | beizi; csj（穿山甲）; meishu | skip类: WDBSplashSkipView |
| `com.kproduce.weightdiary` | csj（穿山甲）; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | skip类: LYKuTSplashCloseView |
| `com.kt.HzVoluntee` | adgain（AdGain）; beizi; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; xhLaunchAd | beizi; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu; qumeng; sdm | skip类: TianmuSplashSkipView; 图片: icon_ad_skip |
| `com.kugou.KGRing` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | skip类: SplashSkipButton |
| `com.kugou.kgyouth` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | 图片: youth_ad_skip |
| `com.kugou.kugou1002` | tencent（腾讯） | — | — |
| `com.kugou.kugouNostalgia` | csj（穿山甲）; kuaishou（快手）; tencent（腾讯） | csj（穿山甲）; kuaishou（快手）; tmead | 图片: icon_ad_skip |
| `com.kwai.videoeditor` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; sigmob（Sigmob）; ubix（UBiX） | beizi; csj（穿山甲）; meishu; qumeng | — |
| `com.kylin.readnew` | bytedance（字节跳动） | — | — |
| `com.laichuangjiutian.ayou` | — | — | skip类: DDSplashSkipButton |
| `com.leisu.sports` | adgain（AdGain）; beizi; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; sdm; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | beizi; csj（穿山甲）; meishu; qumeng; sdm | — |
| `com.lemon.lv` | bytedance（字节跳动）; csj（穿山甲） | csj（穿山甲） | skip类: LVUniteAd.SelfRenderSplashAdSkipButton |
| `com.leoao.mobileapp` | — | — | 图片: ad_button_skip_icon |
| `com.lianjia.beike` | — | — | 对象规则: class=LJHomeContentGuideCloseButton |
| `com.linggan.xiyou` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `com.manwaquick.manyuesk` | csj（穿山甲） | csj（穿山甲） | — |
| `com.maploc.niupaopao` | csj（穿山甲） | csj（穿山甲） | — |
| `com.masseffect.near` | baidu（百度）; beizi; cjzf; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东）; pangle（Pangle（穿山甲国际版））; sdm | beizi; csj（穿山甲）; jd（京东）; meishu; qumeng; sdm | skip类: JYAdxAdUniversalSkipView |
| `com.mcdonalds.gma.cn` | — | umeng | 对象规则: class=UIButton; class=UIImageView |
| `com.meitu.mtxx` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | skip类: MTBSkipButton |
| `com.meitu.myxj` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; pangle（Pangle（穿山甲国际版）） | csj（穿山甲） | skip类: MTBSkipButton |
| `com.meitu.wink` | — | — | skip类: MTBSkipButton |
| `com.meituan.imerchantbiz` | — | — | 图片: screen_skip |
| `com.meta.leyuan` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | beizi; csj（穿山甲）; hc; kuaishou（快手） | 图片: icon_ad_skip |
| `com.metronome.metronome` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.migu.migumobilemusic` | csj（穿山甲） | csj（穿山甲） | — |
| `com.modern.green` | csj（穿山甲） | csj（穿山甲） | — |
| `com.moji.MojiWeather` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东） | csj（穿山甲）; jd（京东） | 图片: suspend_ad_skip |
| `com.motu.motumap` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; umeng | — |
| `com.navigation.ultra` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill） | csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `com.netease.cloudmusic` | — | — | skip类: NMPVCoverFullAdSkipBarView, NMPVCoverFullAdV2SkipBarView, NMPlayViewImmersiveAdSkipBar |
| `com.netease.godlike` | xhLaunchAd | — | — |
| `com.netease.mailmaster` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: NEMSkipAdButton |
| `com.netease.moyi` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `com.netease.news` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | 图片: ad_skip_thirdapp_right |
| `com.njj.mactivepro` | baidu（百度）; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手）; qumeng | skip类: SFSkipAdButton; 图片: icon_ad_skip |
| `com.openet.gtgj` | csj（穿山甲）; gdt（广点通（腾讯广告））; sdm | csj（穿山甲）; hc; sdm | skip类: CXJSSkipView |
| `com.oray.sunlogin.controlclient` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; sdm; sigmob（Sigmob）; tobid（WindMill） | csj（穿山甲）; meishu; sdm; umeng | 图片: ad_skip, ad_skip_btn |
| `com.otb.local` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `com.paopao.ailiao` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: DspSkipButton; 图片: icon_ad_skip |
| `com.phoenix.video` | bytedance（字节跳动） | — | — |
| `com.psbc.mobilebank` | xhLaunchAd | — | — |
| `com.qbb6.app.iphone` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; meishu | — |
| `com.qiekj.QEUser` | baidu（百度）; csj（穿山甲）; cxh; flink; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; meishu; sdm | skip类: JgAdsSplashSkipView, SFSkipAdButton; 图片: icon_ad_skip |
| `com.qiyi.iphone` | gdt（广点通（腾讯广告）） | — | — |
| `com.quark.browser` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; qumeng | 图片: icon_ad_skip |
| `com.quark.scanking` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; qumeng | 图片: icon_ad_skip |
| `com.realtech.xiaocan` | baidu（百度）; beizi; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | beizi; csj（穿山甲）; kuaishou（快手）; meishu; qumeng | 图片: icon_ad_skip, lm_ad_skip_button |
| `com.sdhsie.westeros.weirwood` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi; csj（穿山甲） | skip类: TsspTSplashCloseView |
| `com.shangfang.gaoYongLianMeng` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | beizi; csj（穿山甲）; kuaishou（快手）; sdm | 图片: icon_ad_skip |
| `com.shhj.gotvNo` | gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob） | kuaishou（快手） | skip类: MHAPIAdSkipButton; 图片: icon_ad_skip |
| `com.shuqicenter.reader` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; ubix（UBiX） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; meishu; qumeng; ubix（UBiX） | 图片: icon_ad_skip |
| `com.siji.cn` | gdt（广点通（腾讯广告）） | — | — |
| `com.sina.sinanews` | — | — | skip类: SaxSkipBtView |
| `com.sina.weibo` | — | — | 对象规则: class=UIButton; class=WBAdSdkFlashAdView |
| `com.sinyee.babybus.recommandApp2` | — | — | skip类: BADInterstitialSkipView, BBNativeGameModule.NGAdvertSkipView, BBSAdvert.BADInAppBaseSkipView, BBSAdvert.BADInAppInterstitialSkipView, BBSAdvert.BADInAppLpSkipView, BBSAdvert.BADInstialImageTextSkipView, BBSAdvert.BADInstialOverseasThirdSkipView, BBSAdvert.BADInterstitialCnCommonSkipView, BBSAdvert.BADNativeSidePasterSkipView, BBSAdvert.BADPasterSkipView, BBSAdvert.BADSkipView, BBSAdvert.BADSplashSkipView |
| `com.sinyee.babybus.story` | — | — | skip类: BADInterstitialSkipView, BBSAdvert.BADInAppBaseSkipView, BBSAdvert.BADInAppInterstitialSkipView, BBSAdvert.BADInAppLpSkipView, BBSAdvert.BADInstialImageTextSkipView, BBSAdvert.BADInstialOverseasThirdSkipView, BBSAdvert.BADInterstitialCnCommonSkipView, BBSAdvert.BADNativeSidePasterSkipView, BBSAdvert.BADPasterSkipView, BBSAdvert.BADSkipView, BBSAdvert.BADSplashOverseasThirdSkipView, BBSAdvert.BADSplashSkipView |
| `com.soda.music` | bytedance（字节跳动） | — | skip类: STAd.SplashAdSkipButton |
| `com.sogou.sogouinput` | tencent（腾讯） | — | 图片: screen_skip |
| `com.sougu.MyBus` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill） | csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu; umeng | skip类: GYSAdSDKInterstitialSkipView, GYSChannelSplashSkipButton; 图片: icon_ad_skip |
| `com.soulapp.cn` | csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东） | csj（穿山甲）; jd（京东） | — |
| `com.ss.ios.auto` | bytedance（字节跳动） | — | skip类: DCDADTopViewSkipButton |
| `com.ss.iphone.article.News` | bytedance（字节跳动） | — | skip类: TTAdTopSkipButton |
| `com.ss.iphone.ugc.Aweme` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.Live.lite` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.aweme.lite` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.aweme.livepro` | bytedance（字节跳动） | — | — |
| `com.ss.iphone.ugc.lifeservices` | bytedance（字节跳动） | — | — |
| `com.taobao.fleamarket` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | beizi; csj（穿山甲）; kuaishou（快手） | 图片: icon_ad_skip |
| `com.taobao.live` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; ubix（UBiX） | beizi; csj（穿山甲）; hc; kuaishou（快手）; meishu; qumeng; ubix（UBiX） | 图片: icon_ad_skip |
| `com.taobao.tmall` | — | hc | skip类: TMFlashSkipButton |
| `com.taobao.travel` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; sdm | csj（穿山甲）; sdm | — |
| `com.taofang.iphone` | csj（穿山甲） | csj（穿山甲） | — |
| `com.tencent.QQKSong` | tencent（腾讯） | tmead | — |
| `com.tencent.QQMusic` | tencent（腾讯） | — | — |
| `com.tencent.ied.app.comic` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | — |
| `com.tencent.info` | — | — | skip类: AmsSplashSkipButton, SplashSkipButton, SplashSkipCountdownButton |
| `com.tencent.kairos4iphone` | — | — | 图片: splash_skip |
| `com.tencent.live4iphone` | — | — | skip类: QADSplashSkipButton; 图片: splash_skip |
| `com.tencent.meeting` | tencent（腾讯） | — | — |
| `com.tencent.mqq` | tencent（腾讯） | — | — |
| `com.tencent.mttlite` | tencent（腾讯） | — | — |
| `com.tencent.qqmail` | tencent（腾讯） | — | — |
| `com.tencent.qqreaderiphone` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | skip类: QRSplashSkipView |
| `com.tencent.sosomap` | tencent（腾讯） | — | — |
| `com.tencent.sportskbs` | gdt（广点通（腾讯广告）） | — | skip类: AmsSplashSkipButton, QADSplashSkipButton, QSSplashSkipButton; 图片: splash_skip |
| `com.tencent.watermarkcamera` | tencent（腾讯） | — | — |
| `com.tencent.weshare` | tencent（腾讯） | — | — |
| `com.tongcheng.iphone` | gdt（广点通（腾讯广告）） | — | — |
| `com.tt.WukongBrowser` | bytedance（字节跳动） | — | skip类: TTAdTopSkipButton |
| `com.tuqiao.easyjob` | csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; qumeng | skip类: FSUnionAdSDK.SplashCountdownButton; 图片: icon_ad_skip |
| `com.ucweb.iphone.lowversion` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; meishu; qumeng | skip类: FlashSkipButton; 图片: icon_ad_skip |
| `com.universalbeijingresort.app` | dcloud（DCloud） | — | — |
| `com.visualmidi.app.perfectpiano.Perfect-Piano` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.vstudio.MIX` | beizi; cjzf | beizi | skip类: LYKuTSplashCloseView |
| `com.waimaiii.waimai` | baidu（百度）; beizi; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; sigmob（Sigmob）; ubix（UBiX） | beizi; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu; qumeng; sdm | skip类: ADJgAdapterSplashSkipView, JgAdsSplashSkipView, QYSplashSkipButton, TianmuSplashSkipView; 图片: icon_ad_skip |
| `com.wdk.hmxs` | — | — | skip类: FFAdSkipButton |
| `com.wenyu.bodian` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | — |
| `com.wepie.wespy` | xhLaunchAd | — | — |
| `com.wifi.masterkey.lite` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: FSUnionAdSDK_WK.SplashCountdownButton, WKUnionAdSDK.SplashCountdownButton; 图片: icon_ad_skip |
| `com.wondertek.hecmccmobile` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | — |
| `com.wuba.zhuanzhuan` | — | — | 对象规则: class=UIButton; class=ZZInterestCollectView; class=UIButton; label=跳过; label=zz new media alert close |
| `com.xhey.XCamera` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手）; meishu; sdm | skip类: XCameraMixture.XHLaunchSkipButton, XCameraMixture.XHSplashAdSkipButton; 图片: icon_ad_skip |
| `com.xiachufang.lanfan` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi; csj（穿山甲）; sdm | — |
| `com.xiachufang.recipe` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; ubix（UBiX） | beizi; csj（穿山甲）; jd（京东）; kuaishou（快手） | skip类: XCFLaunchScreenViewSkipButton, recipe.XCFLaunchADSkipButton; 图片: icon_ad_skip |
| `com.xiaojianke99.jianke` | dcloud（DCloud） | — | — |
| `com.xiaojukeji.didi` | — | — | skip类: ORSSplashCountdownButton, ORSSplashSkipButton |
| `com.xiaomi.mishop` | — | — | 图片: splash_skip |
| `com.xiaoyaoyixia.kaihei` | baidu（百度）; cjzf; csj（穿山甲）; cxh; gdt（广点通（腾讯广告））; kuaishou（快手）; sdm; ubix（UBiX） | csj（穿山甲）; kuaishou（快手）; meishu; qumeng; sdm | 图片: icon_ad_skip |
| `com.ximalaya.tingLite` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; tencent（腾讯） | csj（穿山甲）; jd（京东）; tmead | — |
| `com.xinchao.XinChaoBrainWave` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill） | beizi; csj（穿山甲）; kuaishou（快手）; meishu; qumeng; umeng | skip类: DspSkipButton, JYAdxAdUniversalSkipView, ZJFLSkipAdButton, ZJJSSkipView, ZJSTAdSDKInterstitialSkipView, ZJSTChannelSplashSkipButton; 图片: icon_ad_skip |
| `com.xs.fm` | bytedance（字节跳动） | — | — |
| `com.xt.retouch` | bytedance（字节跳动）; csj（穿山甲） | csj（穿山甲） | skip类: LVUniteAd.SelfRenderSplashAdSkipButton |
| `com.xunlei.mvideo` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; ubix（UBiX） | beizi; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu; ubix（UBiX）; umeng | skip类: XCSplashSkipView; 图片: icon_ad_skip |
| `com.xxwolo.cc` | beizi; gdt（广点通（腾讯广告））; sigmob（Sigmob）; ubix（UBiX） | beizi; meishu; qumeng; sdm; ubix（UBiX） | — |
| `com.yadea.smartmoto` | xhLaunchAd | — | — |
| `com.yanglei.tally` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: SplashCountdownButton |
| `com.yaymedialabs.putong` | gdt（广点通（腾讯广告）） | meishu | — |
| `com.yeelion.kwplayer` | tencent（腾讯） | tmead | 图片: 20_version_launch_skip |
| `com.yikaobang.yixue` | xhLaunchAd | — | — |
| `com.yiyou.tt` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; sigmob（Sigmob）; tobid（WindMill）; ubix（UBiX） | beizi; csj（穿山甲）; kuaishou（快手）; meishu | 图片: icon_ad_skip |
| `com.youku.YouKu` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手）; ubix（UBiX） | beizi; csj（穿山甲）; kuaishou（快手）; meishu; qumeng | — |
| `com.youqi.miaomiao` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手） | csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu | skip类: MMUnifiedSplashSkipView; 图片: icon_ad_skip |
| `com.yuan.ios.takuku` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲）; meishu; umeng | — |
| `com.yueyou.cyreader` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; ubix（UBiX） | csj（穿山甲）; hc; jd（京东）; kuaishou（快手）; meishu; qumeng; ubix（UBiX）; umeng | 图片: icon_ad_skip |
| `com.yy.kiwi` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | — |
| `com.yytingting.iting` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲）; tmead | skip类: Advertisement.SplashAdSkipButton |
| `com.zhang333.dd` | baidu（百度）; beizi; cjzf; csj（穿山甲）; flink; gdt（广点通（腾讯广告）） | beizi; csj（穿山甲） | skip类: FSUnionAdSDK.SplashCountdownButton, LMBAdTSplashCloseView, LMSplashAdSkipButton, LTMBZLAdxAdUniversalSkipView, LTMBZLCustomSkipOrCloseView, LTMBZLDownSkipView, LYKuTSplashCloseView, SFSkipAdButton |
| `com.zhangyue.zyiReader.iReader` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; kuaishou（快手） | skip类: ZYADSkipButton; 图片: icon_ad_skip |
| `com.zhihu.ios` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: ZHADLaunchSkipView |
| `com.zhihu.vip.ios` | csj（穿山甲）; gdt（广点通（腾讯广告）） | csj（穿山甲） | skip类: ZHModuleKMKit.LaunchADSkipView |
| `com.zmzx.college.search` | baidu（百度）; csj（穿山甲）; gdt（广点通（腾讯广告））; kuaishou（快手） | csj（穿山甲）; hc; kuaishou（快手） | 图片: icon_ad_skip |
| `ctrip.com` | — | — | 图片: main_launchView_skip_ad |
| `lolaage.2bulu.zhushou` | beizi; cjzf; csj（穿山甲）; flink; gdt（广点通（腾讯广告））; ubix（UBiX） | beizi; csj（穿山甲）; meishu; sdm; umeng | — |
| `m.qidian.QDReaderAppStore` | csj（穿山甲）; tencent（腾讯） | csj（穿山甲） | — |
| `my.maya.iphone` | bytedance（字节跳动） | — | — |
| `net.cpwxw.cpfiction` | baidu（百度）; beizi; csj（穿山甲）; gdt（广点通（腾讯广告））; jd（京东）; kuaishou（快手）; sdm; sigmob（Sigmob）; ubix（UBiX） | beizi; csj（穿山甲）; jd（京东）; kuaishou（快手）; meishu; qumeng; sdm | 图片: icon_ad_skip |
| `tech.echoing.kuril` | beizi; csj（穿山甲）; gdt（广点通（腾讯广告）） | beizi; csj（穿山甲）; qumeng | — |
| `tv.danmaku.bilianime` | — | — | skip类: BFCEventSplashSkipButton |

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
- `com.enjiai.sign`：弹窗关闭 SDK：beizi; csj（穿山甲）; kuaishou（快手）; meishu; qumeng; umeng
- `com.freenotes.aimood`：弹窗关闭 SDK：umeng
- `com.futurefleet.PandaHaiNing`：弹窗关闭 SDK：csj（穿山甲）; kuaishou（快手）; meishu
- `com.google.chrome.ios`：弹窗关闭 SDK：—
- `com.gw.dzhiphone622`：弹窗关闭 SDK：—
- `com.haier.uhome.Uplus`：弹窗关闭 SDK：—
- `com.hxgy.hxgyapp`：弹窗关闭 SDK：umeng
- `com.iflyrec.tjapp`：弹窗关闭 SDK：umeng
- `com.jc.qualitydev.bj`：弹窗关闭 SDK：meishu
- `com.jindidata.SkyEyes`：弹窗关闭 SDK：umeng
- `com.kebida.dushu`：弹窗关闭 SDK：umeng
- `com.koolearn.zhenxuan`：弹窗关闭 SDK：—
- `com.laiwang.DingTalk`：弹窗关闭 SDK：—
- `com.max.xiaoheihe`：弹窗关闭 SDK：—
- `com.meituan.imeituan`：弹窗关闭 SDK：—
- `com.meituan.imovie`：弹窗关闭 SDK：—
- `com.meituan.itakeaway`：弹窗关闭 SDK：—
- `com.ottai.tag`：弹窗关闭 SDK：umeng
- `com.pingan.creditcard`：弹窗关闭 SDK：—
- `com.pingan.haochezhu`：弹窗关闭 SDK：—
- `com.quark.clouddrive`：弹窗关闭 SDK：—
- `com.shadow.imoon`：弹窗关闭 SDK：umeng
- `com.siwuai.duapp`：弹窗关闭 SDK：—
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