# 风墨·TVFM

独立静态全球广播电视发现平台，通过 GitHub Pages 使用。直接打开 index.html 即可使用基本目录；在线广播搜索和媒体需要网络。

## 真实来源（2026-12-29 快照）
- [iptv-org/database](https://github.com/iptv-org/database) CC0：30,350 条非成人、未标为停播的频道记录；23,697 条附官网，231 个国家/地区。另筛选了公开社区 IPTV 索引中与官方域名匹配的 HTTPS HLS 候选，不含匿名转播、鉴权参数、私有地址或请求头伪造。
- [Radio Browser](https://www.radio-browser.info/) 公共领域目录，按需检索、分页、多镜像和本地扩展电台元数据备份（中国区 2,598 条社区近期检查记录）。最近检查通过不等于本站实际播放。
- [广电总局](https://www.nrta.gov.cn/col/col69/index.html) 截至 2026-11-30：386 家地级以上机构、2,097 家县级机构；机构名录不是线上直播源。
- [央视网](https://tv.cctv.com/live/) / [央视频](https://www.yangshipin.cn/) / [云听](https://www.radio.cn/) 官方入口。
- [Natural Earth](https://www.naturalearthdata.com/) public-domain data via [geo-countries](https://github.com/datasets/geo-countries), simplified map as directory navigation.
- [HLS.js 1.6.13](https://github.com/video-dev/hls.js) Apache License 2.0 (see HLS-LICENSE.txt).

电视官网索引和可嵌入官方播放器分开标注；未提供公开直播的频道不能在站内播放。电台的社区来源不保证授权、准确性或可用性，只使用有权访问的来源。无媒体转播代理、录制、绕过版权/地区限制或认证。无 API 密钥、后台或账户。自定义源仅支持公开 HTTPS，勿输入包含凭据的链接。浏览器数据默认只保留在会话中，可选本机留存。

## 功能
AIR 液态毛玻璃界面、顶部浮动导航、双栏探索工作台、全球索引地图、国家地区/类别/省份/频道搜索、官方注册机构台账、官方播放器嵌入、HTML5/HLS 自适应播放、音量、静音、全屏、画中画、一次重连、睡眠定时、收藏历史、随机探索、M3U/JSON 自定义源导入导出、移动适配。节目单由原平台提供。

## 官方嵌入入口
- [EU Audiovisual Service](https://audiovisual.ec.europa.eu/en/about-player) （抽测嵌入受限，保留官网入口）与 [Sioux Falls CityLink](https://www.siouxfalls.gov/government/citylink) 提供公开直播入口，CityLink 官方嵌入已实际显示直播画面。第三方源是否播放取决于其播出时段与网络。
- 已将抽测中失效或被拒绝的 France 24、CNA、Sky News 嵌入改为稳定官方链接。

## AIR Motion
动态极光、玻璃高光、地球装饰光轨、鼠标反射与轻微视差、频道和页面过渡、真实播放状态灯。动效可在偏好中关闭，遵循系统减少动态效果设置；装饰光轨不表示真实电台位置或播放状态。

## 站内播放优先
默认频道目录只显示站内播放入口，包括公开 HLS、市政官方嵌入和央视官方网页等；完整目录与监管名录保留无公开来源的台站。公开同域 HLS 来源不是全台实播保证，中国区清单通过检查 12 条；不转播、不代理、不绕过地区、登录、CORS 或 DRM 限制。

抽测记录（2026-12-29）：CGTN、东莞广播电视台、北京新闻广播在网页内实际播放成功。央视新闻官方网页可以在站内加载，但当次原站提示版权限制。中国之声公开目录两个源未成功，另一官方 HLS 缺少当前网页 CORS 许可；受限源保留在完整目录。新增官方网页大屏、明确的抽测结果筛选，不以网页加载冒充视频实际播放。

### 备用分发通道
[WCETV 公开直播页面](https://wcetv.com/videos/view/liv/0) 与 [R&C / CCTV 合作资料](https://rc-media.com/rc-media-group-inc-cctv-contract-signing-2014/)：核实 8 条公开 HTML5 source 标签对应 HLS 清单可访问与 CORS，接入美洲版 CCTV-4、CGTN 多语种备选、广东国际、台视新闻及 WCETV 自有华语频道。不同地区版本不冒充同一台本地信号；原平台限制不规避。另加入浙江广电官方直播页面（站内打开不等于实际实播）。

### 中国大陆通道
中国专区默认筛选国内通道候选，国际分发另列；央视网国内直播大全（桌面/移动）、云听、浙江及上海官方入口由访问者浏览器直接连接。广东、山东、江苏、福建、河南存在第三方嵌入限制的官方入口仅列目录。国内网络未逐台实测，云端抽测结果不代表用户网络。

### 最新版本：纯直播流接口
本版移除所有 iframe 和网页播放器路径，CSP 禁止嵌入。统一由本站 HTML5/HLS 播放器直连公开 HTTPS 媒体流。历史版本的官网嵌入说明已不适用。缺少流接口的频道只能在完整目录查看，不计入直播流候选。大陆地区未统一实测。
