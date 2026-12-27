# ai-mini-linux

A small, read-only Bash script that produces a basic Linux system information report (`RECON`) for troubleshooting and security-oriented review.

## Purpose and intended users

The tool is intended for Linux users, students, and administrators who need a quick, trustworthy overview of system state without installing packages or running an agent. `VISION.md` sets the long-term goal: a reliable, portable, easy-to-audit tool that collects no secrets, modifies no system state, and produces privacy-preserving output.

## Features

- Single Bash script with no added dependencies and no network calls.
- Seven-line coloured ASCII `RECON` banner, with banner colours enabled only when stdout is a terminal, plus a date header and completion footer.
- Six numbered report sections with bilingual (Swedish/English) labels.
- Clear status message when `pgrep` is unavailable for the SSH process check.
- Read-only checks: no system state is created, modified, or deleted.

### Report sections

1. **System information** — OS and kernel (`uname -a`), `hostname`, and system uptime/load (`uptime`).
2. **User information** — current user (`whoami`) and user ID with group memberships (`id`).
3. **Hardware and storage** — CPU model (`lscpu`), used/total RAM (`free -h`), and root filesystem usage (`df -h /`).
4. **Processes and software** — SSH-related processes via `pgrep -l ssh` (with an availability check) and installed `sudo` version (`sudo -V`).
5. **Network information** — network interfaces (`ifconfig -a`), routing table (`ip route`), and listening TCP/UDP ports (`ss -tuln`).
6. **Security checks** — two LinPEAS-derived checks: IP forwarding (`sysctl`) and NetworkManager connection file permissions (`ls -ld`).

## Requirements and usage

Requires Bash and standard Linux utilities: `uname`, `hostname`, `uptime`, `whoami`, `id`, `lscpu`, `free`, `df`, `date`, `grep`, `sed`, `awk`, `sysctl`, `ls`, `ifconfig`, `ip`, `ss`, and `sudo`. `pgrep` is optional and checked at runtime.

```sh
bash script.sh
```

The script is executable and can also be run directly:

```sh
./script.sh
```

It takes no arguments, writes the report to standard output, and does not clear the terminal.

## Privacy considerations

The script does not collect passwords, tokens, or other secrets, and it makes no network calls. However, the current implementation still prints host- and user-identifying details: hostname, username, user ID and full group memberships, network interface addresses, routing and listening-port details, and NetworkManager profile paths. **Review the output before sharing it** in support tickets or public repositories. Bringing default output into line with the data-minimisation rules in `AGENTS.md` remains an open task.

## Known limitations

- Current output does not yet satisfy the data-minimisation requirements in `AGENTS.md` listed above.
- `sudo -V` invokes `sudo` to report its version, whereas `AGENTS.md` requires the script to avoid privilege-escalating commands.
- Apart from `pgrep`, external commands are not guarded; missing tools such as `ifconfig`, `ip`, or `ss` produce command-not-found messages instead of a graceful fallback status.
- ANSI colour codes in headings are emitted even when output is redirected.
- Report labels are currently bilingual (Swedish/English).
- Linux only; no configuration options or machine-readable output format.
- The security checks section covers two specific checks, not a complete security audit.

## Development and testing

Project rules live in `AGENTS.md`, and `VISION.md` records the long-term direction. Changes should stay read-only, avoid adding dependencies or network calls, and follow the checklist in `.github/pull_request_template.md`.

Validation performed on the current script:

- `bash -n script.sh` — exit code 0.
- `shellcheck script.sh` — exit code 0.

AI-assisted commits include `Assisted-by: OpenCode (Big Pickle)`, and AI-assisted pull requests carry the `ai-assisted` label.

## OpenCode, agents and skills

- `opencode.json` allows read-only git and ShellCheck commands while denying pushes, pull request merges, `sudo`, destructive deletions, and piped `curl` execution; other commands require approval.
- `.opencode/agents/security-reviewer.md` defines a read-only reviewer for secrets, vulnerabilities, logical errors, and `AGENTS.md` deviations.
- `.opencode/skills/bash-linux/SKILL.md` provides read-only, privacy-preserving Bash patterns.
- `.opencode/skills/commit-message/SKILL.md` enforces Conventional Commits and the AI attribution trailer.
- `.opencode/skills/create-readme/SKILL.md` provides local-only, approval-gated README guidance.
- `AGENTS.md` takes precedence whenever a skill conflicts with project rules.
