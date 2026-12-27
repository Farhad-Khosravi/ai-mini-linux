# AGENTS.md

Coding rules and development decisions for this project live in this file.

## Coding rules

- Write all new code and documentation in English.
- Keep code comments minimal. Explain why something is done, rather than what it does.
- Store coding rules and development decisions in AGENTS.md.
- AI-assisted commits must include the following line in the commit message:
  Assisted-by: OpenCode (Big Pickle)
- AI-assisted pull requests must carry the ai-assisted label.
- If a skill contradicts these rules, AGENTS.md always wins.

## Security checks

- Never hardcode, print or log passwords, tokens or other secrets.
- Validate user input and safely quote shell variables.
- Avoid eval and untrusted command execution.
- Check external command availability before use.
- Follow the principle of least privilege.
- Review collected system information for sensitive data and privacy risks.
- Run ShellCheck before creating a pull request.

## Project scope

- Keep the project limited to `script.sh` as a small, read-only Linux system information and troubleshooting tool.
- Do not add dependencies, network calls, or unrelated features.

## Execution and privilege

- The script must run without root privileges and must not invoke privilege-escalating commands (`sudo`, `su`, `doas`).
- Do not create, modify, or delete system state.

## Portability and graceful failure

- Use sensible fallbacks for older and modern Linux systems.
- On missing commands/files or insufficient permissions, print a clear status and continue with a best-effort report.

## Data minimisation

- Default output must be safe to share: do not expose MAC/IP addresses, routing or gateway details, Wi-Fi/VPN/profile names, full process command lines, full group memberships, or other unnecessary personal or host-identifying data.
- These privacy requirements apply to primary commands, fallback commands, and all output.

## Output hygiene

- Do not clear the terminal or hide output by default.
- Keep output auditable and suitable for logs and support tickets.
