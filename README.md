# YKurdo Remote

**YKurdo Remote** securely connects Google Antigravity to your Windows PC over an encrypted cloud tunnel — giving your AI agent real-time access to approved workspaces, files, Git repositories, terminal commands, and live system diagnostics from anywhere.

## Key Capabilities

- **Live Device Monitoring:** Discover online Windows devices, inspect hardware/process telemetry, and check workspace summaries.
- **Remote File System:** Browse directories, search codebases, read files, and apply targeted edits directly on your Windows machine.
- **Git & Command Execution:** Run builds, tests, Git operations, and manage background processes remotely with full auditability.
- **Owner-Controlled Security:** Choose between **Read Only**, **Ask** (per-call desktop approval), and **Full Auto** modes inside the Windows companion app, with an independent **Command execution** switch and approved folder boundaries.

## Getting Started

1. **Install the plugin** in Antigravity (via the Marketplace or `agy plugin install https://github.com/sadollahkarami1-droid/ykurdo-remote-plugin`).
2. **Sign in with OAuth** when prompted by Antigravity — connects securely to `https://ykurdo-api.sdigital.app/mcp`.
3. **Install the Windows Companion App** from [ydesktopcommander.win](https://ydesktopcommander.win) and sign in with the same account.
4. **Toggle Remote On** in the Windows app and start working from Antigravity!

## Pricing & Free Trial

- **Free Trial:** Includes a 30-day free trial with 5,000 credits per device.
- **Pro Plans:** Monthly, Yearly, and Lifetime subscriptions are managed securely via Stripe through your account at [ydesktopcommander.win](https://ydesktopcommander.win) and [sdigital.app](https://sdigital.app).

## Included Components

- **MCP Server:** `ykurdo-remote` (`https://ykurdo-api.sdigital.app/mcp`, OAuth 2.0 + PKCE)
- **Skill:** `/ykurdo-remote` — guided remote device inspection, file editing, Git, and command execution workflows
- **Rules:** Safety guardrails for remote device verification and destructive action confirmation

## Support

- Website & Downloads: https://ydesktopcommander.win
- Account & Billing: https://sdigital.app
- Issues & Feedback: https://github.com/sadollahkarami1-droid/ykurdo-remote-plugin/issues
