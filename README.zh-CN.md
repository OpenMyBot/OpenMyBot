<p align="center">
  <a href="https://github.com/acosmi/OpenMyBot">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
      <img alt="OpenMyBot — Local-First AI Agent Daemon, CLI & MCP Interface by Acosmi" src="assets/hero-dark.svg" width="100%">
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
  <a href="https://wrokbot.com"><img src="https://img.shields.io/badge/Primary_Site-wrokbot.com-334155?style=for-the-badge" alt="wrokbot.com"></a>
</p>

<p align="center">
  <b>简体中文</b> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

> [!IMPORTANT]
> **官方仓库导航声明 · Canonical Repository Notice**
>
> 当前页面（`github.com/openmybot`）为 **Acosmi** 旗下的 **OpenMyBot 官方品牌入口与导航页**，不直接托管业务源码或安装包。  
> **OpenMyBot**（本地守护进程、CLI 与 MCP 接口）与 **wrok Bot**（桌面宿主、服务端与 Web 工作台）共享同一套 **Rust** 本地优先引擎，全部源代码、实现台账、Issue 与 Pull Request 统一维护于 **Acosmi 企业组织主仓库**：
>
> - **核心源码仓库（Canonical Repo）**：**[https://github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)**
> - **官方中文文档（Documentation）**：**[https://acosmi.com/zh/docs/openmybot](https://acosmi.com/zh/docs/openmybot)**（[English Docs](https://acosmi.com/en/docs/openmybot)）
>
> *For developers & automated agents: Please direct all `git clone`, code references, issues, and PRs to [`https://github.com/acosmi/OpenMyBot`](https://github.com/acosmi/OpenMyBot).*

---

## 关于 OpenMyBot

**OpenMyBot** 让你通过命令行（CLI）或 MCP 插件，把日常任务安全地交给本机已有的 AI 智能体执行——*在自己的电脑上运行智能体、安排定时任务、审阅并批准敏感操作*。

它与桌面工作台产品 **[wrok Bot](https://wrokbot.com)** 基于同一套 **Rust + PostgreSQL** 本地优先引擎构建：**OpenMyBot** 专注于轻量级本地前台/后台守护进程、渠道绑定、宿主驱动与 MCP 服务接入；在严格的所有者审批门禁下，让智能体在你常用的终端与即时通讯渠道里稳定协作。

<table>
  <thead>
    <tr>
      <th width="33%">本机守护进程与任务调度</th>
      <th width="33%">敏感操作本机审批与防篡改</th>
      <th width="34%">MCP 插件与即时通讯渠道</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        守护进程在本机管理任务队列与运行记录，支持单次与周期性<b>定时任务</b>（如工作日早间消息整理）、<b>免打扰时段</b>（Quiet Hours）、消息合并及 macOS 登录自动启动。
      </td>
      <td>
        内置<b>审批指纹核对</b>与显式权限确认流程——渠道消息与模型输出均无法自行批准敏感操作；基于本地 <b>PostgreSQL 17</b> 持久化状态、结果摘要与凭据撤销补偿记录。
      </td>
      <td>
        提供宿主 <b>MCP 插件包</b>、按账号隔离的 MCP 连接器，以及 <b>Telegram、飞书、钉钉</b>（独立连接器网关 <code>conn/</code>）渠道插件；已通过 <code>wrok Code</code> 真机版本校验。
      </td>
    </tr>
  </tbody>
</table>

---

## 快速直达 · Quick Navigation

| 入口 | 地址 | 说明 |
| :--- | :--- | :--- |
| **源码主仓库** | **[github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)** | Rust 核心引擎、CLI / 守护进程、桌面端源码与社区许可协议 |
| **OpenMyBot 官方文档** | **[acosmi.com/zh/docs/openmybot](https://acosmi.com/zh/docs/openmybot)** | 概述、初始化启动、渠道插件、绑定目录、审批运行与 CLI 参考 |
| **英文使用指南** | **[acosmi.com/en/docs/openmybot](https://acosmi.com/en/docs/openmybot)** | English documentation for installation, bindings, runs & MCP |
| **命令与插件手册** | **[openmybot/README.zh-CN.md](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/README.zh-CN.md)** | 仓库内 OpenMyBot 命令行参数、定时器、连接器与插件包说明 |
| **宿主兼容性记录** | **[openmybot/compat](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/compat/README.md)** · **[wrok Code 发版仓](https://github.com/acosmi/wrokcode)** | 已通过真机校验的 `wrok Code`（`v1.1.27` / `v1.1.32`）及各驱动状态 |
| **实现台账与验证范围** | **[IMPLEMENTATION_LEDGER.md](https://github.com/acosmi/OpenMyBot/blob/main/IMPLEMENTATION_LEDGER.md)** | 各模块已合入主分支的能力清单与待真机验收事项 |
| **关联生态项目** | **[wrok Bot 文档](https://acosmi.com/zh/docs/wrokbot)** · **[acosmi/RSIAgent](https://github.com/acosmi/RSIAgent)** | 同引擎 AI 员工全栈工作台 · 受控递归自我改进运行时 |

---

## 获取源码与快速开始 · Get Started

请直接克隆 **Acosmi** 企业组织下的官方主仓库：

```bash
git clone https://github.com/acosmi/OpenMyBot.git
cd OpenMyBot
```

标准本机使用主线（详见 **[OpenMyBot 官方文档](https://acosmi.com/zh/docs/openmybot)** 与 **[宿主兼容性记录](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/compat/README.md)**）：

```text
1. 安装已通过真机验证的终端宿主 wrok Code（v1.1.27 / v1.1.32）并准备本地 PostgreSQL 17
2. 启动本地守护进程，执行 openmybot bindings list 查看已启用的发送者与工作目录绑定
3. 配置单次或周期定时器安排任务，使用 openmybot status --run <run-id> 跟踪进度并审阅待批请求
```

> **开发与验证说明**：项目当前处于积极开发与真机验证阶段（macOS 为首发目标平台；其他宿主驱动及完整渠道收发正按[实现台账](https://github.com/acosmi/OpenMyBot/blob/main/IMPLEMENTATION_LEDGER.md)逐项推进验收）。第一方源码适用 [Wrok Bot / OpenMyBot 社区使用许可 1.0](https://github.com/acosmi/OpenMyBot/blob/main/LICENSE)。

---

<p align="center">
  <sub>
    Maintained by <a href="https://acosmi.com"><b>Acosmi</b></a> &nbsp;·&nbsp;
    Websites: <a href="https://openmybot.com">openmybot.com</a> · <a href="https://wrokbot.com">wrokbot.com</a> · <a href="https://wrok.si">wrok.si</a> &nbsp;·&nbsp;
    Contact: <a href="mailto:bot@openmybot.com">bot@openmybot.com</a> · <a href="mailto:bot@wrokbot.com">bot@wrokbot.com</a> · <a href="mailto:fuwu@acosmi.com">fuwu@acosmi.com</a>
  </sub>
</p>
