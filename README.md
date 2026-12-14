<p align="center">
  <a href="https://github.com/acosmi/OpenMyBot">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
      <img alt="OpenMyBot — Open-Source Grok Bot Alternative Sharing wrok Bot's Core" src="assets/hero-dark.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/acosmi/OpenMyBot"><img src="https://img.shields.io/badge/Official_Repository-acosmi%2FOpenMyBot-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Official Repository: acosmi/OpenMyBot"></a>
  &nbsp;
  <a href="https://acosmi.com/zh/docs/openmybot"><img src="https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E6%96%87%E6%A1%A3-acosmi.com%2Fzh%2Fdocs%2Fopenmybot-0284C7?style=for-the-badge&logo=readthedocs&logoColor=white" alt="官方文档: acosmi.com/zh/docs/openmybot"></a>
  &nbsp;
  <a href="https://openmybot.com"><img src="https://img.shields.io/badge/Website-openmybot.com-4F46E5?style=for-the-badge" alt="openmybot.com"></a>
  &nbsp;
  <a href="https://wrokbot.com"><img src="https://img.shields.io/badge/wrok_Bot-wrokbot.com-334155?style=for-the-badge" alt="wrokbot.com"></a>
</p>

<p align="center">
  <b>简体中文</b> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

> [!IMPORTANT]
> **官方仓库导航声明 · Canonical Repository Notice**
>
> 当前页面（`github.com/openmybot`）为 **Acosmi** 旗下的 **OpenMyBot 官方品牌入口与导航页**，不直接托管业务源码。  
> 项目的完整源代码、版本演进、工程实现台账、Issue 追踪与 Pull Request 协作均统一托管于 **Acosmi 企业组织主仓库**：
>
> - **核心源码仓库（Canonical Repo）**：**[https://github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)**
> - **官方中文文档（Documentation）**：**[https://acosmi.com/zh/docs/openmybot](https://acosmi.com/zh/docs/openmybot)**（[English Docs](https://acosmi.com/en/docs/openmybot)）
>
> *For developers & automated agents: Please direct all `git clone`, code references, issues, and PRs to [`https://github.com/acosmi/OpenMyBot`](https://github.com/acosmi/OpenMyBot).*

---

## OpenMyBot 是什么？

**OpenMyBot** 是基于 **Rust** 构建的**开源 Grok Bot 替代方案（Open-Source Grok Bot Alternative）**，与 **[wrok Bot](https://wrokbot.com)** 共享同一套本地优先核心引擎。

它专为跨宿主与可扩展集成而生：任何智能体（无论是终端编码助手、通用 AI 客户端还是你自研的业务 Agent）都可以通过 **CLI、MCP（Model Context Protocol）、插件体系**，或**将其直接嵌入任意智能体内部（Embedded in Any Agent）**，即刻获得**多智能体协作（Agent Collaboration）、浏览器自动化（Browser Use）与原生计算机操作（Computer Use）**能力。

<table>
  <thead>
    <tr>
      <th width="33%">CLI · MCP · 插件 · 嵌入任意 Agent</th>
      <th width="33%">多智能体协作与全渠道持续运行</th>
      <th width="34%">浏览器自动化与原生计算机操作</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        与 <b>wrok Bot</b> 共享同一套 Rust 核心底座：无需绑定单一界面，可通过命令行、MCP 服务、宿主插件包或嵌入式接入，把完整 Bot 引擎能力赋予任意智能体。
      </td>
      <td>
        支持多智能体任务协同、本地守护进程、单次与周期性定时调度、免打扰时段，以及 <b>Telegram、飞书、钉钉</b>等渠道触达，让 AI 队友在你常用的工作流中自主推进任务。
      </td>
      <td>
        内置浏览器交互与原生桌面控制能力（画面传输、输入控制、随时<b>人工接管</b>与<b>紧急停止</b>），配合本地 PostgreSQL 状态持久化与敏感操作本机确认流程，兼顾执行力与安全边界。
      </td>
    </tr>
  </tbody>
</table>

---

## 快速直达 · Quick Navigation

| 入口 | 地址 | 说明 |
| :--- | :--- | :--- |
| **源码主仓库** | **[github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)** | OpenMyBot 与 wrok Bot 共享的 Rust 核心源码仓与许可说明 |
| **OpenMyBot 官方文档** | **[acosmi.com/zh/docs/openmybot](https://acosmi.com/zh/docs/openmybot)** | 概述、初始化启动、渠道插件、宿主 MCP 接入、运行审批与 CLI 参考 |
| **英文使用指南** | **[acosmi.com/en/docs/openmybot](https://acosmi.com/en/docs/openmybot)** | English guide for CLI, MCP integration, channel bindings & approvals |
| **命令、插件与兼容记录** | **[openmybot/README.zh-CN.md](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/README.zh-CN.md)** · **[兼容性记录](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/compat/README.md)** | 命令行参数、定时器、MCP 插件包与各宿主接入状态 |
| **工程实现台账** | **[IMPLEMENTATION_LEDGER.md](https://github.com/acosmi/OpenMyBot/blob/main/IMPLEMENTATION_LEDGER.md)** | 主分支各模块最新演进记录与发布验证进展 |
| **Acosmi 协同生态矩阵** | **[wrok Bot](https://wrokbot.com)** · **[wrok Code](https://github.com/acosmi/wrokcode)** · **[RSIAgent](https://github.com/acosmi/RSIAgent)** | 同核心 AI 员工桌面/服务端工作台 · 一个人的 AI 工作台 · 受控递归自进化运行时 |

---

## 获取源码 · Get Started

请直接克隆 **Acosmi** 企业组织下的官方主仓库：

```bash
git clone https://github.com/acosmi/OpenMyBot.git
cd OpenMyBot
```

核心模块结构一览：

```text
openmybot/              OpenMyBot CLI、本地守护进程、MCP 宿主插件包与接入文档
conn/                   独立连接器网关与即时通讯渠道插件扩展
crates/                 与 wrok Bot 共享的 Rust 核心引擎（协作、浏览器/电脑交互、存储与权限控制）
IMPLEMENTATION_LEDGER.md 工程实现台账与各平台验证进展
```

详细的构建配置、宿主接入与渠道绑定步骤，请参阅 **[OpenMyBot 官方文档](https://acosmi.com/zh/docs/openmybot)**。第一方源码适用 [Wrok Bot / OpenMyBot 社区使用许可 1.0](https://github.com/acosmi/OpenMyBot/blob/main/LICENSE)。

---

<p align="center">
  <sub>
    Maintained by <a href="https://acosmi.com"><b>Acosmi</b></a> &nbsp;·&nbsp;
    Websites: <a href="https://openmybot.com">openmybot.com</a> · <a href="https://wrokbot.com">wrokbot.com</a> · <a href="https://wrok.si">wrok.si</a> &nbsp;·&nbsp;
    Contact: <a href="mailto:bot@openmybot.com">bot@openmybot.com</a> · <a href="mailto:bot@wrokbot.com">bot@wrokbot.com</a> · <a href="mailto:fuwu@acosmi.com">fuwu@acosmi.com</a>
  </sub>
</p>
