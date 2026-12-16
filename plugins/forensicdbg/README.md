# ForensicDbg plugin for Claude Code

Windows crash dump debugger: tells you why it crashed, in a window or through your AI assistant.

This plugin connects Claude Code to an installed copy of ForensicDbg, which is commercial software from Stern Look and
installed separately from [forensicdbg.com](https://www.forensicdbg.com/). It adds two things:

- ForensicDbg's MCP server, ForensicMcp. It starts `ForensicMcp.exe` from ForensicDbg's install folder,
  `%ProgramFiles%\ForensicDbg\Bin`.
- The forensicdbg-investigation skill, which tells the assistant which tools to call, and in what order, for a
  crash, hang, deadlock or heap corruption in a native Windows program.

Install ForensicDbg 1.1 or later first (the x64 installer on 64-bit Windows, ARM64 on ARM64 Windows, x86 only on
32-bit Windows). Then, in Claude Code:

```
/plugin install forensicdbg --marketplace sternlook/forensicdbg
```

(Claude Code 2.1.275 or later. With an earlier version, run `/plugin marketplace add sternlook/forensicdbg`, then
`/plugin install forensicdbg@forensicdbg`.) The repository's
[README](../../README.md) has the install commands, what is sent where ("Your data"), and the licensing. The files in
this repository are under the MIT License; ForensicDbg itself is under its
[End-User License Agreement](https://www.forensicdbg.com/eula).
