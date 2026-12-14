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
  <a href="https://acosmi.com/en/docs/openmybot"><img src="https://img.shields.io/badge/Documentation-acosmi.com%2Fen%2Fdocs%2Fopenmybot-0284C7?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Documentation: acosmi.com/en/docs/openmybot"></a>
  &nbsp;
  <a href="https://openmybot.com"><img src="https://img.shields.io/badge/Website-openmybot.com-4F46E5?style=for-the-badge" alt="openmybot.com"></a>
  &nbsp;
  <a href="https://wrokbot.com"><img src="https://img.shields.io/badge/Primary_Site-wrokbot.com-334155?style=for-the-badge" alt="wrokbot.com"></a>
</p>

<p align="center">
  <a href="README.md">简体中文</a> &nbsp;·&nbsp; <b>English</b>
</p>

> [!IMPORTANT]
> **Canonical Repository Notice**
>
> `github.com/openmybot` is the **official brand portal** maintained by **Acosmi** and does not host source code or release binaries directly.  
> **OpenMyBot** (local daemon, CLI, and MCP interface) and **wrok Bot** (desktop host, server, and web workbench) share the same **Rust** local-first engine inside our organization monorepo:
>
> - **Canonical Repository**: **[https://github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)**
> - **Official Documentation**: **[https://acosmi.com/en/docs/openmybot](https://acosmi.com/en/docs/openmybot)** ([中文文档](https://acosmi.com/zh/docs/openmybot))

---

## Overview

**OpenMyBot** connects the AI agents you already run on your computer to a local daemon, CLI, and MCP plugin — *run AI agents locally, schedule recurring tasks, set quiet hours, and review permission requests before approving sensitive operations*.

Built alongside **[wrok Bot](https://wrokbot.com)** on a shared **Rust + PostgreSQL** local-first engine, **OpenMyBot** focuses on local task orchestration, channel bindings, host drivers, and MCP integration under strict owner-controlled approval gates.

<table>
  <thead>
    <tr>
      <th width="33%">Local Daemon & Task Timers</th>
      <th width="33%">Owner Approval & Integrity</th>
      <th width="34%">MCP Plugin & Chat Channels</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Manages run queues and history locally with one-time and recurring <b>timers</b> (such as weekday morning digests), <b>quiet hours</b>, message batching, and startup at macOS login.
      </td>
      <td>
        Enforces <b>approval fingerprint checks</b> and explicit local owner confirmation — neither chat messages nor model outputs can self-approve permissions; backed by local <b>PostgreSQL 17</b> state and revocation tracking.
      </td>
      <td>
        Ships an <b>MCP host plugin</b>, account-scoped MCP connectors, and <b>Telegram, Feishu, and DingTalk</b> (standalone <code>conn/</code> gateway) channel plugins; verified on real machines with <code>wrok Code</code>.
      </td>
    </tr>
  </tbody>
</table>

---

## Quick Navigation

| Resource | Link | Description |
| :--- | :--- | :--- |
| **Canonical Source Repo** | **[github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)** | Rust workspace engine, CLI/daemon, desktop workbench, and license |
| **OpenMyBot Guide (EN)** | **[acosmi.com/en/docs/openmybot](https://acosmi.com/en/docs/openmybot)** | Installation, pairing, workspace bindings, runs, approvals & CLI reference |
| **OpenMyBot Docs (ZH)** | **[acosmi.com/zh/docs/openmybot](https://acosmi.com/zh/docs/openmybot)** | 中文完整安装配置、渠道插件、运行审批与故障排查指南 |
| **Commands & Setup** | **[openmybot/README.md](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/README.md)** | In-repo CLI commands, timers, connectors, and MCP plugin docs |
| **Host Compatibility** | **[openmybot/compat](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/compat/README.md)** · **[acosmi/wrokcode](https://github.com/acosmi/wrokcode)** | Verified `wrok Code` builds (`v1.1.27` / `v1.1.32`) and host driver status |
| **Implementation Ledger** | **[IMPLEMENTATION_LEDGER.md](https://github.com/acosmi/OpenMyBot/blob/main/IMPLEMENTATION_LEDGER.md)** | Mainline progress and hardware verification scope |
| **Related Projects** | **[wrok Bot Docs](https://acosmi.com/en/docs/wrokbot)** · **[acosmi/RSIAgent](https://github.com/acosmi/RSIAgent)** | Shared-engine AI coworker workbench · Controlled RSI runtime |

---

## Clone the Official Repository

```bash
git clone https://github.com/acosmi/OpenMyBot.git
cd OpenMyBot
```

Typical local workflow (see the **[OpenMyBot Guide](https://acosmi.com/en/docs/openmybot)** and **[Compatibility Records](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/compat/README.md)**):

```text
1. Install a verified wrok Code terminal build (v1.1.27 / v1.1.32) and configure local PostgreSQL 17
2. Start the local daemon and inspect active sender bindings via: openmybot bindings list
3. Schedule one-time or recurring timers, and monitor runs/approvals via: openmybot status --run <run-id>
```

> **Development Status**: Actively developed and validated with macOS as the first target platform; see [IMPLEMENTATION_LEDGER.md](https://github.com/acosmi/OpenMyBot/blob/main/IMPLEMENTATION_LEDGER.md) for current verification scope. Source available under the [Wrok Bot / OpenMyBot Community Use License 1.0](https://github.com/acosmi/OpenMyBot/blob/main/LICENSE).

---

<p align="center">
  <sub>
    Maintained by <a href="https://acosmi.com"><b>Acosmi</b></a> &nbsp;·&nbsp;
    Websites: <a href="https://openmybot.com">openmybot.com</a> · <a href="https://wrokbot.com">wrokbot.com</a> · <a href="https://wrok.si">wrok.si</a> &nbsp;·&nbsp;
    Contact: <a href="mailto:bot@openmybot.com">bot@openmybot.com</a> · <a href="mailto:bot@wrokbot.com">bot@wrokbot.com</a> · <a href="mailto:fuwu@acosmi.com">fuwu@acosmi.com</a>
  </sub>
</p>
