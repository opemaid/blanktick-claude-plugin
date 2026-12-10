# Blanktick for Claude

**Blanktick protects your AI.** Ask Claude how well the AI on this Windows PC is
protected (hijackable agents, open model servers, AI keys in plain text, changed MCP
tools) and the PC it runs on, and get answers read off the machine instead of guesses.
This plugin connects Claude Code to [Blanktick](https://blanktick.org), free, offline
and open source, through Blanktick's own MCP server. Needs Blanktick 0.2.0 or later
for the fix tools.

**Windows only.** Install Blanktick first from [blanktick.org](https://blanktick.org)
or build it from [github.com/opemaid/blanktick](https://github.com/opemaid/blanktick).
This plugin does not include or download Blanktick.

## What you get

- **The `blanktick` MCP server**: thirteen tools. Eleven are questions; two apply and
  undo Blanktick's fixes, and only if you allow it (see below).
- **The `security-checkup` skill**: tells Claude to report what could not be checked
  separately from what passed, to give the score only alongside coverage, and to
  preview every fix with you before applying it.
- **`/blanktick:checkup`**: runs a full check-up and explains it.

| Tool | What it answers |
|---|---|
| `blanktick_scan` | Full scan: score, every finding with its fix, and the checks that could not run (~100 s) |
| `blanktick_facts` | The raw facts read off the machine, including the ones it would not answer |
| `blanktick_probe_script` | The exact PowerShell Blanktick runs, so you can read or re-run it |
| `blanktick_coverage` | What can and cannot be checked on this machine, and why |
| `blanktick_history` | Past scans from the local store |
| `blanktick_search` | Findings across stored scans, by severity, rule, category or date |
| `blanktick_changes` | What is new and what is gone since the previous scan |
| `blanktick_netlog` | Review a Wireshark capture you exported as CSV |
| `blanktick_fixes` | The fixes available for the current findings |
| `blanktick_fix_preview` | Exactly what one fix would change, with its script. Runs nothing |
| `blanktick_fix_apply` | **Changes the PC.** Applies one fix, only if you allowed AI fixes |
| `blanktick_fix_undo` | **Changes the PC.** Reverts a fix from the log, same rule |
| `blanktick_fix_log` | Every fix applied on this PC, with undo status |

## What it runs, reads and sends

Everything here happens on your computer. Nothing is sent anywhere.

- **What it runs.** `bin/blanktick-mcp.cmd` finds `Blanktick.exe` and starts it with
  `--mcp`. It looks first at the `BLANKTICK_EXE` environment variable, if you set it,
  then in `%LOCALAPPDATA%\Blanktick`, `%LOCALAPPDATA%\Programs\Blanktick` and
  `%ProgramFiles%\Blanktick`. It prints nothing itself.
- **How Claude talks to it.** Over standard input and output (stdio). Blanktick opens
  no network socket, and its build fails if networking code is ever added.
- **What Blanktick reads.** To scan, Blanktick runs read-only PowerShell queries
  against Windows settings: firewall, Defender, BitLocker, updates, accounts,
  startup items, AI-assistant configs and similar. `blanktick_probe_script` shows
  the exact script.
- **What it writes.** Scan history only if you turn it on in Blanktick's Settings
  (one summary line per scan in `%APPDATA%\Blanktick\history.jsonl`). Each fix that
  is applied is logged with the setting it replaced in `%APPDATA%\Blanktick\fixes.jsonl`,
  so it can be undone.
- **What it may change, and who decides.** Only `blanktick_fix_apply` and
  `blanktick_fix_undo` change anything, only from Blanktick's reviewed fix catalog,
  and they refuse unless you turn on "Let AI assistants apply fixes" in Blanktick >
  Settings (off by default; Claude cannot turn it on). Fixes that need administrator
  rights still show the Windows UAC prompt for you to accept.

## Setup

1. Install Blanktick.
2. Install this plugin in Claude Code.
3. If you use the portable zip or a source build, set `BLANKTICK_EXE` to the full path
   of `Blanktick.exe`.
4. Ask, for example: "How secure is this PC?" or "What changed since my last scan?"

## License

AGPL-3.0, the same license as Blanktick.
