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
  <a href="https://acosmi.com/en/docs/openmybot"><img src="https://img.shields.io/badge/Documentation-acosmi.com%2Fen%2Fdocs%2Fopenmybot-0284C7?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Documentation: acosmi.com/en/docs/openmybot"></a>
  &nbsp;
  <a href="https://openmybot.com"><img src="https://img.shields.io/badge/Website-openmybot.com-4F46E5?style=for-the-badge" alt="openmybot.com"></a>
  &nbsp;
  <a href="https://wrokbot.com"><img src="https://img.shields.io/badge/wrok_Bot-wrokbot.com-334155?style=for-the-badge" alt="wrokbot.com"></a>
</p>

<p align="center">
  <a href="README.md">简体中文</a> &nbsp;·&nbsp; <b>English</b>
</p>

> [!IMPORTANT]
> **Canonical Repository Notice**
>
> `github.com/openmybot` is the **official brand portal** maintained by **Acosmi** and does not host source code directly.  
> All source code, engineering ledgers, issues, and pull requests for **OpenMyBot** live in our organization monorepo:
>
> - **Canonical Repository**: **[https://github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)**
> - **Official Documentation**: **[https://acosmi.com/en/docs/openmybot](https://acosmi.com/en/docs/openmybot)** ([中文文档](https://acosmi.com/zh/docs/openmybot))

---

## What is OpenMyBot?

**OpenMyBot** is an **open-source Grok Bot alternative** built in **Rust**, sharing **[wrok Bot](https://wrokbot.com)**'s local-first core engine.

It brings **agent collaboration, browser automation, and native computer use** to your workflow — accessible via **CLI, MCP (Model Context Protocol), plugins, or embedded directly into any agent**.

<table>
  <thead>
    <tr>
      <th width="33%">CLI · MCP · Plugins · Any Agent</th>
      <th width="33%">Agent Collaboration & Channels</th>
      <th width="34%">Browser & Native Computer Use</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Powered by <b>wrok Bot</b>'s Rust core without locking you into a single UI: connect through the CLI, an MCP server, host plugins, or embed its bot capabilities into any external or custom agent.
      </td>
      <td>
        Orchestrates multi-agent collaboration, local background/foreground daemons, recurring timers, quiet hours, and messaging channel plugins (<b>Telegram, Feishu, DingTalk</b>).
      </td>
      <td>
        Provides governed browser automation and native desktop interaction (screen streaming, input control, instant <b>manual takeover</b>, and <b>stop controls</b>) backed by local PostgreSQL persistence and owner approval gates.
      </td>
    </tr>
  </tbody>
</table>

---

## Quick Navigation

| Resource | Link | Description |
| :--- | :--- | :--- |
| **Canonical Source Repo** | **[github.com/acosmi/OpenMyBot](https://github.com/acosmi/OpenMyBot)** | Shared Rust core engine for OpenMyBot & wrok Bot, plus license terms |
| **OpenMyBot Guide (EN)** | **[acosmi.com/en/docs/openmybot](https://acosmi.com/en/docs/openmybot)** | Installation, channel pairing, MCP integration, runs, approvals & CLI reference |
| **OpenMyBot Docs (ZH)** | **[acosmi.com/zh/docs/openmybot](https://acosmi.com/zh/docs/openmybot)** | 中文完整安装配置、宿主接入、渠道绑定与运行审批指南 |
| **Commands & Compatibility** | **[openmybot/README.md](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/README.md)** · **[Compat](https://github.com/acosmi/OpenMyBot/blob/main/openmybot/compat/README.md)** | CLI commands, timers, MCP plugin package & host compatibility status |
| **Implementation Ledger** | **[IMPLEMENTATION_LEDGER.md](https://github.com/acosmi/OpenMyBot/blob/main/IMPLEMENTATION_LEDGER.md)** | Mainline engineering progress and platform validation records |
| **Acosmi Ecosystem** | **[wrok Bot](https://wrokbot.com)** · **[wrok Code](https://github.com/acosmi/wrokcode)** · **[RSIAgent](https://github.com/acosmi/RSIAgent)** | Shared-core AI coworker workbench · One-person AI workspace · Controlled RSI runtime |

---

## Clone the Official Repository

```bash
git clone https://github.com/acosmi/OpenMyBot.git
cd OpenMyBot
```

Key workspace directories:

```text
openmybot/              OpenMyBot CLI, local daemon, MCP plugin package & integration guides
conn/                   Standalone connector gateway and messaging channel plugins
crates/                 Shared wrok Bot Rust core (agent collaboration, browser/OS control, storage & auth)
IMPLEMENTATION_LEDGER.md Mainline implementation ledger and validation scope
```

For full setup and integration instructions, visit the **[OpenMyBot Documentation](https://acosmi.com/en/docs/openmybot)**. First-party code is source-available under the [Wrok Bot / OpenMyBot Community Use License 1.0](https://github.com/acosmi/OpenMyBot/blob/main/LICENSE).

---

<p align="center">
  <sub>
    Maintained by <a href="https://acosmi.com"><b>Acosmi</b></a> &nbsp;·&nbsp;
    Websites: <a href="https://openmybot.com">openmybot.com</a> · <a href="https://wrokbot.com">wrokbot.com</a> · <a href="https://wrok.si">wrok.si</a> &nbsp;·&nbsp;
    Contact: <a href="mailto:bot@openmybot.com">bot@openmybot.com</a> · <a href="mailto:bot@wrokbot.com">bot@wrokbot.com</a> · <a href="mailto:fuwu@acosmi.com">fuwu@acosmi.com</a>
  </sub>
</p>
