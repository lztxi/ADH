# 🛡️ ADH-AD 广告过滤规则

> 每 12 小时自动合并 8+ 个主流上游广告过滤源，去重后输出三种格式。
> 只包含**整域规则**，可直接用于 DNS 层过滤，不会误杀正常请求。

## 📊 规则统计

| 项目 | 本次 | 上次 | 变化 |
|------|------|------|------|
| 🕐 更新时间 | 2026-12-15 08:58 UTC | 2026-12-14 | - |
| 📦 黑名单域名 | 238,050 | 236,053 | 📈 +1,997 (+0.85%) |
| 🎯 白名单域名 | 126 | 126 | 无变化 |
| 📋 上游来源 | 8 个 | - | - |
| ⏱️ 构建耗时 | 20.1s | - | - |

> 💡 黑名单本次变化 **1,997** 条规则（新增拦截）。

## 📥 订阅链接

| 客户端 | 订阅地址 |
|--------|----------|
| AdGuard Home | `https://raw.githubusercontent.com/lztxi/ADH/release/adguardhome.txt` |
| dnsmasq / 路由器 | `https://raw.githubusercontent.com/lztxi/ADH/release/dnsmasq.conf` |
| Clash / Mihomo | `https://raw.githubusercontent.com/lztxi/ADH/release/clash.yaml` |

**AdGuard Home 添加路径**：筛选器 → DNS 过滤 → 添加过滤器 → 粘贴上面的链接 → 保存。

## 📋 上游来源明细

| 名称 | 黑名单 | 白名单 | 大小 | 状态 |
|------|--------|--------|------|------|
| 秋风（适配路由器） | 977 | 0 | 23.2KB | ✅ |
| 大萌主（轻量去除色情 / 悬浮广告） | 4,517 | 4 | 127.0KB | ✅ |
| cjx-annoyance（弹窗 / 跳转 / 自我推广） | 115 | 0 | 55.0KB | ✅ |
| EasyPrivacy（隐私保护 / 跟踪器） | 43,670 | 4 | 1.5MB | ✅ |
| AdGuard 中文 | 5,913 | 11 | 743.1KB | ✅ |
| anti-AD（中文区主要规则） | 95,606 | 107 | 2.0MB | ✅ |
| I-Don't-Care-About-Cookies | 81 | 0 | 755.5KB | ✅ |
| AdGuard DNS Filter（DNS 层拦截广告 / 跟踪器 / 恶意软件） | 205,070 | 11 | 5.0MB | ✅ |

## 🔐 产物校验和

订阅拉取异常时，可用以下 SHA256 校验文件是否被截断或篡改：

| 文件 | SHA256 |
|------|--------|
| `adguardhome.txt` | `127fad60418b9145edd88e232ca0ceed19806769afedb16f36c26644ab65bf13` |
| `dnsmasq.conf` | `898b77ee9f8f260dadedd363667b677d7f6930923656948d4b0f23f57f5b31a6` |
| `clash.yaml` | `97f4dd388ef2c0ff6197d8cfefaf6c6ecfd38616e1c80008848fbed381e89a4c` |

## ⚙️ 规则说明

| 语法 | 含义 |
|------|------|
| `\|\|domain^` | **黑名单** —— 拦截该域名**及其所有子域名** |
| `\|domain^` | **白名单** —— 仅放行该域名本身，不影响其子域 |

> ⚠️ **为什么白名单用单竖线？**
>
> AdGuard 中例外规则（`@@`）的优先级**硬性高于**屏蔽规则，与书写顺序无关。
> 而 `||domain^` 会连带匹配所有子域。若白名单写成 `@@||example.com^`，
> 则 `ads.example.com`、`track.example.com` 等子域上的黑名单规则会全部失效。
> 因此本列表统一使用精确匹配 `|domain^`，只放行该域名本身。

- 刻意**不含** URL 级规则（`||a.com/path^`）、带修饰符的条件规则、元素隐藏规则与通配符规则——DNS 层无法正确执行这些语法。
- dnsmasq / Clash 格式同样剔除了白名单域名之下的黑名单子域，保证三端行为一致。

---

- 🔄 自动更新：每 12 小时（GitHub Actions cron）
- ⏰ 最近构建：2026-12-15 08:58 UTC
- 📦 项目地址：[GitHub](https://github.com/lztxi/ADH)
