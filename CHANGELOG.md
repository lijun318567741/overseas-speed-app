# 更新日志

## v1.2（versionCode 3，2027-01-01）
- 新增导出清单：按大厂和实测地区分组的最快IP清单（含每家数量、地区、延迟/抖动/下载成绩），导出到 Download
- 新增导出配置：手机本地选现有 FlClash 配置作模板（只在本机读取、密钥只存本机），替换 server 生成单独配置文件，不覆盖现有整合版/地区版；策略组只保留节点选择+自动选择，节点名只写实测地区+编号
- 导出范围只含 Cloudflare、Fastly、AWS CloudFront、Microsoft Azure、GitHub 五家；Azure 为 RIPEstat AS8075 子集并如实标注（非 Azure Front Door 官方清单）
- Akamai、Google 无干净官方清单，清单中明确标注降级、不进配置、不凑数；Meta/Telegram/Apple 未纳入导出
- 每家默认导出最快 10 个，界面可切换 5/10/20/50
- 地区逐 IP 实测（ipwho.is），查不到标「地区未测」/节点名「未测地区+编号」，不猜标

## v1.1（versionCode 2，2026-12-25）
- 代理拦截判定（0ms 占比过半判拦截）、开测前代理检测、下载失败中文原因、每家用途标注

## v1.0（versionCode 1，2026-12-25）
- 首版：10 家延迟+下载测速三档、总榜/详情/复制/导出 txt/历史/自检/自动更新
