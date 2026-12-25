<div align="center">

<img src="image/socatminer-log.webp" alt="SocatMiner" width="2800">

# SocatMiner

**High-Performance Mining Pool Proxy & Full-Link Node Management System**

<h4 align="center"> MinerProxy </h4>

<p>
  <img src="https://img.shields.io/badge/Version-Stable-8B5CF6?logo=semver&logoColor=white" alt="Version">
  <a href="https://t.me/SocatMiner">
    <img src="https://img.shields.io/badge/Telegram-SocatMiner-2CA5E0?logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-22C55E?logo=open-source-initiative&logoColor=white" alt="License">
  </a>
  <a href="https://github.com/735840086/SocatMiner">
    <img src="https://img.shields.io/github/stars/735840086/SocatMiner?style=flat&color=F59E0B&logo=github" alt="GitHub Stars">
  </a>
  <img src="https://img.shields.io/badge/Performance-10K%20Concurrency-8B5CF6?logo=lightning&logoColor=white" alt="Performance">
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-06B6D4?logo=linux&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Built%20with-Rust-DEA584?logo=rust&logoColor=white" alt="Rust">
</p>

<p>
  <a href="https://github.com/735840086/SocatMiner">Repository</a>
  ·
  <a href="https://github.com/735840086/SocatMiner">Documentation</a>
  ·
  <a href="https://t.me/SocatMiner">Telegram</a>
</p>

<p>
  <a href="README.md">📜 简体中文</a>
  ·
  <strong>📜 English</strong>
</p>

## SocatMiner Dashboard Preview ##
<img src="image/socatminer1.webp" alt="SocatMiner Dashboard Preview" width="900">

</div>

---

## 📚 Overview

**SocatMiner** is a high-performance mining pool proxy and full-link node management system designed for large-scale mining farms, pool relay operators, and professional operations teams. It combines low-latency miner traffic forwarding, an exclusive fixed-quota fee model, multi-tier account and node management, and real-time visual monitoring in one unified platform.

Built on a zero-copy asynchronous **Rust** architecture, a single node reliably sustains **10,000+** concurrent miner connections with ultra-low forwarding latency. Paired with the companion [SocatProxy](https://github.com/735840086/SocatProxy) local secure client, it delivers end-to-end encrypted transport and traffic compression between mining farms and remote nodes, helping defend against link hijacking, ISP DPI inspection, and plaintext traffic sniffing.

> **Design Philosophy**: Stability First · Peak Performance · Ops-Friendly · Minimalist Workflow

---

## 💥 Key Highlight: Exclusive Fixed-Quota Fee Model

Unlike conventional percentage-based fee models, **SocatMiner** delivers an **exclusive fixed-quota fee model**. Operators set a fixed fee quota per device, and fees are collected strictly according to the configured quota—unaffected by real-time hashrate fluctuations, overclocking adjustments, or short-term variance—making node revenue **stable, transparent, and predictable**.

> **Public Billing Formula**: `Device Count × Fixed-Quota Rate = Expected Fee Revenue`

### 📊 Fixed-Quota Fee vs. Traditional Percentage Fee

| Dimension | Fixed-Quota Fee (SocatMiner Exclusive) | Traditional Percentage Fee |
|:---|:---|:---|
| **Billing Method** | Collects a fixed configured quota per connected device | Collects a variable share proportional to real-time hashrate or output |
| **Hashrate Fluctuation Impact** | Unaffected by per-rig hashrate swings; fee output remains steady | Fee output drops whenever hashrate dips; volatility flows directly into revenue |
| **Revenue Predictability** | Expected fee revenue is clear upfront from device count, simplifying budgeting | Must be estimated after actual output settles; revenue shifts with rig conditions |
| **High-Hashrate / Overclocking** | Extra yield from overclocking or tuning stays 100% with the miner, with no extra fee | Absolute fee grows as hashrate rises, creating higher cost sensitivity for miners |
| **Reconciliation Clarity** | Transparent and intuitive (`Device Count × Fixed-Quota Rate`), lowering billing friction | Requires checking historical hashrate curves and ratios, raising reconciliation effort |

### 🧮 Revenue Calculation Example

> Illustrative comparison only: assuming a nominal single-rig hashrate of `100 TH/s` and a fixed-quota rate of `1 TH/s / rig` (compared against a traditional `1%` percentage fee). Other coins and miner models convert directly using their respective hashrate units.

| Fleet Size | Hashrate Condition | Actual Total | 1% Percentage Fee | Fixed-Quota (1 TH/s / rig) | Commercial Impact |
|:---:|:---|:---:|:---:|:---:|:---|
| **10 Rigs** | Hashrate Dip `-15%` | `850 TH/s` | `8.5 TH/s` | **`10 TH/s`** | Steady revenue during dips |
| **10 Rigs** | Nominal Baseline | `1,000 TH/s` | `10 TH/s` | **`10 TH/s`** | Matches expected target |
| **10 Rigs** | Overclock `+20%` | `1,200 TH/s` | `12 TH/s` | **`10 TH/s`** | Overclock gains stay with miner |
| **100 Rigs** | Hashrate Dip `-15%` | `8,500 TH/s` | `85 TH/s` | **`100 TH/s`** | Predictable income at farm scale |
| **100 Rigs** | Overclock `+20%` | `12,000 TH/s` | `120 TH/s` | **`100 TH/s`** | Clear flat rate improves retention |
| **500 Rigs** | Hashrate Dip `-15%` | `42,500 TH/s` | `425 TH/s` | **`500 TH/s`** | Reliable budgeting for large fleets |
| **500 Rigs** | Overclock `+20%` | `60,000 TH/s` | `600 TH/s` | **`500 TH/s`** | Strong value for high-hashrate clients |

- **Flexible Multi-Coin & Multi-Pool Configuration**: Configure fixed-quota rates cleanly per node, coin, and mining pool to fit diverse hosting and operator partnerships.
- **Unified Visual Dashboard**: View online device counts, live hashrate trends, and fee statistics in one Web console for effortless daily reconciliation.
- **Low-Latency High-Concurrency Delivery**: Built to sustain 10,000+ concurrent connections per node so large mining fleets run smoothly alongside stable fee management.

---

## 🏗️ Architecture & Workflow

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">① Miner Fleet&nbsp;➔</th>
      <th align="center">② SocatProxy Client (Optional)&nbsp;➔</th>
      <th align="center">③ SocatMiner Core Node&nbsp;➔</th>
      <th align="center">④ Global Mining Pools</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>Farm Hardware Access</b><br><sub>ASIC / GPU / CPU<br>Standard Stratum Protocol</sub></td>
      <td align="center"><b>Local Encrypted Relay</b><br><sub>End-to-End Link Encryption<br>Compression &amp; Anti-DPI</sub></td>
      <td align="center"><b>Proxy &amp; Node Hub</b><br><sub>10K+ Concurrent Low-Latency Relay<br>Fixed-Quota &amp; Multi-Tier Accounts<br>Hashrate Splitting &amp; Node Control</sub></td>
      <td align="center"><b>Upstream Stratum Pools</b><br><sub>F2Pool / AntPool / ViaBTC, etc.<br>Compatible with All Stratum Pools</sub></td>
    </tr>
    <tr>
      <td align="center"><b>Visual Control Plane</b></td>
      <td colspan="3" align="left"><b>SocatMiner Web Management Console</b> (Real-Time Node Control)<br><sub>Key Views: <code>Node Deployment &amp; Routing</code> · <code>Fixed-Quota &amp; Fee Profiles</code> · <code>Live Hashrate Trends</code> · <code>Online Status &amp; Revenue Stats</code></sub></td>
    </tr>
  </tbody>
</table>

</div>

- **Direct or Encrypted Connectivity**: Miners can point straight to a `SocatMiner` node or connect through a LAN-deployed `SocatProxy` secure client for compressed, encrypted transport.
- **Centralized Policy Management**: Manage forwarding nodes, multi-tier accounts, and fixed-quota profiles by coin and pool from one intuitive Web dashboard.
- **Full-Link Observability**: Monitor device availability, hashrate curves, node health, and revenue summaries in real time for streamlined daily operations.

---

## ✨ Core Features

<div align="center">

| Feature | Description |
|:---:|:---|
| 💥 **Fixed-Quota Fee Management** | Exclusive fixed-quota fee model collecting a set quota per device—unaffected by hashrate swings, with flexible multi-rate configuration and clear reconciliation |
| 🎯 **High-Performance Proxy Relay** | Zero-copy asynchronous Rust core handling 10,000+ concurrent connections per node with millisecond latency across mainstream PoW algorithms and global pools |
| ⚡ **Full-Link Node Management** | One-click Stratum node provisioning supporting custom fee rules, hashrate splitting, and multi-tier account hierarchies |
| 🔐 **Secure Transport Synergy** | Multi-layer proprietary encryption paired with the SocatProxy local secure client for traffic compression and end-to-end link protection |
| 📊 **Visual Monitoring Dashboard** | Built-in Web console featuring real-time hashrate trends, online rig status, node metrics, and multi-dimensional revenue analytics |
| 🌐 **High Availability & Easy Setup** | One-click Linux x86 deployment with automatic process daemon recovery for low-maintenance farm operations |

</div>

---

## 💰 Supported Coins & Algorithms

<div align="center">

### 🔥 Mainstream Coins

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
<summary><strong>📋 Full Algorithm Support List (18 Algorithms)</strong></summary>

| Algorithm | Supported Coins |
|:---|:---|
| **SHA256** | BTC, BCH, SPACE, NMC |
| **Ethash / Etchash** | ETC, ETHW, ETHF, OCTA, CLORE, NEURAI, NEOXA, ZIL, CLO, UBQ, PWR, BTN |
| **Scrypt** | LTC, BEL, DOGE |
| **kHeavyHash** | KASPA, PYI, SDR, KLS |
| **Blake2s** | KDA |
| **Blake2b** | SC, HNS, Siacoin |
| **Octopus** | CFX |
| **DynexSolve** | DNX |
| **Eaglesong** | CKB |
| **Equihash** | ZEC, ZEN, BTG |
| **RandomX** | XMR, ZEPH, NEVO |
| **KawPow** | RVN, MEWC, AIPG |
| **Autolykos2** | ERG |
| **NexaPow** | NEXA |
| **Blake3** | ALPH, IRON |
| **GhostRider** | RTM, RTC, MECU, MAXE |
| **Cuckatoo32** | GRIN |
| **ProgPow** | SERO, FIRO |

</details>

---

## 🏊 Supported Mining Pools

<div align="center">
<table>
  <tr>
    <td align="center" width="140">
      <a href="https://www.f2pool.com" target="_blank">
        <img src="https://img.shields.io/badge/F2Pool-%2300A0E9?style=flat&logoColor=white" alt="F2Pool" height="32">
      </a>
      <br><sub>F2Pool</sub>
    </td>
    <td align="center" width="140">
      <a href="https://www.antpool.com" target="_blank">
        <img src="https://img.shields.io/badge/AntPool-%231677FF?style=flat&logoColor=white" alt="AntPool" height="32">
      </a>
      <br><sub>AntPool</sub>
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
      <br><sub>Poolin</sub>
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
<sub>Compatible with all standard Stratum mining pools</sub>
</div>

---

## 📊 Performance Benchmarks

| Metric | Value | Notes |
|:---|:---:|:---|
| **Max Concurrent Connections** | 10,000+ | Single node (2 vCPU / 4 GB RAM) |
| **Forwarding Latency** | < 3 ms | LAN P99 latency |
| **Memory Footprint** | ~ 100 MB / 1K connections | Ultra-low memory overhead |
| **CPU Utilization** | < 5% / 1K connections | Asynchronous non-blocking architecture |
| **Crash Recovery Time** | < 3 s | Process daemon auto-restart |
| **Daily Hashrate Accuracy** | 99.9% | Share-level precision statistics |

---

## 🔐 Companion SocatProxy Secure Client

| Module | Description |
|:---|:---|
| 🔐 **Secure Transport Tunnel** | Multi-layer proprietary encryption paired with the local secure client for traffic compression and end-to-end link encryption |
| 🧩 **Seamless Ecosystem Integration** | Works natively with SocatMiner nodes to maintain stable, low-latency encrypted relay channels between miners and remote nodes |
| 📖 **Client Documentation** | [View SocatProxy Repository & Usage Guide](https://github.com/735840086/SocatProxy) |

---

## 🚀 Quick Deployment

### System Requirements

| Component | Minimum | Recommended |
|:---|:---|:---|
| **Operating System** | Ubuntu 20.04 / CentOS 8 | Ubuntu 22.04 LTS |
| **CPU** | 0.5 vCPU | 2+ vCPUs |
| **Memory** | 512 MB | 2 GB+ |
| **Bandwidth** | 10 Mbps | 100 Mbps+ |
| **Storage** | 20 GB SSD | 20 GB SSD |

### 🌍 Linux One-Click Deployment

> One-click deployment and management script (Domestic Acceleration / China Mirror)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/735840086/hhminer/main/------)"
```

> One-click deployment and management script (Overseas Acceleration / Global)
```bash
/bin/bash -c "$(curl -fsSL https://gitee.com/hhminer/socat/raw/main/install.sh)"
```

SocatMiner Installation script preview
<img src="image/socatminer001.webp" alt="SocatMiner Installation script preview" width="900">

Once installation finishes, visit `https://<server-host>:<port>` in your browser to access the Web Management Console (using the address and port displayed in the terminal).

---

## 🌐 Community & Support

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Join%20Group-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/SocatMiner)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/socatminer)
[![Twitter/X](https://img.shields.io/badge/X-@socatminer-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/socatminer)
[![GitHub Issues](https://img.shields.io/badge/GitHub-Submit%20Issue-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/735840086/SocatMiner/issues)

</div>

### 😊 Special Thanks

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
<sub>✅ Special thanks to the mining pools above for their technical support</sub>
</div>

### ✨ Cooperation & Inquiries

For customization, technical support, or business cooperation, please reach out via:

- 📧 Email: `18628808761h@sina.cn`
- 💬 Telegram: `@cm1388s`

---

## ⚖️ Legal & Compliance

> [!WARNING]
> **Compliance Notice**
>
> Regulatory requirements governing cryptocurrency mining and related activities vary across countries and jurisdictions.
>
> Before using SocatMiner, please ensure that cryptocurrency mining and related services are permitted in your jurisdiction. Users bear sole responsibility for any consequences arising from violations of local laws and regulations.

<details>
<summary><strong>📜 Full Terms of Service</strong></summary>

### 1. Software Nature
SocatMiner is a mining pool protocol forwarding and node management tool. It is not a VPN or general network proxy product and does not provide capabilities to bypass network restrictions or access restricted content.

### 2. Prerequisites for Use
- You confirm full ownership or lawful administrative authority over all connected mining equipment
- All connected devices are actively configured with connection endpoints by their owners
- You are not affiliated with any terrorist organization or listed on any sanctions list
- Cryptocurrency-related activities are permitted in your jurisdiction

### 3. Restricted Regions
This software does not provide services to users in the following regions:
- Mainland China
- Internationally sanctioned jurisdictions including Cuba, Iran, North Korea, and Syria
- Any other jurisdiction that explicitly prohibits cryptocurrency mining activities

### 4. Disclaimer
- This software is provided "as is", without any express or implied warranties
- Developers assume no liability for any direct or indirect losses resulting from use of this software
- If use of this software is unlawful under local laws or regulations, the user bears sole responsibility
- This tool is completely free to use, with no activation, subscription, or backend service fees
- Only a fixed **0.1%** development and maintenance fee is collected uniformly from connected device hashrate to fund version updates, server maintenance, and ongoing technical support

By using this software, you acknowledge that you have read and agreed to all of the terms above.

</details>

---

## 📄 License

This project is open-sourced under the [MIT License](LICENSE).

---

<div align="center">

**If you find this project helpful, please consider giving it a ⭐ Star!**

Made with ❤️ by SocatMiner Team

</div>
