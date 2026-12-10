# Evoxt 日本大阪（Osaka Premium）`$2.99/月` `VM-0.5` 实机跑分与三网回程实测报告

![Evoxt Japan Osaka VM-0.5 Real Benchmark](./assets/evoxt-osaka-benchmark-16x9.png)

> **Quick Summary (EN):** Real-world hardware and 3-ISP return routing test on a live **Evoxt Japan Osaka (`Premium Network`) `VM-0.5`** instance (`$2.99/mo`, `1 vCPU AMD EPYC-Genoa @ 4.19 GHz`, `464 MiB RAM`, `4.9 GiB NVMe`, `Debian 13`). Measured on `2026-12-10` without burning monthly transfer on `iperf3`.
>
> - **Console Sign-up (Affiliate):** [https://console.evoxt.com/aff.php?aff=5360](https://console.evoxt.com/aff.php?aff=5360)
> - **Promo Code (5% OFF on eligible new orders):** `AFF5360-yang` (Enter in *Promotional Code* -> click *Validate Code*)
> - *(Disclosure: The link and promo code above are affiliate referrals. Using them supports updates at no extra cost to you.)*

---

## 一、测试环境与实机硬件规格

为保证客观性，本文全部数据均采自 **2026 年 12 月 10 日 11:38 (+08:00)** 一台实际购买的 **Evoxt 日本大阪 `Premium Network` `VM-0.5`**（`$2.99/月`）机器：

| 项目 | 实机采集结果 |
| :--- | :--- |
| **机房 / 所属 ASN** | 日本大阪 Osaka, JP / `AS149440 Evoxt Sdn. Bhd.`（IP 段 `166.88.x.x`） |
| **处理器 (CPU)** | **`AMD EPYC-Genoa Processor`** · 1 核 @ **`4192.124 MHz`**（~4.19 GHz）· 开启 `AES-NI` |
| **内存 / Swap** | `464.1 MiB` 可用内存 / `0.0 KiB` 默认 Swap |
| **磁盘系统** | `4.9 GiB` NVMe（`/dev/vda2`，Debian 13 基础占用约 `1.3 GiB`） |
| **操作系统与内核** | `Debian GNU/Linux 13 (trixie)` · 内核 `6.12.95+deb13-amd64`（KVM 虚拟化） |
| **月流量与备份** | `250 GB / 月`（`Premium Network` 规格）· 含每周免费自动备份 |

---

## 二、CPU 单核性能与 NVMe 磁盘 I/O 实测

由于大阪 `VM-0.5` 月流量配额为 `250 GB` 且可用内存为 `464 MiB`（未开 Swap 时不建议强跑 Geekbench 6 以防 OOM），本轮采用 **`yabs.sh -i -g`**（跳过烧流量的 `iperf3` 和大内存 GB6）配合 **`openssl speed`** 进行零流量损耗压测：

### 1. 官方 YABS `fio` 磁盘随机混合读写（50% 读 / 50% 写）

| 块大小 | 读取速度 | 写入速度 | 混合总吞吐与 IOPS |
| :--- | :--- | :--- | :--- |
| **4k** | `55.87 MB/s` (`13.6k`) | `55.97 MB/s` (`13.6k`) | **`111.84 MB/s` (`27.3k IOPS`)** |
| **64k** | `820.00 MB/s` (`12.5k`) | `824.31 MB/s` (`12.5k`) | **`1.64 GB/s` (`25.0k IOPS`)** |
| **512k** | `2.19 GB/s` (`4.1k`) | `2.31 GB/s` (`4.4k`) | **`4.50 GB/s` (`8.5k IOPS`)** |
| **1m** | `2.48 GB/s` (`2.3k`) | `2.65 GB/s` (`2.5k`) | **`5.14 GB/s` (`4.9k IOPS`)** |

> **点评**：在这个 `$2.99/月` 入门档位里，`4.19 GHz` EPYC Genoa 单核配 4k 混合 `27.3k IOPS`、大块顺序破 `5 GB/s`，日常做轻量 Web/API 服务、博客、CI 小型脚本或轻量面板响应非常干脆，不会卡 I/O。

### 2. OpenSSL 单核加解密与哈希吞吐（3 秒采样，16 KB 块）

- **`AES-256-GCM`**：**`8,594,580.63 kB/s`（约 `8.59 GB/s`）**
- **`SHA-256`**：**`1,933,666.99 kB/s`（约 `1.93 GB/s`）**

`AES-NI` 硬件指令集完全打通，HTTPS TLS 握手与高并发加密请求负载余量很大。

---

## 三、国内三网真实回程路由（NextTrace + Ping 实测）

网上不少旧评测默认“大阪软银三网全直连”，但这次我们直接用 `NextTrace` 在上午时段实测国内三大运营商各地测试点，拿到了**更真实的一手分化结果**（先说明：NextTrace 地理库将第 1 跳 `23.27.11.x` 标为美国圣克拉拉，实际延迟 `1.8–4.8ms` 且第 2 跳即进入大阪 `xTom AS4785`，物理起点就在日本大阪）：

| 目标运营商节点 | 测试方法 | 实际路由路径摘要 | 平均延迟 / 丢包率 | 客观评价 |
| :--- | :--- | :--- | :--- | :--- |
| **中国电信 · 上海** (`202.96.209.5`) | `ping -c 10` + `nexttrace` | `Evoxt` → `xTom` → 大阪软银 (`AS17676`) → 上海软银 (`83.50ms`) → 上海电信 (`AS4812`, `95.09ms`) | **`95.4 ms`**（`min 91.7 / max 101.6`，公网 DNS ICMP 7/10） | **直连回程**，典型中日软银直连路由 |
| **中国电信 · 广州** (`202.96.128.86`) | `ping -c 10` + `nexttrace` | `Evoxt` → `xTom` → 大阪软银 → 上海 163 (`AS4134`, `105.79ms`) → 广州电信 (`133.16ms`) | **`129.5 ms`**（`min 123.9 / max 135.6`） | **经上海电信落地转华南** |
| **中国移动 · 上海** (`211.136.112.50`) | `ping -c 10` + `nexttrace` | `Evoxt` → `xTom` → 大阪/东京软银 (`9.41ms`) → 上海移动 CMI (`AS58453`, `84.75ms`) → `AS9808` | **`107.2 ms`**（**`0%` 丢包**，抖动 `mdev 0.32 ms`） | **极其稳健**，东京软银直交上海 CMI |
| **中国联通 · 上海 / 北京** (`210.22.97.1` / `202.106.0.20`) | `ping -c 10` + `nexttrace` | `Evoxt` → `xTom` → 大阪软银 (`1.58ms`) → **圣何塞软银 (`320.02ms`)** → 上海联通 `AS4837` (`319.67ms`) | **`324.2 ms`**（`0%` 丢包，北京 DNS 禁 Ping） | **本次时段绕道美西**：未走中日直连 |

### 为什么这份实测很关键？（选区建议）
1. **如果你自己主力用【移动 / 电信】，或做全国跨网服务**：大阪 `Premium Network` 在本次实测中移动回程表现极稳（`0%` 丢包、抖动 `0.32ms`），上海电信走软银直连约 `83–99ms`。
2. **如果你是【中国联通】高频直连运维/SSH 用户**：软银骨干网对部分联通回程路由会在特定窗口绕美西圣何塞（实测拉高到 `320ms+`）。如果你主要依赖联通直连低延迟，更建议优先看 **香港 `Premium`（带联通 AS9929 优化）** 或利用 Evoxt **7 天退款政策**实机测试你本地宽带的回程！

---

## 四、使用 `VM-0.5` 的 4 条实战建议（避坑备忘）

1. **只跑轻量任务就够用，重业务从 `VM-1` 起步**：`464 MiB` 内存跑单个 Go/Rust/Node 微服务、静态站点或轻量 API 很顺，但如果要装 Docker、MySQL 或博客建站面板，推荐直接上 **`VM-1`（2 GB 内存 + 500 GB 流量，`$5.99/月`）**。
2. **装完系统先限日志 + 看紧流量**：`4.9 GiB` 硬盘和 `250 GB/月` 流量都算精打细算型，建议配置 `journald` 总容量上限（如 `50M`），跑 YABS 测机务必带 `-i -g` 跳过 `iperf3`。
3. **下单选网记住开关**：日本区在 **`Standard`**（东京普通 BGP）和 **`Premium Network`**（大阪软银）都有节点，面对国内直连需求请务必切到中间的 **`Premium Network`**。
4. **付款与优惠**：控制台支持 **支付宝（Alipay）**、PayPal 等；新用户首次注册下单可在结账页 Promotional Code 栏填写 `AFF5360-yang` 点 **Validate Code** 获取 5% 折扣（注：同一账号已有历史订单后，通常无法再叠加新客 `AFF` 码）。

---

[← 返回总览首页 README](./README.md) · [港/日/马机房深度对比](./regions-comparison.md) · [Looking Glass 测速指南](./looking-glass-and-test-guide.md)
