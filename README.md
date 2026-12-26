# Surge Modules

![Modules](https://img.shields.io/badge/modules-126-blue) ![Enabled](https://img.shields.io/badge/enabled-64-green) ![Surge](https://img.shields.io/badge/Surge-iOS-2563eb)

## ✨ 项目简介

Wang 自用 Surge 模块仓库：全部模块统一**四字命名**、**四分类**（Purifying / Unlocking / Enhancing / Utilities Modules）托管于此，尽量保持可用、好读、方便查找。Surge 装 CDN 链接自动更新。

> 涉及 HTTPS 解密的模块需启用 MITM 并信任 Surge 证书。每个模块 desc 内注明原作者/来源与本地改动，派生自他人模块的均注明出处，不冒充原创；来源未知的如实标注未知。上游更新每日检查合并，保留本地改动与来源标注。

## 📦 使用方式

1. 在下方表格复制需要的安装链接（jsDelivr CDN 镜像，与仓库内容一致；raw GitHub 偶发 503 时用 CDN）。
2. Surge → 模块 → + → 从 URL 安装，启用即可。
3. 按「排序」一节的队列调整顺序；更新前先备份自己的配置。

## 🔀 排序

模块按排序页从上到下依次应用，**最底部优先级最高**（后覆盖前）。启用 64 个的队列：

通用合集打底（墨鱼拦截、脚本合集、毒奶特供、墨鱼开屏）→ 单 App 净化 → 工具 → 功能增强（哔哩四件相邻：哔哩净化→哔哩全球→哔哩增强→哔哩重定）→ 解锁 → 播放分流、定位修改垫底。

开关顺序决定排序页顺序：全关后按队列正序逐个开启，先开的在上、后开的在下。完整队列：

```
墨鱼拦截 → 脚本合集 → 毒奶特供 → 墨鱼开屏 → 微博净化 → 大师净化 → 闲鱼净化 → 优酷净化 → 理想净化 → 腾讯净化 → 汽水净化 → 金十净化 → 影视净化 → 埋堆净化 → 网易净化 → 墨迹净化 → 影站网页 → 知乎净化 → 高德净化 → 红书净化 → 值买净化 → 红果净化 → 萤石净化 → 喜马净化 → 每日资讯 → 小程净化 → 番茄去广 → 网盘修复 → 影站净化 → 公交净化 → 影库应用 → 雪球净化 → 酷安净化 → 解锁检测 → 京东比价 → 脚本转换 → 会话管理 → 墨鱼添加 → 脚本中心 → 银行直连 → 网上国网 → 天气增强 → 搜索增强 → 智能语音 → 飞行中继 → 微博助手 → 推特助手 → 腾讯助手 → 油管功能 → 油管短片 → 哔哩净化 → 哔哩全球 → 哔哩增强 → 哔哩重定 → 部分解锁 → 订阅解锁 → 财新解锁 → 黄豆解锁 → 蛋蛋解锁 → 傲软解锁 → 影站解锁 → 草稿解锁 → 播放分流 → 定位修改
```

## 模块一览（126 个，启用 64）

### Purifying Modules（净化，60）

| 模块 | 原名 | 状态 | 来源 | 安装 |
|---|---|---|---|---|
| 墨鱼拦截 | FakeiOSAds | 启用 | 未知（模块头无作者/主页，脚本无远程地址） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/fake-ios-ads.sgmodule) |
| 毒奶特供 | 毒奶特供 | 启用 | https://limbopro.com/Adguard/Adblock4limbo.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/dunai-tegong.sgmodule) |
| 墨鱼开屏 | 墨鱼去开屏2.0去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/moyu-splash.sgmodule) |
| 微博净化 | 微博去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/weibo-clean.sgmodule) |
| 大师净化 | 大师兄影视去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/dashixiong-clean.sgmodule) |
| 闲鱼净化 | 闲鱼去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/xianyu-clean.sgmodule) |
| 优酷净化 | 优酷去广告 | 启用 | https://github.com/xingjiu29/Youku | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youku-clean.sgmodule) |
| 理想净化 | 看理想 App：去广告 + VIP 与播放兼容 | 启用 | https://github.com/Aioneas/Surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/kanlixiang-clean.sgmodule) |
| 腾讯净化 | 腾讯视频净化 | 启用 | 作者：TG@ZenMoFiShi | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/tencent-clean.sgmodule) |
| 汽水净化 | 汽水音乐去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/qishui-clean.sgmodule) |
| 金十净化 | 金十数据去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/jinshi-clean.sgmodule) |
| 影视净化 | 影视去广告去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/yingshi-clean.sgmodule) |
| 埋堆净化 | 埋堆堆去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/maidui-clean.sgmodule) |
| 网易净化 | 网易云音乐去广告@ddgksf2013 | 启用 | https://gist.githubusercontent.com/ddgksf2013/4f53b7c6083678df25fecc8ff68b52c4 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/netease-clean.sgmodule) |
| 墨迹净化 | 墨迹天气去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/moji-clean.sgmodule) |
| 影站网页 | Pornhub网页去广告@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/pornhub.ads.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/pornhub-clean.sgmodule) |
| 知乎净化 | 知乎去广告@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/zhihu.ads.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/zhihu-clean.sgmodule) |
| 高德净化 | 高德地图去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/amap-clean.sgmodule) |
| 红书净化 | 小红书去广告@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/redbook.ads.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/rednote-moyu.sgmodule) |
| 值买净化 | 什么值得买去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/smzdm-clean.sgmodule) |
| 红果净化 | 红果短剧去广告 | 启用 | https://github.com/zhiaon/Modules | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/hongguo-clean.sgmodule) |
| 萤石净化 | 萤石云视频去广告 | 启用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/ezviz-clean.sgmodule) |
| 喜马净化 | 喜马拉雅去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/ximalaya-clean.sgmodule) |
| 每日资讯 | iDaily去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/idaily-clean.sgmodule) |
| 小程净化 | 微信小程序去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/wechat-mini-clean.sgmodule) |
| 番茄去广 | 番茄小说去广告 | 启用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/fanqie-clean2.sgmodule) |
| 网盘修复 | 百度网盘精简·修复版 | 启用 | https://raw.githubusercontent.com/yisaings/surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/baidupan-fix.sgmodule) |
| 影站净化 | MissAV网页去广告@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/missav.ads.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/missav-clean.sgmodule) |
| 公交净化 | 车来了去广告@ddgksf2013 | 启用 | https://raw.githubusercontent.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/chelaile-clean.sgmodule) |
| 影库应用 | JavDB应用去广告@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/javdbapp.ads.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/javdb-app-clean.sgmodule) |
| 雪球净化 | 雪球去广告@ddgksf2013 | 启用 | 作者：@ddgksf2013（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/xueqiu-clean.sgmodule) |
| 酷安净化 | 酷安去广告@ddgksf2013 | 启用 | https://github.com/ddgksf2013/Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/kooan-clean.sgmodule) |
| 哔哩净化 | 📺 BiliBili: 🛡️ ADBlock | 启用 | https://biliverse.github.io/guide/ad-block | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/bili-adblock.sgmodule) |
| 东财净化 | 东方财富 | 备用 | https://raw.githubusercontent.com/Script-Hub-Org/Script-Hub | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/dongcai-clean.sgmodule) |
| 五五净化 | 555电影去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/movie555-clean.sgmodule) |
| 优酷去广 | 优酷视频去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youku-clean2.sgmodule) |
| 体育净化 | 腾讯体育去广告 | 备用 | https://raw.githubusercontent.com/Hey-sayiwanna/TencentSports-Surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/tencent-sports.sgmodule) |
| 域名拦截 | HTTPDNS拦截器 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/httpdns-block.sgmodule) |
| 夸克净化 | 夸克去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/quark-clean.sgmodule) |
| 广告拦截 | 广告平台拦截器 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/ad-platform-block.sgmodule) |
| 微读净化 | 微信读书 | 备用 | https://paste.srlihg.cc/~wxread | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/weread-clean2.sgmodule) |
| 微阅净化 | 微信阅读去广告@Maasea | 备用 | https://raw.githubusercontent.com/Maasea/sgmodule | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/weread-maasea.sgmodule) |
| 快对净化 | 快对去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/kuaidui-clean.sgmodule) |
| 拼多净化 | 拼多多去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/pinduoduo-clean.sgmodule) |
| 有道净化 | 有道翻译官去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youdao-clean.sgmodule) |
| 油管净化 | YouTube去广告隐藏Shorts版@Aioneas | 备用 | https://github.com/Aioneas/Surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youtube-clean.sgmodule) |
| 油管音乐 | Youtube (Music) Enhance | 备用 | https://raw.githubusercontent.com/Maasea/sgmodule | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youtube-music-clean.sgmodule) |
| 滴滴净化 | 滴滴去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/didi-clean.sgmodule) |
| 爱奇净化 | 爱奇艺去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/iqiyi-clean.sgmodule) |
| 瑞幸净化 | 瑞幸咖啡去广告 | 备用 | https://t.me/XinG9102 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/luckin-clean.sgmodule) |
| 瓜子净化 | 瓜子影视去广告@ZenmoFeiShi | 备用 | 作者：@ZenmoFeiShi（模块名标注，无主页） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/guazi-clean.sgmodule) |
| 番茄净化 | 番茄小说 | 备用 | https://github.com/fmz200/wool_scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/fanqie-clean.sgmodule) |
| 红书可莉 | 小红书去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/rednote-clean.sgmodule) |
| 网盘可莉 | 百度网盘去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/baidupan-keli.sgmodule) |
| 网盘墨鱼 | 百度网盘去广告@ddgksf2013 | 备用 | https://ddgksf2013.top/scripts/bdpan.ads.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/baidupan-moyu.sgmodule) |
| 网盘强修 | 百度网盘精简·修复版（仓库原稿） | 备用 | https://raw.githubusercontent.com/yisaings/surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/baidupan.sgmodule) |
| 网盘精简 | 百度网盘精简 | 备用 | https://raw.githubusercontent.com/yisaings/surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/baidupan-jingjian.sgmodule) |
| 翻译净化 | 百度翻译去广告 | 备用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/baidu-translate-clean.sgmodule) |
| 视频净化 | 视频广告 | 备用 | https://raw.githubusercontent.com/Yswag/for-own-use | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/video-clean.sgmodule) |
| 车来净化 | 车来了去广告 | 备用 | https://github.com/CaoXiaoMann/XiaoMan | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/chelaile-clean2.sgmodule) |

### Unlocking Modules（解锁，13）

| 模块 | 原名 | 状态 | 来源 | 安装 |
|---|---|---|---|---|
| 部分解锁 | 部分解锁 | 启用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/unlock-part.sgmodule) |
| 订阅解锁 | RevenueCat会员解锁@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/revenuecat.vip.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/revenuecat-unlock.sgmodule) |
| 财新解锁 | 财新文章解锁 | 启用 | https://caixin-surge.pages.dev/surge/caixin-article.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/caixin-unlock.sgmodule) |
| 黄豆解锁 | 黄豆短剧 解锁（v3） | 启用 | https://github.com/7452323/QuantumultX | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/huangdou-unlock.sgmodule) |
| 蛋蛋解锁 | 蛋蛋不语VIP解锁 | 启用 | https://github.com/curtinp118/Surge5 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/dandan-unlock.sgmodule) |
| 傲软解锁 | 傲软抠图会员解锁@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/apowersoft.vip.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/aoruan-unlock.sgmodule) |
| 影站解锁 | JVID大陆版 + XVIDEOS免费版 | 启用 | https://raw.githubusercontent.com/chmg2025/js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/jvid-unlock.sgmodule) |
| 草稿解锁 | drafts会员解锁@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/drafts.vip.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/drafts-unlock.sgmodule) |
| 收入解锁 | Reven | 备用 | 未知（模块头无作者/主页，脚本无远程地址） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/reven-unlock.sgmodule) |
| 果系解锁 | iTunes系列解锁 | 备用 | 未知（模块头无作者/主页，脚本无远程地址） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/itunes-unlock-2.sgmodule) |
| 苹果解锁 | iTunes系列解锁 | 备用 | 未知（模块头无作者/主页，脚本无远程地址） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/itunes-unlock.sgmodule) |
| 运动解锁 | 运动解锁 | 备用 | https://raw.githubusercontent.com/89996462/Quantumult-X | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/sports-unlock.sgmodule) |
| 通用解锁 | 通用解锁 | 备用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/unlock-all.sgmodule) |

### Enhancing Modules（增强，24）

| 模块 | 原名 | 状态 | 来源 | 安装 |
|---|---|---|---|---|
| 解锁检测 | 解锁检测 | 启用 | https://raw.githubusercontent.com/githubdulong/Script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/unlock-check.sgmodule) |
| 京东比价 | 京东比价 | 启用 | https://raw.githubusercontent.com/wf021325/qx | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/jd-price.sgmodule) |
| 脚本转换 | Scriptable 链接转 Scripting | 启用 | https://raw.githubusercontent.com/Zerolost/scripting-script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/scriptable-convert.sgmodule) |
| 墨鱼添加 | 墨鱼手记页一键添加模块 | 启用 | 作者：@ddgksf2013 @小白脸 @xream @keywos @ckyb | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/moyu-add.sgmodule) |
| 网上国网 | 网上国网 | 启用 | 作者：𝐎𝐍𝐙𝟑𝐕 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/sgcc.sgmodule) |
| 天气增强 | Apple天气增强 | 启用 | https://hub.kelee.one | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/weather-enhance.sgmodule) |
| 搜索增强 | Safari超级搜索功能增强@ddgksf2013 | 启用 | https://github.com/search?q=$1 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/safari-search.sgmodule) |
| 智能语音 | Siri 大模型 | 启用 | 作者：baby | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/siri-llm.sgmodule) |
| 飞行中继 | TestFlight Relay | 启用 | https://raw.githubusercontent.com/ScriptingApp/Community-Scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/testflight-relay.sgmodule) |
| 微博助手 | 微博助手功能增强@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/weibo_json.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/weibo-helper.sgmodule) |
| 推特助手 | 推特助手功能增强@ddgksf2013 | 启用 | https://ddgksf2013.top/scripts/twitterweb.ads.js | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/twitter-helper.sgmodule) |
| 腾讯助手 | Hey腾讯视频！ | 启用 | https://raw.githubusercontent.com/Hey-sayiwanna/Surge-Modules | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/tencent-helper.sgmodule) |
| 油管功能 | YouTube Enhance | 启用 | https://raw.githubusercontent.com/gholts/surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youtube-enhance.sgmodule) |
| 油管短片 | YouTube Shorts Cleanup (iOS app) | 启用 | https://raw.githubusercontent.com/cyberenchanter/surge-scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youtube-shorts-clean.sgmodule) |
| 哔哩全球 | 📺 BiliBili: 🌐 Global | 启用 | https://biliverse.github.io/guide/global | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/bili-global.sgmodule) |
| 哔哩增强 | 🪐 Biliverse: ⚙️ Enhanced | 启用 | https://biliverse.github.io/guide/enhanced | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/bili-enhanced.sgmodule) |
| 哔哩重定 | 📺 BiliBili: 🔀 Redirect | 启用 | https://biliverse.github.io/guide/redirect | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/bili-redirect.sgmodule) |
| 京东助手 | 京东助手 | 备用 | https://raw.githubusercontent.com/githubdulong/Script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/jd-helper.sgmodule) |
| 影库网页 | JavDB网页功能增强@ddgksf2013 | 备用 | 作者：ddgksf2013 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/javdb-web.sgmodule) |
| 微博增强 | Hey微博！ | 备用 | 作者：Hey-sayiwanna | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/weibo-hey.sgmodule) |
| 快捷搜索 | 快捷搜索 | 备用 | https://github.com/search?q=$1 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/quick-search.sgmodule) |
| 拼多助手 | Hey拼多多！ | 备用 | 作者：Hey-sayiwanna | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/pinduoduo-helper.sgmodule) |
| 纯净检测 | IP 纯净度检测 | 备用 | https://raw.githubusercontent.com/Likhixang/Egerny | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/ip-purity.sgmodule) |
| 解析转换 | 解析转换 | 备用 | 未知（模块头无作者/主页，脚本无远程地址） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/parse-convert.sgmodule) |

### Utilities Modules（工具，29）

| 模块 | 原名 | 状态 | 来源 | 安装 |
|---|---|---|---|---|
| 脚本合集 | 脚本合集 | 启用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/script-collection.sgmodule) |
| 会话管理 | 会话管理 | 启用 | https://docs.boxjs.app/ | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/boxjs-session.sgmodule) |
| 脚本中心 | Script Hub(β): 重写 & 规则集转换 | 启用 | 作者：@小白脸 @xream @keywos @ckyb | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/script-hub.sgmodule) |
| 银行直连 | Bank & UnionPay DIRECT | 启用 | 未知（模块头无作者/主页，脚本无远程地址） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/bank-direct.sgmodule) |
| 播放分流 | REX 播放器 | 启用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/rex-player.sgmodule) |
| 定位修改 | 定位修改 | 启用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/location-mod.sgmodule) |
| 今日油价 | 今日油价 | 备用 | https://raw.githubusercontent.com/githubdulong/Script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/oil-price.sgmodule) |
| 全局抓包 | 全局抓包 | 备用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/global-capture.sgmodule) |
| 内置模块 | 内置模块 | 备用 | 未知（模块头无作者/主页，脚本无远程地址） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/builtin-module.sgmodule) |
| 去重二剪 | 去重二剪 | 备用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/dedupe-cut.sgmodule) |
| 可莉适配 | 适配可莉插件中心 | 备用 | 作者：原作者@iKeLee | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/keli-adapt.sgmodule) |
| 字幕翻译 | X字幕 (xzimu) 无限翻译次数 | 备用 | 作者：怎么肥事 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/xzimu-translate.sgmodule) |
| 家居兼容 | HomeKit Accessories Quirk | 备用 | Surge 内置 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/homekit-quirk.sgmodule) |
| 应用安装 | 应用安装 | 备用 | https://raw.githubusercontent.com/githubdulong/Script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/app-install.sgmodule) |
| 应用调试 | 应用调试 | 备用 | https://raw.githubusercontent.com/githubdulong/Script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/app-debug.sgmodule) |
| 彩云天气 | 彩云天气 | 备用 | https://raw.githubusercontent.com/wf021325/qx | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/caiyun-weather.sgmodule) |
| 打断请求 | 打断请求 | 备用 | https://raw.githubusercontent.com/xream/scripts | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/break-request.sgmodule) |
| 抖音国际 | 抖音国际 | 备用 | https://raw.githubusercontent.com/Tartarus2014/Script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/douyin-intl.sgmodule) |
| 捷停签到 | 捷停车签到 | 备用 | https://raw.githubusercontent.com/Tag36/Surge | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/jieting-checkin.sgmodule) |
| 本地回环 | Local Device Loopback | 备用 | 作者：bb | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/local-loopback.sgmodule) |
| 油管翻译 | 油管翻译 | 备用 | https://raw.githubusercontent.com/Maasea/sgmodule | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/youtube-translate.sgmodule) |
| 红书时间 | 小红书 Feed 时间 | 备用 | 作者：rednote-feed-time | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/rednote-time.sgmodule) |
| 网络信息 | 网络信息 | 备用 | https://t.me/zhetengsha | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/network-info.sgmodule) |
| 腾讯旧版 | 腾讯视频净化 | 备用 | 作者：TG@ZenMoFiShi | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/tencent-old.sgmodule) |
| 薯条地图 | 薯条地图 | 备用 | https://NSRingo.github.io/guide/GeoServices/maps | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/maps-geo.sgmodule) |
| 规则查找 | Surge FindRule | 备用 | https://raw.githubusercontent.com/Keywos/rule | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/find-rule.sgmodule) |
| 订阅信息 | 订阅信息 | 备用 | https://raw.githubusercontent.com/githubdulong/Script | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/subscription-info.sgmodule) |
| 路由配置 | router.com | 备用 | Surge 内置 | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/router-config.sgmodule) |
| 限行查询 | 限行查询 | 备用 | 本地模块（iCloud/本地文件） | [安装](https://cdn.jsdelivr.net/gh/noba123/surge-modules@main/traffic-query.sgmodule) |

## 已知失效脚本（2026-12-26 检查）

以下 script-path 返回 404，模块文件保留不删，启用前注意：

| 模块 | 脚本 |
|---|---|
| 毒奶特供 | `https://limbopro.com/Adguard/Adblock4limbo.js`（404，规则部分仍在） |
| 规则查找 | `surge_findrule.js`（404，备用未启用） |
| 纯净检测 | `IPPure.js`（404，备用未启用） |
| 运动解锁 | `AppRaven.js`（404，备用未启用） |

另有 kelee.one 两个脚本返回 403（防盗链，Surge 内可能正常）；个别 raw 脚本偶发 503 为上游限流，稍后重试更新即可。

## 🙏 致谢

感谢所有原作者与开源项目（排名不分先后）：ddgksf2013（墨鱼）、yisaings、Biliverse、githubdulong（MuTu）、fmz200、RuCu6、Aioneas、kelee 等。各模块具体来源见表格与模块 desc。

## 说明

- 状态为 2026-12-26 手机实测：总数 68、启用 64；仓库另存备用模块，未装/未启用。
- 本地模块（脚本合集、定位修改、播放分流、部分解锁等）仓库存档，手机保留本地版。
- 安全扫描：仓库无真实密钥/订阅，参数均为占位符。
