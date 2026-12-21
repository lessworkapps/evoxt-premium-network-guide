# Evoxt 马来西亚吉隆坡（Premium Plus）`$3.49/月` `VM-0.5` 晚高峰实机跑分与三网回程实测报告

![Evoxt Malaysia Premium Plus VM-0.5 Real Benchmark](./assets/evoxt-malaysia-benchmark-16x9.png)

> **Quick Summary (EN):** Real-world evening-peak (`20:48 +08:00`) hardware and 3-ISP return routing test on a live **Evoxt Malaysia (`Premium Plus Network`) `VM-0.5`** instance (`$3.49/mo`, `$3.32/mo` with 5% code; `1 vCPU AMD EPYC-Genoa @ 4.29 GHz`, `464 MiB RAM`, `4.9 GiB NVMe`, `150 GB/mo`, `Debian 13`). Measured on `2026-12-21` without burning monthly transfer on `iperf3`.
>
> - **Console Sign-up (Affiliate):** [https://console.evoxt.com/aff.php?aff=5360](https://console.evoxt.com/aff.php?aff=5360)
> - **Promo Code (5% recurring OFF on eligible new orders):** `AFF5360-yang` (Enter in *Promotional Code* -> click *Validate Code*)
> - *(Disclosure: The link and promo code above are affiliate referrals. Using them supports updates at no extra cost to you.)*

---

## 一、测试环境与实机硬件规格

全部数据均采自 **2026 年 12 月 21 日 20:46 (+08:00)** 晚高峰时段一台实际购买的 **Evoxt 马来西亚吉隆坡 `Premium Plus Network` `VM-0.5`** 机器：

| 项目 | 实机采集结果 |
| :--- | :--- |
| **机房 / 所属 ASN** | 马来西亚吉隆坡 Kuala Lumpur, MY / `AS149440 Evoxt Sdn. Bhd.` |
| **处理器 (CPU)** | **`AMD EPYC-Genoa Processor`** · 1 核 @ **`4291.936 MHz`**（~4.29 GHz）· 开启 `AES-NI` |
| **内存 / Swap** | `464.1 MiB` 可用内存 / `0.0 KiB` 默认 Swap |
| **磁盘系统** | `4.9 GiB` NVMe（`/dev/vda2`，Debian 13 基础占用约 `1.3 GiB`） |
| **操作系统与内核** | `Debian GNU/Linux 13 (trixie)` · 内核 `6.12.95+deb13-amd64`（KVM 虚拟化） |
| **月流量与价格** | `150 GB / 月` · `$3.49/月`（5% 折扣后 `$3.32/月`）· 含每周免费自动备份 |

---

## 二、CPU 单核性能与 NVMe 磁盘 I/O 实测

受限于 `464 MiB` 内存和 `150 GB/月` 配额，本轮继续采用零流量损耗、防 OOM 的 **`yabs.sh -i -g`** + **`openssl speed`** 方案：

### 1. 官方 YABS `fio` 磁盘随机混合读写（50% 读 / 50% 写）

| 块大小 | 读取速度 | 写入速度 | 混合总吞吐与 IOPS |
| :--- | :--- | :--- | :--- |
| **4k** | `41.86 MB/s` (`10.2k`) | `41.95 MB/s` (`10.2k`) | **`83.82 MB/s` (`20.4k IOPS`)** |
| **64k** | `643.00 MB/s` (`9.8k`) | `646.38 MB/s` (`9.8k`) | **`1.28 GB/s` (`19.6k IOPS`)** |
| **512k** | `1.68 GB/s` (`3.2k`) | `1.77 GB/s` (`3.3k`) | **`3.45 GB/s` (`6.5k IOPS`)** |
| **1m** | `1.41 GB/s` (`1.3k`) | `1.51 GB/s` (`1.4k`) | **`2.93 GB/s` (`2.7k IOPS`)** |

### 2. OpenSSL 单核加解密与哈希吞吐（3 秒采样，16 KB 块）

- **`AES-256-GCM`**：**`17,331,979.34 kB/s`（约 `17.33 GB/s`）**
- **`SHA-256`**：**`2,263,023.62 kB/s`（约 `2.26 GB/s`）**

`EPYC-Genoa` 单核在马来西亚这台宿主机上的加密吞吐非常亮眼，达到了大阪测试机的 2 倍左右。

---

## 三、晚高峰 20:48 国内三网真实回程路由（NextTrace + Ping 实测）

*(注：第一跳机房出口网关（已隐藏 IP）在部分 GeoIP 库中可能显示为美国，但延迟仅 `0.24–0.42ms`，下一跳直接进入新加坡/香港节点，确认物理机房位于吉隆坡。)*

| 目标运营商节点 | 测试方法 | 实际路由路径摘要 | 平均延迟 / 丢包率 | 客观评价 |
| :--- | :--- | :--- | :--- | :--- |
| **中国电信 · 广州测试点** | `ping -c 10` + `nexttrace` | `Evoxt` → SG `xTom` → `CTGNet (AS23764)` → HK (`7.97ms`) → GZ `AS4134` (`47.92ms`) | **`48.0 ms`**（**`0%` 丢包**，`mdev 0.78ms`） | **极低延迟直连** |
| **中国电信 · 上海测试点** | `ping -c 10` + `nexttrace` | `Evoxt` → SG `xTom` → `CTGNet` → HK → **CN2 骨干节点** → SH `AS4812` | **`72.3 ms`**（**`0%` 丢包**，`mdev 0.22ms`） | **真 CN2 回程，抖动极低** |
| **中国移动 · 广州测试点** | `ping -c 10` + `nexttrace` | `Evoxt` → `CMI (AS58453)` → HK (`40.27ms`) → `CMNET (AS9808)` → GZ | **`51.1 ms`**（**`0%` 丢包**，`mdev 3.20ms`） | **华南移动极稳** |
| **中国移动 · 上海测试点** | `ping -c 10` + `nexttrace` | `Evoxt` → `CMI (AS58453)` → HK (`40.31ms`) → SH `CMNET (AS9808)` | **`95.3 ms`**（`9/10`，`mdev 0.31ms`） | **路径干净、抖动极小** |
| **中国联通 · 上海测试点** | `ping -c 10` + `nexttrace` | `Evoxt` → **`CUII (AS10099 HK)`** → **`AS9929` (`48.6ms`)** → 泉州 → SH `AS17621` | **`198.3 ms`**（`9/10`，`mdev 0.05ms`） | 前段走 9929，但晚高峰省内跳至 ~198ms |
| **中国联通 · 北京测试点** | `nexttrace` | `Evoxt` → **`CUII (AS10099 HK)`** → **`AS9929` (`53.1ms`)** → 泉州 (`189.4ms`) | DNS 禁 Ping | 同样进入 9929，后半段延迟升高 |

---

## 四、马来西亚 Premium Plus vs 日本大阪 Premium 实测对照

| 维度 | 马来西亚 `Premium Plus` | 日本大阪 `Premium` |
| :--- | :--- | :--- |
| **月付 / 5% 折后** | `$3.49` / **`$3.32`** | **`$2.99`** / `$2.84` |
| **月流量配额** | `150 GB/月` | **`250 GB/月`** |
| **CPU / AES-256-GCM** | **`4.29 GHz` / `17.33 GB/s`** | `4.19 GHz` / `8.59 GB/s` |
| **fio 4k / 512k 混合** | `20.4k IOPS` / `3.45 GB/s` | **`27.3k IOPS` / `4.50 GB/s`** |
| **电信回程** | **广州 `48.0ms` / 上海 CN2 `72.3ms`** | 上海软银 `95.4ms` / 广州 `129.5ms` |
| **移动回程** | **广州 `51.1ms` / 上海 `95.3ms`** | 上海 CMI `107.2ms` |
| **联通回程** | 晚高峰 9929 省内 `198.3ms` | 上午曾绕圣何塞 `324.2ms` |

---

## 五、下单入口与避坑提醒

- **务必认准标签**：马来西亚选 **`Premium Plus Network`**，日本大阪选 **`Premium Network`**，不要误选 `Standard` 普通国际线。
- **流量与内存边界**：`VM-0.5` 仅 `464 MiB` 内存；马来西亚月流量 `150 GB`，大阪 `250 GB`。跑 Docker / MySQL / 建站面板建议至少从 **`VM-1`（2 GB 内存，`$5.99/月`）** 起步。
- **直达链接（含返利）**：[https://console.evoxt.com/aff.php?aff=5360](https://console.evoxt.com/aff.php?aff=5360)
- **5% 循环折扣码**：`AFF5360-yang`（结算页 *Promotional Code* -> *Validate Code*，支持支付宝 / 新用户 7 天退款）

---

[← 返回总览首页 README](./README.md) · [日本大阪 VM-0.5 实机评测](./osaka-benchmark.md) · [港/日/马机房深度对比](./regions-comparison.md)
