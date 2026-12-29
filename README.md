## Mihomo Party 常用覆写脚本/示例

### 使用方法

1. 复制对应文件 raw 直连，如 `https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.js`。
2. 打开 Mihomo Party，左侧导航栏打开“覆写”页面，粘贴链接后导入，即可看到对应的覆写脚本/配置。
3. 左侧导航栏打开“订阅管理”，点击需要覆写的订阅右上角的三个点，选择“编辑信息”。
4. 在打开的对话框中最后一项“覆写”，选择刚刚导入的覆写脚本/配置，保存即可。

### YAML

[布丁狗的订阅转换.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.yaml)

[ACL4SSR_Online_Full.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/ACL4SSR_Online_Full.yaml)

- **本仓库定制版（r404r）** · [ACL4SSR_Online_Full_WithIcon.yaml](yaml/ACL4SSR_Online_Full_WithIcon.yaml)。打开文件后点 **Raw**，把地址栏中包含 `r404r/override-hub` 的链接复制到客户端的覆写设置。
- **上游原版（mihomo-party-org）** · [ACL4SSR_Online_Full_WithIcon.yaml（Raw）](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/ACL4SSR_Online_Full_WithIcon.yaml)。使用此入口会加载上游规则，其中没有本仓库的 Telegram UDP 兜底。

本仓库定制版为 `电报消息` 增加了 UDP 兜底，覆盖 Telegram 规则集及补充的 4 个 IPv4／IPv6 网段。当前出口不支持 UDP 时，Mihomo 会跳过原规则，再由紧随其后的拒绝规则拦住该流量。策略组显式选择 `DIRECT` 时仍会直连。遇到语音或视频通话失败，可在 `电报消息` 中切到已验证能转发 UDP 的出口，并在连接日志里检查规则和实际出站。此兜底适用于 Mihomo 主覆写，下面的派生配置仍对应生成时的源版本。

`X` 是定制版的独立策略组，候选项和顺序与 `电报消息` 相同，默认跟随 `节点选择`。需要指定单个节点时，可在 `X` 中选 `手动切换`，再到 `手动切换` 组选择节点。内置规则集采用 [ACL4SSR Twitter.list](https://github.com/ACL4SSR/ACL4SSR/blob/master/Clash/Ruleset/Twitter.list) 的域名后缀，覆盖 `x.com`、`twitter.com`、`twimg.com`、`t.co` 及各自的子域。后缀随主覆写更新，省去单独下载规则集。Mihomo 在当前出站不支持 UDP 时会拒绝命中这组域名的 UDP，避免落入通用分流。

- **网络检测**默认跟随 `节点选择`。可单独选地区组、`手动切换` 或 `DIRECT`，用 `ipinfo.io` 查看出口，用 `dnsleaktest.com` 查看浏览器测试报告的 DNS 解析器，再在连接详情核对 `NetworkTest` 和实际出站。规则清单参考 [Perfect-Rules](https://github.com/n0de-sudo/Perfect-Rules/blob/04a2304f5581684f3362083803193b2e4a38f3d5/Clash/rules/network-test.yaml)。
- **Perplexity** 的 `pplx.ai` 短链和 `pplx-res.cloudinary.com` 图片主机随主站走 `AI中转`。客户端缓存了旧规则时，刷新 `AI-Transit` 规则集即可生效。 [MetaCubeX 域名清单](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/classical/perplexity.yaml)
- **meta-ai** 统一分流 `muse.ai`、`meta.ai`、`metaaivm.com`、`metaaiusercontent.com` 及其子域。组内候选项和顺序与 `AI-MIX` 一致，默认跟随 `AI固定出口`。需要锁定单个出口时，在 `meta-ai` 选 `手动切换`，再到 `手动切换` 组指定节点。 [MetaCubeX 域名清单](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/classical/meta-ai.yaml)
- **自动选择**按名称排除形如 `剩余流量：18.5 GB`、`套餐到期：2027-01-31` 的订阅公告。筛选只应用于该测速组，`手动切换` 仍可看到完整节点列表。Stash 将 `exclude-filter` 标为 iOS／tvOS／macOS 5.1+ Beta，可通过策略组成员核对是否生效。 [Stash 策略组文档](https://stash.wiki/proxy-protocols/proxy-groups#过滤与排除节点)

[添加直连规则.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/%E6%B7%BB%E5%8A%A0%E7%9B%B4%E8%BF%9E%E8%A7%84%E5%88%99.yaml)

### sing-box

[ACL4SSR_Online_Full_WithIcon.sing-box.json](https://raw.githubusercontent.com/r404r/override-hub/main/yaml/ACL4SSR_Online_Full_WithIcon.sing-box.json)

由 `ACL4SSR_Online_Full_WithIcon.yaml` 派生的 sing-box 订阅转换模板，策略组、组成员和规则顺序与之一致（不含图标）。它不是可直接运行的配置：需要用 [sing-box-subscribe](https://github.com/Toperlock/sing-box-subscribe) 把订阅节点填入 `{all}`，并按 `filter` 正则分组。例如在其 `providers.json` 中把 `config_template` 设为上面的链接，`emoji` 设为 `0`，`prefix` 留空（地区和 `pure` 筛选依赖原始节点名），`auto_set_outbounds_dns` 留空。节点名不能与 `DIRECT`、`REJECT` 或策略组同名。

- **`pure` 组的判定口径**：`纯净节点`、`纯净节点-USA`、`AI固定出口`、`纯日韩台自动` 四个组要求「节点名**任意位置**含 `pure`」**且**「含对应地区关键词」，两者先后顺序不限 —— `pure-JP-01`、`JP-01-pure`、`hk-pure-JP-01`、`pure日本02` 都算。`pure` 的**前一个字符不能是 ASCII 字母**：这既排除了 `impure`、`unpure`（字面意思相反），也顺带排除了 `USpure`、`日本-JPpure`、`SuperPure-US`、`LosAngelesPure` 这类 `pure` 紧贴前一个英文字母的名字；CJK 在前可以，`东京Pure`、`日本pure` 算。地区关键词一侧保留原有词边界，因此 `pureJP-01`、`pure-USA-01`、`pure-JPN-01` 这类关键词紧贴字母的名字也**不算**。该口径对塔台方案同样适用。
- **注意误收**：判定只看名字，因此机场的套餐名、公告或信息条目里出现 `pure` 且同时含地区关键词时也会被算作纯节点，例如 `纯净-pure套餐-美国`、`官网 purevpn.example.com 日本`。名字含地区词的中转节点（`中转-pure-美国-02`）真实出口也未必在该地区。建议在塔台中开启「过滤订阅节点信息」；Mihomo 侧没有对应开关，请自行确认各 pure 组当前选中的节点。
- **`SPEC节点` 的判定口径**：只有一个条件 —— 节点名**任意位置**含 `-spec-`（不分大小写）。两侧连字符本身就是分隔符，所以不需要额外边界：`pure-spec-JP-01`、`HK-spec-01`、`结尾-spec-` 都算；缺一侧连字符的 `spec-JP-01`、`JP-spec`、下划线写法 `jp_spec_01`、以及把 `spec` 当词根的 `-special-`、`-specimen-`、`respec-` 都**不算**。与 pure 组一样，它也只看名字：机场套餐名或公告里出现 `-spec-` 同样会被收进来。该组同样对塔台方案适用。可以选到它的分组共 22 个（见下面「四个节点组现在能在哪些分组里选到」），它在每个组里都**不占首位**，所有组的默认项不变。其中 `共享服务` 要特别注意：它命中的是验证码、登录、支付等被众多网站共用的域名，在这个组里选 `SPEC节点` 会一并改变所有这些网站的该类请求出口；若订阅里没有 `-spec-` 节点，该组为空并落到 `REJECT`，这些共用域名会**全部连接失败**，表现为各网站的验证码或登录流程卡住，而不是只有某一个站点出问题。
- **`英国节点` 的判定口径**：节点名含 `英国`、`伦敦`、`🇬🇧` 任意一项，或含 `UK`、`GBR`、`London`、`Britain`、`British`、`England`、`United Kingdom` 之一且两侧不紧贴 ASCII 字母（所以 `Ukraine`、`UKR`、`Londonderry` 都**不算**）。**`GB` 不是关键词**：它同时是机场写流量的单位，`剩余流量：100.5GB`、`套餐流量 1024GB/月` 这类信息条目会被当成英国节点并参与测速，因此宁可漏掉 `GB-01` 这种少见写法。与其他地区组一样，它只看名字，中转节点的真实出口未必在英国。该组是 `url-test`，无匹配节点时落 `REJECT`（不直连）。可以选到它的分组有 2 个：`节点选择`、`GLOBAL`，均**不占首位**，两组的默认项不变。**塔台两套方案不含该组**（内置方案的专属分组清单未变），Shadowrocket 配置与 sing-box 模板含该组。
- **`SPEC-ORACLE` 的判定口径**：节点名**同时**满足两条 —— 含 `-spec-`（与 `SPEC节点` 完全同一口径，两侧连字符即分隔符）**且**含 `oracle` 或 `甲骨文`（不分大小写）。两者先后不限：`pure-spec-美国-oraclehost11`、`oracle-spec-02`、`甲骨文-spec-03` 都算；`pure-spec-US-01`（没有 oracle）、`oracle-US-04`（没有 `-spec-`）、`spec-oracle-01`（`spec` 缺一侧连字符）、拼错的 `oracal-spec-05` 都**不算**。因此 **`SPEC-ORACLE` 必定是 `SPEC节点` 的子集**。写法上它与四个 `纯*` 组有一处有意不同：「含 A 且含 B」写成 `(-spec-.*oracle|oracle.*-spec-)` 这种**普通择一**，而不是 `^(?=.*A)(?=.*B).*` 的前瞻 —— 两者在对抗语料上命中集合完全相同，但择一式连 Go 标准库 RE2 都能编译，少一种在不支持环视的引擎上静默失效的可能。该组是 `url-test`，无匹配节点时落 `REJECT`（不直连）。可以选到它的分组共 22 个（见下面「四个节点组现在能在哪些分组里选到」），均**不占首位**，所有组的默认项不变。塔台两套方案**现在含该组**。想自己指定用哪一个 Oracle 节点、不要内核自动换的，见下一条的 `SPEC-ORACLE手选`；只要美国或只要日韩的 Oracle 节点的，见 `SPEC-ORACLE美国` 与 `SPEC-ORACLE日韩`。
- **`SPEC-ORACLE手选` 的判定口径**：与 `SPEC-ORACLE` **完全同一条正则**，成员集合逐个节点相同 —— 区别只有一个：它是 `select`（手动选择），不是 `url-test`。内核不会替你测速，也不会替你换节点；你选中哪个 Oracle 节点，它就一直是那个，直到你自己改。没选过时默认是组内第一个匹配到的节点。用途：`SPEC-ORACLE` 自动挑延迟最低的那个，适合不关心用哪个；`SPEC-ORACLE手选` 适合「我就要走这一个出口」的场合（固定出口 IP、某节点单独开通了什么、排查某个节点）。代价对称：**没有故障切换** —— 你选中的节点挂了，它不会自己换走。
  - **只能在 `节点选择` 里选到它**，其余 48 个分组都不含它，所有分组的默认项不变（`节点选择` 仍默认 `自动选择`，塔台两套方案里是 `♻️ 自动选择`）。它在 `节点选择` 里排在 `SPEC-ORACLE` 之后。
  - 和它的孪生组一样是 `empty-fallback: REJECT`：订阅里没有 `-spec-…oracle` 节点时选中它会**拒绝，不回落直连**。
  - 已用 Mihomo v1.19.31 实测：内核把它报告为 `Selector`（`SPEC-ORACLE` 仍是 `URLTest`），两组成员逐个相同，一个只有 `-spec-` 而没有 `oracle` 的节点**不在**组内，手动指定的节点在等待后仍留在原处，空集时解析为 `REJECT`。
  - 五份文件都有它：Mihomo 覆写、sing-box 模板、塔台两套方案、Shadowrocket 配置。塔台两套方案里它都是手动选择，所以**没有让任何一方的自动测速组变多**。
- **`SPEC-ORACLE美国` 与 `SPEC-ORACLE日韩` 的判定口径**：在 `SPEC-ORACLE` 的两个条件之上再加一个地区条件，三者先后不限。地区关键词**逐字沿用现有的地区组**，没有另立一套，所以这两个组恰好就是集合交集：
  - `SPEC-ORACLE美国` = `SPEC-ORACLE` ∩ `美国节点`
  - `SPEC-ORACLE日韩` = `SPEC-ORACLE` ∩ (`日本节点` ∪ `韩国节点`)
  - 这条等式已用 Mihomo v1.19.31 **实测**，不是由正则推出来的：内核读回的成员集合与两侧交集逐个相同；只有 `-spec-`+`oracle` 而无地区词的节点（如 `pure-spec-oracle-HK-05`）只留在母组；`PLUS` 里藏着 `US` 的诱饵节点**不**算美国；同时含「美国」和「东京」的节点**两个组都在**。沿用现有口径的代价也一并说明：`美国节点` 的关键词含**单字「美」**，所以 `南美`、`美洲` 一类名字同样会被收进 `SPEC-ORACLE美国`；`韩国节点` 的 `Korea` 带词边界，所以 `Korean` 这种写法**不**算韩国。想换口径就得改地区组本身，否则上面的等式不再成立。
  - 两个组都是 `url-test`（与母组同样的测速 URL、300 秒间隔、50 毫秒容差），都是 `empty-fallback: REJECT`：订阅里没有对应地区的 Oracle 节点时**拒绝，不回落直连**，实测确认。
  - **只能在 `节点选择` 里选到它们**，其余 47 个分组都不含它们，排在 `SPEC-ORACLE手选` 之后，所有分组的默认项不变。
  - 五份文件都有它们。塔台原方案里是自动测速（加入这两个组时测速组由 13 个变为 15 个），**内存优化版里改为手动选择**；当前 AI固定出口 改为自动测速后，原方案共 16 个、lite 共 5 个测速组。
  - 写法上有一处与 `SPEC-ORACLE` 不同，是沿用地区口径的后果：地区组的关键词自带 `(?<![A-Za-z])` 环视，所以这两个组的正则**不能被 Go 标准库 RE2 编译**。这不是本组独有 —— 当前 16 个带 `filter` 的分组里已有 11 个如此（含全部地区组与四个 `纯*` 组），加上这两个是 13 个。Mihomo 实测正常；在不支持环视的引擎上会整条失效。
- **四个节点组现在能在哪些分组里选到**：`纯日韩台自动`、`纯净节点-USA`、`SPEC节点`、`SPEC-ORACLE` 已补进原先没有它们的服务组。现在：

  | 节点组 | 可选到它的分组 |
  | --- | --- |
  | `纯日韩台自动` | 22 个：`节点选择`、`电报消息`、`X`、`OpenAI`、`Gemini`、`Claude`、`AI中转`、`共享服务`、`AI-MIX`、`油管视频`、`奈飞视频`、`国外媒体`、`谷歌FCM`、`Google`、`GitHub`、`微软Bing`、`微软云盘`、`微软服务`、`苹果服务`、`游戏平台`、`漏网之鱼`、`GLOBAL` |
  | `纯净节点-USA` | 23 个：上面 22 个再加 `AI固定出口` |
  | `SPEC节点`、`SPEC-ORACLE` | 各 22 个：与 `纯日韩台自动` 上面列出的名单相同，不再包含 `AI固定出口` |

  **`AI固定出口` 现在自动测速**：组名保留，但已由 `select` 改为 `url-test`，300 秒间隔、50 毫秒容差，与 `纯净节点-USA` 使用相同的测速 URL 和 204 状态检查。显式候选只保留 `纯净节点-USA`，删除 `SPEC节点`、`SPEC-ORACLE`，并保留原来的 pure+美国节点正则；因此只在与 `纯净节点-USA` 相同的美区 pure 名称匹配范围内自动选择，不再保证手选后出口保持不动。名字不能证明真实地区或公网 IP，实际出口待真机验证。Mihomo v1.19.31 在没有匹配的美区 pure 节点时，经内层 `纯净节点-USA` 的 `empty-fallback: REJECT` 拒绝连接；外层 `AI固定出口` 仍有该显式成员，不会触发自身的 `empty-fallback`，**不再有 SPEC 备选**；需要 SPEC 出口时，在 OpenAI、Gemini 等业务组手动选 `SPEC节点` 或 `SPEC-ORACLE`。五个 AI 业务组的首项仍为 AI固定出口。派生物同样改为各自的自动测速类型，测速参数保留各端既有映射；Shadowrocket/QX 的空组行为仍待真机验证。

  **Mihomo v1.19.31 的旧选择迁移**：启用 `profile.store-selected` 时，会按组名恢复缓存到 url-test，存活的已选成员会优先于延迟选择。**重新点一次成员会再次固定**，不能用它恢复自动。请在支持的面板使用「解除固定 / 恢复自动」；若面板无此操作，可向自己的外部控制器发送 `DELETE /proxies/AI%E5%9B%BA%E5%AE%9A%E5%87%BA%E5%8F%A3`（按本机设置提供地址与认证），再用同路径 `GET` 确认 `type` 为 `URLTest`、`fixed` 为 `""`，重载后复查。该 DELETE 会清空运行中的固定选择，并在启用选择持久化时把该组缓存写为空；不要把 PUT 选节点当作解除固定。依据：[缓存恢复](https://github.com/MetaCubeX/mihomo/blob/v1.19.31/hub/executor/executor.go#L439-L467)、[优先使用固定成员](https://github.com/MetaCubeX/mihomo/blob/v1.19.31/adapter/outboundgroup/urltest.go#L96-L133)、[解除固定路由](https://github.com/MetaCubeX/mihomo/blob/v1.19.31/hub/route/proxies.go#L150-L160)。这些是源码核对，未替用户清过缓存或操作设备；Stash、Shadowrocket、QX、塔台的选择保存与恢复必须分别验证，不能套用此 API。

  旧缓存若保存的是已移除的 `SPEC节点` / `SPEC-ORACLE` 组，或不再匹配当前正则的 SPEC 单节点，Mihomo 的 `ForceSet` 仍会载入这个名字，但 `fast()` 找不到该成员就走自动计算，不会把被移除的节点重新加入；此时 `fixed` 可能仍显示旧名字，所以仍应解除固定并重载复查。若某 SPEC 单节点的名字同时满足原 pure+美国正则，它仍在合法候选内，缓存会继续优先使用它；它被保留是因为通过名称筛选，和移除两个 SPEC 组不矛盾。这些同样是源码结论，设备结果待验证。

  **有意不加的组**，各有理由：`哔哩哔哩`、`巴哈姆特`、`国内媒体`、`网易音乐` 依赖特定地区解锁，放美区或 SPEC 出口进去只会选错；`全球直连`、`Google直连例外` 是直连语义组；`广告拦截`、`应用净化` 只有 `REJECT`/`DIRECT`；`手动切换` 是手选**节点**的组。

  **其他业务组的插入位置**：此前插在该组第一个地区组之前、且不占首位，默认项未变（`苹果服务` 仍默认 `DIRECT`、`微软服务` 仍默认 `节点选择`，依此类推）。历史 Mihomo v1.19.31 实测覆盖 `苹果服务`、`微软服务`、`游戏平台`、`漏网之鱼` 的四种选择；本次仅移除 AI固定出口 中的两个 SPEC 候选，其他组的类型、成员顺序不变。

  **选中它们的代价**：这四个组都是 `url-test` + `empty-fallback: REJECT`。订阅里没有匹配节点时它们**不回落直连，而是拒绝**。实测：`苹果服务` 选中 `SPEC-ORACLE` 而订阅无 `-spec-…oracle` 节点时，`www.apple.com` 直接落 `REJECT`。所以只在确认订阅里有对应节点时才选；不选则完全不受影响。
- **`共享服务` 的 Datadog 口径与两条新增**：`共享服务` 原本用精确 `DOMAIN` 收 `browser-intake-datadoghq.com`，接不住 Datadog 按区域命名的上报主机 —— `browser-intake-us5-datadoghq.com` 是**平级域名而不是子域**，`DOMAIN` 和 `DOMAIN-SUFFIX` 都匹配不到。现改为一条 `DOMAIN-KEYWORD,datadoghq`，覆盖全部区域前缀与 `.com`/`.eu`；代价是 Datadog 自家控制台 `app.datadoghq.com` 也会进 `共享服务`（此前落 `漏网之鱼`），而 Datadog 的市场站 `datadog.com` 不含该关键词，不受影响。同时新增 `DOMAIN-SUFFIX,siftscience.com`（Sift 反欺诈，登录链路上的共用服务，`api2`/`api3` 这类编号主机所以用后缀形式）。两项都经 Mihomo v1.19.31 实测。
- **`应用净化` 新增一条**：`DOMAIN-SUFFIX,app-ads-services.com,应用净化`，紧跟 `RULE-SET,BanProgramAD` 之后。这是 Google/Firebase 的广告投放域，同族的 `app-analytics-services.com`、`app-measurement.com` 在 `Google.list` 里，唯独它不在任何上游列表里，此前一直落到 `漏网之鱼`。`应用净化` 是 REJECT 组，所以这些请求现在会**连接失败**而不是走代理。
- **`电报消息` 的 IP 补充**：ACL4SSR `Telegram.list` 的 IP 段落后于 Telegram 官方清单（`https://core.telegram.org/resources/cidr.txt`，2026-10-10 取回，其 `last-modified` 为 2021-10-01），官方 14 个段里有 4 个不被它覆盖，因此覆写在 `RULE-SET,Telegram` 之后补了 4 条同策略规则：`91.105.192.0/23`、`185.76.151.0/24`、`2001:b28:f23c::/48`、`2a0a:f280::/32`，都带 `no-resolve`。`no-resolve` 的效果经内核实测：这 4 条**只匹配目标已经是 IP 的连接**，不会为域名触发解析，所以通过域名访问 Telegram 时仍由列表里的 6 条 `DOMAIN-SUFFIX` 决定，域名侧行为完全不变。例外是地址不经解析就已知的情况：若在客户端自己的 `hosts` 里把某域名指到这 4 段内，该域名也会命中这些规则。另外三点**没有**改动，它们属于上游列表而不是本覆写的内容：`95.161.64.0/20` 与 `109.239.140.0/24` 已不在官方清单中（未删除），`91.108.0.0/16` 比官方的六个 /22 宽得多（未收窄），本覆写也没有把 Telegram 规则另建成独立规则集。实际效果请按实测理解：补之前这 4 段落到最后的 `MATCH`，由 `漏网之鱼` 决定；补之后由 `电报消息` 决定。两个组的默认项都是 `节点选择`，所以在默认选择下出口不变，差别出现在把这两个组设成不同出口（或把 `漏网之鱼` 设为直连）的时候。
- sing-box 侧这 4 条是 4 条 `ip_cidr` 路由规则，位置在末尾 `GEOIP,CN` 前那次 `resolve` 动作**之前**，因此与 Mihomo 的 `no-resolve` 同义；策略与域名规则相同，所以下面「fake-ip 域名的 UDP 连接在匹配规则前就已解析」那一条对 Telegram 不产生新的分流差异。
- 使用 sing-box 1.14 配置格式，已用 sing-box 1.14.1 与 sing-box-subscribe `4782237` 验证。入站为 TUN（`auto_route`、`strict_route`；Linux 可自行加 `auto_redirect`）和 `127.0.0.1:7890` mixed。clash_api 监听 `127.0.0.1:9090`，未设 `secret`，CORS 只允许本地来源；使用网页面板时请设置 `secret` 并加入面板来源。`7890` 与 Mihomo Party 默认 mixed 端口相同，两者的 TUN 也会互相冲突，不要同时启用。
- DNS：`geosite-cn`、`geosite-private` 等国内与局域网列表的域名经 223.5.5.5 DoH 返回真实 IP（`nas.lan` 这类局域网主机名公共 DNS 解析不了）。其余域名的 A/AAAA 查询返回 fake-ip（`198.18.0.0/15`、`fc00::/18`，TTL 1 秒），HTTPS/SVCB 查询返回空应答。
- 这些 fake-ip 域名的连接：
  - 按规则直连的 TCP 连接用 223.5.5.5 解析；按规则走代理的 TCP 连接把域名交给节点。
  - UDP 连接，以及未命中列表、需要按 `GEOIP,CN` 判断的连接，先经 `自动选择` 用 8.8.8.8 DoH 解析，再以 IP 发出。
  - 其他类型的查询也经 `自动选择` 用 8.8.8.8 解析。`自动选择` 没有可用节点时，这些解析失败，对应连接直接断开，即使最终会走直连；只有切到 Direct 模式能恢复 UDP，Global 模式不行。
  - 在国内列表中、却被规则分到代理的域名，节点收到的是 223.5.5.5 解析出的 IP。
- 停止 sing-box 后，系统或应用缓存的 fake-ip 会短暂失效；删除 `cache.db` 会重新分配 fake-ip。
- `REJECT` 是指向本机未监听端口的占位出站，用于替代 Mihomo 的 REJECT，所以可能为空的组末尾都会带一个 `REJECT` 选项。筛选不到节点的组、`广告拦截` 与 `应用净化` 会连接失败，而不是回退直连。
- 规则集从 jsDelivr 镜像直连下载（KaringX/karing-ruleset、senshinya/singbox_ruleset、MetaCubeX/meta-rules-dat），并缓存到 `cache.db`；首次启动时镜像不可达会导致启动失败。`BanAD` 内联了 ACL4SSR `70d11f1` 版本的快照，不会自动更新。`Download`、`AI-Transit`、`SharedServices`、`UnBan-Lowercase`、`OneDrive-Process` 也为内联。
- 与 Mihomo 版的已知差异：
  - 不支持 URL-REGEX；Android 包名形式的进程规则不生效。
  - `ProxyGFWlist` 的转换源缺少 `ip138.com`；`OneDrive` 使用 geosite，会多出少量域名，例如 `sharepoint.cn`。
  - 测速不检查 204 状态码；UDP 流量会跳过不支持 UDP 的节点，没有可用节点时落到 `REJECT`。
  - TCP 连接中，IP 规则（最后的 `GEOIP,CN` 除外）只匹配目标已经是 IP 的连接。
  - fake-ip 域名的 UDP 连接在匹配规则前就已解析，所有规则集里的 IP 段都会生效，例如 `WeChat` 包含腾讯云国际 AS132203，`Apple` 包含 `17.0.0.0/8`，还有局域网段。这类 UDP（如 QUIC）可能先被这些规则直连，与同域名的 TCP 以及 Mihomo 的 `no-resolve` 行为不同；解析失败的域名，其 UDP 连接会直接断开。
- 其他：`LocalAreaNetwork` 包含 `100.64.0.0/10`，Tailscale 等 CGNAT 地址会直连；`strict_route` 在 Windows 上可能影响虚拟机网络。

### Shadowrocket（小火箭，iOS）

[ACL4SSR_Online_Full_WithIcon.shadowrocket.conf](https://raw.githubusercontent.com/r404r/override-hub/main/yaml/ACL4SSR_Online_Full_WithIcon.shadowrocket.conf)

由 `ACL4SSR_Online_Full_WithIcon.yaml` 派生的 Shadowrocket 配置文件，48 个策略组、87 条规则（其中 37 条是远程规则集引用）。**域名侧与 Mihomo 版等价**：四类域名规则（`DOMAIN-SUFFIX` 10986、`DOMAIN` 234、`DOMAIN-KEYWORD` 117、`DOMAIN-REGEX` 1）两侧条数相同，135 个回放主机名首个命中的规则与目标策略两侧逐条一致。

- **导入**：Shadowrocket 首页 →「配置」→ 右上 `+` → 粘贴上面的链接（或从「文件」App 导入本地副本），导入后点选使其生效。
- **节点从哪来**：`[Proxy]` 段**故意留空**，文件里不含任何节点、订阅链接或凭证。节点用 Shadowrocket 自己的订阅/手动添加，策略组通过 `policy-regex-filter` 按节点名正则吃到它们 —— `纯净节点`、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE手选`、`SPEC-ORACLE美国`、`SPEC-ORACLE日韩`、各地区组等 21 个组都靠这个机制。**导入后请先确认这些组里确实有节点**；若为空，说明你的节点名与正则不匹配，或需要改用 `<订阅名>,use=true` 的写法。
- **`pure` 与 `-spec-` 的判定口径**与上面 sing-box 一节完全相同（正则从主配置原样搬运），不再重复。
- **与 Mihomo 版的已知差异**（由生成器逐项统计，文件头部也有同样的摘要）：
  - **20 个组失去 `empty-fallback: REJECT`**。Shadowrocket 没有等价物，筛不到节点的组会发生什么**未经验证**。`[General]` 里的 `udp-policy-not-supported-behaviour = REJECT` 只覆盖 UDP，不能替代它。这是与 Mihomo 版最实质的差距。
  - 17 个 `url-test` 组失去 `expected-status: 204`；测速地址去掉了查询串（`url=` 是键值对，值里不能带 `=`）；**测速间隔由 300 秒改为 600 秒**，可能改变重新选点的时机；省电效果待真机验证。
  - IPv6 规则一律写 `IP-CIDR` 而非 `IP-CIDR6`（Shadowrocket 的规则类型表里没有后者）。远程列表里自带的 14 条 `IP-CIDR6` 会被忽略，其中 `LocalAreaNetwork` 的 4 条私网段已在本文件中以 `IP-CIDR` 原样补回，净损失 10 条（`ChinaDomain` 4、`Telegram` 3、`ProxyGFWlist` 3）。
  - 3 个只发布 YAML 形态的规则集换成纯文本源：`GitHub` 与 `OpenAI` 换后条目集合**逐条相同**；`Google` 换成 blackmatrix7 的 Shadowrocket 版，**没有域名条目增减**，差别是 5 条 IP 规则多了 `no-resolve`、6 条 `PROCESS-NAME`（Android/Windows 进程名）被去掉、3 条 `USER-AGENT` 被加上。
  - Shadowrocket 支持而 Mihomo 会丢弃的 9 条 `URL-REGEX` 在这里会生效（迅雷/BT/360 → 全球直连等）；不开 MITM 时它们只能匹配明文 HTTP，实际影响面很小。
  - 去掉了 `GLOBAL` 组（Mihomo 专有，且主配置里没有任何规则引用它）。
  - `MATCH` 写成 `FINAL,漏网之鱼,dns-failed`。`dns-failed` 让本地解析失败的请求仍然交给兜底策略，而不是直接断开 —— Mihomo 侧 fake-ip 本来就不会在匹配阶段遇到解析失败，加这个标记是为了让两侧表现一致。把 `漏网之鱼` 手动设成 `DIRECT` 时该标记失效。
- **`[General]` 是这份文件新加的**（主配置不含 `dns`/`tun` 等段，Mihomo 侧那些值全是内核默认）：`dns-server` 固定为两条国内加密 DNS，因为末尾 `GEOIP,CN` 要靠国内解析结果才能把没有域名规则的国内站点判成直连；`hijack-dns = *:53` 与 Mihomo 默认的全量劫持同立场；`ipv6 = false`；`fallback-dns-server` 与 `block-quic` 留成注释行，需要时自行打开。
- **规则集可达性**：37 个远程规则集中 29 个走 `testingcf.jsdelivr.net`，**8 个走 `raw.githubusercontent.com`**。后者在部分网络下不可达，而 Shadowrocket 没有 Mihomo 那样的本地 provider 缓存；若导入后多数域名都落到兜底组，先查这一项。
- **验证范围**：以上全部来自静态比对与格式取证 —— 规则链逐条取回核对、策略引用闭包检查、与 Mihomo 侧的域名规则逐条等价比对。**没有在 iOS 设备上导入运行过**，因此不对延迟、连通性或分流效果作任何声称。文件由脚本从主配置生成，请勿手改。

### Quantumult X（iOS）

[quantumultx/ACL4SSR_Online_Full_WithIcon.quantumultx.conf](https://raw.githubusercontent.com/r404r/override-hub/main/quantumultx/ACL4SSR_Online_Full_WithIcon.quantumultx.conf)

独立完整配置，节点和订阅在 QX 客户端添加。**本轮 AI 自动测速候选尚无导入结果，导入和分流待真机验证；本轮合入 main 后，raw URL 将提供此自动测速候选，下载后须核对文件哈希**。主线的策略引用修复已合并；`日韩台自动` 保持自动节点测速，使用日本、台湾、韩国节点正则的逻辑或，测三地区中的节点，而非三个区域组当前选中的出口。本轮 `AI固定出口` 也保持自动节点测速，只用原美区 pure 节点正则，不再引用 `纯净节点-USA` 策略。历史成功与失败回报相互矛盾，均不作为已验证结果。导入后必须在 App 中关闭「分流匹配优化」，并确认全部 38 个远程资源加载成功。导入步骤、与主配置的差距和再生方法见 [quantumultx/README.md](quantumultx/README.md)。

### Stash（iOS/macOS）

#### UDP 手选与验收

[stash/udp-verified-outbound.stoverride](https://raw.githubusercontent.com/r404r/override-hub/main/stash/udp-verified-outbound.stoverride)

可选覆写。用 `UDP 已验节点` 手选组处理 Telegram 规则集、主覆写补充的 4 个 Telegram 网段，以及 `Epic`、`Origin`、`Sony`、`Steam`、`Nintendo` 五个规则集命中的 UDP。TCP 继续走主覆写。游戏服务器或 Telegram 点对点通话的 IP 可能不在这些规则里，按连接详情判断实际命中范围。

1. **先测节点再填名单。** 用原配置和单个固定节点做一次真实 UDP 收发，例如 Telegram 中继语音双向有声音，且连接详情里确实有 UDP。URL 延迟测速只测 HTTP。下载覆写，在本地 `proxies` 中写入已通过测试的节点原名，并保留首项 `REJECT`。订阅通过 `proxy-providers` 供节点时，可在该组增加 `use` 和只匹配通过测试节点原名的 `filter`，保留显式的 `REJECT`。启用后在组内点选已验节点。没有点选可用节点时，默认选择 `REJECT`。 [Stash 策略组](https://stash.wiki/proxy-protocols/proxy-groups) · [Stash 延迟测试](https://stash.wiki/proxy-protocols/proxy-benchmark)
2. **核对覆写顺序。** 把它放在主覆写下方，让这些 UDP 规则在整合后排到主规则之前。先确认现有直连例外、广告拦截等规则有没有与它重叠。如果重叠，删除本覆写中对应范围，或将需要优先的例外放到这组规则之前。仅需语音或游戏时，可在本地删掉另一类规则。 [Stash 覆写合并顺序](https://stash.wiki/configuration/override)
3. **验收 UDP 入站。** 用「规则」模式启动 Stash 隧道，发起一条新语音或游戏会话。确认连接详情有 `UDP`、预期规则、最终节点和双向流量。没看到记录时，先查 Stash 隧道是否接管了该流量。有双栈网络时，分别用实际 IPv4、IPv6 UDP 目标验证。IPv6 字面地址流量要进 Stash 隧道时，按需启用 `Tunnel IPv6 路由`。开始新会话后，再手选 `REJECT` 检查同一范围的 UDP 会被拦下，测完切回已验节点。 [Stash 连接详情](https://stash.wiki/en/features/http-api#connections) · [Stash IPv6](https://stash.wiki/faq/ipv6-compatible)
4. **对照同域名的 TCP 和 UDP。** 用同一个已验节点，在同一主机分别发起 HTTP/2 和 HTTP/3，比较连接详情的目标、命中规则和最终出站。若 UDP 只显示 IP 并走了不同策略，先查 DNS 记录与 Fake IP 映射。仍缺域名时，在测试设备上对照启停 Stash 的「嗅探域名」，每次重新建立连接。Mihomo 可在客户端现有 `sniffer` 中启用 `QUIC`、设置 `ports: [443]` 和 `override-destination: false`。从纯 IP 流量恢复域名时还需 `parse-pure-ip: true`。已有嗅探项目可一起保留。 [Stash DNS](https://stash.wiki/features/dns-server) · [Stash HTTP 引擎](https://stash.wiki/http-engine/intro) · [Mihomo 嗅探](https://wiki.metacubex.one/config/sniff/)

回滚时停用这份覆写，关闭该测试会话后重新连接。

#### 按域名限制 UDP/443

[stash/block-quic-by-domain.stoverride](https://raw.githubusercontent.com/r404r/override-hub/main/stash/block-quic-by-domain.stoverride)

可选覆写。先在同一节点确认某个主机的 HTTP/3 反复失败而 HTTP/2 可用，再把本地副本里的示例域名 `example.com` 换成该主机名。每个主机一条，只有明确需要拦子域时才用 `DOMAIN-SUFFIX`。规则仅匹配指定主机的 UDP/443。若连接只显示 IP，先按上一步恢复域名识别。把此覆写放在主覆写和 UDP 手选覆写下方，使这条规则排在前面。停用下方的全局 `Block QUIC` 覆写后，再检查指定主机的 UDP/443 被拒、TCP 可用，且其他主机未命中此规则。回滚时停用此覆写。

Stash 官方文档说明，代理默认拦截 QUIC。若要做 HTTP/3 正常转发的对照测试，可在测试节点的本地定义里设置 `block-quic: off`，并用连接详情确认实际发出了 HTTP/3。Mihomo 可把相同的域名规则放在客户端 `rules` 中对应业务规则之前。 [Stash 代理协议](https://stash.wiki/proxy-protocols/proxy-types) · [Stash 分流规则](https://stash.wiki/rules/rule-types) · [Mihomo 分流规则](https://wiki.metacubex.one/config/rules/)

#### 全局限制 UDP/443

[stash/block-quic.stoverride](https://raw.githubusercontent.com/r404r/override-hub/main/stash/block-quic.stoverride)

Stash 专用覆写（`.stoverride`），只做一件事：拒绝 UDP/443，让 HTTP/3 回落到 TCP。与 `ACL4SSR_Online_Full_WithIcon.yaml` 独立，两者可同时启用。

- **导入**：在 Stash 中添加远程覆写，粘贴上面的链接；随后在订阅/配置的覆写列表里启用它。
- **必须放在主覆写的下方**。Stash 的覆写「按照从上到下的顺序依次覆盖」，而同名数组「会插入到原数组前面」，所以越靠下的覆写其规则在合并后越靠前。放到主覆写上方，这条规则就会落在主覆写末尾的 `MATCH,漏网之鱼` 之后，永远不命中，而且界面上不报错。启用后请在 Stash 的规则页确认它排在第一条。
- **它不只影响代理流量**：所有目的端口为 443 的 UDP 都被拒，国内直连的 QUIC（B 站视频、部分 DoH3、iCloud 专用代理）同样受影响；它还排在主覆写的 `RULE-SET,LocalAreaNetwork,DIRECT` 之前，所以**局域网内的 UDP/443 也会被拒**（实测 `192.168.1.1:443` 落 REJECT，而 `192.168.1.1:53` 仍直连）。Stash 官方 FAQ 的示例是把 QUIC 拒绝放在 `GEOIP,CN,DIRECT` 之后、只针对代理流量；文件末尾的注释里给了对应的 `NOT,((GEOIP,CN))` 版本，以及一条放过私网段的版本（`GEOIP,CN` 救不了局域网 —— 私网地址不属于 CN）。
- **用 `REJECT` 而不是 `REJECT-DROP`**：官方规则文档写明前者「立即返回错误」、后者「静默丢弃」。要让应用尽快放弃 QUIC 改走 TCP，需要的是立即失败。
- 文件末尾另有两条注释选项：`no-track`（隐藏被拒连接，避免连接列表刷屏，建议确认规则生效后再加）、`pre-matching`（Stash iOS/tvOS 3.7+、macOS 4.4+ 的 Beta 特性，UDP 首包直接回 ICMP 端口不可达，回落更快，且不受上面的顺序问题影响；低版本行为未验证）。
- **若节点本身是 Hysteria2 / TUIC 这类基于 UDP/443 的协议**，启用后请确认节点仍可用。Clash 系内核通常不把自己拨号的出站送进规则引擎，但这一点在 Stash 上未经验证。
- **验证范围**：规则语法与语义在 Mihomo v1.19.31 真内核上实测通过（UDP→:443 命中 `AND((Network,udp) && (DstPort,443))` 落 REJECT，UDP→:53 不受影响，`mihomo -t` rc 0）；Stash 侧的判定全部来自官方文档原文（覆写页 2026-10-14、规则类型页 2026-08-25），**没有在 iOS/macOS 设备上运行过**，不对延迟、连通性或省电作任何声称。
- 回滚：在 Stash 中停用该覆写即可，不影响主覆写。

[stash/adblock-enhance.stoverride](https://raw.githubusercontent.com/r404r/override-hub/main/stash/adblock-enhance.stoverride)

Stash 专用去广告增强覆写。主覆写已有 BanAD + BanProgramAD，本文件只补它缺的三组规则集（AWAvenue 秋风去广告、BanEasyListChina、BanEasyList），并带两条定点拦截；全部走主覆写的「广告拦截」策略组（默认 `REJECT`，误杀时在组里切 `DIRECT` 即可放行）。纯规则覆写，无 MITM、无脚本、不改 DNS。

- **导入**：在 Stash 中添加远程覆写，粘贴上面的链接并启用；或下载文件后从文件导入。规则默认插入主覆写 rules 最前面，广告域名在命中 `MATCH` 之前先被拦。
- **定点拦截的来历**：2026-11-22 用真浏览器拆解 UU看书章节页（`uukanshu.cc/book/27529/17863013.html`）实测——正文前两块广告均为外部广告网络的 iframe，大图位来自 `political-effort.com`（轮换创意），BTC 位来自 A-Ads（`acceptable.a-ads.com` 投放、`click.a-ads.com` 跳转、`static.a-ads.com` 素材），正文是本站纯文本，与广告域名完全分离，所以只拦这两个域名后缀不影响正文与翻页。
- **验证范围**：2026-11-22 在 iPhone 的 Stash 上实测导入成功，UU看书章节页广告消失、正文正常显示（机主实测回报）。这是网络层拦截：广告改用本站域名内嵌投放时拦不干净，需另配浏览器内容拦截器（元素隐藏）。
- 回滚：在 Stash 中停用该覆写即可，不影响主覆写。

### 塔台（Tower）

[ACL4SSR_Online_Full_WithIcon.tower.ini](https://raw.githubusercontent.com/r404r/override-hub/main/yaml/ACL4SSR_Online_Full_WithIcon.tower.ini)

[塔台](https://github.com/pengchujin/tower)规则方案（subconverter INI 语法），以塔台内置的“ACL4SSR 全分组”（ACL4SSR `75f0101`）为底：内置规则一行未改，内置分组的内容除下面列出的 13 个选择组新增可选项外保持原样，仅分组的列出顺序被重排。在此基础上只插入 `ACL4SSR_Online_Full_WithIcon.yaml` 的专属规则，并追加以下专属分组：`纯净节点`、`纯净节点-USA`、`AI固定出口`、`OpenAI`、`Gemini`、`Claude`、`AI中转`、`AI-MIX`、`共享服务`、`Google`、`Google直连例外`、`GitHub`、`日韩台自动`、`纯日韩台自动`、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE手选`、`SPEC-ORACLE美国`、`SPEC-ORACLE日韩`。

- **导入**：在塔台“规则方案”中通过上面的链接或复制文本导入，节点来自塔台里的订阅。导入时塔台会下载全部规则列表，任一下载失败都会中止导入；其中 ACL4SSR 列表使用 raw.githubusercontent.com 固定版本，网络受限时请在可访问 GitHub 的环境下导入。
- **沿用塔台内置方案的部分**（与 Mihomo 覆写不同）：
  - 组名带 emoji；地区组正则较宽松；
  - `Ⓜ️ 微软服务` 默认直连，并使用 ACL4SSR 的 Microsoft 列表；
  - `🎥 奈飞视频` 默认 `🎥 奈飞节点`；
  - 没有 `GLOBAL` 组；保留 `💬 Ai平台`，但 AI 域名会先被专属规则匹配；
  - 地区组筛选不到节点时会被塔台改为直连。
- **失败即拒绝**：`纯净节点`、`纯净节点-USA`、`日韩台自动`、`纯日韩台自动`、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE手选`、`SPEC-ORACLE美国`、`SPEC-ORACLE日韩` 以 `REJECT` 结尾，保证没有匹配节点时被拒绝而不是直连；sing-box 中 `REJECT` 是 `block` 出站。`日韩台自动` 直接按严格的日本、台湾、韩国节点名正则测速，不再嵌套内置地区组，因为塔台会把没有节点的地区组改为直连。`纯日韩台自动` 在此之上再要求节点名**含有** `pure`，正则与 Mihomo 覆写中的同名组一致。`SPEC节点` 只按一个条件筛选：节点名**含有** `-spec-`（两侧连字符即分隔符，无需额外边界）。
- **追加的可选项**：`🚀 节点选择` 的第二、三项为 `日韩台自动` 和 `纯日韩台自动`，末尾加了两个 pure 组、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE手选`、`SPEC-ORACLE美国` 与 `SPEC-ORACLE日韩`；`🌍 国外媒体`、`📹 油管视频`、`📢 谷歌FCM` 末尾加了 `纯日韩台自动`、两个 pure 组、`SPEC节点` 与 `SPEC-ORACLE`；`📲 电报消息`、`🎥 奈飞视频`、`Ⓜ️ 微软Bing`、`Ⓜ️ 微软云盘`、`Ⓜ️ 微软服务`、`🍎 苹果服务`、`🎮 游戏平台`、`🐟 漏网之鱼` 末尾加了 `纯日韩台自动`、`纯净节点-USA`、`SPEC节点` 与 `SPEC-ORACLE`；`💬 Ai平台` 的首项加了 `AI固定出口`（该组默认项因此变为 `AI固定出口`）。专属分组 `共享服务`、`OpenAI`、`Gemini`、`Claude`、`AI中转`、`AI-MIX`、`AI固定出口`、`Google`、`GitHub` 整体由 Mihomo 覆写派生，成员与覆写一致，不是内置组。内置组一律是**追加**而不是插入，所以它们的新成员都排在最末，而 Mihomo 覆写里这几项排在地区组之前 —— 两边成员集合相同，只有列出顺序不同，**内置组的默认项全部未变**。
- **`📲 电报消息` 的 IP 补充**：在内置的 Telegram 列表行**之后**插入了 4 条内联 IP 规则（官方清单中该列表未覆盖的 4 个段，见上文 sing-box 一节），策略为内置组 `📲 电报消息`；内置行本身仍是一行未改。塔台导出 sing-box 时会丢弃 `GEOIP`、进程名、`URL-REGEX`、`IP-ASN`，但**保留 `IP-CIDR` 与 `IP-CIDR6`**，所以这 4 条在导出产物中仍然存在。
- **分组顺序**：`🚀 节点选择`、`🚀 手动切换`、`♻️ 自动选择` 在最前，其后是 AI 相关组，再是其他服务组与直连/拦截组，节点类分组（地区、pure、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE手选`、`SPEC-ORACLE美国`、`SPEC-ORACLE日韩`、奈飞、`日韩台自动`、`纯日韩台自动`）排在最后。顺序只影响列表显示。
- **`💬 Ai平台`**：保留内置分组与其两条规则。它的两个列表共 52 条规则，其中 51 条会先被前面的专属规则匹配；已知例外是 `challenges.cloudflare.com` 的子域（专属规则用的是精确域名，内置列表用的是后缀），这类请求仍由 `💬 Ai平台` 处理，没有 pure 节点时会被拒绝。
- **导出 sing-box 时**：
  - 打开塔台导出页高级选项里的“优先使用规则集”后，塔台**内置的那 32 个 ACL4SSR 列表**会换成预编译规则集（sing-box 启动时下载）；该开关默认关闭，关闭时所有列表都会内联进配置。
  - 进程名、URL-REGEX、IP-ASN 规则会被丢弃。`GEOIP,CN` 也会被丢弃，因此在它前面加入了 MetaCubeX 的国内 IP 列表 `geo/geoip/classical/cn.yaml`（9741 条，含 IPv4 与 IPv6）。没有它时，按 IP 发起、嗅探不到域名的国内连接（微信自有协议就是这样）会被送去代理，表现为微信提示网络不稳定。
  - 该列表不在塔台内置的 32 个列表中，所以导出 sing-box 时，无论“优先使用规则集”开或关都会内联进配置，不依赖这个开关。它与 Mihomo geodata 模式下 `GEOIP,CN` 的数据同源（已比对 `geoip.dat` 的 CN 段，9741 条完全一致）。
  - 导出到 Clash、Surge 等目标时这一行是冗余的：这些客户端本来就保留 `GEOIP,CN`，各自使用自带的数据库。另外该列表的 IPv6 条目写作 `IP-CIDR` 而非 `IP-CIDR6`，Surge、Loon、Quantumult X 可能忽略或报错；Clash 系与 sing-box 不受影响。
  - 体积：导出 sing-box 时，开启“优先使用规则集”的 lite 由约 146 KB 增至约 379 KB，默认关闭时由约 225 KB 增至约 458 KB。本机模拟（120 节点）显示内存增加约 1 MiB 量级，与多次运行的波动同量级。
  - 该列表的地址未固定版本，跟随上游更新；导入时塔台会下载它（任一列表下载失败会中止导入）。导出 Clash 系目标并开启“优先使用规则集”时，它会成为一条每天自动更新的远程规则集。
- **代理集合**：为 Clash、Surge、Loon、Quantumult X、Egern 导出时不要开启塔台的“代理集合”，否则以 `REJECT` 结尾的那 9 个组（`纯净节点`、`纯净节点-USA`、`日韩台自动`、`纯日韩台自动`、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE手选`、`SPEC-ORACLE美国`、`SPEC-ORACLE日韩`）会把 `REJECT` 排在订阅节点之前；sing-box 导出不受影响。
- **分组选择会被记住**：sing-box 按组名保存手动选择，并可能在不同配置之间沿用。导入后请在 sing-box 的分组页确认 `🐟 漏网之鱼`、`🚀 节点选择` 和各 AI 组的当前选择，特别是之前用过同名分组的配置时。
- **验证范围**：按塔台 1.0.21 源码，在本机用模拟塔台行为的脚本和 sing-box 1.14.1 验证；未在塔台 App 中实际导入和导出。

#### 塔台内存优化版

[ACL4SSR_Online_Full_WithIcon.tower-lite.ini](https://raw.githubusercontent.com/r404r/override-hub/main/yaml/ACL4SSR_Online_Full_WithIcon.tower-lite.ini)

由上面的塔台方案派生，供 iOS 上 sing-box 内存紧张时使用。iOS 的 sing-box 网络扩展内存上限为 50 MB，启动时、每次网络切换时，以及内存告警触发网络重置时，所有自动测速组都会同时测试各自的节点。

- **与原方案的差异**：
  - `🇭🇰 香港节点` 等 6 个地区组、`纯净节点`、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE美国` 与 `SPEC-ORACLE日韩` 改为手动选择（`SPEC-ORACLE手选` 两套方案里本来就是手动选择，不在此列），不再自动测速，默认为组内第一个匹配的节点，没有故障切换。无节点时这三个非地区组仍为 `REJECT`，地区组仍会被塔台改为直连。
  - 当前自动测速组从原方案的 16 个减为 5 个：`♻️ 自动选择`、`纯净节点-USA`、`日韩台自动`、`纯日韩台自动`、`AI固定出口`。本次 AI固定出口 自动化使 lite 从 4 个增为 5 个，增加的测速与内存代价**待真机验证**。`SPEC节点`、`SPEC-ORACLE`、两个 SPEC 地区细分组及 `纯净节点` 在 lite 里仍为手动选择；AI固定出口 已不再包含两个 SPEC 组。其他组成员顺序未变，但 AI 业务默认链中的 AI固定出口 现在允许按测速切换；空组和选择缓存的真实行为待设备验证。
  - `📺 巴哈姆特` 默认的 `🇨🇳 台湾节点` 从自动测速变为该组第一个节点。
  - ACL4SSR `ProxyGFWlist` 换为 `ProxyLite`：`ProxyGFWlist` 中有、`ProxyLite` 中没有的约 5,500 个域名改由最后的 `🐟 漏网之鱼` 决定，默认同样走 `🚀 节点选择`。如果 `🐟 漏网之鱼` 被选为直连，这些域名也会直连。约 20 个同时在国内列表中的域名改为直连。
- **导入后请检查**：
  - 地区组沿用塔台内置的宽松正则，并且不区分大小写，第一个匹配的节点可能是“剩余流量”之类的信息节点，或名字里碰巧带 US、台等字样的其他地区节点。**四个 pure 组、`SPEC节点`、`SPEC-ORACLE`、`SPEC-ORACLE手选`、`SPEC-ORACLE美国` 与 `SPEC-ORACLE日韩` 同样如此**：它们只看名字 —— pure 组看有没有 `pure` 和地区关键词，`SPEC节点` 看有没有 `-spec-`，`SPEC-ORACLE` 还要同时含 `oracle`/`甲骨文`；套餐名或公告条目命中后，在本方案里 `纯净节点` 与 `SPEC节点` 都是 `select`、默认取组内第一个匹配项，可能直接落在信息条目上。建议在塔台中开启“过滤订阅节点信息”，导入后在 sing-box 分组页确认各地区组与各 pure 组的当前节点。
  - sing-box 按组名记住手动选择，从原方案切换过来时，原来的选择可能沿用。
- **效果**：在 Linux 上用 sing-box 1.14.1 模拟 120 个节点、GOGC 与 iOS 相同（Go 内存上限按 50 MiB，iOS 为 40 MiB），启动时进程内存峰值约减少 4 MiB；节点更少时减少得更少。这不是 iOS 实测，实际效果以设备为准。导出的 sing-box 配置约为原方案的四分之三（开启“优先使用规则集”时本机实测 368 KiB vs 503 KiB）——早先“约为一半”的说法基于 2026-09-20-001 的体积，此后两套方案都内联了约 233 KB 的国内 IP 列表，比例已经变了。
- **可能的其他因素**：订阅节点数量、自动测速组中的 Hysteria2/TUIC 等 QUIC 节点，影响大小尚未测量。如需定位，可在 sing-box App 的“工具 → 内存不足报告”（OOM Report）中导出报告；分享时请关闭“附带配置”（With Configuration，含节点凭证）。
- 若不需要 `日韩台自动` 或 `纯日韩台自动`，删掉其中任一个可各少一个测速组（早先对 `日韩台自动` 的模拟中约减少 2 MiB；`纯日韩台自动` 的代价未单独测量）。

### JavaScript

[布丁狗的订阅转换.js](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.js)

[防止dns泄露(雾).js](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E9%98%B2%E6%AD%A2dns%E6%B3%84%E9%9C%B2(%E9%9B%BE).js)

### 开发说明

仓库约定见 [AGENTS.md](AGENTS.md)，Claude Code 入口见 [CLAUDE.md](CLAUDE.md)。
