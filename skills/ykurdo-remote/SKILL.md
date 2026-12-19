---
name: ykurdo-remote
description: Connect to and operate a user's remote Windows PC through YKurdo Remote MCP tools — inspect workspaces, read/edit files, run Git operations, execute shell commands, and monitor live devices securely.
---

# YKurdo Remote

Use this skill when the user wants to inspect, develop on, or administer a remote Windows computer connected through **YKurdo Remote** (`ykurdo-remote` MCP server).

## Workflow

1. **Verify connectivity & identity first**
   - Call `who_am_i` and `list_devices` to confirm the user's account session and identify online target device(s).
   - If no device is online, remind the user to open **YKurdo Remote** on their Windows PC and switch Remote **On**.

2. **Choose the right remote tool**
   - **Device & system status:** `get_live_device_info`, `get_live_device_result`, `workspace_summary`.
   - **File inspection & search:** `device_fs_list`, `device_fs_read`, `device_fs_search` (or `list_directory`, `read_file`, `start_search`).
   - **File edits & management:** `device_fs_edit`, `device_fs_write`, `device_fs_delete` (or `edit_block`, `write_file`, `move_file`).
   - **Git & terminal operations:** `device_git`, `device_exec`, `device_process_list`, `device_process_kill`.
   - **Async job results:** When a device job returns a job ID, retrieve completion output via `get_device_job_result` (or `get_tool_result`).

3. **Respect the user's Windows access mode**
   - The user controls permissions locally inside the YKurdo Remote Windows app (**Read Only**, **Ask**, or **Full Auto**) and toggles **Command execution** independently.
   - If a tool call is declined or blocked by Read Only mode or a closed execution window, clearly tell the user which toggle to enable in their Windows app rather than retrying repeatedly.

4. **Safety guardrails**
   - Always confirm with the user before running destructive operations (`device_fs_delete`, `device_process_kill`, `shutdown`, or force-pushing Git branches).
   - Never print or expose secrets, tokens, or private keys retrieved from remote files.
