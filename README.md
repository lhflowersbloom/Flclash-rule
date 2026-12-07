# FlClash 手机端配置 · 去广告优先

> 一份 YAML 解决四件事：**拦截广告、少误杀、常用服务分流、手机端省电。**
> 适配 FlClash（Android / 桌面端）及任意 Mihomo / Clash Meta 内核客户端（iOS 可用 Stash / Clash Mi 等）。

| 内核要求 | 规则集格式 | 校验状态 |
|---|---|---|
| Mihomo ≥ 1.19（FlClash ≥ 0.8.85） | 主体 `mrs` 二进制 + `ads-app` 文本 | Mihomo v1.19.34 实测通过（0 error） |

## 文件说明

```text
.
├── config-rule.yaml   # 主配置：只需改 1 行订阅链接，导入即可用
├── my-ad.yaml         # 自定义补充拦截清单（可选，默认未启用）
└── README.md          # 本文档
```

## 快速上手

1. **改订阅**：打开 `config-rule.yaml`，把最上面的 `Airport1.url` 换成你的 **Clash 格式** 订阅（有第二个订阅时取消 `Airport2` 注释即可；非 Clash 订阅需先用 subconverter 转换）。
2. **导入 FlClash**：
   - **推荐（导入文件）**：下载 `config-rule.yaml` → FlClash **配置** → **+** → **导入文件** → 点击卡片激活。
   - **链接导入**：`https://fastly.jsdelivr.net/gh/lhflowersbloom/Flclash-rule@main/config-rule.yaml`（同步更新方便，但更新会覆盖你的订阅链接，仅建议熟悉编辑配置时使用）。
3. **更新规则集与订阅（首次必做）**：配置卡 **⋮** → 先点 **更新规则集**（等 20~60 秒）→ 再点 **更新订阅**。之后每 24 小时自动更新。
4. **开代理**：主界面切到 **规则** 模式，打开代理开关（TUN 已默认开启），进 **代理** 页确认 `🚀 节点选择` 与 `⚡ 自动选择` 非空。

## 广告拦截与误杀排查

所有广告规则统一指向 **`🛡️ 广告拦截`**（默认 `REJECT`）：

- **遇到 App 登录 / 支付 / 推送异常**：把 `🛡️ 广告拦截` 临时切到 `DIRECT` 验证；切完恢复正常就是广告规则误杀（测完记得切回 `REJECT`）。
- **精准加白**：FlClash **日志** 切到 `info` → 复现问题 → 搜 `REJECT` 找到被拦域名 → 加到 `config-rule.yaml` 顶部的「兼容白名单」段（`DOMAIN-SUFFIX,xxx.com,DIRECT`）并重新加载。
- **已预置白名单**：微信/微信支付（`weixin.qq.com`、`res.wx.qq.com`、`wechat.com`、`tenpay.com`、`wechatpay.com`、`mmbiz.qpic.cn`、`mmbiz.qlogo.cn`）、支付宝（`alipay.com`、`alipayobjects.com`）、`mybank.cn`、`12306.cn`，以及境外风控/人机验证（`online-metrix.net`、`hcaptcha.com`、`challenges.cloudflare.com`）。

### 拦截来源（4 层叠加）

| 规则集 | 上游 | 覆盖重点 | 规则数 |
|---|---|---|---|
| `ads-anti` | [DustinWin/ruleset_geodata](https://github.com/DustinWin/ruleset_geodata) `ads.mrs`（含 [anti-AD](https://github.com/privacy-protection-tools/anti-AD)） | 中文站点 / 国内 App 广告主力 | 约 10.6 万 |
| `ads-awa` | [AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) | App 开屏、信息流、广告 SDK 补充 | 约 980 |
| `ads-meta` | [MetaCubeX geosite](https://github.com/MetaCubeX/meta-rules-dat) `category-ads-all` | 国际广告 / 追踪域名兜底 | 约 910 |
| `ads-app` | [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) `BanProgramAD`（应用净化） | 国内 App 开屏、激励视频、广点通素材 | 约 1,010 |

> **为什么部分 App 内广告拦不干净？**
> 规则层只能按**域名**拦截，能清掉广点通、穿山甲、百度联盟等第三方广告 SDK 请求与素材 CDN（如 `pgdt.gtimg.com`）；但像酷安这类把广告和正常内容放在同一个接口（`api.coolapk.com`）下发的 App，或走硬编码 IP / 自带 DoH 的广告，Clash / Mihomo 内核无法在不破坏业务的前提下拦截（这类需靠支持 HTTPS MITM 改写的客户端或 GKD 等跳过工具）。

## 分流逻辑与策略组

规则按从上到下顺序匹配：

```text
0. 兼容白名单（微信 / 支付宝 / 12306 / 风控验证码…）
1. 私有地址与局域网（DIRECT）
2. 广告拦截（4 层 → 🛡️ 广告拦截）
3. 服务分流：AI / YouTube·Netflix·Spotify / Google / Telegram / TikTok / GitHub / 微软·OneDrive / Apple
4. 地域兜底：非中国域名 → 代理；中国域名与 IP → 直连
5. 剩余流量 → 🐟 漏网之鱼
```

| 策略组 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `🚀 节点选择` | 手动 | `⚡ 自动选择` | 全局出口 |
| `⚡ 自动选择` | 自动测速 | — | 全部有效节点择优，`lazy: true` 省电 |
| `🛡️ 广告拦截` | 手动 | `REJECT` | 拦截总开关 |
| `🤖 AI 服务` | 手动 | `🚀 节点选择` | ChatGPT / Claude / Gemini，可手动切 US / TW / JP |
| `📺 国际流媒体` | 手动 | `🚀 节点选择` | YouTube / Netflix / Spotify |
| `🍀 Google` | 手动 | `🚀 节点选择` | 搜索、Play 服务、登录链路 |
| `📲 Telegram` | 手动 | `🚀 节点选择` | 可按需固定地区 |
| `🎵 TikTok` | 手动 | `🚀 节点选择` | 建议手动切 US / TW / SG / JP |
| `Ⓜ️ 微软服务` | 手动 | `DIRECT` | 微软、OneDrive、Xbox |
| `🐟 漏网之鱼` | 手动 | `🚀 节点选择` | 未命中任何规则的流量 |
| `🇭🇰 🇹🇼 🇯🇵 🇸🇬 🇺🇸 🌍` | 手动 | 自动归类 | 按节点名自动分 5 大地区，其余全部归入 `🌍 其他节点` |

> **为什么服务组默认都指向 `🚀 节点选择`？** 防止机场缺少某地区节点导致地区组为空、对应服务直接断网。需要固定地区（如 AI / TikTok 避开香港）时手动切换即可。

## 自定义扩展

- **加分流/白名单规则**：写在 `config-rule.yaml` 的 `rules:` 段（白名单放最顶部，分流按优先级插入）：
  ```yaml
  - DOMAIN-SUFFIX,example.com,🚀 节点选择   # 走代理
  - DOMAIN-SUFFIX,example.cn,DIRECT         # 直连
  - IP-CIDR,1.2.3.0/24,DIRECT,no-resolve    # 网段直连
  ```
- **启用自定义广告清单 `my-ad.yaml`**：
  1. 在 `my-ad.yaml` 按 `behavior: domain` 格式写入域名（**`+.` 前缀表示匹配域名及所有子域名**，不带 `+.` 仅精确匹配根域名）：
     ```yaml
     payload:
       - "+.ads.example.com"
     ```
  2. 在 `config-rule.yaml` 取消 `rule-providers` 里的 `ads-custom` 注释（非本仓库作者请换成自己 Fork 的 URL，或改为 `type: file, path: ./my-ad.yaml`）以及 `rules:` 广告段的 `- RULE-SET,ads-custom,🛡️ 广告拦截` 注释，保存后更新规则集。

## 性能设计 & 与 JS 覆写脚本的区别

- **手机端省电设计**：主体规则集用 `mrs` 二进制（加载快、内存低）、`find-process-mode: "off"` 关闭常驻进程扫描、`lazy: true` 按需测速、`interval: 86400` 每天更新一次、规则集默认 `proxy: DIRECT`（节点全挂也能更新）。
- **与社区 `.js` 覆写脚本的区别**：运行时转发性能完全一致（都是同一个 Go 内核）。完整 `.yaml` 的优势是标准格式、启动直接解析、不依赖客户端脚本 API 版本；代价是换机场需要改 `Airport1.url` 一行。

## 常见问题

- **规则集更新失败？** 把 URL 里的 `fastly.jsdelivr.net` 换成 `cdn.jsdelivr.net`；若仍失败，将 `rule-anchor` **和** `ads-app` 中的 `proxy: DIRECT` 均改为 `proxy: 🚀 节点选择`。
- **导入后节点为空？** 检查 `Airport1.url` 是否已替换为自己的 **Clash 格式** 订阅，再点「更新订阅」。
- **日志怎么快速定位问题？**
  - `dial ... refused / timeout` → 规则命中正常，是所选节点不可用；
  - `match Match/` 掉进漏网之鱼 → 规则集未下载成功；
  - `DNS failed` → 节点或 DNS 异常，与分流规则无关。
- **想按 App（进程）分流？** 将 `find-process-mode` 改为 `strict`，再加 `PROCESS-NAME,包名,策略组`（Android 部分机型可能读不到进程名）。

## 致谢与免责

- **上游项目**：[yudong820/Flclash-rule](https://github.com/yudong820/Flclash-rule)（参考 [qichiyuhub](https://github.com/qichiyuhub)）、[anti-AD](https://github.com/privacy-protection-tools/anti-AD)、[AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)、[ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)、[MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)、[DustinWin/ruleset_geodata](https://github.com/DustinWin/ruleset_geodata)、[wwqgtxx/clash-rules](https://github.com/wwqgtxx/clash-rules)、[Wuzhenshi8874/flclash-v-series](https://github.com/Wuzhenshi8874/flclash-v-series)
- **工具与协作**：[WorkBuddy](https://www.workbuddy.cn)、[DeepSeek](https://www.deepseek.com)（DeepSeek-V4.1-Flash）
- **免责声明**：本仓库仅提供客户端分流配置，不提供任何代理服务或节点。请遵守所在地区法律法规。
