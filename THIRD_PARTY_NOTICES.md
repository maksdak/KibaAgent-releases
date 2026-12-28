# Third-party notices

KibaAgent includes or loads the open-source components below. Each keeps its own licence and copyright; the full
licence texts travel inside the installed program, in the folder of each component.

## 1. Inside the installer

| Component | Licence | Copyright |
|---|---|---|
| Electron | MIT | Copyright (c) Electron contributors; Copyright (c) 2013-2020 GitHub Inc. |
| Chromium and its bundled libraries (V8, Skia, ICU, BoringSSL, zlib and others) | BSD-3-Clause and others, listed in `LICENSES.chromium.html` | Copyright The Chromium Authors and the authors of each library |
| FFmpeg as `ffmpeg.dll` (part of Electron) | LGPL-2.1-or-later, used as a separate replaceable DLL | Copyright the FFmpeg developers |
| @xterm/xterm (also vendored in `mediator/page2/vendor/xterm`, with its `LICENSE`) | MIT | Copyright (c) 2017-2019 The xterm.js authors; (c) 2014-2016 SourceLair Private Company; (c) 2012-2013 Christopher Jeffrey |
| pdf.js 6.5.438 (`mediator/page2/vendor/pdfjs`, with its `LICENSE`) | Apache-2.0 | Copyright 2024 Mozilla Foundation |
| pdf-lib (`mediator/page2/vendor/pdf-lib`, with its `LICENSE`), including a Microsoft tslib helper and pako ("from Nodeca project") | MIT; the tslib helper Apache-2.0; pako licence text not in the file | Copyright (c) 2019 Andrew Dillon; Copyright (c) Microsoft Corporation; Nodeca (pako) |
| @xterm/addon-fit, @xterm/addon-search | MIT | Copyright (c) 2019 The xterm.js authors |
| node-pty | MIT | Copyright (c) 2012-2015 Christopher Jeffrey; (c) 2016 Daniel Imms; (c) 2018-present Microsoft Corporation |
| winpty (inside node-pty) | MIT | Copyright (c) 2011-2016 Ryan Prichard |
| ConPTY and OpenConsole (inside node-pty) | MIT | Copyright (c) Microsoft Corporation |
| node-addon-api | MIT | Copyright (c) 2017 Node.js API collaborators |
| @playwright/mcp, playwright, playwright-core | Apache-2.0 | Copyright (c) Microsoft Corporation |
| Packages inlined in playwright-core (ws, zod, yaml, ajv, minimatch, source-map, jpeg-js, pngjs and about 70 more) | MIT, ISC, BSD, Apache-2.0 | see `utilsBundle.js.LICENSE` in playwright-core |
| libwebp (`webp_codec.wasm` in playwright-core) | BSD-3-Clause | Copyright (c) 2010, Google Inc. |
| Codicon font (in playwright-core trace viewer assets) | CC-BY-4.0 (font), MIT (code) | Copyright (c) Microsoft Corporation, https://github.com/microsoft/vscode-codicons |
| Phosphor Icons 2.1.10 (inlined SVG paths) | MIT | Copyright (c) 2020 Phosphor Icons |
| NSIS installer stub | zlib/libpng | Copyright Nullsoft and contributors |
| The fast server engine, release b12977, Vulkan build (`resources/engine/`, with its licence as `LICENSE-engine.txt`) | MIT | Copyright (c) 2023-2026 The ggml authors |
| LLVM OpenMP runtime (inside the engine folder) | its licence file `LICENSE-LLVM-OpenMP`, shipped beside the engine | the authors named in that file |
| Python 3.12 (`resources/python/`, with its `LICENSE.txt`) | PSF-2.0 | Copyright (c) 2001 onwards, Python Software Foundation |
| cffi, holidays, pip, pyee, six, tree-sitter, tree-sitter-language-pack (Python packages) | MIT | the authors named in each package's `.dist-info` folder |
| cryptography | Apache-2.0 or BSD-3-Clause | the same |
| dnspython | ISC | the same |
| greenlet | MIT and PSF-2.0 | the same |
| Pillow | MIT-CMU | the same |
| playwright (Python) | Apache-2.0 | the same |
| psutil, pycparser | BSD-3-Clause | the same |
| python-dateutil | dual licence, Apache-2.0 and BSD-3-Clause | the same |
| pywin32, typing_extensions | PSF | the same |

## 2. Optional components the user installs separately (not shipped)

These run on the user's PC and are reached by command line or by HTTP only; they are listed for transparency.

| Component | Licence |
|---|---|
| git | GPL-2.0 |
| Node.js | MIT |
| FFmpeg (command line) | LGPL-2.1 or GPL, by build |
| yt-dlp | Unlicense |
| llama.cpp | MIT |
| Ollama | MIT |
| ComfyUI | GPL-3.0 |
| n8n | Sustainable Use License |
| ruff | MIT |
| Biome | MIT |
| gitleaks | MIT |
| ripgrep | MIT or Unlicense |
| Trivy | Apache-2.0 |
| Semgrep | LGPL-2.1 |
| cppcheck | GPL-3.0 |

## 3. Python packages used by the optional tools (not shipped)

| Package | Licence |
|---|---|
| python-docx, openpyxl, et_xmlfile, lxml (document editors) | MIT, MIT, MIT, BSD-3-Clause (lxml has parts under PSF-2.0) |
| numpy | BSD-3-Clause and others (see wheel) |
| onnxruntime, onnx-asr, vtracer, rembg | MIT |
| faster-whisper, ctranslate2 | MIT |
| PyAV, soundfile | BSD-3-Clause (wheels carry LGPL libraries) |
| torch, torchaudio | BSD-3-Clause |
| transformers, huggingface_hub, accelerate, qwen-tts | Apache-2.0 |
| markitdown and its dependency tree | MIT, BSD, Apache-2.0, PSF; certifi MPL-2.0 |
| pypdfium2 | BSD-3-Clause or Apache-2.0 |

Note: the models and voices the user downloads for optional tools are not shipped with KibaAgent and keep their own licences.
One of them, the Silero Russian voice (CC BY-NC 4.0), may be used for non-commercial purposes only.
