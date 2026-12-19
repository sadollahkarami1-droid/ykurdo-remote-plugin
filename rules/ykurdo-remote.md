---
trigger: model_decision
description: Operational safety and access-mode guardrails whenever calling YKurdo Remote MCP tools on a connected Windows PC.
---

# YKurdo Remote Operational Rules

- Before running remote file, Git, or command operations on a user's Windows PC, verify an online device exists using `list_devices`.
- Respect the access mode configured by the user in the YKurdo Remote Windows app (`Read Only`, `Ask`, or `Full Auto`). If an operation is rejected due to access policy, report the exact requirement to the user instead of retrying in a loop.
- Always ask for explicit user confirmation before executing destructive remote actions (deleting files, killing system processes, or shutting down/restarting the remote machine).
- Never echo or commit credentials, API tokens, or private key files read from a remote machine.
