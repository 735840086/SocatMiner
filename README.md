<div align="center">

<img src="image/socatminer-log.webp" alt="SocatMiner" width="2800">

# SocatMiner

**高性能矿池代理与全链路节点管理系统**

<h4 align="center"> MinerProxy </h4>

<p>
  <img src="https://img.shields.io/badge/Version-Stable-8B5CF6?logo=semver&logoColor=white" alt="Version">
  <a href="https://t.me/SocatMiner">
    <img src="https://img.shields.io/badge/Telegram-SocatMiner-2CA5E0?logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-22C55E?logo=open-source-initiative&logoColor=white" alt="License">
  </a>
  <a href="https://github.com/735840086/SocatMiner">
    <img src="https://img.shields.io/github/stars/735840086/SocatMiner?style=flat&color=F59E0B&logo=github" alt="GitHub Stars">
  </a>
  <img src="https://img.shields.io/badge/%E6%80%A7%E8%83%BD-10K%20%E5%B9%B6%E5%8F%91-8B5CF6?logo=lightning&logoColor=white" alt="Performance">
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Linux%20%7C%20Windows-06B6D4?logo=linux&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Built%20with-Rust-DEA584?logo=rust&logoColor=white" alt="Rust">
</p>

<p>
  <a href="https://github.com/735840086/SocatMiner">仓库地址</a>
  ·
  <a href="https://github.com/735840086/SocatMiner">文档中心</a>
  ·
  <a href="https://t.me/SocatMiner">Telegram</a>
</p>

<p>
  <strong>📜 简体中文</strong>
  ·
  <a href="README.en-US.md">📜 English</a>
</p>

## SocatMiner 产品预览 ##
<img src="image/socatminer1.webp" alt="SocatMiner 产品预览" width="900">

</div>

---

## 📚 简介概述

**SocatMiner** 是一款面向大规模矿场、矿池节点转发运营商与专业运维团队打造的高性能矿池代理与全链路节点管理系统，集成了低延迟矿机流量转发、全网独家定量抽水管理、多级账户与节点调度以及可视化 Web 监控等核心能力。

系统基于 **Rust** 零拷贝异步架构构建，单节点即可稳定支撑 **10,000+** 矿机并发连接并保持极低转发延迟。搭配配套本地安全客户端 [SocatProxy](https://github.com/735840086/SocatProxy)，可实现矿机到远端节点的端到端加密传输与流量压缩，有效防范链路劫持、运营商 DPI 识别与明文流量嗅探。

> **设计理念**：稳定优先 · 性能极致 · 运维友好 · 极简操作

---

## 💥 核心亮点：全网独家定量抽水方案

区别于行业常见的百分比抽水模式，**SocatMiner** 提供**全网独家定量抽水方案**：运营商按单台设备设定固定抽水额度，严格依据设定额度执行定量抽取，不受终端矿机实时算力波动、超频调参或短时起伏干扰，让节点收益真正做到**稳定可控、清晰可预期**。

> **公开计费公式**：`设备数 × 定量费率 = 预期抽取收益`

### 📊 定量抽水 vs 传统百分比抽水

| 对比维度 | 定量抽水（SocatMiner 独家） | 传统百分比抽水 |
|:---|:---|:---|
| **计费方式** | 按接入设备数量与设定定额抽取（固定额度） | 按矿机实时算力或产出比例浮动抽取（固定比例） |
| **算力波动影响** | 不受单机算力上下起伏干扰，抽水额度保持平稳 | 算力下跌时抽水同步缩水，波动直接传导至收益 |
| **收益可预期性** | 接入台数明确即可提前锁定预期收益，便于财务预算 | 需事后汇总实际产出估算，收益随矿机工况起伏 |
| **大算力 / 超频场景** | 矿机超频或性能提升的额外收益全部归矿工，抽水不额外加码 | 算力越高抽水绝对值越高，大算力矿工成本感知更强 |
| **对账直观度** | 规则直观透明，`设备数 × 定量费率` 一目了然，沟通成本低 | 需结合时段算力曲线与比例逐项核对，对账成本较高 |

### 🧮 收益计算示例

> 以下仅作商业模式对比演示：假设单台矿机标称算力 `100 TH/s`，定量费率设为 `1 TH/s / 台`（对比传统 `1%` 百分比抽水）；不同币种与机型可按对应算力单位直接换算。

| 设备规模 | 算力工况 | 实际总算力 | 传统 1% 抽水 | 定量抽水（1 TH/s / 台） | 商业效果 |
|:---:|:---|:---:|:---:|:---:|:---|
| **10 台** | 算力波动 `-15%` | `850 TH/s` | `8.5 TH/s` | **`10 TH/s`** | 波动期收益稳健不缩水 |
| **10 台** | 标称平稳运行 | `1,000 TH/s` | `10 TH/s` | **`10 TH/s`** | 与预期收益完全一致 |
| **10 台** | 超频提升 `+20%` | `1,200 TH/s` | `12 TH/s` | **`10 TH/s`** | 超频增量归矿工，合作更友好 |
| **100 台** | 算力波动 `-15%` | `8,500 TH/s` | `85 TH/s` | **`100 TH/s`** | 规模化节点收益高度可控 |
| **100 台** | 超频提升 `+20%` | `12,000 TH/s` | `120 TH/s` | **`100 TH/s`** | 定额清晰透明，矿场更易留存 |
| **500 台** | 算力波动 `-15%` | `42,500 TH/s` | `425 TH/s` | **`500 TH/s`** | 大型集群预算可提前清晰规划 |
| **500 台** | 超频提升 `+20%` | `60,000 TH/s` | `600 TH/s` | **`500 TH/s`** | 高算力大客户性价比优势显著 |

- **多币种 / 多矿池灵活配置**：支持按节点、币种与矿池业务灵活设定定量费率，兼顾不同矿场合作方案。
- **可视化仪表盘统一统计**：Web 管理后台集中展示在线设备数、实时算力趋势与收益统计报表，日常对账一目了然。
- **高并发低延迟稳健承载**：单节点稳定承载万级并发连接，在保障矿机低延迟接入的同时实现平稳收益管理。

---

## 🏗️ 架构与工作流

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">① 矿机集群&nbsp;➔</th>
      <th align="center">② SocatProxy 加密端（可选）&nbsp;➔</th>
      <th align="center">③ SocatMiner 核心节点&nbsp;➔</th>
      <th align="center">④ 全球主流矿池</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>矿场设备接入</b><br><sub>ASIC / GPU / CPU<br>标准 Stratum 协议</sub></td>
      <td align="center"><b>本地安全转发终端</b><br><sub>端到端链路加密<br>数据压缩与抗 DPI</sub></td>
      <td align="center"><b>代理转发与节点中心</b><br><sub>万级并发低延迟转发<br>定量费率与多级账户<br>算力拆分与节点管理</sub></td>
      <td align="center"><b>上游 Stratum 矿池</b><br><sub>F2Pool / AntPool / ViaBTC 等<br>兼容所有标准 Stratum 矿池</sub></td>
    </tr>
    <tr>
      <td align="center"><b>可视化控制面</b></td>
      <td colspan="3" align="left"><b>SocatMiner Web 管理后台</b>（实时管控核心节点）<br><sub>核心视图：<code>节点部署与路由管理</code> · <code>定量 / 费率策略配置</code> · <code>实时算力趋势</code> · <code>在线状态与收益统计</code></sub></td>
    </tr>
  </tbody>
</table>

</div>

- **直连与加密双模式**：矿机既可直接指向 `SocatMiner` 节点，也可经内网 `SocatProxy` 安全客户端建立加密压缩隧道接入。
- **策略集中管控**：在 Web 管理后台按币种、矿池与多级账户维度统一管理转发节点与定量费率配置，运维高效清晰。
- **全链路可视监测**：在线矿机状态、算力波动曲线、节点性能与收益报表一屏掌握，日常巡检与排障更轻松。

---

## ✨ 核心特性

<div align="center">

| 特性 | 说明 |
|:---:|:---|
| 💥 **定量费率管理** | 全网独家定量抽水方案，按设备定额抽取，不受算力波动干扰，支持多费率灵活配置与清晰对账 |
| 🎯 **高性能代理转发** | 基于 Rust 零拷贝异步架构，单节点支撑 10,000+ 并发连接与毫秒级转发，适配主流 PoW 算法与全球矿池 |
| ⚡ **全链路节点管理** | 一键部署与管理 Stratum 节点，支持自定义费率、算力拆分与多级账户体系 |
| 🔐 **安全传输隧道** | 私有加密协议多重保护，配合 SocatProxy 本地安全客户端实现数据压缩与端到端链路加密 |
| 📊 **实时监控仪表** | 内置 Web 管理后台，提供算力趋势、在线状态、收益统计等多维度实时可视化图表 |
| 🌐 **高可用一键部署** | 支持 Linux x86 架构一键脚本部署与进程守护自动恢复，运维省心省力 |

</div>

---

## 💰 支持币种与算法

<div align="center">

### 🔥 主流币种

<p>
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/btc.svg" alt="Bitcoin" title="Bitcoin (BTC)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/eth.svg" alt="EthereumPoW" title="EthereumPoW (ETHW)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/etc.svg" alt="Ethereum Classic" title="Ethereum Classic (ETC)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/ltc.svg" alt="Litecoin" title="Litecoin (LTC)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/bch.svg" alt="Bitcoin Cash" title="Bitcoin Cash (BCH)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/zec.svg" alt="Zcash" title="Zcash (ZEC)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/dash.svg" alt="Dash" title="Dash (DASH)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/xmr.svg" alt="Monero" title="Monero (XMR)" height="40" hspace="8">
</p>

<p>
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/dcr.svg" alt="Decred" title="Decred (DCR)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/zen.svg" alt="Horizen" title="Horizen (ZEN)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/sc.svg" alt="Siacoin" title="Siacoin (SC)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/prl.svg" alt="Oyster" title="Oyster (PRL)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/zil.svg" alt="Zilliqa" title="Zilliqa (ZIL)" height="40" hspace="8">
  <img src="https://cdn.jsdelivr.net/npm/@creativebrandon/cryptocurrency-icons@0.0.4/svg/color/doge.svg" alt="Dogecoin" title="Dogecoin (DOGE)" height="40" hspace="8">
</p>

</div>

<details>
<summary><strong>📋 完整算法支持列表（18 种主流算法）</strong></summary>

| 算法 | 支持币种 |
|:---|:---|
| **SHA256** | BTC、BCH、SPACE、NMC |
| **Ethash / Etchash** | ETC、ETHW、ETHF、OCTA、CLORE、NEURAI、NEOXA、ZIL、CLO、UBQ、PWR、BTN |
| **Scrypt** | LTC、BEL、DOGE |
| **kHeavyHash** | KASPA、PYI、SDR、KLS |
| **Blake2s** | KDA |
| **Blake2b** | SC、HNS、Siacoin |
| **Octopus** | CFX |
| **DynexSolve** | DNX |
| **Eaglesong** | CKB |
| **Equihash** | ZEC、ZEN、BTG |
| **RandomX** | XMR、ZEPH、NEVO |
| **KawPow** | RVN、MEWC、AIPG |
| **Autolykos2** | ERG |
| **NexaPow** | NEXA |
| **Blake3** | ALPH、IRON |
| **GhostRider** | RTM、RTC、MECU、MAXE |
| **Cuckatoo32** | GRIN |
| **ProgPow** | SERO、FIRO |

</details>

---

## 🏊 支持矿池

<div align="center">
<table>
  <tr>
    <td align="center" width="140">
      <a href="https://www.f2pool.com" target="_blank">
        <img src="https://img.shields.io/badge/F2Pool-%2300A0E9?style=flat&logoColor=white" alt="F2Pool" height="32">
      </a>
      <br><sub>F2Pool 鱼池</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.antpool.com" target="_blank">
        <img src="https://img.shields.io/badge/AntPool-%231677FF?style=flat&logoColor=white" alt="AntPool" height="32">
      </a>
      <br><sub>AntPool 蚂蚁矿池</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.viabtc.com" target="_blank">
        <img src="https://img.shields.io/badge/ViaBTC-%231E80FF?style=flat&logoColor=white" alt="ViaBTC" height="32">
      </a>
      <br><sub>ViaBTC</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.poolin.com" target="_blank">
        <img src="https://img.shields.io/badge/Poolin-%23FF6A00?style=flat&logoColor=white" alt="Poolin" height="32">
      </a>
      <br><sub>Poolin 币印</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="140">
      <a href="https://www.binance.com/zh-CN/pool" target="_blank">
        <img src="https://img.shields.io/badge/Binance%20Pool-%23F3BA2F?style=flat&logoColor=black" alt="Binance Pool" height="28">
      </a>
      <br><sub>Binance Pool</sub>
    </td>
    <td align="center" width="140">
      <a href="https://foundrydigital.com" target="_blank">
        <img src="https://img.shields.io/badge/Foundry-%23111827?style=flat&logoColor=white" alt="Foundry" height="28">
      </a>
      <br><sub>Foundry</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.btc.com" target="_blank">
        <img src="https://img.shields.io/badge/BTC.com-%23F7931A?style=flat&logoColor=white" alt="BTC.com" height="28">
      </a>
      <br><sub>BTC.com</sub>
    </td>
    <td align="center" width="140">
      <a href="https://icriver.net" target="_blank">
        <img src="https://img.shields.io/badge/iCriver-%232563EB?style=flat&logoColor=white" alt="iCriver" height="28">
      </a>
      <br><sub>iCriver</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="140">
      <a href="https://miningpoolstats.stream" target="_blank">
        <img src="https://img.shields.io/badge/MiningPoolStats-%230E7490?style=flat&logoColor=white" alt="MiningPoolStats" height="28">
      </a>
      <br><sub>MiningPoolStats</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.nicehash.com" target="_blank">
        <img src="https://img.shields.io/badge/NiceHash-%23000000?style=flat&logoColor=white" alt="NiceHash" height="28">
      </a>
      <br><sub>NiceHash</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.miningdutch.nl" target="_blank">
        <img src="https://img.shields.io/badge/MiningDutch-%230066CC?style=flat&logoColor=white" alt="MiningDutch" height="28">
      </a>
      <br><sub>MiningDutch</sub>
    </td>
    <td align="center" width="140">
      <a href="https://prohashing.com" target="_blank">
        <img src="https://img.shields.io/badge/ProHashing-%2328A745?style=flat&logoColor=white" alt="ProHashing" height="28">
      </a>
      <br><sub>ProHashing</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="140">
      <a href="https://zergpool.com" target="_blank">
        <img src="https://img.shields.io/badge/ZergPool-%230088CC?style=flat&logoColor=white" alt="ZergPool" height="28">
      </a>
      <br><sub>ZergPool</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.luxor.tech" target="_blank">
        <img src="https://img.shields.io/badge/Luxor-%237B2FFD?style=flat&logoColor=white" alt="Luxor" height="28">
      </a>
      <br><sub>Luxor</sub>
    </td>
    <td align="center" width="140">
      <a href="https://braiins.com" target="_blank">
        <img src="https://img.shields.io/badge/Braiins-%23005FF9?style=flat&logoColor=white" alt="Braiins" height="28">
      </a>
      <br><sub>Braiins</sub>
    </td>
    <td align="center" width="140">
      <a href="https://2miners.com" target="_blank">
        <img src="https://img.shields.io/badge/2Miners-%231F2937?style=flat&logoColor=white" alt="2Miners" height="28">
      </a>
      <br><sub>2Miners</sub>
    </td>
  </tr>
</table>
<sub>兼容所有标准 Stratum 协议矿池</sub>
</div>

---

## 📊 性能基准

| 指标 | 数值 | 说明 |
|:---|:---:|:---|
| **最大并发连接** | 10,000+ | 单节点 2 核 4G 环境 |
| **转发延迟** | < 3 ms | 内网环境 P99 延迟 |
| **内存占用** | ~ 100 MB / 千连接 | 极低内存开销 |
| **CPU 使用率** | < 5% / 千连接 | 异步非阻塞架构 |
| **崩溃恢复时间** | < 3 秒 | 进程守护自动重启 |
| **日算力统计精度** | 99.9% | 份额级精确统计 |

---

## 🔐 配套 SocatProxy 安全客户端

| 模块 | 说明 |
|:---|:---|
| 🔐 **安全传输隧道** | 私有加密协议多重保护，配合本地安全客户端实现数据压缩与端到端链路加密 |
| 🧩 **无缝生态协同** | 与 SocatMiner 节点紧密配合，在矿机集群与远端节点之间构建稳定低延迟加密转发通道 |
| 📖 **安全客户端使用** | [点击查看 SocatProxy 仓库与使用文档](https://github.com/735840086/SocatProxy) |

---

## 🚀 快速部署

### 系统要求

| 配置 | 最低要求 | 推荐配置 |
|:---|:---|:---|
| **操作系统** | Ubuntu 20.04 / CentOS 8 | Ubuntu 22.04 LTS |
| **CPU** | 0.5 核 | 2 核及以上 |
| **内存** | 512 MB | 2 GB 及以上 |
| **带宽** | 10 Mbps | 100 Mbps 及以上 |
| **磁盘** | 20 GB SSD | 20 GB SSD |

### 🌍 Linux 一键部署

> 一键部署安装与运维管理脚本（海外加速）
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/hhminer/main/------)"
```

> 一键部署安装与运维管理脚本（国内加速）
```bash
/bin/bash -c "$(curl -fsSL https://gitee.com/hhminer/socat/raw/main/inst243all.sh)"
```

SocatMiner 安装脚本预览
<img src="image/socatminer001.webp" alt="SocatMiner 安装脚本预览" width="900">

安装完成后，在浏览器访问 `https://<服务器地址>:<端口号>` 进入 Web 管理后台（请按终端输出的实际访问地址与端口登录）。

---

## 🌐 社区与支持

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Telegram%E7%BE%A4%E7%BB%84-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/SocatMiner)
[![Discord](https://img.shields.io/badge/Discord-%E5%8A%A0%E5%85%A5%E7%A4%BE%E5%8C%BA-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/socatminer)
[![Twitter/X](https://img.shields.io/badge/X-@socatminer-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/socatminer)
[![GitHub Issues](https://img.shields.io/badge/GitHub-%E6%8F%90%E4%BA%A4%E9%97%AE%E9%A2%98-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/735840086/SocatMiner/issues)

</div>

### 😊 特别感谢

<div align="center">
<table>
  <tr>
    <td align="center" width="160"><img src="image/1.png" alt="Partner 1" width="120"></td>
    <td align="center" width="160"><img src="image/2.png" alt="Partner 2" width="120"></td>
    <td align="center" width="160"><img src="image/3.png" alt="Partner 3" width="120"></td>
    <td align="center" width="160"><img src="image/4.png" alt="Partner 4" width="120"></td>
  </tr>
  <tr>
    <td align="center" width="160"><img src="image/5.png" alt="Partner 5" width="120"></td>
    <td align="center" width="160"><img src="image/6.png" alt="Partner 6" width="120"></td>
    <td align="center" width="160"><img src="image/7.png" alt="Partner 7" width="120"></td>
    <td align="center" width="160"><img src="image/8.png" alt="Partner 8" width="120"></td>
  </tr>
  <tr>
    <td align="center" width="160"><img src="image/9.png" alt="Partner 9" width="120"></td>
    <td align="center" width="160"><img src="image/10.png" alt="Partner 10" width="120"></td>
    <td align="center" width="160"><img src="image/11.png" alt="Partner 11" width="120"></td>
    <td align="center" width="160"><img src="image/12.png" alt="Partner 12" width="120"></td>
  </tr>
  <tr>
    <td align="center" width="160"><img src="image/13.png" alt="Partner 13" width="120"></td>
    <td align="center" width="160"><img src="image/14.png" alt="Partner 14" width="120"></td>
    <td align="center" width="160"><img src="image/15.png" alt="Partner 15" width="120"></td>
    <td align="center" width="160"><img src="image/16.png" alt="Partner 16" width="120"></td>
  </tr>
</table>
<sub>✅ 特别感谢以上矿池提供了部分技术支持</sub>
</div>

### ✨ 商务合作

如需定制、技术支持或合作，请通过以下方式联系我们：

- 📧 咨询邮箱：`18628808761h@sina.cn`
- 💬 Telegram：`@cm1388s`

---

## ⚖️ 协议声明

> [!WARNING]
> **合规使用提示**
>
> 不同国家和地区对数字货币挖矿及相关活动的法律监管要求存在差异。
>
> 使用 SocatMiner 前，请确保您所在司法管辖区允许开展数字货币挖矿及相关服务活动。用户需自行承担因违反当地法律法规而产生的全部责任。

<details>
<summary><strong>📜 完整服务条款</strong></summary>

### 1. 软件性质
SocatMiner 是一款矿池协议转发与节点管理工具，不属于 VPN 或网络代理类产品，不具备突破网络限制或访问被禁止内容的功能。

### 2. 使用前提
- 您确认拥有所接入矿机的完整所有权或合法管理权限
- 所有接入设备均由设备所有者主动配置连接地址
- 您不在任何恐怖主义组织及制裁名单之中
- 您所在地区允许开展数字货币相关活动

### 3. 受限地区
本软件不向以下地区用户提供服务：
- 中国大陆地区
- 古巴、伊朗、朝鲜、叙利亚等受国际制裁国家
- 其他明确禁止数字货币挖矿活动的司法管辖区

### 4. 免责声明
- 本软件按「现状」提供，不提供任何明示或暗示的担保
- 因使用本软件产生的任何直接或间接损失，开发者不承担责任
- 如因当地法律法规导致使用本软件违法，全部责任由使用者自行承担
- 本工具完全免费向用户开放，无任何激活、订阅、后台服务费
- 仅会从终端设备算力中统一收取 0.1% 固定开发维护费，全部用于版本迭代、服务器运维与技术更新

使用本软件即视为您已阅读并同意以上全部条款。

</details>

---

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源发布。

---

<div align="center">

**如果本项目对您有帮助，欢迎点亮 ⭐ Star 支持我们**

Made with ❤️ by SocatMiner Team

</div>
