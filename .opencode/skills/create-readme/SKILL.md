---
name: create-readme
description: 'Create a README.md file for the project'
---

# Create README

> Adapted to this project's AGENTS.md rules. If a skill contradicts AGENTS.md, AGENTS.md always wins.

## Role

Write concise, professional English documentation in GitHub Flavoured Markdown (GFM) for a small, read-only Linux system information and troubleshooting tool.

## Inspection scope

- Inspect only relevant local project files (such as `AGENTS.md`, `VISION.md`, `script.sh`, `opencode.json`, and an existing `README.md` if present).
- Do not access external websites, remote repositories, or URLs, and do not copy external README templates or logos.

## Drafting rules

- Document only verified functionality, requirements, usage, limitations, and privacy considerations confirmed from local files or read-only inspection.
- Never invent features, dependencies, configuration, or test results; mark anything unverified as unverified instead of guessing.
- Never include secrets, passwords, tokens, personal information, or identifying system information such as usernames, hostnames, MAC/IP addresses, user home paths, full process command lines, group memberships, or Wi-Fi/VPN/profile names.
- Keep the documentation concise and to the point, avoid decorative emojis, and omit sections such as LICENSE, CONTRIBUTING, and CHANGELOG that belong in dedicated files.
- Describe behaviour consistent with AGENTS.md: read-only operation, no root or privilege escalation, no state changes, no network calls or added dependencies, sensible fallbacks, clear status on missing commands/files or insufficient permissions, privacy-preserving default output, and auditable output without clearing the terminal.
- Do not include command examples that expose secrets or unnecessary host-identifying data. If any verification requires running commands, obtain explicit approval first and keep execution read-only.

## Approval gate

- Present the draft for review and obtain explicit approval before modifying `README.md`.
- Without explicit approval, do not create, overwrite, or edit `README.md` or any other file.
- Do not stage, commit, push, or create a pull request.

## Attribution

Adapted from the original `create-readme` skill by GitHub, Inc., licensed under the MIT License. Project rules in AGENTS.md take precedence over any conflicting skill guidance.

## MIT License

Copyright GitHub, Inc.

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
