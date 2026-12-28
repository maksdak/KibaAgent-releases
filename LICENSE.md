# KibaAgent — Software License & Third-Party Notices

Copyright (c) 2026 Kiba Team. All rights reserved.

## 1. Proprietary License
KibaAgent, including its desktop application, mediator backend, local automation hooks, UI, icons,
and documentation, is proprietary software owned by Kiba Team.

- **Permitted Use:** KibaAgent is free of charge for everyone. Anyone may download, install and run it on
  computers and private local-network servers they own or control, for personal or commercial work.
- **Restrictions:** Selling, renting or sublicensing KibaAgent, redistributing modified installers, presenting it as
  your own product, reverse engineering it (except where the law expressly allows it), or removing copyright notices
  is prohibited. The source code is not published.
- **No Warranty:** The software is provided "AS IS", without warranty of any kind. You remain
  responsible for reviewing code changes, tests, and deployments produced in your repositories.

## What the agent sends
KibaAgent collects no usage data. It contacts our licence server for two things only: the activation and daily
refresh of the free licence (install public key, a one-way hash of the computer's id, app version, operating system
name, a signed time), and a tamper report, once per finding, when the agent sees its own shipped files changed
(install public key, app version, operating system name, a signed time, three counts and a hash of the changed paths;
never file names or contents). Both stop when `licence-server.json` sets an empty `url`. The complete list of
outbound requests is in `docs/PRIVACY.md`.

## 2. Third-Party Open-Source Components
KibaAgent ships some open-source components and interoperates with others; each is governed by its own
license. The components shipped in the installer, with their licenses and required notices, are listed in
`THIRD_PARTY_NOTICES.md` next to this file. The command-line tools named below (ruff, Biome, gitleaks, Semgrep,
Trivy, ripgrep, fd, ast-grep, cppcheck) and the local model runtimes are NOT bundled: the user installs them
separately, and KibaAgent only runs them as external programs. This license does not change the terms of any
third-party component.

- **Electron** (MIT) · **xterm.js** (MIT) · **node-pty** (MIT)
- **Python 3** (PSF) · **Playwright** (Apache-2.0) · **Tree-Sitter** (MIT)
- **ruff** (MIT) · **Biome** (MIT/Apache-2.0) · **gitleaks** (MIT) · **Semgrep** (LGPL-2.1, invoked offline) · **Trivy** (Apache-2.0, invoked offline)
- **ripgrep** (MIT/Unlicense) · **fd** (MIT/Apache-2.0) · **ast-grep** (MIT) · **cppcheck** (GPL-3.0, invoked as external CLI)
- **faster-whisper / Silero / Qwen3-TTS / llama.cpp** (their respective open licenses, run 100% locally)
