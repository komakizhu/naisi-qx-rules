# 奶思 Quantumult X 转换验证报告

本报告验证规则拆分、语法、出处、静态覆盖和下载结果，未运行真实 QX / iOS App。静态通过不代表 100% 实机兼容，也不代表所有广告都会消失。

## 来源与复现

- 原版仓库：[fmz200/wool_scripts](https://github.com/fmz200/wool_scripts)。
- 固定输入 commit：`cecfa51b91338d127bd7d768be30ccaed5864a8d`；日期 `2026-12-18T10:04:14Z`。
- 规则地址：[QuantumultX/rewrite/rewrite.snippet](https://raw.githubusercontent.com/fmz200/wool_scripts/cecfa51b91338d127bd7d768be30ccaed5864a8d/QuantumultX/rewrite/rewrite.snippet)。
- 输入 SHA-256：`a04a608f49062863ced05e06c592d3283fcd216c8da85693f011448a16ac184f`。完整原始字节保存在 [upstream/naisi-original.snippet](upstream/naisi-original.snippet)。
- 转换器固定从上述官方路径拉取；不读取 clean、compatible、v2 或其他历史修正版。
- 每个物理行见 [source-ledger.json](source-ledger.json)；每条规则的原文、App、状态、修复、出处见 [rule-inventory.json](rule-inventory.json)。

## 数量与去向

| 项目 | 数量 |
|---|---:|
| 原版物理行 | 7648 |
| 原版有效规则行（不含注释、空行、hostname） | 4446 |
| 原版重写候选 | 1658 |
| 原版分流候选（包括隔离的 User-Agent） | 2788 |
| 输出唯一重写 | 1633 |
| 输出唯一域名/IP分流 | 2694 |
| 标准化后去重来源行 | 96 |
| 合并到其他规则的来源行 | 1 |
| 有修复说明的来源行 | 84 |
| 隔离来源行 | 22 |
| 可追溯保留来源行（输出+去重+合并） | 4424 |
| 上游 hostname 唯一项（含排除项） | 972 |
| 输出有效 hostname 项 | 994 |
| 补充的 hostname 项 | 80 |
| 保留出处但未激活的上游 hostname 项 | 58 |

静态可追溯保留比例：4424/4446（99.51%）。这是源规则的可追溯比例，不是实测功能成功率。隔离的冲突行在原匹配位置仍可能有保留的首条规则。
源规则总数 = 输出重写 + 输出分流 + 去重 + 合并 + 隔离；没有未交代去向的删除。

### 重写动作的保留对比

类型按解析后动作统计，大小写修复归入同一类。

| 动作 | 原版来源行 | 输出唯一规则 | 可追溯保留来源行 |
|---|---:|---:|---:|
| 302 | 3 | 3 | 3 |
| echo-response | 3 | 3 | 3 |
| jsonjq-response-body | 33 | 32 | 33 |
| reject | 533 | 525 | 528 |
| reject-200 | 243 | 234 | 234 |
| reject-dict | 465 | 463 | 464 |
| reject-img | 113 | 111 | 111 |
| response-body | 28 | 28 | 28 |
| script-analyze-echo-response | 1 | 1 | 1 |
| script-request-body | 2 | 2 | 2 |
| script-request-header | 2 | 2 | 2 |
| script-response-body | 231 | 228 | 228 |
| script-response-header | 1 | 1 | 1 |

## 校验结果与范围

- 生成检查：通过。
- 测试：passed；48 个测试。
- ICU 库：`libicui18n.so.78`。逐条编译 URL、头部和替换匹配式；QX 内部引擎与导入器未公开，ICU 不是实机验收。
- JSONJQ：用系统 jq 编译不可执行分支；保留全部能编译的源 JSONJQ 功能，同条件表达式顺序组合。QX 内置 jq 的边界差异仍需实测。
- JavaScript：下载完整文件、拒绝空响应/HTML/HTTP 错误，用 Node 解析语法；不执行第三方脚本，不证明 QX API、二进制响应、超时或 App 数据结构兼容。
- 输出重新独立解析；重写中没有裸域名/IP分流，分流中没有 URL Rewrite；每个输出 hostname 关联具体有效 HTTPS 重写。
- 规则语法证据、版本差异和无法确认项见 [docs/compatibility.md](docs/compatibility.md)。

## 全部修复

修复数量按来源行计，不按替换次数计；大小写、类型别名、CIDR、链接和正文参数的改动均保留出处。

| 原行 | App / 分类 | 修复说明 | 原文 | 转换结果 |
|---:|---|---|---|---|
| 85 | 2345天气王 | 将 http?: 修成 https?:；原式只匹配 htt/http，遗漏 HTTPS | `^http?:\/\/tianqi\.2345\.com\/api\/content\/getContentFeeds\.php url reject-dict` | `^https?:\/\/tianqi\.2345\.com\/api\/content\/getContentFeeds\.php url reject-dict` |
| 386 | 阿里云 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject；CIDR 网络地址标准化：203.107.1.1/24 → 203.107.1.0/24（同一子网） | `IP-CIDR, 203.107.1.1/24, reject` | `ip-cidr, 203.107.1.0/24, reject` |
| 457 | 爱奇艺 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 203.107.63.154/32, reject` | `ip-cidr, 203.107.63.154/32, reject` |
| 458 | 爱奇艺 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 101.227.97.240/32, reject` | `ip-cidr, 101.227.97.240/32, reject` |
| 459 | 爱奇艺 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 101.227.200.11/32, reject` | `ip-cidr, 101.227.200.11/32, reject` |
| 460 | 爱奇艺 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 101.227.200.28/32, reject` | `ip-cidr, 101.227.200.28/32, reject` |
| 461 | 爱奇艺 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 124.192.153.42/32, reject` | `ip-cidr, 124.192.153.42/32, reject` |
| 858 | 百度贴吧 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 180.76.76.200/32, reject` | `ip-cidr, 180.76.76.200/32, reject` |
| 1382 | 滴滴青桔 | CIDR 网络地址标准化：203.107.1.1/24 → 203.107.1.0/24（同一子网） | `ip-cidr, 203.107.1.1/24, reject` | `ip-cidr, 203.107.1.0/24, reject` |
| 1538 | 斗鱼直播 | 斗鱼 getStartSend 后的查询问号转义为字面字符；原式把前一个字母设为可选 | `^https?:\/\/capi\.douyucdn\.cn\/api\/v1\/getStartSend?client_sys=ios url reject-img` | `^https?:\/\/capi\.douyucdn\.cn\/api\/v1\/getStartSend\?client_sys=ios url reject-img` |
| 1569 | Dr.Peng | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 211.161.101.110/32, reject` | `ip-cidr, 211.161.101.110/32, reject` |
| 1642 | 番茄小说 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 49.71.37.101/32, reject` | `ip-cidr, 49.71.37.101/32, reject` |
| 1643 | 番茄小说 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 117.71.105.23/32, reject` | `ip-cidr, 117.71.105.23/32, reject` |
| 1644 | 番茄小说 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 218.94.207.205/32, reject` | `ip-cidr, 218.94.207.205/32, reject` |
| 1645 | 番茄小说 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 117.92.229.188/32, reject` | `ip-cidr, 117.92.229.188/32, reject` |
| 1646 | 番茄小说 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 101.36.166.16/32, reject` | `ip-cidr, 101.36.166.16/32, reject` |
| 1647 | 番茄小说 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 180.96.2.114/32, reject` | `ip-cidr, 180.96.2.114/32, reject` |
| 2191 | 广告联盟 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD, mathtag, reject` | `host-keyword, mathtag, reject` |
| 2591 | 航旅纵横 | 将 http?: 修成 https?:；原式只匹配 htt/http，遗漏 HTTPS | `^http?:\/\/(discardrp\|startup)\.umetrip\.com\/gateway\/api\/umetrip\/native url reject` | `^https?:\/\/(discardrp\|startup)\.umetrip\.com\/gateway\/api\/umetrip\/native url reject` |
| 2592 | 航旅纵横 | 将 http?: 修成 https?:；原式只匹配 htt/http，遗漏 HTTPS；航旅纵横主机二选一补成同一组，使协议、路径和结尾同时约束两个分支，避免 IP 分支匹配全部路径 | `^http?:\/\/(114\.115\.217\.129)\|(home\.umetrip\.com)\/gateway\/api\/umetrip\/native$ url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/umetrip/umetrip_ads.js` | `^https?:\/\/(114\.115\.217\.129\|home\.umetrip\.com)\/gateway\/api\/umetrip\/native$ url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/umetrip/umetrip_ads.js` |
| 2808 | Huawei AspiegelBot | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 114.119.160.0/21, reject` | `ip-cidr, 114.119.160.0/21, reject` |
| 2900 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,clk.gentags.net, reject` | `host-keyword, clk.gentags.net, reject` |
| 2901 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,dm.pstatp.com, reject` | `host-keyword, dm.pstatp.com, reject` |
| 2902 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,dm.bytedance.com, reject` | `host-keyword, dm.bytedance.com, reject` |
| 2903 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,uop.umeng.com, reject` | `host-keyword, uop.umeng.com, reject` |
| 2904 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,m.suning.com, reject` | `host-keyword, m.suning.com, reject` |
| 2905 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,adshare.toutiao.com, reject` | `host-keyword, adshare.toutiao.com, reject` |
| 2906 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,tunion-api.m.taobao.com, reject` | `host-keyword, tunion-api.m.taobao.com, reject` |
| 2907 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,s1.pstatp.com, reject` | `host-keyword, s1.pstatp.com, reject` |
| 2908 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,s2.pstatp.com, reject` | `host-keyword, s2.pstatp.com, reject` |
| 2909 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,s3.pstatp.com, reject` | `host-keyword, s3.pstatp.com, reject` |
| 2910 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,a3.pstatp.com, reject` | `host-keyword, a3.pstatp.com, reject` |
| 2911 | 今日头条 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,a3.bytecdn.cn, reject` | `host-keyword, a3.bytecdn.cn, reject` |
| 3014 | 京东 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 101.124.19.122/32, reject` | `ip-cidr, 101.124.19.122/32, reject` |
| 3015 | 京东 | 规则类型/动作标准化：IP6-CIDR → ip6-cidr，策略 reject | `IP6-CIDR, 2402:db40:5100:1011::5/128, reject` | `ip6-cidr, 2402:db40:5100:1011::5/128, reject` |
| 3090 | 肯德基 | 肯德基域名误写的 \c 控制字符改为字面域名点，与源注释 res.kfc.com.cn 一致 | `^https?:\/\/res\.kfc\.com.\cn\/advertisement\/ url reject` | `^https?:\/\/res\.kfc\.com\.cn\/advertisement\/ url reject` |
| 3236 | 快手 | 与 L3237 的同条件 JSONJQ 按源顺序合并，避免仅首条生效 | `^https:\/\/(apissl\|az2-api(-js\|-idc)?)\.(gifshow\|ksapisrv)\.com\/rest\/system\/startup\? url jsonjq-response-body 'del(.reskinConfig.sidebarExSquareStyle.moreList, .reskinConfig.sidebarExSquareStyle.topList)'` | `^https:\/\/(apissl\|az2-api(-js\|-idc)?)\.(gifshow\|ksapisrv)\.com\/rest\/system\/startup\? url jsonjq-response-body '(del(.reskinConfig.sidebarExSquareStyle.moreList, .reskinConfig.sidebarExSquareStyle.topList)) \| (.sidebarExSquareStyle.commonlyUsedList \|= map(select(.title == "设置" or .title == "历史记录" or .title == "草稿箱" or .title == "我的钱包" or .title == "小程序" or .title == "未成年人模式" or .title == "官方客服" or .title == "内容偏好" or .title == "离线模式" or .title == "稍后再看" or .title == "举报中心" or .title == "挂件")))'` |
| 3695 | 美丽修行 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https:\/\/api\.bevol\.com\/(?:appmain\/app\/home\/page\|usercenter\/account\/info\|personal\/page\|appmain\/app\/home\/launch\|trialbox\/shop\/app\/homePage)$ url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/mlxx/mlxx.js` | `^https:\/\/api\.bevol\.com\/(?:appmain\/app\/home\/page\|usercenter\/account\/info\|personal\/page\|appmain\/app\/home\/launch\|trialbox\/shop\/app\/homePage)$ url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/mlxx/mlxx.js` |
| 3848 | 墨迹天气 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,me.api.moji.com, reject` | `host-keyword, me.api.moji.com, reject` |
| 3849 | 墨迹天气 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,android.bugly.qq.com, reject` | `host-keyword, android.bugly.qq.com, reject` |
| 3850 | 墨迹天气 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,av1.xdrig.com, reject` | `host-keyword, av1.xdrig.com, reject` |
| 3851 | 墨迹天气 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD,adash.man.aliyuncs.com, reject` | `host-keyword, adash.man.aliyuncs.com, reject` |
| 4112 | 朴朴超市 | 重写操作符/动作改为官方示例的小写 | `^http:\/\/139\.196\.12\.179:8053\/httpdns\/ url REJECT` | `^http:\/\/139\.196\.12\.179:8053\/httpdns\/ url reject` |
| 4113 | 朴朴超市 | 重写操作符/动作改为官方示例的小写 | `^http:\/\/106\.55\.220\.18:8053\/httpdns\/ url REJECT` | `^http:\/\/106\.55\.220\.18:8053\/httpdns\/ url reject` |
| 4114 | 朴朴超市 | 重写操作符/动作改为官方示例的小写 | `^http:\/\/54\.222\.159\.138:8053\/httpdns\/ url REJECT` | `^http:\/\/54\.222\.159\.138:8053\/httpdns\/ url reject` |
| 4115 | 朴朴超市 | 重写操作符/动作改为官方示例的小写 | `^http:\/\/101\.42\.130\.147\/httpdns\/resolve\/ url REJECT` | `^http:\/\/101\.42\.130\.147\/httpdns\/resolve\/ url reject` |
| 4117 | 朴朴超市 | 重写操作符/动作改为官方示例的小写 | `^https:\/\/j1\.pupuapi\.com\/client\/member_card\/index\/my url REJECT` | `^https:\/\/j1\.pupuapi\.com\/client\/member_card\/index\/my url reject` |
| 4129 | 朴朴超市 | 为 JSONJQ 表达式补齐官方示例使用的外层单引号 | `^https:\/\/j1\.pupuapi\.com\/client\/notification\/message_center\/unread_number url jsonjq-response-body .data = []` | `^https:\/\/j1\.pupuapi\.com\/client\/notification\/message_center\/unread_number url jsonjq-response-body '.data = []'` |
| 4417 | QQ音乐 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 120.222.240.171/32, reject` | `ip-cidr, 120.222.240.171/32, reject` |
| 4892 | Soul | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 47.56.131.76/32, reject` | `ip-cidr, 47.56.131.76/32, reject` |
| 4893 | Soul | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 47.97.215.55/32, reject` | `ip-cidr, 47.97.215.55/32, reject` |
| 4894 | Soul | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 47.99.42.29/32, reject` | `ip-cidr, 47.99.42.29/32, reject` |
| 4895 | Soul | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 120.27.235.201/32, reject` | `ip-cidr, 120.27.235.201/32, reject` |
| 4896 | Soul | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 121.196.197.147/32, reject` | `ip-cidr, 121.196.197.147/32, reject` |
| 5809 | 微博去广告&净化 | echo-response 远程 JSON 改为官方明确支持的本地 Data 文件；原 URL 保存在依赖报告 | `^https?:\/\/api\.weibo\.cn\/\d\/(cardlist\?v_f=\d\|ad\/weibointl\?) WeiboOverseas url-and-header echo-response text/html echo-response https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/template/reject-dict.json` | `^https?:\/\/api\.weibo\.cn\/\d\/(cardlist\?v_f=\d\|ad\/weibointl\?) WeiboOverseas url-and-header echo-response text/html echo-response Naisi-263c15e1d6c6.json` |
| 5810 | 微博去广告&净化 | echo-response 远程 JSON 改为官方明确支持的本地 Data 文件；原 URL 保存在依赖报告 | `^https?:\/\/weibointl\.api\.weibo\.cn\/portal\.php\?a=hot_search_users WeiboOverseas url-and-header echo-response text/html echo-response https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/template/reject-dict.json` | `^https?:\/\/weibointl\.api\.weibo\.cn\/portal\.php\?a=hot_search_users WeiboOverseas url-and-header echo-response text/html echo-response Naisi-263c15e1d6c6.json` |
| 5811 | 微博去广告&净化 | echo-response 远程 JSON 改为官方明确支持的本地 Data 文件；原 URL 保存在依赖报告 | `^https?:\/\/weibointl\.api\.weibo\.cn\/portal\.php\?a=get_coopen_ads WeiboOverseas url-and-header echo-response text/html echo-response https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/template/reject-dict.json` | `^https?:\/\/weibointl\.api\.weibo\.cn\/portal\.php\?a=get_coopen_ads WeiboOverseas url-and-header echo-response text/html echo-response Naisi-263c15e1d6c6.json` |
| 5887 | 微博去广告&净化 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/new\.vip\.weibo\.c(n\|om)/aj/appicon/list Weibo url-and-header script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/weibo/weibo_vip.js` | `^https?:\/\/new\.vip\.weibo\.c(n\|om)/aj/appicon/list Weibo url-and-header script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/weibo/weibo_vip.js` |
| 6079 | 下厨房 | 将 http?: 修成 https?:；原式只匹配 htt/http，遗漏 HTTPS | `^http?:\/\/.*\.pglstatp-toutiao\.com url reject-200` | `^https?:\/\/.*\.pglstatp-toutiao\.com url reject-200` |
| 6200 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/search\/(banner_list\|hot_list) url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/search\/(banner_list\|hot_list) url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6201 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/search\/(hint\|trending)\? url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/search\/(hint\|trending)\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6202 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/(so\|edith)\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/search\/notes\? url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/(so\|edith)\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/search\/notes\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6204 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/system_service\/config\? url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/system_service\/config\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6205 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/system_service\/splash_config url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/system_service\/splash_config url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6207 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/note\/widgets url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/edith\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/note\/widgets url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6211 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/note\/(imagefeed\|live_photo\/save) url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/note\/(imagefeed\|live_photo\/save) url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6212 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/(followfeed\|homefeed)\? url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/v\d+\/(followfeed\|homefeed)\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6213 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/(v2\/note\/feed\|v3\/note\/videofeed)\? url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/(v2\/note\/feed\|v3\/note\/videofeed)\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6214 | 小红书 | GitHub /raw/ 链接改用 raw.githubusercontent.com；仓库/引用/路径不变 | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/(v4\/note\/videofeed\|v10\/note\/video\/save)\? url script-response-body https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js` | `^https?:\/\/(edith\|rec\|www)\.(xiaohongshu\|rnote)\.com\/api\/sns\/(v4\/note\/videofeed\|v10\/note\/video\/save)\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaohongshu/xiaohongshu.js` |
| 6247 | 小米 | 规则类型/动作标准化：host-KEYWORD → host-keyword，策略 reject | `host-KEYWORD, XiaoQiang, reject` | `host-keyword, xiaoqiang, reject` |
| 6420 | 晓晓优选 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 114.132.165.205/32, reject` | `ip-cidr, 114.132.165.205/32, reject` |
| 6918 | 优酷 | 规则类型/动作标准化：DOMAIN → host，策略 reject | `DOMAIN, httpdns.alicdn.com, reject` | `host, httpdns.alicdn.com, reject` |
| 6919 | 优酷 | 规则类型/动作标准化：DOMAIN → host，策略 reject | `DOMAIN, adsmind.ugdtimg.com, reject` | `host, adsmind.ugdtimg.com, reject` |
| 6920 | 优酷 | 规则类型/动作标准化：DOMAIN → host，策略 reject | `DOMAIN, amdc.m.youku.com, reject` | `host, amdc.m.youku.com, reject` |
| 6921 | 优酷 | 规则类型/动作标准化：DOMAIN → host，策略 reject | `DOMAIN, apiv4-iyes.youku.com, reject` | `host, apiv4-iyes.youku.com, reject` |
| 6924 | 优酷 | 规则类型/动作标准化：DOMAIN → host，策略 reject | `DOMAIN, yk-ssp.ad.youku.com, reject` | `host, yk-ssp.ad.youku.com, reject` |
| 6925 | 优酷 | 规则类型/动作标准化：DOMAIN → host，策略 reject | `DOMAIN, ykad-data.youku.com, reject` | `host, ykad-data.youku.com, reject` |
| 6926 | 优酷 | 规则类型/动作标准化：DOMAIN → host，策略 reject | `DOMAIN, ad.mobile.youku.com, reject` | `host, ad.mobile.youku.com, reject` |
| 7026 | 邮储银行 | 将其他软件的 ‘- reject-*’ 写法转换为 QX ‘url reject-*’ | `^https?:\/\/static.psbc.com:8090\/mbank_f\/images\/[0-9]+\.png - reject-200` | `^https?:\/\/static.psbc.com:8090\/mbank_f\/images\/[0-9]+\.png url reject-200` |
| 7297 | 知乎 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 118.89.204.198/32, reject` | `ip-cidr, 118.89.204.198/32, reject` |
| 7298 | 知乎 | 规则类型/动作标准化：IP6-CIDR → ip6-cidr，策略 reject | `IP6-CIDR,2402:4e00:1200:ed00:0:9089:6dac:96b6/128, reject` | `ip6-cidr, 2402:4e00:1200:ed00:0:9089:6dac:96b6/128, reject` |
| 7389 | 中国电信 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 122.229.8.47/32, reject` | `ip-cidr, 122.229.8.47/32, reject` |
| 7390 | 中国电信 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 122.229.29.89/32, reject` | `ip-cidr, 122.229.29.89/32, reject` |
| 7466 | 中国移动 | 规则类型/动作标准化：IP-CIDR → ip-cidr，策略 reject | `IP-CIDR, 120.240.95.37/32, reject` | `ip-cidr, 120.240.95.37/32, reject` |

## 全部隔离（原文、原因、证据与替代）

### L803 · 百度

```text
^https?:\/\/baichuan\.baidu\.com\/rs\/adpmobile\/launch url reject-img
```

原因：与 L802 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L802；本次不改变优先级

### L806 · 百度

```text
^https?:\/\/afd\.baidu\.com\/afd\/entry url reject-img
```

原因：与 L805 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L805；本次不改变优先级

### L847 · 百度输入法

```text
^https?:\/\/mime\.baidu\.com\/v5\/start_screen_ads/list url reject-dict
```

原因：与 L842 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L842；本次不改变优先级

### L3110 · 酷安

```text
^https?:\/\/api\.coolapk\.com\/v6\/feed\/(detail|replyList)\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/coolapk.js
```

原因：按用户要求暂时停用酷安重写，排查网络环境检测；不再对 api.coolapk.com 做 MITM

证据：用户提供的酷安提示将去广告、DNS、Hosts、代理列为可能原因，并反馈关闭 Quantumult X 后恢复；上游酷安分类对 api.coolapk.com 的首页、动态和帖子响应执行脚本修改。该证据说明存在关联风险，不能证明它是唯一原因。

替代：确认酷安恢复后，若要重新启用去广告，先逐条验证规则；本次不恢复 api.coolapk.com 的 MITM。

### L3111 · 酷安

```text
^https?:\/\/api\.coolapk\.com\/v6\/main\/(dataList|indexV8|init) url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/coolapk.js
```

原因：按用户要求暂时停用酷安重写，排查网络环境检测；不再对 api.coolapk.com 做 MITM

证据：用户提供的酷安提示将去广告、DNS、Hosts、代理列为可能原因，并反馈关闭 Quantumult X 后恢复；上游酷安分类对 api.coolapk.com 的首页、动态和帖子响应执行脚本修改。该证据说明存在关联风险，不能证明它是唯一原因。

替代：确认酷安恢复后，若要重新启用去广告，先逐条验证规则；本次不恢复 api.coolapk.com 的 MITM。

### L3112 · 酷安

```text
^https?:\/\/api\.coolapk\.com\/v6\/page\/dataList\? url script-response-body https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/coolapk.js
```

原因：按用户要求暂时停用酷安重写，排查网络环境检测；不再对 api.coolapk.com 做 MITM

证据：用户提供的酷安提示将去广告、DNS、Hosts、代理列为可能原因，并反馈关闭 Quantumult X 后恢复；上游酷安分类对 api.coolapk.com 的首页、动态和帖子响应执行脚本修改。该证据说明存在关联风险，不能证明它是唯一原因。

替代：确认酷安恢复后，若要重新启用去广告，先逐条验证规则；本次不恢复 api.coolapk.com 的 MITM。

### L3313 · 来疯

```text
^https?:\/\/api\.jxedt\.com\/ad\/ url reject-200
```

原因：与 L2858 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L2858；本次不改变优先级

### L5131 · 腾讯游戏

```text
^https?:\/\/qt\.qq\.com\/lua\/mengyou\/get_splash_screen_info url reject
```

原因：与 L5052 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L5052；本次不改变优先级

### L5699 · 网易新闻

```text
^https?:\/\/c\.m\.163\.com\/nc\/gl\/ url reject-200
```

原因：与 L5677 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L5677；本次不改变优先级

### L5703 · 网易严选

```text
^https?:\/\/support\.you\.163\.com\/xhr\/boot\/getBootMedia\.json url reject-200
```

原因：与 L3037 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L3037；本次不改变优先级

### L5710 · 网易邮箱

```text
^https?:\/\/appconf\.mail\.163\.com\/mmad\/ url reject-200
```

原因：与 L3036 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L3036；本次不改变优先级

### L5742 · 网易有钱

```text
^https?:\/\/client\.mail\.163\.com\/apptrack\/confinfo\/searchMultiAds url reject-200
```

原因：与 L5676 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L5676；本次不改变优先级

### L6004 · WPS

```text
^https?:\/\/mobile-pic\.cache\.iciba\.com\/feeds_ad\/ url reject-200
```

原因：可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告；与 L2948 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L2948；本次不改变优先级

### L6222 · 小桔科技

```text
^https?:\/\/ct\.xiaojukeji\.com\/agent\/v3\/feeds url reject
```

原因：可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告；与 L1358 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L1358；本次不改变优先级

### L6224 · 小桔科技

```text
^https?:\/\/res\.xiaojukeji\.com\/resapi\/activity\/mget url reject
```

原因：与 L1361 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L1361；本次不改变优先级

### L6796 · 一淘

```text
^https?:\/\/acs\.m\.taobao\.com\/gw\/mtop\.etao\.noah\.query\/.+tao_splash url reject
```

原因：与 L5007 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L5007；本次不改变优先级

### L6797 · 一淘

```text
^https?:\/\/acs\.m\.taobao\.com\/gw\/mtop\.alimama\.etao\.config\.query\/.+?etao_advertise url reject
```

原因：与 L5005 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L5005；本次不改变优先级

### L7241 · 掌上英雄联盟

```text
^https?:\/\/us\.l\.qq\.com\/exapp url reject-200
```

原因：与 L4419 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L4419；本次不改变优先级

### L7291 · 知乎

```text
USER-AGENT,AVOS*, reject
```

原因：不是本交付范围的域名/IP 分流类型：USER-AGENT

证据：固定的 QX 官方示例、源规则及静态编译检查；详见 docs/compatibility.md

替代：USER-AGENT 是 QX 官方支持的分流类型，但本任务要求分流只含域名/IP；可自行将 user-agent, AVOS*, reject 加入现有 [filter_local]，本工具不改主配置

### L7584 · 追书神器

```text
^https?:\/\/adx-cn\.anythinktech\.com\/bid url reject-200
```

原因：与 L1392 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L1392；本次不改变优先级

### L7590 · 字节跳动

```text
host-suffix, -normal-lq.zijieapi.com, reject
```

原因：目标不符合本工具的标准主机名/通配符检查：-normal-lq.zijieapi.com；不据此断言所有 QX 版本都会拒绝

证据：固定的 QX 官方示例、源规则及静态编译检查；详见 docs/compatibility.md

替代：可能意在匹配含 -normal-lq.zijieapi.com 的域名后缀字符串；改成 host-keyword 会改变匹配边界，需上游说明或 QX 实测后决定

### L7612 · 字节跳动

```text
^https?:\/\/dsp\.toutiao\.com\/api\/xunfei\/ads\/ url reject-200
```

原因：与 L4650 相同匹配条件但动作/参数冲突；保留上游靠前的行为

证据：原版相同匹配式；QX 官方仓库 issue #43 记录首条响应重写行为（用户报告，非完整引擎规范）

替代：逐 App 实测不同返回类型后决定是否替换 L4650；本次不改变优先级

## 全部去重与合并

同一规则即使跨 App 重复，也通过这里和规则清单保留两个 App 的原始归属。

| 原行 | App / 分类 | 去向 | 代表原行 | 原文 |
|---:|---|---|---|---|
| 437 | 爱奇艺 | duplicate | [425] | `host-suffix, cupid.iqiyi.com, reject` |
| 787 | 百度 | duplicate | [781] | `host-suffix, mobads.baidu.com, reject` |
| 796 | 百度 | duplicate | [776] | `host-suffix, baidustatic.com, reject` |
| 797 | 百度 | duplicate | [638] | `host-suffix, duapps.com, reject` |
| 819 | 百度地图 | duplicate | [641] | `host, afd.baidu.com, reject` |
| 879 | 百度网盘 | duplicate | [812] | `^https?:\/\/update\.pan\.baidu\.com\/statistics url reject` |
| 1382 | 滴滴青桔 | duplicate | [386] | `ip-cidr, 203.107.1.1/24, reject` |
| 1624 | 番茄小说 | duplicate | [422] | `host, dig.bdurl.net, reject` |
| 2485 | Google | duplicate | [618] | `host, safebrowsing.googleapis.com, reject` |
| 3122 | 酷狗音乐 | duplicate | [3117] | `host, adsfile.bssdlbig.kugou.com, reject` |
| 3237 | 快手 | merged | [3236] | `^https:\/\/(apissl\|az2-api(-js\|-idc)?)\.(gifshow\|ksapisrv)\.com\/rest\/system\/startup\? url jsonjq-response-body '.sidebarExSquareStyle.commonlyUsedList \|= map(select(.title == "设置" or .title == "历史记录" or .title == "草稿箱" or .title == "我的钱包" or .title == "小程序" or .title == "未成年人模式" or .title == "官方客服" or .title == "内容偏好" or .title == "离线模式" or .title == "稍后再看" or .title == "举报中心" or .title == "挂件"))'` |
| 3580 | 买单吧 | duplicate | [3579] | `host-suffix, c-hzgt2.getui.com, reject` |
| 4193 | 七猫小说 | duplicate | [644] | `host, mobads.baidu.com, reject` |
| 4404 | QQ音乐 | duplicate | [4386] | `host, ad.tencentmusic.com, reject` |
| 4405 | QQ音乐 | duplicate | [4385] | `host, adstats.tencentmusic.com, reject` |
| 4406 | QQ音乐 | duplicate | [4394] | `host, tmead.y.qq.com, reject` |
| 4409 | QQ音乐 | duplicate | [4194] | `host-suffix, gdt.qq.com, reject` |
| 4564 | 什么值得买 | duplicate | [3752] | `host, aaid.uyunad.com, reject` |
| 4609 | 盛趣游戏 | duplicate | [1531] | `^https?:\/\/daoyu\.sdo\.com\/api\/userCommon\/getAppStartAd url reject` |
| 4683 | 顺丰快递小程序 | duplicate | [4674] | `^https?:\/\/ucmp\.sf-express\.com\/proxy\/esgcempcore\/memberGoods\/pointMallService\/goodsList url reject-dict` |
| 4727 | 搜狗 | duplicate | [1826] | `host-suffix, shouji.sougou.com, reject` |
| 5047 | 腾讯广告 | duplicate | [1852] | `^https?:\/\/mi\.gdt\.qq\.com\/gdt_mview\.fcg url reject` |
| 5106 | 腾讯系 | duplicate | [2507] | `host-suffix, cmshow.gtimg.cn, reject` |
| 5107 | 腾讯系 | duplicate | [2508] | `host-suffix, discuz.gtimg.cn, reject` |
| 5108 | 腾讯系 | duplicate | [2509] | `host-suffix, gu.qlogo.cn, reject` |
| 5109 | 腾讯系 | duplicate | [2510] | `host-suffix, py.qlogo.cn, reject` |
| 5110 | 腾讯系 | duplicate | [2511] | `host-suffix, py2.qlogo.cn, reject` |
| 5111 | 腾讯系 | duplicate | [2517] | `host-suffix, beacon.gtimg.com, reject` |
| 5112 | 腾讯系 | duplicate | [2518] | `host-suffix, bla.gtimg.com, reject` |
| 5113 | 腾讯系 | duplicate | [2519] | `host-suffix, lb.gtimg.com, reject` |
| 5114 | 腾讯系 | duplicate | [2520] | `host-suffix, pgdt.gtimg.com, reject` |
| 5115 | 腾讯系 | duplicate | [2521] | `host-suffix, ra.gtimg.com, reject` |
| 5116 | 腾讯系 | duplicate | [2522] | `host-suffix, splashqqlive.gtimg.com, reject` |
| 5117 | 腾讯系 | duplicate | [2523] | `host-suffix, swa.gtimg.com, reject` |
| 5118 | 腾讯系 | duplicate | [2524] | `host-suffix, tui.gtimg.com, reject` |
| 5119 | 腾讯系 | duplicate | [2525] | `host-suffix, wa.gtimg.com, reject` |
| 5120 | 腾讯系 | duplicate | [2526] | `host-suffix, wb.gtimg.com, reject` |
| 5304 | Talkatone | duplicate | [575] | `host-suffix, amazon-adsystem.com, reject` |
| 5307 | Talkatone | duplicate | [2013] | `host-suffix, gum.criteo.com, reject` |
| 5308 | Talkatone | duplicate | [2322] | `host-suffix, smaato.net, reject` |
| 5312 | Talkatone | duplicate | [5309] | `host-suffix, spadsync.com, reject` |
| 5313 | Talkatone | duplicate | [2493] | `host-suffix, tpc.googlesyndication.com, reject` |
| 5314 | Talkatone | duplicate | [2488] | `host-suffix, googleadsserving.cn, reject` |
| 5316 | Talkatone | duplicate | [5302] | `host-suffix, inner-active.mobi, reject` |
| 5359 | TubeMax | duplicate | [2512] | `host-suffix, app-measurement.com, reject` |
| 5454 | UC浏览器 | duplicate | [5428] | `host-suffix, applog.uc.cn, reject` |
| 5466 | UC浏览器 | duplicate | [5431] | `host-suffix, track.uc.cn, reject` |
| 5473 | UC浏览器 | duplicate | [1629] | `host, tnc3-aliec2.snssdk.com, reject` |
| 5534 | 歪麦霸王餐 | duplicate | [1930] | `host-suffix, zlsdk.1rtb.net, reject` |
| 6509 | 新浪 | duplicate | [6469] | `host-suffix, ad.sina.com.cn, reject` |
| 6510 | 新浪 | duplicate | [6470] | `host-suffix, ad4.sina.com.cn, reject` |
| 6511 | 新浪 | duplicate | [6471] | `host-suffix, adbox.sina.com.cn, reject` |
| 6512 | 新浪 | duplicate | [6472] | `host-suffix, counter.sina.com.cn, reject` |
| 6513 | 新浪 | duplicate | [6473] | `host-suffix, current.sina.com.cn, reject` |
| 6514 | 新浪 | duplicate | [6474] | `host-suffix, d0.sina.com.cn, reject` |
| 6515 | 新浪 | duplicate | [6475] | `host-suffix, d00.sina.com.cn, reject` |
| 6516 | 新浪 | duplicate | [6476] | `host-suffix, d1.sina.com.cn, reject` |
| 6517 | 新浪 | duplicate | [6477] | `host-suffix, d2.sina.com.cn, reject` |
| 6518 | 新浪 | duplicate | [6478] | `host-suffix, d3.sina.com.cn, reject` |
| 6519 | 新浪 | duplicate | [6479] | `host-suffix, d4.sina.com.cn, reject` |
| 6520 | 新浪 | duplicate | [6480] | `host-suffix, d5.sina.com.cn, reject` |
| 6521 | 新浪 | duplicate | [6481] | `host-suffix, d6.sina.com.cn, reject` |
| 6522 | 新浪 | duplicate | [6482] | `host-suffix, d7.sina.com.cn, reject` |
| 6523 | 新浪 | duplicate | [6483] | `host-suffix, d8.sina.com.cn, reject` |
| 6524 | 新浪 | duplicate | [6484] | `host-suffix, d9.sina.com.cn, reject` |
| 6525 | 新浪 | duplicate | [6485] | `host-suffix, dcads.sina.com.cn, reject` |
| 6526 | 新浪 | duplicate | [6486] | `host-suffix, p4p.sina.com.cn, reject` |
| 6527 | 新浪 | duplicate | [6487] | `host-suffix, pfp.sina.com.cn, reject` |
| 6528 | 新浪 | duplicate | [6488] | `host-suffix, rm.sina.com.cn, reject` |
| 6529 | 新浪 | duplicate | [6489] | `host-suffix, sax.sina.com.cn, reject` |
| 6530 | 新浪 | duplicate | [6490] | `host-suffix, saxn.sina.com.cn, reject` |
| 6531 | 新浪 | duplicate | [6491] | `host-suffix, saxs.sina.com.cn, reject` |
| 6532 | 新浪 | duplicate | [6492] | `host-suffix, sbeacon.sina.com.cn, reject` |
| 6533 | 新浪 | duplicate | [6493] | `host-suffix, slog.sina.com.cn, reject` |
| 6534 | 新浪 | duplicate | [6494] | `host-suffix, woocall.sina.com.cn, reject` |
| 6535 | 新浪 | duplicate | [6495] | `host-suffix, img.amp.ad.sina.com.cn, reject` |
| 6536 | 新浪 | duplicate | [6496] | `host-suffix, img.adbox.sina.com.cn, reject` |
| 6537 | 新浪 | duplicate | [6497] | `host-suffix, m.beacon.sina.com.cn, reject` |
| 6538 | 新浪 | duplicate | [6498] | `host-suffix, r.dmp.sina.com.cn, reject` |
| 6539 | 新浪 | duplicate | [6499] | `host-suffix, int.dpool.sina.com.cn, reject` |
| 6540 | 新浪 | duplicate | [6500] | `host-suffix, mg.games.sina.com.cn, reject` |
| 6541 | 新浪 | duplicate | [6501] | `host-suffix, adm.leju.sina.com.cn, reject` |
| 6542 | 新浪 | duplicate | [6502] | `host-suffix, staticadm.leju.sina.com.cn, reject` |
| 6543 | 新浪 | duplicate | [6503] | `host-suffix, cre.mix.sina.com.cn, reject` |
| 6544 | 新浪 | duplicate | [6504] | `host-suffix, interest.mix.sina.com.cn, reject` |
| 6545 | 新浪 | duplicate | [6505] | `host-suffix, s.img.mix.sina.com.cn, reject` |
| 6546 | 新浪 | duplicate | [6506] | `host-suffix, motu.p4p.sina.com.cn, reject` |
| 6547 | 新浪 | duplicate | [6507] | `host-suffix, count.video.sina.com.cn, reject` |
| 7599 | 字节跳动 | duplicate | [2912] | `host-suffix, ad.toutiao.com, reject` |
| 7600 | 字节跳动 | duplicate | [2913] | `host-suffix, dm.toutiao.com, reject` |
| 7601 | 字节跳动 | duplicate | [2914] | `host-suffix, dsp.toutiao.com, reject` |
| 7602 | 字节跳动 | duplicate | [2915] | `host-suffix, nativeapp.toutiao.com, reject` |
| 7603 | 字节跳动 | duplicate | [2916] | `host-suffix, partner.toutiao.com, reject` |
| 7604 | 字节跳动 | duplicate | [2917] | `host-suffix, track.toutiao.com, reject` |
| 7605 | 字节跳动 | duplicate | [2918] | `host-suffix, dm.pstatp.com, reject` |
| 7606 | 字节跳动 | duplicate | [2919] | `host-suffix, pb3.pstatp.com, reject` |
| 7607 | 字节跳动 | duplicate | [2920] | `host-suffix, s3a.pstatp.com, reject` |

## MITM hostname 核对

完整主机名清单及每项关联规则见 [hostname-audit.json](hostname-audit.json)。保留能关联 HTTPS 重写的原声明；补充有限可枚举的精确主机名，不自动生成全局 `*`。HTTP-only 规则不额外启用解密；可选/无法 MITM 的提示遵循原作者意图，不自动扩大范围。
上游 `-i.vip.iqiyi.com` 的减号排除语法在固定官方示例中未得到确认；因此保留排除含义，将覆盖它的宽泛 IQIYI 通配符替换成实际规则可枚举的正向主机名。未自动解密排除主机。

### 补充的 hostname（完整）

上游全局声明缺失或范围不符时，优先沿用 App 注释，再从规则展开有限主机；动态匹配仅投影为带固定域名尾部的窄通配符。这些是静态关联推断，仍需核对 QX 实际 SNI，不代表新增主机已经实机证实可 MITM。

| 补充主机名 | 对应原行 | 提取依据 |
|---|---|---|
| `*.amemv.com` | [7613] | projected-wildcard |
| `114.115.217.129` | [2592] | finite-url-host |
| `47.100.65.202` | [1690, 1691, 1692] | finite-url-host |
| `789.kakamobi.cn` | [2846] | finite-url-host |
| `access.if.iqiyi.com` | [467] | finite-url-host |
| `act.vip.iqiyi.com` | [464] | finite-url-host |
| `agn.aty.sohu.com` | [4827] | finite-url-host |
| `als.baidu.com` | [807] | finite-url-host |
| `api-bk*.tv.sohu.com` | [4826] | projected-wildcard |
| `api.k.sohu.com` | [4823, 4828] | finite-url-host |
| `api.tv.sohu.com` | [4826] | finite-url-host |
| `az2-api-idc.gifshow.com` | [3236] | finite-url-host |
| `az2-api-js.ksapisrv.com` | [3236] | finite-url-host |
| `az2-api.gifshow.com` | [3236] | finite-url-host |
| `bootpreload.uve.weibo.com` | [5876] | finite-url-host |
| `bootrealtime.uve.weibo.com` | [5875] | finite-url-host |
| `c.tieba.baidu.com` | [860, 861] | finite-url-host |
| `cards.iqiyi.com` | [468, 469, 471, 473] | finite-url-host |
| `catdot.dianping.com` | [1302] | finite-url-host |
| `catfront.dianping.com` | [1313] | finite-url-host |
| `comment-card.iqiyi.com` | [475] | finite-url-host |
| `config-service.seeyouyima.com` | [3763, 3764] | finite-url-host |
| `csc-service.sgcc.com.cn` | [5565, 5566, 5567, 5568, 5569] | finite-url-host |
| `damang.api.mgtv.com` | [3649] | finite-url-host |
| `data-collector.soulapp.cn` | [4899] | finite-url-host |
| `dc.bz.mgtv.com` | [3656] | finite-url-host |
| `dc2.bz.mgtv.com` | [3656] | finite-url-host |
| `firefly.abchina.com.cn` | [3955] | finite-url-host |
| `gae2-spclient.spotify.com` | [4929] | finite-url-host |
| `hb-boom.api.mgtv.com` | [3651] | finite-url-host |
| `hui.sohu.com` | [4829] | finite-url-host |
| `iadmusicmat.music.126.net` | [5671] | finite-url-host |
| `iface2.iqiyi.com` | [477, 479, 481, 483, 485, 487, 489] | finite-url-host |
| `image.suning.cn` | [4856] | finite-url-host |
| `img.yun.01zhuanche.com` | [4643] | finite-url-host |
| `js-ad.ayximgs.com.ad-universe-cdn.hzhcbkj.cn` | [1235] | finite-url-host |
| `kjp.cupid.iqiyi.com` | [493] | finite-url-host |
| `live.ximalaya.com` | [6067] | finite-url-host |
| `livewsa.ximalaya.com` | [6067] | finite-url-host |
| `m.aty.sohu.com` | [4830] | finite-url-host |
| `m5.amap.com` | [1830, 1831] | finite-url-host |
| `mapi.dianping.com` | [1303, 1304, 1305, 1306] | finite-url-host |
| `me.bz.mgtv.com` | [3653] | finite-url-host |
| `mmg.aty.sohu.com` | [4831, 4832] | finite-url-host |
| `mob-st.bz.mgtv.com` | [3655] | finite-url-host |
| `mobile-consumer-sapp.chery.cn` | [4214] | finite-url-host |
| `mobile-thor.api.mgtv.com` | [3663] | finite-url-host |
| `mobile.api.mgtv.com` | [3658, 3660, 3662] | finite-url-host |
| `mobileapi.ly.com` | [5223] | finite-url-host |
| `mobileso.bz.mgtv.com` | [3665, 3666] | finite-url-host |
| `new.vip.weibo.cn` | [5884, 5887] | finite-url-host |
| `new.vip.weibo.com` | [5884, 5887] | finite-url-host |
| `p.c.music.126.net` | [5668] | finite-url-host |
| `p?.music.126.net` | [5667, 5672] | projected-wildcard |
| `p?c.music.126.net` | [5667] | projected-wildcard |
| `photocdn.sohu.com` | [4833] | finite-url-host |
| `pic.k.sohu.com` | [4824, 4834] | finite-url-host |
| `ptf.flyertrip.com` | [1689] | finite-url-host |
| `richmanmain.jxedt.com` | [2860] | finite-url-host |
| `s.go.sohu.com` | [4835] | finite-url-host |
| `s1.api.tv.itc.cn` | [4825] | finite-url-host |
| `sdkapp.uve.weibo.com` | [5820, 5877, 5878] | finite-url-host |
| `search.video.iqiyi.com` | [491] | finite-url-host |
| `so.xiaohongshu.com` | [6202] | finite-url-host |
| `t7z.cupid.iqiyi.com` | [493] | finite-url-host |
| `t??.baidu.com` | [811] | projected-wildcard |
| `tcmobileapi.17usoft.com` | [5219, 5220, 5221] | finite-url-host |
| `tower.ubixioe.com` | [3572] | finite-url-host |
| `ucmp-static.sf-express.com` | [4682] | finite-url-host |
| `wbapp.uve.weibo.com` | [5878] | finite-url-host |
| `web-mmap-pay.line-apps.com` | [3475] | finite-url-host |
| `weibointl.api.weibo.cn` | [5810, 5811, 5814, 5816, 5818, 5823] | finite-url-host |
| `wmapi.meituan.com` | [3729] | finite-url-host |
| `www.binance.net` | [1040] | finite-url-host |
| `www.flyert.com` | [1693, 1694, 1695] | finite-url-host |
| `www.flyert.com.cn` | [1694, 1695] | finite-url-host |
| `www.yingwangtech.com` | [1040] | finite-url-host |
| `www.yingwangtech.info` | [1040] | finite-url-host |
| `wx.17u.cn` | [5217, 5218, 5225] | finite-url-host |
| `zhstatic.zhihu.com` | [7341] | finite-url-host |

### 未自动解决 / 可选的重写

| 原行 | App | 状态 | 说明 |
|---:|---|---|---|
| 466 | 爱奇艺 | unresolved | 动态主机名未找到可证实范围；需实机核对 |
| 813 | 百度 | unresolved | 动态主机名未找到可证实范围；需实机核对 |
| 1548 | 豆瓣 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 1549 | 豆瓣 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 1550 | 豆瓣 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 1551 | 豆瓣 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 1552 | 豆瓣 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 1728 | 丰巢 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 1847 | 工商银行 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 1862 | 工银e生活小程序 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 2537 | Google | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 2538 | Google | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 2539 | Google | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 2540 | Google | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 2816 | i3 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 3645 | 芒果TV | unresolved | 动态主机名未找到可证实范围；需实机核对 |
| 3647 | 芒果TV | unresolved | 动态主机名未找到可证实范围；需实机核对 |
| 4184 | PushPlus微信推送广告 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 4424 | QQ音乐 | unresolved | 动态主机名未找到可证实范围；需实机核对 |
| 5353 | TT语音 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 6453 | 携程 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 6455 | 携程 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 6457 | 携程 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 6458 | 携程 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 6849 | 翼支付 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 6851 | 翼支付 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 7031 | 邮储银行 | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 7356 | 智行APP | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |
| 7535 | 中银跨境GO | optional | 上游可选/证书限制提示；不自动扩张 MITM 范围 |

### 未激活的上游 hostname（没有丢弃出处）

| 原主机名 | 状态 | 原因 |
|---|---|---|
| `gateway.36kr.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `-i.vip.iqiyi.com` | exclusion | 保留排除含义：未输出相应宽泛通配符；仅输出有限正向主机 |
| `*.iqiyi.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `lego.boohee.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `wrapper.cyapi.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `ad.myfriday.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `js-ad.ayximgs.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `*.dianping.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `api.douban.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `consumer.fcbox.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `mobile.flightradar24.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `m*.amap.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `gha.ghac.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `pagead2.googlesyndication.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `elife.icbc.com.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `jiucaigongshe.oss-cn-beijing.aliyuncs.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `api.coolapk.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `ebk.17u.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `*.ubixioe.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `x.seeyouyima.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `*.pipix.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `image.pushplus.plus` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `www.pushplus.plus` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `api.mos.csvw.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `img.yun.01zhuanche` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `mapi.sichuanair.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `business-cdn.shouji.sogou.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `api-pay.soulapp.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `api.shenyin.name` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `image.suning.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `ga-album-cdnqn.52tt.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `*.ly.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `*.17usoft.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `*.17u.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `quic-tcmapi.elong.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `*.music.126.net` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `analytics.163.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `osg-static.sgcc.com.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `weibo.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `m.ctrip.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `ma-adx.ctrip.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `gslbali.ximalaya.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `39.103.79.14` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `39.106.97.84` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `47.95.49.75` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `101.201.62.20` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `101.201.62.26` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `101.201.175.228` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `124.250.48.3` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `182.92.145.50` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `182.92.251.113` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `www.vgtime.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `static.mobile-bank.psbc.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `wallet.95516.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `tysdk.95516.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `ads.95516.com` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `mapi-app.bestpay.com.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |
| `openapi.boc.cn` | inactive | 没有可追溯的有效 HTTPS 重写，或属上游可选/排除范围；保留原声明但不启用 |

## 远程脚本及数据依赖

每行是一次完整 GET 与语法/JSON 检查的证据。检测时间保存在 JSON 清单；相同内容的再次检测记录到 logs，不为制造差异刷新产物时间。脚本内部 eval、网络加载或按环境分支的逻辑，只标记待实测，未执行或声称已经验证其二次依赖。

| 源行 | 原始 URL | 检查 | 字节数 | 动态代码 / 内部网络 |
|---|---|---|---:|---|
| [3695] | [https://github.com/fmz200/wool_scripts/raw/main/Scripts/mlxx/mlxx.js](https://github.com/fmz200/wool_scripts/raw/main/Scripts/mlxx/mlxx.js) | 通过 | 2295 |  |
| [5887] | [https://github.com/fmz200/wool_scripts/raw/main/Scripts/weibo/weibo_vip.js](https://github.com/fmz200/wool_scripts/raw/main/Scripts/weibo/weibo_vip.js) | 通过 | 520 |  |
| [6200, 6201, 6202, 6204, 6205, 6207, 6211, 6212, 6213, 6214] | [https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js](https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js) | 通过 | 28643 | 内部网络 |
| [7191] | [https://raw.githubusercontent.com/Maasea/sgmodule/refs/heads/master/Script/Youtube/youtube.response.js](https://raw.githubusercontent.com/Maasea/sgmodule/refs/heads/master/Script/Youtube/youtube.response.js) | 通过 | 132973 | 内部网络 |
| [1513] | [https://raw.githubusercontent.com/NobyDa/Script/master/Bahamut/BahamutAnimeAds.js](https://raw.githubusercontent.com/NobyDa/Script/master/Bahamut/BahamutAnimeAds.js) | 通过 | 1860 | 内部网络 |
| [6133] | [https://raw.githubusercontent.com/NobyDa/Script/master/QuantumultX/File/xjsp.js](https://raw.githubusercontent.com/NobyDa/Script/master/QuantumultX/File/xjsp.js) | 通过 | 1889 |  |
| [5924] | [https://raw.githubusercontent.com/Sliverkiss/QuantumultX/main/AdBlock/xmApp/wnbz.js](https://raw.githubusercontent.com/Sliverkiss/QuantumultX/main/AdBlock/xmApp/wnbz.js) | 通过 | 604 |  |
| [6240] | [https://raw.githubusercontent.com/Sliverkiss/QuantumultX/main/AdBlock/xmApp/xmApp.js](https://raw.githubusercontent.com/Sliverkiss/QuantumultX/main/AdBlock/xmApp/xmApp.js) | 通过 | 340 |  |
| [3246] | [https://raw.githubusercontent.com/app2smile/rules/master/js/adsense.js](https://raw.githubusercontent.com/app2smile/rules/master/js/adsense.js) | 通过 | 2354 |  |
| [4230] | [https://raw.githubusercontent.com/app2smile/rules/master/js/qidian.js](https://raw.githubusercontent.com/app2smile/rules/master/js/qidian.js) | 通过 | 5761 |  |
| [5127] | [https://raw.githubusercontent.com/app2smile/rules/master/js/qq-news.js](https://raw.githubusercontent.com/app2smile/rules/master/js/qq-news.js) | 通过 | 2283 |  |
| [4928] | [https://raw.githubusercontent.com/app2smile/rules/master/js/spotify-json.js](https://raw.githubusercontent.com/app2smile/rules/master/js/spotify-json.js) | 通过 | 381 |  |
| [4927] | [https://raw.githubusercontent.com/app2smile/rules/master/js/spotify-proto.js](https://raw.githubusercontent.com/app2smile/rules/master/js/spotify-proto.js) | 通过 | 71920 | 动态代码、内部网络 |
| [4926] | [https://raw.githubusercontent.com/app2smile/rules/master/js/spotify-qx-header.js](https://raw.githubusercontent.com/app2smile/rules/master/js/spotify-qx-header.js) | 通过 | 135 |  |
| [860] | [https://raw.githubusercontent.com/app2smile/rules/master/js/tieba-json.js](https://raw.githubusercontent.com/app2smile/rules/master/js/tieba-json.js) | 通过 | 9971 |  |
| [861] | [https://raw.githubusercontent.com/app2smile/rules/master/js/tieba-proto.js](https://raw.githubusercontent.com/app2smile/rules/master/js/tieba-proto.js) | 通过 | 97069 |  |
| [5508] | [https://raw.githubusercontent.com/app2smile/rules/master/js/vgtime.js](https://raw.githubusercontent.com/app2smile/rules/master/js/vgtime.js) | 通过 | 292 |  |
| [161, 162] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/51card.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/51card.js) | 通过 | 536 |  |
| [173] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/555Ad.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/555Ad.js) | 通过 | 360 |  |
| [4130, 4131, 4132, 4134, 4136, 4138] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/PupuSplashAds.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/PupuSplashAds.js) | 通过 | 1799 |  |
| [4341] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/QuDa.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/QuDa.js) | 通过 | 267 |  |
| [6703] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/X/X_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/X/X_ads.js) | 通过 | 15446 | 内部网络 |
| [391, 392] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/adrive/adrive.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/adrive/adrive.js) | 通过 | 1105 |  |
| [830] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/baidumap.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/baidumap.js) | 通过 | 80326 | 动态代码、内部网络 |
| [1095] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/blued.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/blued.js) | 通过 | 246 |  |
| [913, 925, 927] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/bohe/bohe_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/bohe/bohe_ads.js) | 通过 | 956 |  |
| [264, 1146, 1150, 1152] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/cainiao/cainiao.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/cainiao/cainiao.js) | 通过 | 4973 |  |
| [1129] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/caixin/caixinAd.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/caixin/caixinAd.js) | 通过 | 1710 |  |
| [7269] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/cmschina/cmschina.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/cmschina/cmschina.js) | 通过 | 408 |  |
| [466, 467, 468, 469, 471, 473, 475, 477, 479, 481, 487, 491, 493, 3653, 3655, 3656, 3658, 3662, 3663, 3666, 6969, 6971, 6973, 6977, 6979, 6981] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/cnftp.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/cnftp.js) | 通过 | 31606 |  |
| [1411] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/dianyinglieshou.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/dianyinglieshou.js) | 通过 | 1137 |  |
| [1358, 1359, 1360, 1361, 1362, 1364, 1365, 1366, 1367, 1369] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/didi/didiAds.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/didi/didiAds.js) | 通过 | 2745 |  |
| [1720] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/fenbi.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/fenbi.js) | 通过 | 826 |  |
| [1692] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/fly.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/fly.js) | 通过 | 488 |  |
| [2638] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/hengdian.json](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/hengdian.json) | 通过 | 711 |  |
| [2785, 2786] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/huifutianxia_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/huifutianxia_ads.js) | 通过 | 322 |  |
| [2821] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/ithome/ithome.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/ithome/ithome.js) | 通过 | 1311 |  |
| [3017] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/jingdong/jingdong.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/jingdong/jingdong.js) | 通过 | 10303 |  |
| [3047] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/jingxiAd.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/jingxiAd.js) | 通过 | 285 |  |
| [3288, 3292, 3294, 3296] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/keep.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/keep.js) | 通过 | 12394 |  |
| [3194, 3196, 3197, 3198, 3199] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/kuwo/kuwo.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/kuwo/kuwo.js) | 通过 | 4640 |  |
| [3445, 3446] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/lawson.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/lawson.js) | 通过 | 1847 |  |
| [3440] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/lvtusuishenting/ltsst-ad.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/lvtusuishenting/ltsst-ad.js) | 通过 | 869 |  |
| [3602, 3604] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/maimai/maimai_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/maimai/maimai_ads.js) | 通过 | 861 |  |
| [3763, 3764] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/meiyou/meiyou_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/meiyou/meiyou_ads.js) | 通过 | 13949 | 内部网络 |
| [265, 266, 5013, 5014, 6319] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/myBlockAds.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/myBlockAds.js) | 通过 | 7652 |  |
| [7446, 7448] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/picc/picc_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/picc/picc_ads.js) | 通过 | 609 |  |
| [3203] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/quark.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/quark.js) | 通过 | 14279 |  |
| [4504] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/reddit.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/reddit.js) | 通过 | 742 |  |
| [4450, 4454, 4456, 4458, 4460, 4462, 4464, 4466, 4468] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/rrtv_json.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/rrtv_json.js) | 通过 | 25962 | 内部网络 |
| [4582, 4584, 4585, 4586, 4587, 4588, 4589, 4590] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/smzdm/Smzdm.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/smzdm/Smzdm.js) | 通过 | 3220 |  |
| [4577, 4578, 4579, 4580, 4581] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/smzdm/smzdm_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/smzdm/smzdm_ads.js) | 通过 | 1210 |  |
| [4840] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/soda.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/soda.js) | 通过 | 220 |  |
| [4906, 4907, 4908, 4909, 4910, 4911, 4912, 4913, 4914, 4915, 4916, 4917] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/soul/soul_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/soul/soul_ads.js) | 通过 | 15235 | 内部网络 |
| [5809, 5810, 5811] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/template/reject-dict.json](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/template/reject-dict.json) | 通过 | 2 |  |
| [4899, 5834] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/template/req_replace_body.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/template/req_replace_body.js) | 通过 | 353 |  |
| [2592] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/umetrip/umetrip_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/umetrip/umetrip_ads.js) | 通过 | 215 |  |
| [5843, 5846, 5849, 5852, 5855, 5858, 5859, 5862, 5865, 5866, 5869] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/weibo/weibo_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/weibo/weibo_ads.js) | 通过 | 11082 |  |
| [5818, 5819, 5820] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/weibo/weibo_lite.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/weibo/weibo_lite.js) | 通过 | 2462 |  |
| [5872] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/weibo/weibo_main.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/weibo/weibo_main.js) | 通过 | 31695 | 动态代码、内部网络 |
| [5751, 5752, 5753, 5754, 5755, 5756, 5757] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/wyy/wyy.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/wyy/wyy.js) | 通过 | 17300 |  |
| [6349] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaotucc.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/xiaotucc.js) | 通过 | 340 |  |
| [5716] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/youdao/dict-youdao-ad.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/youdao/dict-youdao-ad.js) | 通过 | 1202 |  |
| [7000] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/yx.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/yx.js) | 通过 | 134 |  |
| [7218] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/zhangshanggongjiao.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/zhangshanggongjiao.js) | 通过 | 688 |  |
| [7301, 7302, 7305, 7307, 7309, 7312, 7322, 7324, 7326, 7330, 7333] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/zhihu/zhihu.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/zhihu/zhihu.js) | 通过 | 7358 |  |
| [7575] | [https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/zhuanzhuan/zhuanzhuan.js](https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/zhuanzhuan/zhuanzhuan.js) | 通过 | 1020 |  |
| [3807] | [https://raw.githubusercontent.com/fmz200/wool_scripts/refs/heads/main/Scripts/miguvideo/miguvideo_ads.js](https://raw.githubusercontent.com/fmz200/wool_scripts/refs/heads/main/Scripts/miguvideo/miguvideo_ads.js) | 通过 | 13377 | 内部网络 |
| [6117, 6119, 6121, 6123, 6125, 6127, 6129] | [https://raw.githubusercontent.com/ishowshu/qx/refs/heads/main/script/goofish.js](https://raw.githubusercontent.com/ishowshu/qx/refs/heads/main/script/goofish.js) | 通过 | 7810 |  |
| [51] | [https://raw.githubusercontent.com/kokoryh/Script/master/js/12306.js](https://raw.githubusercontent.com/kokoryh/Script/master/js/12306.js) | 通过 | 357 |  |
| [5906] | [https://raw.githubusercontent.com/zZPiglet/Task/master/asset/UnblockURLinWeChat.js](https://raw.githubusercontent.com/zZPiglet/Task/master/asset/UnblockURLinWeChat.js) | 通过 | 86443 | 内部网络 |
| [4314, 4316] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/51job.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/51job.js) | 通过 | 1169 |  |
| [7421] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/airchina.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/airchina.js) | 通过 | 808 |  |
| [2874] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/alicdn.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/alicdn.js) | 通过 | 604 |  |
| [1061, 1062, 1063, 1064] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/bilibiliManga.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/bilibiliManga.js) | 通过 | 2295 |  |
| [2872] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/ccblife.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/ccblife.js) | 通过 | 3262 |  |
| [1447, 1449, 1457] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/ddxq.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/ddxq.js) | 通过 | 1836 |  |
| [1307, 1319] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/dianping.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/dianping.js) | 通过 | 2257 |  |
| [1695] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/flyert.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/flyert.js) | 通过 | 842 |  |
| [1774] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/foliday.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/foliday.js) | 通过 | 972 |  |
| [2633] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/freshippo.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/freshippo.js) | 通过 | 2852 |  |
| [3559] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/mafengwo.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/mafengwo.js) | 通过 | 1044 |  |
| [3585] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/mdb.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/mdb.js) | 通过 | 738 |  |
| [4219] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/qmai.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/qmai.js) | 通过 | 2092 |  |
| [5260, 5261, 5262] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/tuhu.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/tuhu.js) | 通过 | 2610 |  |
| [6448] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/usmile.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/usmile.js) | 通过 | 739 |  |
| [1606, 1608] | [https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/wechatApplet.js](https://raw.githubusercontent.com/zirawell/R-Store/main/Res/Scripts/AntiAd/wechatApplet.js) | 通过 | 5966 |  |
| [5878] | [https://raw.githubusercontent.com/zmqcherish/proxy-script/main/weibo_launch.js](https://raw.githubusercontent.com/zmqcherish/proxy-script/main/weibo_launch.js) | 通过 | 999 |  |
| [5881, 5884] | [https://raw.githubusercontent.com/zmqcherish/proxy-script/main/weibo_main.js](https://raw.githubusercontent.com/zmqcherish/proxy-script/main/weibo_main.js) | 通过 | 25783 | 动态代码、内部网络 |

完整 HTTP 状态、最终 URL、内容摘要、脚本 API 线索及时间见 [dependency-audit.json](dependency-audit.json)。
保留原作者的 main/master 等可变脚本 URL，以延续其更新能力；本报告只证明采集时的内容。失败时保留的是本项目上一版文件，无法回滚别人仓库的脚本，也无法保证 QX 后来重新下载的脚本仍与本次摘要相同。
`echo-response` 官方示例要求本地 Data 文件。本次保持原 JSON 内容，只把引用改为配套 Data 文件名；该文件的后续更新需在手机同步，不能假称订阅会自动更新手机本地数据。

## 潜在误拦截（完整关键词筛查结果）

以下是静态风险线索，不是确认存在 bug。保留上游正常商品推荐精简行为，特别是闲鱼，不把‘推荐’一概称为广告。是否关闭某条由实机回归决定。

| 原行 | App / 分类 | 状态 | 风险线索 |
|---:|---|---|---|
| 44 | 12123 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 85 | 2345天气王 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 118 | 360 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 160 | 51信用卡管家 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 173 | 555影视 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 222 | 9to5Mac | kept | 整站阻断 temu.com，会影响正常购物访问；保留上游规则，建议已有 Cats 时先不开奶思分流 |
| 386 | 阿里云 | kept | 阻断整个 IP 子网，可能包含非广告/共享服务；CIDR 标准化未扩大原子网 |
| 407 | 爱美剧 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 435 | 爱奇艺 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 466 | 爱奇艺 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 467 | 爱奇艺 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 469 | 爱奇艺 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 587 | Amazon | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 711 | 百度 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 815 | 百度 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 861 | 百度贴吧 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 869 | 百度网盘 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 943 | 宝宝树孕育 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1056 | 哔哩哔哩漫画 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1060 | 哔哩哔哩漫画 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1063 | 哔哩哔哩漫画 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1091 | Blued | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1093 | Blued | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 1147 | 菜鸟裹裹 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1240 | Clubmed | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 1338 | 到梦空间 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 1358 | 滴滴出行 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1382 | 滴滴青桔 | duplicate | 阻断整个 IP 子网，可能包含非广告/共享服务；CIDR 标准化未扩大原子网；上游注释已提示误杀/影响运行，保留原文供核对 |
| 1411 | 电影猎手 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1415 | 电E宝 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 1419 | 丁香医生 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1427 | 叮嗒出行 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1459 | 叮咚买菜 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 1461 | 叮咚买菜 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 1476 | 钉钉 | kept | 上游注释已提示误杀/影响运行，保留原文供核对 |
| 1500 | 懂车帝 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1501 | 懂车帝 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1505 | 懂球帝 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1522 | 抖音 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1523 | 抖音 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1548 | 豆瓣 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1549 | 豆瓣 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1550 | 豆瓣 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1551 | 豆瓣 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1552 | 豆瓣 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1636 | 番茄小说 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 1642 | 番茄小说 | kept | 上游注释已提示误杀/影响运行，保留原文供核对 |
| 1656 | 番茄小说 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 1660 | 番茄小说 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 1728 | 丰巢 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1847 | 工商银行 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1862 | 工银e生活小程序 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 1905 | 光大银行 阳光惠生活 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1920 | 广告联盟 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1921 | 广告联盟 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1922 | 广告联盟 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1934 | 广告联盟 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 1949 | 广告联盟 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2031 | 广告联盟 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2191 | 广告联盟 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2537 | Google | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 2538 | Google | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 2539 | Google | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 2540 | Google | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 2590 | 航旅纵横 | kept | 上游注释已提示误杀/影响运行，保留原文供核对 |
| 2612 | 合利宝展业通 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 2630 | 盒马 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 2631 | 盒马 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 2632 | 盒马 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 2633 | 盒马 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 2795 | 火猫 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 2808 | Huawei AspiegelBot | kept | 阻断整个 IP 子网，可能包含非广告/共享服务；CIDR 标准化未扩大原子网 |
| 2816 | i3 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 2821 | IT之家 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 2900 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2901 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2902 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2903 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2904 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2905 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2906 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2907 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2908 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2909 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2910 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2911 | 今日头条 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 2923 | 今日头条 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 2924 | 今日头条 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 2947 | 金山词霸 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 2948 | 金山词霸 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3017 | 京东 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3032 | 京东金融 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 3110 | 酷安 | quarantined | 按用户要求暂时停用酷安重写，排查网络环境检测；不再对 api.coolapk.com 做 MITM |
| 3111 | 酷安 | quarantined | 按用户要求暂时停用酷安重写，排查网络环境检测；不再对 api.coolapk.com 做 MITM |
| 3112 | 酷安 | quarantined | 按用户要求暂时停用酷安重写，排查网络环境检测；不再对 api.coolapk.com 做 MITM |
| 3125 | 酷狗音乐 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告；关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3126 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3127 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3128 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3129 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3130 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3131 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3132 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3133 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3134 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3135 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3136 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3137 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3138 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3139 | 酷狗音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3176 | 酷我音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3177 | 酷我音乐 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3193 | 酷我音乐 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3196 | 酷我音乐 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3197 | 酷我音乐 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3238 | 快手 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3241 | 快手 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3272 | Keep | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 3326 | 蓝基因 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3430 | 鲁班到家用户版 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3475 | Line | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3488 | LING Club-原菱菱邦 | kept | 上游注释已提示误杀/影响运行，保留原文供核对 |
| 3514 | lofter | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 3585 | 买单吧 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3598 | 脉脉 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 3602 | 脉脉 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3604 | 脉脉 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3666 | 芒果TV | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3684 | 每日精选 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 3685 | 每日精选 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 3802 | 咪咕视频 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3806 | 咪咕视频 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 3819 | 米家 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 3832 | 民生银行 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3833 | 民生银行 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3834 | 民生银行 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3835 | 民生银行 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3848 | 墨迹天气 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3849 | 墨迹天气 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3850 | 墨迹天气 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 3851 | 墨迹天气 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4053 | 皮皮虾 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4054 | 皮皮虾 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4055 | 皮皮虾 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4121 | 朴朴超市 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 4125 | 朴朴超市 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4136 | 朴朴超市 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 4138 | 朴朴超市 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 4161 | pikpak | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4184 | PushPlus微信推送广告 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 4226 | 起点读书 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4227 | 起点读书 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4228 | 起点读书 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4230 | 起点读书 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4246 | 汽车之家 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4248 | 汽车之家 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4249 | 汽车之家 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4250 | 汽车之家 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 4288 | 汽水音乐 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4301 | 前程无忧 51Job | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 4311 | 前程无忧 51Job | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 4313 | 前程无忧 51Job | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4314 | 前程无忧 51Job | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4356 | 全民生活 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4454 | 人人视频 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4466 | 人人视频 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4468 | 人人视频 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4470 | 人人视频 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4475 | 日产智联 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4490 | 瑞幸咖啡 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 4511 | 三联中读 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 4518 | 山姆会员商店 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 4519 | 山姆会员商店 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4553 | 少数派 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对；可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4640 | 首汽约车 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4642 | 首汽约车 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4661 | 书旗小说 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4677 | 顺丰快递 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4685 | 顺丰快递小程序 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4766 | 搜狗 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 4874 | 苏e行 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5036 | 腾讯乘车码 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5074 | 腾讯手机管家 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5127 | 腾讯新闻 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5161 | 天府银行小程序 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5168 | 天猫精灵 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5212 | 天翼云盘 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5221 | 同程旅行 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5241 | 同花顺 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5252 | 途虎养车 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5253 | 途虎养车 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5276 | 团油 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5353 | TT语音 | kept | 上游注释已提示误杀/影响运行，保留原文供核对；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 5403 | UC浏览器 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5413 | UC浏览器 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5436 | UC浏览器 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5443 | UC浏览器 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5492 | udn news | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5493 | udn news | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5522 | Vivo | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5523 | Vivo | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5526 | VIVO商城 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5552 | 万词王 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5668 | 网易 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5669 | 网易 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5670 | 网易 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5671 | 网易 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5673 | 网易 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5674 | 网易 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5675 | 网易 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对；可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5678 | 网易 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5688 | 网易考拉 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5704 | 网易严选 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5724 | 网易有道词典 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5746 | 网易云音乐 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5748 | 网易云音乐 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5749 | 网易云音乐 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5750 | 网易云音乐 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5754 | 网易云音乐 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5809 | 微博去广告&净化 | kept | 此条需要将配套 JSON 复制到 QX 的 Data 目录；更新后也需同步该文件 |
| 5810 | 微博去广告&净化 | kept | 此条需要将配套 JSON 复制到 QX 的 Data 目录；更新后也需同步该文件 |
| 5811 | 微博去广告&净化 | kept | 此条需要将配套 JSON 复制到 QX 的 Data 目录；更新后也需同步该文件 |
| 5818 | 微博去广告&净化 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5823 | 微博去广告&净化 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5825 | 微博去广告&净化 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5826 | 微博去广告&净化 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5840 | 微博去广告&净化 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5843 | 微博去广告&净化 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5906 | 微信解除链接限制 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 5963 | Whale Cloud (鲸云) | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5967 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5968 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5969 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5970 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5971 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5972 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5973 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5974 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5975 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5976 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5977 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5978 | WiFi万能钥匙 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5979 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5980 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5981 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5982 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5983 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5984 | WiFi万能钥匙 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 5992 | WiFi万能钥匙 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 5996 | Wostore (联通沃商店) | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5998 | Wostore (联通沃商店) | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 5999 | Wostore (联通沃商店) | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6004 | WPS | quarantined | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6050 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6051 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6053 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6057 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6061 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6062 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6069 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6070 | 喜马拉雅 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6089 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6091 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6093 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6095 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6097 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6107 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6109 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6117 | 闲鱼 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6143 | 向日葵 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6150 | 小爱音箱 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6181 | 小合拓展 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 6196 | 小红书 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6211 | 小红书 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6212 | 小红书 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6213 | 小红书 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6214 | 小红书 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6222 | 小桔科技 | quarantined | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6228 | 小利生活 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 6230 | 小利生活 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6238 | 小芒 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 6240 | 小芒 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 6247 | 小米 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 6327 | 小米运动 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6375 | 小艺 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 6376 | 小艺 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 6381 | 小宇宙 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6453 | 携程 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 6455 | 携程 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 6457 | 携程 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 6458 | 携程 | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 6558 | 新浪 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6559 | 新浪 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6622 | 兴业银行 | kept | 上游注释已提示误杀/影响运行，保留原文供核对 |
| 6628 | 兴业证券 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 6641 | 雪球 | kept | 上游注释已提示误杀/影响运行，保留原文供核对 |
| 6648 | 雪球 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6649 | 雪球 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6650 | 雪球 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6651 | 雪球 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6669 | 讯飞输入法 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 6670 | 讯飞输入法 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 6671 | 讯飞输入法 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 6672 | 讯飞输入法 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 6791 | 一汽大众 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6849 | 翼支付 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 6851 | 翼支付 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 6862 | 银盛通 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6867 | 银盛小Y管家 | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6969 | 优酷 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 6996 | 悠洗APP | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 6999 | 悠洗APP | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 7026 | 邮储银行 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 7027 | 邮储银行 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 7031 | 邮储银行 | kept | 上游注释已提示误杀/影响运行，保留原文供核对；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 7043 | 游民星空 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 7044 | 游民星空 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 7099 | 元聚网络（漫画岛，追书神器，甜瓜小说） | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段 |
| 7243 | 掌上英雄联盟 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7291 | 知乎 | quarantined | 不是本交付范围的域名/IP 分流类型：USER-AGENT |
| 7305 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7307 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7318 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7323 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7324 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7326 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7335 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7336 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7340 | 知乎 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7356 | 智行APP | kept | 上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 7490 | 中华万年历 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 7491 | 中华万年历 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 7492 | 中华万年历 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 7493 | 中华万年历 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 7494 | 中华万年历 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 7495 | 中华万年历 | kept | 关键词会匹配任意包含该字符串的域名，作用范围较宽 |
| 7527 | 中信银行 | kept | 主机匹配式存在未转义的点，可能匹配其他字符；保留原意，不批量重写正则，需实机核对 |
| 7535 | 中银跨境GO | kept | 匹配式含登录/支付/订单/购物车/验证相关字样；关键词筛查，需实机确认是否只改广告字段；上游标注可选/无法 MITM；保留规则，但不自动增加相应解密主机名，实际效果未确认 |
| 7573 | 转转 | kept | 可能同时精简正常推荐/信息流；尤其闲鱼商品详情推荐，并非全部是付费广告 |
| 7590 | 字节跳动 | quarantined | 目标不符合本工具的标准主机名/通配符检查：-normal-lq.zijieapi.com；不据此断言所有 QX 版本都会拒绝 |

## 功能对比、Cats 与实机待验

- 全量 App / 功能类型对比：[coverage.md](coverage.md) / [coverage.json](coverage.json)。
- Cats 语义去重与完整差集：[cats-comparison.md](cats-comparison.md)。
- 实机验收步骤：[docs/device-checklist.md](docs/device-checklist.md)。
- 尚未实机验证：QX 导入解析、脚本 API 与内置 jq 版本、MITM 合并和证书锁定、App 启动/登录/支付/订单/购物车/验证码、广告实际命中、缓存、不同 App/iOS/QX 版本、自动刷新是否加载到新脚本。
- 本工具没有读取或改写用户 QX 节点、策略组、DNS、证书、主配置、Cats 订阅或 Google 重定向。
