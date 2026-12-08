# Nuanu AI Lab

An AI-native R&D lab in Nuanu, Bali. We build products and infrastructure for a world where AI agents work, pay and make deals. This page lists what we publish as open source.

[Website](https://nuanu.ai) · [X](https://x.com/nuanuailab) · [LinkedIn](https://www.linkedin.com/company/nuanu-ai-lab) · [Telegram](https://t.me/nuanuailab)

## Start here

### [Immunity Core](https://github.com/nuanu-ai/immunity-core)

The open-source detection core of Artificial Immunity, for a Mac where AI coding agents work. It checks dependencies against OSV and CISA KEV, judges program starts and new files with SigmaHQ and Elastic rules, and says what it could not see. It reports and blocks nothing. Rust, MIT.

```sh
git clone https://github.com/nuanu-ai/immunity-core && cd immunity-core && ./build
```

[Website](https://immunity.bot) · [Docs](https://immunity.bot/docs/) · [Signed builds of the Mac app](https://github.com/nuanu-ai/immunity-releases/releases/latest)

### [Agent Payment Node (APN)](https://github.com/nuanu-ai/agent-payment-node)

A local-first payment runtime and MCP server for AI agents: x402 purchases and USDC transfers on EVM, Solana and TRON, under limits the owner sets. Direct transfers wait for the owner's approval in a terminal. TypeScript, MIT.

```sh
brew install nuanu-ai/tap/apn
```

[Website](https://agentpaymentnode.com) · [Docs](https://github.com/nuanu-ai/agent-payment-node/blob/main/docs/README.md) · [Releases](https://github.com/nuanu-ai/agent-payment-node/releases)

## More open source

| Project | What it is |
| --- | --- |
| [Corpus](https://github.com/nuanu-ai/Corpus) | A self-hosted AI workspace for company documents and business data. Every answer points to its evidence. Public beta, Apache-2.0. |
| [Slatrix](https://github.com/nuanu-ai/slatrix) | A native macOS client for Matrix that works the way Slack does. Apache-2.0. |
| [git-sight](https://github.com/nuanu-ai/git-sight) | A macOS app that shows the work coding agents left behind in every repository at once: uncommitted files, unpushed commits, stashes, worktrees. Read-only, MIT. |
| [VibeShield](https://github.com/nuanu-ai/vibeshield) | Security checks for a repository you did not read line by line: five scanners in a throwaway sandbox, then a short list of fixes, each with a prompt for a coding agent. Experimental. |
| [AI Hottell](https://github.com/nuanu-ai/ai-hottell-testing) | Self-hosted telemetry for a team that works with Claude Code and Codex: server, dashboard and macOS clients in Docker Compose. The guide is in Russian. MIT. |
| [MagicBrowse](https://github.com/nuanu-ai/magicbrowse) | A browser automation runtime for AI agents: drives Chromium over CDP with a planner and navigator loop, plus exact click, type and fill steps. MIT. |
| [Fintech: How Money Moves](https://github.com/nuanu-ai/fintech-textbook-2026) | A textbook in 65 lessons on payments, cards, stablecoins and purchases made by AI agents, with exercises and primary sources. |

## Also from the Lab

These are products, not open source.

- [Agentify](https://agentify.ad) shows how AI assistants describe a business and which sources they cite.
- [Nuanu App](https://app.nuanu.com) is the guest app of Nuanu city: a 3D map, food and buses, tickets and QR payments.

Pilots and the rest of the work are at [nuanu.ai](https://nuanu.ai).

## Working with us

- **Found a vulnerability?** Report it privately: open the Security tab of the repository and choose "Report a vulnerability". Please do not open a public issue for it.
- **Found a bug or have an idea?** Open an issue in the repository it concerns. Each project's `CONTRIBUTING.md` says how changes are accepted.
- **Want to build with the Lab?** Start at [nuanu.ai](https://nuanu.ai).
