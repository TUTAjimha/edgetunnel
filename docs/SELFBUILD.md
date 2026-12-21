# 后台自建设置清单（jimha.ccwu.cc/admin）

域名暂时不变（jimha.ccwu.cc），代码走 TUTAjimha/edgetunnel fork。以下设置都在管理后台改，改前先导出备份。

## 0. 先备份
- 后台导出当前配置（config.json）存到自己电脑/仓库私有位置；记录当前 UUID、TOKEN、订阅链接（只存自己处，不发聊天）。
- 不要点「初始化/重置」：重置会回到代码默认的作者服务。

## 1. 出口层：PROXYIP
- 现状：ProxyIP.SG.CMLiussss.net（作者公共出口）。
- 自建：换成自己 VPS 的 PROXYIP 域名（自有域名+443），或先清空/关闭 PROXYIP 纯 CF 出口实测常用站点。
- 「启用自动获取」保持不勾选（自动获取会拉作者的池子）。

## 2. 优选 IP 层
- 现状：优选订阅生成器 sub.cmliussss.net。
- 自建：切到本地生成模式；自定义 IP（ADD）填自己测速得到的表（本地跑 CloudflareSpeedTest 后填入），ADDAPI 如需填，填自己仓库的 raw 文件地址（TUTAjimha/edgetunnel 里的 ADD.txt），不要用作者的地址表。
- 香港直连够用时可整层关闭优选，只用域名本身。

## 3. 订阅转换层
- 现状：SUBAPI.cmliussss.net + ACL4SSR_Online_NoAuto 远程配置。
- 自建二选一：
  a) 自部署 subconverter/WorkerVless2sub 到自己 CF 账号，SUBAPI 填自有地址，规则文件放自己仓库；
  b) 不用转换：客户端直接导入自适应订阅（base64/mixed）或 vless:// 链接，转换后端留空/停用。
- 订阅 TOKEN 在迁移完成后轮换（改 KEY 后重新生成订阅，旧订阅作废）。

## 4. ECH / DNS
- 现状：DoH = dns.alidns.com（阿里）。
- 自建：改 https://cloudflare-dns.com/dns-query（或自建 DoH）；ECH 域名 cloudflare-ech.com 是 CF 标准值可保留。

## 5. 密钥层（环境变量，在 CF Pages 设置里改）
- ADMIN：强随机密码（自己生成）。
- KEY：必须设置自有随机值（不设会用代码默认密钥，UUID 派生与订阅 token 都受影响）。
- UUID：保持环境变量设置；迁移完成后轮换新 UUID，客户端重新导入。
- CF Account ID / API Token：继续留空（不要把 Global API Key 填进后台/KV）；请求数统计如需用，另建最小权限 Token 且只放 CF 环境变量，不进 KV。

## 6. 部署层
- fork 已备：TUTAjimha/edgetunnel（HEAD fc73682，与线上 v2.1.20261215 一致）。
- 用 fork-patch 里的 sync.yml 替换原文件（关每日自动同步，只留手动）。
- 用 fork-patch 里的 deploy.yml 新增自动部署；仓库 Secrets 填 CLOUDFLARE_API_TOKEN（Pages Edit 最小权限）与 CLOUDFLARE_ACCOUNT_ID，Variables 填 CF_PAGES_PROJECT（现有 Pages 项目名）。
- 之后每次改代码：改 fork → push main → 自动部署 → 后台核对设置未被重置 → 客户端实测。

## 7. 验收
- 后台远程主机只剩自己的：PROXYIP 自有/空、优选本地、SUBAPI 自有/空、DoH 非阿里。
- 客户端新订阅可用，旧订阅（旧 TOKEN）已作废。
- GitHub 仓库无每日同步记录；部署记录来自自己的 Actions。
