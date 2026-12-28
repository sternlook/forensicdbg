# ForensicDbg for AI assistants

ForensicDbg is commercial software from Stern Look, used under its
[End-User License Agreement](https://www.forensicdbg.com/eula). This repository holds no
ForensicDbg source code. It holds only the files that connect an AI assistant to an installed copy of ForensicDbg: a
Claude Code plugin, an agent skill, configuration examples and an MCP registry entry. The MIT License in
[LICENSE](LICENSE) covers these files only. It grants no rights to ForensicDbg itself, and no right to use the
ForensicDbg or Stern Look names.

## What it is

Windows crash dump debugger: shows what failed and where, in a window or through your AI assistant.

It's a debugger for native Windows programs in user mode. It opens crash dumps (`.dmp`) of x86, x64 and ARM64
programs, attaches to a running process, and runs a program under the debugger. You can't step through code or set breakpoints with it.

ForensicMcp, its MCP server, lets an AI assistant do the same on its own: open a dump, attach to a process, or, if you
allow it, run a program it has built, and then ask for the exception triage, every thread's stack, locals, typed objects, memory, the
heap, locks and the wait graph of a deadlock, as structured results. Its tools read the dump or process, and never
write to its memory. The exceptions: attach, break and continue stop and resume a running process; attach starts a
short thread in it, as any debugger does when it attaches (Windows makes that thread, with its stack); while it is
attached, Windows marks the process as being debugged, which a program can check (IsDebuggerPresent) and act on; attach
with stop_on_exit sets a hardware breakpoint in its threads until it lets the process go; save_dump writes a new dump file;
report_problem sends a report when you ask; enter_license saves a license key you give it; start_trial (1.1 and later)
starts this computer's free trial, only after you tell the assistant to; launch stays off until you turn it on.

## Install

1. Install ForensicDbg 1.0.323 or later from
   [forensicdbg.com](https://www.forensicdbg.com/download?utm_source=github&utm_medium=listing&utm_campaign=listings):
   the x64 installer on 64-bit Windows (it debugs 32-bit programs too), ARM64 on ARM64 Windows, x86 on 32-bit Windows. ForensicMcp is installed with it.
2. Add it to your assistant.

**Claude Code**, the server and the skill together, from this repository's plugin marketplace:

```
claude plugin marketplace add sternlook/forensicdbg
claude plugin install forensicdbg@forensicdbg
```

Or the server alone:

```
claude mcp add --scope user ForensicDbg -- "C:\Program Files\ForensicDbg\Bin\ForensicMcp.exe"
```

**GitHub Copilot CLI**:

```
copilot mcp add ForensicDbg -- "C:\Program Files\ForensicDbg\Bin\ForensicMcp.exe"
```

**GitHub Copilot in VS Code** (1.143 or later, in a local window): VS Code and Copilot CLI share one settings file, so the `copilot mcp add` command above sets up both. Without the CLI, add ForensicDbg to the `mcpServers` object of `%USERPROFILE%\.copilot\mcp-config.json`:

```
"ForensicDbg": {
  "type": "stdio",
  "command": "C:\\Program Files\\ForensicDbg\\Bin\\ForensicMcp.exe",
  "args": [],
  "tools": ["*"]
}
```

**Visual Studio 2022** (17.14 or later): add ForensicDbg to the `servers` object of `%USERPROFILE%\.mcp.json`, then in Copilot Chat's Agent mode tick ForensicDbg in the tools list. Name it in your request ("Using ForensicDbg, open ..."), because Copilot doesn't always turn to it by itself:

```
"ForensicDbg": {
  "type": "stdio",
  "command": "C:\\Program Files\\ForensicDbg\\Bin\\ForensicMcp.exe"
}
```

**Cursor**: add ForensicDbg to the `mcpServers` object of `%USERPROFILE%\.cursor\mcp.json`, keeping the inner quotes:

```
"ForensicDbg": {
  "command": "\"C:\\Program Files\\ForensicDbg\\Bin\\ForensicMcp.exe\""
}
```

**Codex CLI**:

```
codex mcp add forensicdbg -- "C:\Program Files\ForensicDbg\Bin\ForensicMcp.exe"
```

**Claude Desktop**: in Claude choose File > Settings..., then Developer, and Edit Config in the Local MCP servers panel.
Add this to the `mcpServers` object, save, and restart Claude with File > Exit:

```
"ForensicDbg": {
  "command": "C:\\Program Files\\ForensicDbg\\Bin\\ForensicMcp.exe"
}
```

**Any other assistant** that can start a local MCP server (stdio): the command is
`C:\Program Files\ForensicDbg\Bin\ForensicMcp.exe`, with no arguments.

The path is the same for every installer in step 1: `Bin` is the folder of the programs for your Windows. If Windows
isn't on drive C, use your Program Files folder; the plugin finds it by itself. The plugin starts the server by this
path, so Claude Code needs no restart after you install ForensicDbg. If you installed the plugin first, the server
shows as failed in `/mcp`: install ForensicDbg, then choose **Reconnect** from the server's menu in `/mcp`.

The plugin's tools are named `mcp__plugin_forensicdbg_ForensicDbg__*`, so a permission rule for `mcp__ForensicDbg__*`
doesn't cover them: add the rule `mcp__plugin_forensicdbg_ForensicDbg__*` in `/permissions` to let them run without a
prompt.

If you added the server or the skill by hand before, remove them when you install the plugin, or Claude Code has each
twice: run `claude mcp remove ForensicDbg --scope user`, and `rmdir` the `forensicdbg-investigation` link in
`%USERPROFILE%\.claude\skills`.

**Updates.** Claude Code doesn't update plugins from this marketplace by itself unless you turn auto-update on for it.
Each ForensicDbg release updates the plugin here. To get it, run `claude plugin marketplace update forensicdbg`, then
`claude plugin update forensicdbg@forensicdbg`, and restart Claude Code.

ForensicDbg's [AI Tools Setup help page](https://static.forensicdbg.com/help/ai-setup.html) has the details for each
assistant: checking it's connected, letting its tools run without a prompt each time, adding the skill by hand, and
letting it run programs under the debugger.

## Then

Ask your assistant about a crash: "Open C:\dumps\app.dmp and find out why it crashed." The server tells the assistant
what it is for, and the skill names the tools to call and in what order.

## Your data

ForensicDbg doesn't send us the crash dumps, processes or memory you examine, except in a crash report or problem
report you choose to send. A crash report of ForensicDbg itself can hold parts of what it was showing. When an AI
assistant uses ForensicMcp, what ForensicMcp returns, which includes data from the dump or process, goes to that
assistant, under its provider's terms. Under an online license, ForensicDbg sends our server the license, the versions
of ForensicDbg and Windows, the processor architecture, and a random id and the time of each assistant session, and nothing about the dump. With no license,
ForensicDbg sends a hash that identifies the computer when it starts, to check whether the computer can have a Trial, and
again if you start one. To find symbols and source files, ForensicDbg asks symbol and source
servers for them by the names of the modules and files it needs: Microsoft's symbol server by default, the host that
a program's PDB names for its source files (Source Link), and others only if you turn them on in Settings or add them
yourself. The
[privacy policy](https://www.forensicdbg.com/privacy) says what is sent, why, and for how long it
is kept.

The plugin's `network.hosts` lists the fixed hosts ForensicDbg can contact, by default or once you turn them on. It
also downloads source files from the host that a program's PDB names (Source Link), and you can add symbol servers of
your own.

## Licensing and support

- [Pricing and licenses](https://www.forensicdbg.com/pricing-plans?utm_source=github&utm_medium=listing&utm_campaign=listings)
- [End-User License Agreement](https://www.forensicdbg.com/eula)
- [Privacy policy](https://www.forensicdbg.com/privacy)
- [Support](https://www.forensicdbg.com/contact), or **Help > Report a Problem** in ForensicDbg
  ([how](https://static.forensicdbg.com/help/report-a-problem.html))

Issues about the files in this repository are welcome here. For problems with ForensicDbg itself, use Report a Problem
in ForensicDbg, which reaches our support queue.

ForensicDbg is a product of Stern Look.
