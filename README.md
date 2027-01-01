# 境外测速

个人自用安卓 App：测 10 家境外大厂 IP 的延迟与下载速度。

厂商：Cloudflare、Google、AWS CloudFront、Microsoft Azure、Akamai、Fastly、Meta、Telegram、GitHub、Apple。

## 怎么测

1. 选档位：快速档（每家采样 200 IP，预计流量约 25MB）/ 标准档（800，约 70MB）/ 深度档（3000，约 170MB）。下载测满才到上限，实际常更少。
2. 扫描前关掉 FlClash 等代理，否则测的是代理线路（App 会检测并提醒）。
3. 第一轮每家按 IP 段均匀采样，TCP 443 连接测延迟，前 10 复测 3 次算抖动。
4. 第二轮每家测下载：Cloudflare 用官方测速端点 IP 直连；Google/AWS/Azure/Meta/Telegram/GitHub/Apple 下官方域名大文件；Akamai/Fastly 官方只有小文件，重复下载凑满。三种口径不可直接横比，界面如实标注。
5. 总榜点任意一行看该家前 20 IP；可一键复制各家最优 IP、导出 txt；上次结果保存，超 7 天提醒重测。

## 重要说明

只有支持 SNI 路由的 IP（如 Cloudflare 优选）能直接当代理入口。其他大厂 IP 测速只反映到该厂商网络的线路质量和出口参考，不能拿来当优选入口用。

成功率低不等于厂商慢：Azure/Akamai/Apple 等段内很多 IP 不开 443。

## IP 段来源（2026-12-25 核对，代表性子集）

- Cloudflare：cloudflare.com/ips-v4 全量
- Google：gstatic.com/ipranges/goog.json 前端段子集
- AWS CloudFront：ip-ranges.amazonaws.com 中 CLOUDFRONT 子集
- Fastly：api.fastly.com/public-ip-list 全量
- Telegram：core.telegram.org/resources/cidr.txt IPv4 全量
- GitHub：api.github.com/meta web 大段
- Azure/Akamai/Meta/Apple：RIPEstat BGP 公告前缀子集（AS8075/AS20940/AS32934/AS714）

## 版本

- v1.2（code3）：新增导出——最快IP清单（按大厂和实测地区分组，含数量/地区/成绩）与单独FlClash配置（选本地模板配置替换server生成，策略组只保留节点选择+自动选择，节点名只写实测地区+编号）；导出只含Cloudflare/Fastly/CloudFront/Azure/GitHub五家（Azure为RIPEstat AS8075子集并标注），Akamai/Google无干净官方清单降级标注不凑数，Meta/Telegram/Apple未纳入；每家默认最快10个可改（5/10/20/50）；地区逐IP实测（ipwho.is），查不到标地区未测不猜标；模板密钥只存本机

- v1.1（code2）：修复代理开着测出全0ms——延迟<3ms标记疑似本地拦截，占比>50%判定代理拦截（红色横幅、延迟列显示「拦截」、下载标注经代理）；开测前多路代理检测（VPN传输/隧道网卡/系统代理）；下载失败显示中文原因；每家加用途标注
- v1.0（code1）：首版，10家延迟+下载测速三档

## 工程

- 包名 `com.lijun.overseasspeed`，原生 Kotlin 零第三方依赖，minSdk 26 / target 34
- 权限仅联网 + 网络状态
- 自动更新：GitHub 仓库 `lijun318567741/overseas-speed-app`，多镜像（gh-proxy/jsDelivr/raw）取版本号最大，流式下载 + SHA256 校验
- 构建：`android-app/build-apk.sh`（手工流水线）；单测：`android-app/test-jvm.sh`
- 签名：`android-app/debug.keystore` 为本 App 独立签名，**勿删勿换**，否则无法覆盖升级
- 版本号单一来源：`Features.kt` 的 APP_VERSION_CODE/NAME，不要同版本号重发改过的包
