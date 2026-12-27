---
name: bash-linux
description: "Bash/Linux terminal patterns. Critical commands, piping, error handling, scripting. Use when working on macOS or Linux systems."
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/vudovn/ag-kit/blob/d64d2fcf56908aaf76ed86e124c7616397ea72f5/LICENSE"
license_attribution: "Adapted for AAS from vudovn/ag-kit (.agent/skills/bash-linux/SKILL.md)."
---

# Bash Linux Patterns

> Read-only Bash patterns for Linux system information and troubleshooting, adapted to this project's AGENTS.md rules.

---

## Scope and safety rules

- Inspect only: never create, modify, or delete system state, install packages, or start background jobs.
- Run without root privileges and never invoke `sudo`, `su`, or `doas`.
- Make no network calls and add no dependencies.
- Never hardcode, print, or log passwords, tokens, or other secrets. Check presence without revealing values:
  `[ -n "${GH_TOKEN:-}" ] && printf 'GH_TOKEN is set\n'`
- Validate user input, safely quote shell variables, and avoid `eval` and untrusted command execution.
- Check external command availability before use.
- On missing commands/files or insufficient permissions, print a clear status and continue with a best-effort report.
- Apply data minimisation to primary and fallback commands alike: never print MAC/IP addresses, routing or gateway details, Wi-Fi/VPN/profile names, full process command lines, full group memberships, or other unnecessary personal or host-identifying data.
- Do not clear the terminal or hide output; keep output auditable and suitable for logs and support tickets.
- Use sensible fallbacks for older and modern Linux systems.
- Write documentation in English and keep code comments minimal, explaining why rather than what.
- Run ShellCheck before creating a pull request. AI-assisted commits must include `Assisted-by: OpenCode (Big Pickle)`; AI-assisted pull requests must carry the `ai-assisted` label.

---

## 1. Operator Syntax

### Chaining Commands

| Operator | Meaning | Example |
|----------|---------|---------|
| `;` | Run sequentially | `uname -s; uname -r` |
| `&&` | Run if previous succeeded | `command -v pgrep >/dev/null 2>&1 && pgrep -x sshd` |
| `\|\|` | Run if previous failed | `command -v pgrep >/dev/null 2>&1 \|\| printf 'pgrep unavailable\n'` |
| `\|` | Pipe output | `ps -eo comm \| sort -u` |

---

## 2. Read-only File Inspection

| Task | Command |
|------|---------|
| List directory entries | `ls -la` |
| Find files | `find . -maxdepth 2 -type f -name '*.sh'` |
| File content | `cat script.sh` |
| First N lines | `head -n 20 script.sh` |
| Last N lines | `tail -n 20 script.sh` |
| Follow log (interactive) | `tail -f log.txt` |
| Search in files | `grep -rn --include='*.sh' -- 'pattern' .` |
| File size | `du -sh .` |
| Disk usage | `df -h` |

Quote glob patterns so the shell does not expand them before `find` sees them. Review collected system information for sensitive data and privacy risks before sharing it; paths and ownership listings can reveal usernames or home directories.

---

## 3. Process Inspection

| Task | Command |
|------|---------|
| List process names and PIDs | `ps -eo pid,comm` |
| Find by exact name | `command -v pgrep >/dev/null 2>&1 && pgrep -x sshd` |
| Inspect one owned PID | `ps -p "$pid" -o pid,comm,stat,etime` |

Prefer `comm` over `args` or `cmd`, and avoid `ps aux`: full command lines can expose secrets or personal data. Do not signal, stop, or background processes, and do not inspect listening ports or socket owners (e.g. `lsof -i`), since those reveal addresses and process ownership.

---

## 4. Text Processing

### Core Tools

| Tool | Purpose | Example |
|------|---------|---------|
| `grep` | Search | `grep -rn -- 'TODO' .` |
| `sed` | Preview replacement | `sed 's/old/new/g' file.txt` (no `-i`; in-place flags differ on macOS/GNU and modify files) |
| `awk` | Extract columns | `awk '{print $1}' file.txt` |
| `cut` | Cut fields | `cut -d',' -f1 data.csv` |
| `sort` | Sort lines | `sort -u file.txt` |
| `uniq` | Unique lines | `sort file.txt \| uniq -c` |
| `wc` | Count | `wc -l file.txt` |

Quote patterns and file paths, use `--` to end option parsing where supported, and never print files that may contain credentials.

---

## 5. Environment Variables

| Task | Command |
|------|---------|
| Check presence without revealing value | `[ -n "${VAR:-}" ] && printf 'VAR is set\n'` |
| Check command availability | `command -v ip >/dev/null 2>&1` |

Do not dump `env` or `printenv`: they can expose tokens, secrets, and home paths. Do not set or export environment variables.

---

## 6. Network

Out of scope. This project makes no network calls and adds no dependencies. Do not use `curl`, `wget`, `nc`, or similar clients, and do not print MAC/IP addresses, routing or gateway details, Wi-Fi/VPN/profile names, or socket owners (e.g. `ip addr`, `ifconfig`, `lsof -i`).

---

## 7. Read-only Script Template

```bash
#!/usr/bin/env bash

report_pgrep() {
    if command -v pgrep >/dev/null 2>&1; then
        printf 'pgrep: available\n'
    else
        printf 'pgrep: unavailable\n'
    fi
}

main() {
    printf 'RECON\n'
    report_pgrep
    if [ -r /proc/uptime ]; then
        printf 'uptime file: readable\n'
    else
        printf 'uptime file: unavailable\n'
    fi
}

main "$@"
```

- Use `printf` rather than `echo -e` for predictable escaping.
- Enable artwork colours only when output is a terminal (`[ -t 1 ]`); never clear the terminal or hide output.
- Avoid unconditional `set -e` in best-effort reports: a missing command or unreadable file should yield a clear status and let the rest of the report continue. Check consequential operations explicitly.
- Validate user input and quote all variable expansions (`"$1"`, `"${VAR:-}"`).

---

## 8. Common Patterns

### Check if command exists

```bash
if command -v pgrep >/dev/null 2>&1; then
    printf 'pgrep: available\n'
else
    printf 'pgrep: unavailable\n'
fi
```

### Default variable value

```bash
name=${1:-unknown}
printf '%s\n' "$name"
```

### Read file line by line

```bash
while IFS= read -r line || [ -n "$line" ]; do
    printf '%s\n' "$line"
done < "$file"
```

### Loop over files

```bash
for file in "$dir"/*.sh; do
    [ -f "$file" ] || continue
    printf '%s\n' "$file"
done
```

The `[ -f "$file" ] || continue` check skips an unmatched glob instead of treating the pattern as a filename.

---

## 9. Differences from PowerShell

| Task | PowerShell | Bash |
|------|------------|------|
| List files | `Get-ChildItem` | `ls -la` |
| Find files | `Get-ChildItem -Recurse` | `find . -type f` |
| Environment | `Test-Path Env:VAR` | `[[ -v VAR ]]` (presence check only; never dump secrets) |
| String concat | `"$a$b"` | `"$a$b"` (same) |
| Null check | `if ($x)` | `[ -n "${x:-}" ]` |
| Pipeline | Object-based | Text-based |

---

## 10. Error Handling and Portability

- Prefer explicit checks over global `set -e` in best-effort reporting; `set -e` has conditional and pipeline exceptions and can abort a report before it finishes.
- `set -u` catches unset variables; `${VAR:-}` supplies a safe default.
- `set -x` prints expanded arguments: never enable it when secrets may appear in environment or arguments.
- Do not use `trap` cleanup that deletes files or alters system state; the project creates, modifies, and deletes no system state.
- Check availability with `command -v` and readability with `[ -r ... ]`, then print a clear status and continue.
- Run `shellcheck script.sh` before committing or opening a pull request.

---

> **Remember:** Bash is text-based. Quote variables, validate input, check commands before use, never expose secrets or unnecessary host-identifying data, and keep output read-only and auditable.

## When to Use
Use for read-only interactive Bash work on Linux, including pipelines, file inspection, and command troubleshooting, consistent with AGENTS.md. Do not use it for system changes, network access, or privilege escalation.

## Limitations
- Use this skill only when the task clearly matches the scope described above.
- Do not treat the output as a substitute for environment-specific validation, testing, or expert review.
- Stop and ask for clarification if required inputs, permissions, safety boundaries, or success criteria are missing.

## Attribution and licence
MIT licensed; adapted for AAS from vudovn/ag-kit (.agent/skills/bash-linux/SKILL.md). The original source, date, licence source, and attribution are preserved in the frontmatter; the guidance above is adapted to this project's read-only, privacy-preserving scope.

## MIT License

Copyright (c) 2026 VUDOVN

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
