# Evoxt 官方 Looking Glass 测试 IP 大全与购前/购后验机指南

很多朋友在买 **Evoxt** 之前都想先测一下自己本地宽带（电信 / 联通 / 移动）的真实延迟与丢包情况，但官网首页并没有把所有 Looking Glass 入口集中列在一个页面里。

本文整理了目前已验证可正常访问（HTTP 200）的 **Evoxt 官方 Looking Glass 页面与测试 IP**，以及购前测速、购后安全验机（**不浪费入门款月流量**）和 `VM-0.5` 小内存防 OOM 优化命令。

> - **Evoxt 控制台注册入口（含返利链接）**：[https://console.evoxt.com/aff.php?aff=5360](https://console.evoxt.com/aff.php?aff=5360)
> - **专属 5% 折扣优惠码**：`AFF5360-yang`（结算页 Promotional Code 栏填入并点击 **Validate Code**）
> - *(Disclosure: 以上链接与优惠码为 Affiliate 推广返利链接，通过它们下单可享 5% 折扣，同时我会获得少量返佣，不增加你的额外费用。)*

---

## 一、Evoxt 官方 Looking Glass 与测试 IP 汇总（已验证可用）

以下 6 个节点均已逐一验证为 **HTTP 200 可直接打开** 的官方 Looking Glass 测速页面（`Powered by LookingGlass`）：

| 机房地区 | 网络分级参考 | 官方 Looking Glass 地址 | 测试 IPv4 | 100MB 测速文件 | 访问提示 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **中国香港 (Hong Kong)** | **Premium Network** | `http://hkping.evoxt.com/` | `166.88.77.128` | `http://hkping.evoxt.com/100MB.test` | ⚠️ 请用 `http://` 打开（`https://` 无响应） |
| **马来西亚吉隆坡 (Kuala Lumpur)** | Standard / Plus 参考 | `https://myping.evoxt.com/` | `193.57.57.254` | `https://myping.evoxt.com/100MB.test` | HTTPS 正常访问 |
| **美国洛杉矶 (Los Angeles)** | Standard | `https://usping.evoxt.com/` | `103.179.142.254` | `https://usping.evoxt.com/100MB.test` | HTTPS 正常访问 |
| **美国纽约 (New York)** | Standard | `http://usnyping.evoxt.com/` | `136.0.10.10` | `http://usnyping.evoxt.com/100MB.test` | ⚠️ 请用 `http://` 打开 |
| **英国伦敦 (London)** | Standard | `https://ukping.evoxt.com/` | `193.247.144.253` | `https://ukping.evoxt.com/100MB.test` | HTTPS 正常访问 |
| **德国法兰克福 (Frankfurt)** | Standard | `https://deping.evoxt.com/` | `104.164.11.81` | `https://deping.evoxt.com/100MB.test` | HTTPS 正常访问 |

> **关于日本大阪（Japan Osaka）：** Evoxt 目前未在官网公开独立的日本大阪 Looking Glass 网页入口；如果需要下单前核对日本大阪或各机房实时路由，可在注册登录后通过控制台提交工单向客服索取对应机房测试 IP，或利用新用户 7 天退款政策实机测试。

---

## 二、购前 3 分钟本地自测（测清真实延迟与路由）

> ⚠️ **关键提醒：** 测试前请务必**关闭本地代理软件或网络加速器**，否则测出来的是中转路径而不是你家宽带直连的真实延迟。

### 1. Windows（CMD / PowerShell）

测试中国香港（Premium）与马来西亚平均延迟及丢包：

```powershell
ping -n 20 166.88.77.128
ping -n 20 193.57.57.254
```

查看本地去程路由是否绕路欧美：

```cmd
tracert -d 166.88.77.128
```

### 2. macOS / Linux

```bash
ping -c 20 166.88.77.128
ping -c 20 193.57.57.254
```

也可以直接打开上面表格中的 Looking Glass 网页（如 `http://hkping.evoxt.com/`），在网页端自带工具里运行 **MTR / Traceroute** 并下载 `100MB.test` 查看单线程测速表现。

---

## 三、购后 1 分钟实测验机与 Linux 基础优化

### 1. 跑 YABS 验机（注意加上 `-i` 参数省流量！）

Evoxt 的 `Premium` 入门档（`VM-0.5`）每月只有 `150 GB ~ 250 GB` 流量，**千万不要直接无脑跑默认全套 YABS**——里面的 `iperf3` 多节点大带宽测速一次就能跑掉几十 GB 流量！

推荐加上 `-i` 参数（跳过 iperf 网络烧流量测试，专测高频 CPU 单核性能与 NVMe 硬盘 I/O）：

```bash
curl -sL yabs.sh | bash -s -- -i
```

### 2. 查看三网回程路由（NextTrace）

在服务器内执行 NextTrace，快速确认你买到的机房回程是否符合预期（例如香港 Premium 是否走 CN2 / AS9929 / CMI）：

```bash
curl -sL nxtrace.org/nt | bash
# 安装后可对本地测试目标或运营商 DNS 节点测回程，例如：
nexttrace 114.114.114.114
```

### 3. `VM-0.5`（512 MB 内存）加 1GB Swap 防 OOM

如果你买的是 `$2.99/月` 的 `512 MB` 内存入门款，建议开机第一件事先加 `1 GB` Swap 虚拟内存，避免运行容器或更新软件时进程被系统强杀：

```bash
fallocate -l 1G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
free -h
```

### 4. 开启 Linux 内核自带 TCP BBR 拥塞控制

改善高延迟或丢包环境下的建站与 SSH 传输吞吐（Debian / Ubuntu 新版内核原生支持）：

```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
sysctl net.ipv4.tcp_congestion_control
```

---

## 四、实用入口速查

- **Evoxt 注册与购买（含返利链接）**：[https://console.evoxt.com/aff.php?aff=5360](https://console.evoxt.com/aff.php?aff=5360)
- **5% 折扣优惠码**：`AFF5360-yang`
- **相关阅读**：[← 返回选购避坑首页 README](./README.md) · [港/日/马机房实盘对比](./regions-comparison.md)
