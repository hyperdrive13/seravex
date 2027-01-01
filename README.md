# SERAVEX

A local AI agent for your desktop: it chats, remembers, uses tools and plugins, and asks you before it changes anything.
It runs on your own PC with the models you choose. This repository holds **finished releases only**. The source code is private.

| Version | For whom | Download |
| --- | --- | --- |
| **SERAVEX 0.2.0 beta** | testers invited by the owner; Windows 10/11 installer, Linux from source | private |
| **First public release** | everyone; Windows 10/11 x64 installer | coming soon: [Releases](../../releases) |

## Take a look

<img src="docs/images/talkPage.png" alt="Chat: SERAVEX and its seven citizens" width="100%">

<table>
<tr><td width="50%"><img src="docs/images/memoryPage.png" alt="Memory"><br>Memory: every fact keeps its source and how sure it is (owner-confirmed, tool-verified or unverified)</td><td width="50%"><img src="docs/images/enginePage.png" alt="Brains"><br>Brains: a fast model and a deep model, routed by the question, with every inference setting</td></tr>
<tr><td width="50%"><img src="docs/images/polisPage.png" alt="Polis"><br>Polis: seven specialist agents ("citizens") you can summon from chat</td><td width="50%"><img src="docs/images/automationPage.png" alt="Automation"><br>Automation: computer control is off until you grant it; workflows resume from the step that failed</td></tr>
<tr><td width="50%"><img src="docs/images/pluginsPage.png" alt="Plugins"><br>Plugins: each tool is one program with JSON arguments, never a shell line</td><td width="50%"><img src="docs/images/settingsPage.png" alt="Settings"><br>Settings: 44 settings for look, memory, chat and tools</td></tr>
</table>

These are real pictures of the 0.2.0 source (1 January 2027). They come from a fresh copy with a made-up owner, Sam, and no model connected, so the counters are at zero. The top bar shows the live hardware of the PC the pictures were taken on, an RTX 3090 with two 25GbE network cards.

## What it does

- **Chat with any model.** SERAVEX connects to any server that speaks the OpenAI chat-completions protocol, such as llama.cpp, LM Studio, vLLM, Ollama or a cloud API. It can also drive six command-line programs: Claude, Gemini, Codex, Ollama, OpenCode and llm. Two "brains" can share one memory. The fast one answers, and the deep one takes long or hard questions or checks the fast one's answer.
- **Memory that belongs to SERAVEX, not to the model.** It is kept in SQLite on your PC and searched by words (FTS5) and by meaning (256-dimension vectors). Each fact keeps:
  - its source
  - how sure it is
  - its older versions
  - its corrections

  Changing models loses nothing. Forgetting is for good. Facts from the web are saved as *unverified*, never as trusted.
- **33 built-in tools:** read and write files, run commands, search and read the web, fact-check claims, a calculator, a sandbox for trying code first, memory, computer control (mouse, keyboard, screenshots), workflows, and ten "city" tools for the agents.
- **Plugins and mods.** A plugin is a folder with a `plugin.json`. Git, PC status and an office board come built in. Mods change SERAVEX's instructions or style.
- **Agents ("Polis").** There are seven specialists: commander, security, Rust, memory, critic, workflows and crypto research. Each has its own instructions, and contracts are routed to the one with the best record.
- **Workflows.** Saved steps run in order or in parallel. Each step is checkpointed, so a failed run resumes from the step that failed.
- **Phone and friends.**
  - **Phone:** a companion page on your home network with a pairing token.
  - **Friends:** invited friends can chat through a tunnel, but they get no tools and cannot write to your memory.
  - **Friend PCs:** they can lend compute by claiming and answering jobs.

## Built with Rust

| Part | Language | What it is |
| --- | --- | --- |
| Desktop window (`Seravex.exe`) | **Rust** (tao + wry) | native window on WebView2 (Windows) or WebKitGTK (Linux); no Electron |
| SERAVEX engine (`seravex-engine`, on RustingBrain) | **Rust** + CUDA | a general engine for training and serving models, not tied to one model. It trains one model across two PCs as one unit over dual 25GbE, serves the chat-completions protocol, and quantizes to INT8. RustingBrain also loads Hugging Face LLaMA/Mistral and ONNX models. Not in the installer yet; until then you can point SERAVEX at any model server |
| Training and GPU control (`rlt`) | **Rust** | VRAM/NVMe control, tokenizer, training dashboard (owner's PC) |
| App server: chat, memory, tools, agents | Node.js | built-in `node:sqlite` with FTS5; no other dependencies |

## What it can do on each kind of PC

SERAVEX itself does not need a graphics card: the model server you connect does the heavy work. What the card changes:

| Your PC | What works |
| --- | --- |
| **Any PC, no GPU** | Everything in the app. Models run on another PC, in the cloud, or on the CPU (slow). |
| **NVIDIA card** | Everything, plus live card telemetry in the top bar and the *PC status → card* tool (through `nvidia-smi`). |
| **AMD or Intel card** | Everything in the app. The model server can use the card (for example llama.cpp with Vulkan or ROCm). The card telemetry stays empty, because it reads `nvidia-smi` only. |

How big a local model fits: this is a common rule of thumb for 4-bit quantized models with a normal context, **not our measurement**. Real limits depend on the server, the context length and what else uses the card.

| Card memory | Typical model size |
| --- | --- |
| 8 GB | up to about 8B |
| 12 GB | up to about 14B |
| 16 GB | up to about 20B |
| 24 GB (e.g. RTX 3090/4090) | up to about 32B dense, or larger mixture-of-experts models |

**The owner's training pipeline** is *not* part of the installer. On the owner's Linux PC, SERAVEX also trains its own small models and shows their tiers. Here is what each tier needs, as set in the code:

| Tier | Size | Card memory needed |
| --- | --- | --- |
| v5 / v5 Pro | 304M | 8 GB / 12 GB |
| v6 | 1.2B mixture-of-experts (357M active) | 12 GB |
| v7 | 3B mixture-of-experts | 48 GB |
| v8 | 7B mixture-of-experts | 80 GB |
| v9 | 14B+ across two PCs | 96 GB |

## Proven numbers

| Measured | Result |
| --- | ---: |
| Questions answered right about the owner's own facts with SERAVEX memory and vault / without, on a 9B local model (27 Dec 2026) | **26 / 26** vs 1 / 26 |
| Automated tests, on Linux and on Windows (GitHub Actions, Windows Server) | **56 / 56 pass** |
| Status panel answer, repeated polls (5-second shared cache) | 326 ms → **1 ms** |
| Installer size (with Node.js) | 27 MB |

## Safety

- **Approvals.**
  - Read-only commands (`ls`, `cat`, `git status`, …) run at once.
  - Anything that changes files, starts programs, adds a tool, controls the mouse or writes to your notes waits for you.
  - You can set every action to wait for you.
- **Protected places.** SERAVEX cannot rewrite its own code or its own settings, your SSH/GPG keys, shell profiles, autostart, git config or system settings. Path tricks are caught: links, `..`, backslashes, upper/lower case, and Windows short names and streams.
- **Sandbox.** On Linux, test code runs in bubblewrap with no network, with your home folder and system sockets hidden.
- **Web tools.** They reach only the public internet, never your own PC, your home network or cloud metadata. This is checked on every redirect and on the address actually connected to.
- **Local only.** The app listens on `127.0.0.1` only. Every call needs the owner key the window gets at start.

## Install (Windows 10/11, x64)

1. Download `Seravex-Setup-<version>.exe` from [Releases](../../releases). Optional: compare it with `SHA256SUMS.txt`.
2. Run it. It installs for your user only (no admin rights) and adds a Start menu entry. WebView2 is installed only if it is missing (Windows 11 has it).
3. Open **Models** and enter your model server's address (for example `http://127.0.0.1:8080/v1`), or choose a command-line preset. **No model is included.**

Your data stays in `%LOCALAPPDATA%\seravex-agent`. Windows may show a SmartScreen warning because the installer is not signed yet: choose **More info → Run anyway**.

## Known limits

- The Windows build passes every automated test on Windows (GitHub's Windows Server), but has not yet been run by hand on a physical Windows PC.
- The installer is not code-signed and has no automatic updates yet.
- Card telemetry is NVIDIA only.
- Some panels are built for the owner's setup and stay empty elsewhere: training monitor, 25GbE cluster, helper PC, services.
- The Polis agents' 100/100 grade comes from a check of their own instruction template, not from a test of their work.
- The phone pairing QR code needs `qrencode` (Linux). On Windows, use the pairing link instead.
