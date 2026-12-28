[![YKurdo Remote — listed on Serverdex](https://serverdex.io/brand/badge.svg)](https://serverdex.io/server/io-github-sadollahkarami1-droid-ykurdo-remote?utm_source=badge)

# YKurdo Remote

**YKurdo Remote** securely connects Google Antigravity to your Windows PC over an encrypted cloud tunnel — giving your AI agent real-time access to approved workspaces, files, Git repositories, terminal commands, and live system diagnostics from anywhere.

## Key Capabilities

- **Live Device Monitoring:** Discover online Windows devices, inspect hardware/process telemetry, and check workspace summaries.
- **Remote File System:** Browse directories, search codebases, read files, and apply targeted edits directly on your Windows machine.
- **Git & Command Execution:** Run builds, tests, Git operations, and manage background processes remotely with full auditability.
- **Owner-Controlled Security:** Choose between **Read Only**, **Ask** (per-call desktop approval), and **Full Auto** modes inside the Windows companion app, with an independent **Command execution** switch and approved folder boundaries.

## Getting Started

Install **YKurdo Remote** in your preferred AI agent platform:

- **Google Antigravity:**
  ```bash
  agy plugin install https://github.com/sadollahkarami1-droid/ykurdo-remote-plugin
  ```
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/sadollahkarami1-droid/ykurdo-remote-plugin
  ```
- **Claude Code:**
  ```text
  /plugin marketplace add sadollahkarami1-droid/ykurdo-remote-plugin
  /plugin install ykurdo-remote@ykurdo-remote-marketplace
  ```
- **Claude.ai / Claude Desktop (Custom Connector):** Add `https://ykurdo-api.sdigital.app/mcp` under **Settings → Connectors → Add custom connector**.

Then:
1. **Sign in with OAuth** when prompted — connects securely to `https://ykurdo-api.sdigital.app/mcp`.
2. **Install the Windows Companion App** from [ydesktopcommander.win](https://ydesktopcommander.win) and sign in with the same account.
3. **Toggle Remote On** in the Windows app and start working!

## Pricing & Free Credits

- **Free Tier:** Includes 5,000 free credits per device to get started.
- **Pro Plans:** Monthly, Yearly, and Lifetime subscriptions are managed securely via Stripe through your account at [ydesktopcommander.win](https://ydesktopcommander.win) and [sdigital.app](https://sdigital.app).

## Included Components

- **MCP Server:** `ykurdo-remote` (`https://ykurdo-api.sdigital.app/mcp`, OAuth 2.0 + PKCE)
- **Skill:** `/ykurdo-remote` — guided remote device inspection, file editing, Git, and command execution workflows
- **Rules:** Safety guardrails for remote device verification and destructive action confirmation

## Support

- Website & Downloads: https://ydesktopcommander.win
- Account & Billing: https://sdigital.app
- Issues & Feedback: https://github.com/sadollahkarami1-droid/ykurdo-remote-plugin/issues
