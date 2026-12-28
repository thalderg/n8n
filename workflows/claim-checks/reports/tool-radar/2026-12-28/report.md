![Tool Radar  |  14 Dec – 28 Dec 2026](thumbnail.png)

# Tool Radar · 28 Dec 2026

14 Dec – 28 Dec 2026 · 19 tools checked

Coding agents are getting dedicated control planes and new surfaces to work on: desktops, phones, 3D engines, and even motion design. Tools like t3code and orca unify multiple agents across devices, while freefall and NOCA let them control computers directly.

🔥 Top 10 growing: most stars gained in the last 14 days on all of GitHub (found in GitHub’s public star feed, counted up to 2026-12-27; the numbers come from each repository’s own star history). ✅ Official: an organisation whose domain GitHub shows as verified, or whose repository homepage is on its own site. 👥 Community: every other author. 📰 Covered by: independent articles about the tool inside the window. 🚀 Born this week: created in the last 7 days with at least 200 stars, most stars gained first; it can also sit in the top list. 🗓 Created: the age of the repository. Unverified, disputed and non-AI tools are left out. ⚠️ A warning on a card (no discussion found, or stars far ahead of use: no code change for 3+ weeks, or very few comments) never removes a tool. Marks inside a card: ✅ confirmed, 🔸 stated by the tool only, 👥 reported by users, ❔ not confirmed, ❌ contradicted.

## 🔥 Top 10 growing: Official and Community, any age, most stars gained in the last 14 days

### 1\. #531 freefall 👥 _Community_

[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · 🗓 Created 13 days ago · <freefall.run>

_Voice and screen agent for macOS that controls your computer via any LLM._

![freefall](images/01.png)

**46k stars (+45k in 14 days, +6.7k last 7) · 7.5k forks (+100+) · 444 upvotes · 75 comments · 3 X posts** · in the last 14 days

**What it is.** Freefall is a voice-controlled desktop agent for macOS (with Windows and Linux in preview) that watches your screen and clicks for you. Made by Walid Boulanouar, a France-based independent engineer. It needs an API key for a chosen model provider, or it can run a local model via Ollama or LM Studio.

**How it works.** It streams your screen and voice input to a chosen LLM, uses a fast decision model for quick judgments, and executes clicks and keystrokes on your Mac. It runs from the menu bar and can be triggered by a talk shortcut or typed request.

**Why use it.** It replaces manual clicking for users who want hands-free computer control or cannot use a mouse and keyboard. Example: saying "open Calculator" launches the app via voice. It also offers a dry-run mode that shows where it would click without acting, and a Demo mode that needs no key or network.

**What people said.** Users on Reddit praised the speed of the open-source release but some called it a wrapper over screenshots and transcripts, not a true Skydive reverse-engineer. Several asked urgently for Windows and Linux support; the owner labeled the issue "help wanted" but has not shipped stable builds. One user reported successfully running it on Linux with a local Qwen model, though model thinking time was the main bottleneck. On Hacker News and Reddit, commenters noted the CI badge showed failing status. There was little detailed discussion of daily use.

**Likes**

* Works with local models through Ollama and LM Studio
* Dry-run mode shows actions without clicking
* Fast open-source release after Skydive announcement

**Pause**

* Windows and Linux are preview only, not stable
* Not code-signed or notarized on macOS
* Some users question if it truly replicates Skydive's architecture

**Safety.** MIT licence, last commit today (2026-12-28), 12 contributors. It can capture your full screen, record your voice, read screen contents, and execute mouse and keyboard actions. The README warns that screen content and voice may be sent to external AI providers depending on configuration.

**My take.** Worth trying for macOS users who want a free, local-friendly alternative to commercial voice agents. Watch the unsigned installer warnings and verify the SHA-256 checksum before installing.

**What was checked**

* ✅ confirmed: Freefall is an open-source alternative to OpenAI Skydive. ([source](https://github.com/walidboulanouar/freefall))
* ✅ confirmed: It works with any model including OpenAI, Anthropic, Google Gemini, OpenRouter, and local models. ([source](https://github.com/walidboulanouar/freefall))
* ✅ confirmed: Windows and Linux versions are in preview. ([source](https://github.com/walidboulanouar/freefall))
* 🔸 stated by the tool only: The developer built it in less than 24 hours after Skydive's launch. ([source](https://github.com/walidboulanouar/freefall))
* ❔ not confirmed: It reverse-engineered OpenAI Skydive. ([source](https://www.reddit.com/r/accelerate/comments/1ylk5bh/))
* ✅ confirmed: The macOS app is not signed with an Apple Developer ID. ([source](https://github.com/walidboulanouar/freefall))
* ✅ confirmed: Screen-watching AI agents can expose credentials and confidential data. ([source](https://cybernews.com/ai-news/skydive-alternative-freefall/))
* 👥 reported by users: The CI badge shows failing status. ([source](https://www.reddit.com/r/DigitalEscapeTools/comments/1yo1qeq/))

**📰 Covered by**

* [lucijatomsic.substack.com](https://lucijatomsic.substack.com/p/freefall-openai-skydive-alternative) · 2026-12-20
* [cybernews.com](https://cybernews.com/ai-news/skydive-alternative-freefall/) · 2026-12-15

**Threads**

* <https://www.reddit.com/r/accelerate/comments/1ylk5bh/>
* <https://www.reddit.com/r/DigitalEscapeTools/comments/1yo1qeq/>
* <https://news.ycombinator.com/item?id=50928492>

Label: Community. A personal repository; covered by lucijatomsic.substack.com, cybernews.com. Score 23.49.

---

### 2\. #528 orca ✅ _Official_

[stablyai/orca](https://github.com/stablyai/orca) · 🗓 Created 286 days ago · <https://orca.dev>

_Runs multiple coding agents in parallel worktrees across desktop, mobile and remote machines._

![orca](images/02.jpg)

**218k stars (+34k in 14 days, +15k last 7) · 14k forks (+100+) · 133 upvotes · 140 comments · 1 X post** · in the last 14 days

**What it is.** An open-source agent development environment (ADE) made by Stably, a YC-backed organization. It lets users run their own Claude Code, Codex, Grok and other bots in isolated Git worktrees. It needs the user to bring their own subscriptions and API keys for the agents they want to run, and supports macOS, Windows, Linux, iOS and Android.

**How it works.** Each task gets its own Git worktree with its own checkout, agent terminal, editor, browser tabs and diff viewer. Users can split the view to watch multiple agents side by side, move conversations between chat UI and terminal without losing context, and hand off long-running tasks to remote machines or a cloud VM so agents keep running when the laptop sleeps.

**Why use it.** It replaces switching between separate agent tools and terminals by hand when several tasks run at once. Example: one command creates a worktree named fix-login with the Claude agent, then you drag the diff tab to split the view and annotate changed lines to send focused feedback back to the agent.

**What people said.** Users like that Orca is a proper ADE with bots and worktrees rather than just a terminal multiplexer, and praise the smooth setup and agent coordination across endpoints. Some switched back to simpler tools like Herdr because they found Orca's bots added no value for their multi-repo setup. A major concern in threads is whether routing Claude Code through Orca violates Anthropic's Terms of Service; some users report that using ACP is a grey area and warn that accounts could be banned, while others argue Orca uses the Claude ACP legitimately and does not collect credentials.

**Likes**

* Proper ADE with bots and worktrees
* Smooth setup and agent coordination
* Relay across devices and always-on remote machines

**Pause**

* Possible ToS grey area with Claude Code
* Bots felt like a novelty for some multi-repo workflows
* Account ban risk discussed by users

**Safety.** MIT licence, last commit today (2026-12-28), 1520 contributors. It can read and change every file in the repositories you add, run agents that access your accounts, and connect to remote machines via SSH.

**My take.** Useful for developers who already pay for multiple coding agents and want a single control plane. Watch the evolving policy around third-party Claude Code integrations before relying on it for critical work.

**What was checked**

* ✅ confirmed: Orca is an open-source agent development environment. ([source](https://github.com/stablyai/orca))
* ✅ confirmed: It runs Claude Code, Codex, Grok and other bots in parallel Git worktrees. ([source](https://github.com/stablyai/orca))
* ✅ confirmed: It supports desktop, mobile and remote runtime. ([source](https://github.com/stablyai/orca))
* 🔸 stated by the tool only: Orca does not collect Claude.ai credentials. ([source](https://https://github.com/stablyai/orca))
* 👥 reported by users: Users report possible Anthropic ToS violations when using Claude Code through Orca. ([source](https://www.reddit.com/r/Jetbrains/comments/1yq7hoy/))
* 👥 reported by users: Orca uses the Claude ACP legitimately. ([source](https://www.reddit.com/r/Jetbrains/comments/1yq7hoy/))
* ✅ confirmed: Orca is developed by Stably, a YC-backed organization. ([source](https://github.com/stablyai/orca))
* ✅ confirmed: The mobile app requires signing in to Orca for Relay to work over cellular. ([source](https://jimmysong.io/blog/orca-balanced-recommendation/))

**📰 Covered by**

* [jimmysong.io](https://jimmysong.io/blog/orca-balanced-recommendation/) · 2026-12-25

**Threads**

* <https://www.reddit.com/r/Jetbrains/comments/1yq7hoy/>
* <https://www.reddit.com/r/OrcaADE/comments/1youeba/>

Label: Official. Published by Stably (stably.ai), domain verified on GitHub; covered by jimmysong.io. Score 21.05.

---

### 3\. #530 dsh-Go 👥 _Community_

[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · 🗓 Created 63 days ago · <go.chimneys.ai>

_Mobile and desktop client for DeepSeek Harness and other coding agents._

![dsh-Go](images/03.gif)

**82k stars (+28k in 14 days, +13k last 7) · 3.4k forks (+100+) · 3 X posts** · in the last 14 days

⚠️ Stars far ahead of use: +28,093 stars in 14 days, but only 3 comments found.

**What it is.** DSH Go is a community client for DeepSeek Harness and other coding agents, made by Chimney, an individual developer. It runs on Android, iOS, HarmonyOS, Windows, macOS, and Linux. It needs API keys for model channels and can bundle local engines or connect over SSH to remote machines.

**How it works.** The app bundles local DSH engines on mobile devices and desktop builds with Node 22 and an encrypted LAN gateway. Users chat natively or switch between agents like Claude Code, Codex, and Antigravity in the same UI. It supports plugins, MCP servers, and optional on-device automation via Android Accessibility/Shizuku, iOS CoreDevice/XCTest, or HarmonyOS system actions.

**Why use it.** It puts multiple coding agents in one cross-platform app so you do not need separate tools for each agent. Example: enter an API key once under Model Channels to share it across compatible agents, or scan a QR code from your phone to pair with a Windows desktop instance over LAN.

**What people said.** Users report crashes after the 2.3.1 update and a Dart/JNI initialization timing issue on 2.3.1\. Several ask how to make the Android version control the OS like the Linux agent does. Windows users note SSH host detection fails because /proc and ps -o do not work in Git Bash. HarmonyOS 7 users with Zhuoyitong cannot start the local engine due to getcwd ENOSYS and exec EFAULT errors.

**Likes**

* Cross-device Agent Hive with shared task boards
* Live2D companion room and 3D Whale Island diorama
* One API key shared across multiple agents

**Pause**

* 2.3.1 crash and Dart/JNI timing bugs
* HarmonyOS local engine startup failures
* Windows SSH host detection broken in Git Bash

**Safety.** AGPL-3.0 licence, last commit one day ago (2026-12-27), 4 contributors. It can read and change files on connected machines, run commands via SSH, and access on-device automation including sensitive actions like passwords and payments, though these are blocked by default.

**My take.** Worth trying for developers who want to manage multiple coding agents from a phone or tablet. Watch the 2.3.1 stability issues before relying on it for critical work.

**What was checked**

* ✅ confirmed: Supports Android, iOS, HarmonyOS, Windows, macOS, and Linux. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* ✅ confirmed: Bundles DSH 0.3.0-rc.2 locally on Android, iOS, and HarmonyOS. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* ✅ confirmed: Desktop builds include Node 22 and an encrypted LAN gateway. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* 👥 reported by users: 2.3.1 update causes crashes and Dart/JNI initialization timing issues. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/4280))
* 👥 reported by users: HarmonyOS 7 with Zhuoyitong cannot start local engine due to getcwd ENOSYS. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/24))
* 👥 reported by users: Windows SSH host detection fails in Git Bash. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/326))

Label: Community. A personal repository; no independent article yet. Score 17.92.

---

### 4\. #542 rea 👥 _Community_

[morluto/rea](https://github.com/morluto/rea) · 🗓 Created 258 days ago · <https://rea.tools>

_Lets coding agents inspect and reverse-engineer software locally._

![rea](images/04.png)

**513k stars (+14k in 14 days, +6.3k last 7) · 122k forks (+100+) · 11 upvotes · 10 comments · 1 X post** · in the last 14 days

**What it is.** REA is an open-source reverse-engineering toolkit for AI coding agents, made by morluto, a solo developer. It runs locally via Node.js and connects to agents through MCP or a CLI, using optional external decompilers such as Hopper, Ghidra, IDA or Kuna.

**How it works.** The agent asks a specific question about a local target; REA selects analysis tools, inspects the binary or runtime, and returns evidence such as decompiled functions, module relationships, or network requests together with stated unknowns. Each CLI invocation runs one command, and evidence can be saved for later steps.

**Why use it.** It replaces manual reverse engineering when you want to understand how a feature in an existing app, game, or website works before rebuilding it. Example: ask how the Chrome dinosaur game speeds up, and REA returns the rule so the agent can rebuild it with a slider.

**What people said.** There was little direct discussion in the provided threads. One Reddit post about an AI agent trying to break an app for nine hours drew comments praising the experiment and noting that AI often claims it is 'one step away' when it is actually stuck. Another thread on decompiling advice received generic suggestions unrelated to REA. On X, one user praised REA as a free alternative to paid reverse-engineering tools.

**Likes**

* Free open-source alternative to paid tools
* Evidence-first results with stated unknowns
* Evidenc

**Pause**

* Requires local setup of Node.js and optional decompilers
* Only works with supported agents or manual MCP registration
* Targets must be available locally; no cloud analysis

**Safety.** MIT licence, last commit today (2026-12-28), 598 contributors. It can read and modify files in the folder you run it from, launch external decompilers, and inspect running processes with Frida, GDB, or Rizin.

**My take.** Useful for developers and security researchers who already use AI agents and need to understand closed-source software. Watch that the agent does not treat inferred findings as confirmed facts.

**What was checked**

* ✅ confirmed: REA is an open-source reverse-engineering toolkit for AI coding agents. ([source](https://github.com/morluto/rea))
* ✅ confirmed: It supports native binaries, JavaScript and Electron apps, .NET assemblies, Android apps, websites, firmware, and recorded runtime and network activity. ([source](https://github.com/morluto/rea))
* ✅ confirmed: It connects to agents via MCP or a CLI. ([source](https://github.com/morluto/rea))
* ✅ confirmed: It can use Hopper, Ghidra, IDA, or Kuna for native decompilation. ([source](https://github.com/morluto/rea))
* ❌ contradicted: It has close to 480,000 stars on GitHub. ([source](https://github.com/morluto/rea))
* ✅ confirmed: It distinguishes observations from inferences in its evidence. ([source](https://www.mindstudio.ai/blog/reverse-engineer-anything-rea-claude-code))
* ✅ confirmed: Setup installs Hopper for you after asking. ([source](https://github.com &lt;span class="highlight"&gt;morluto/rea&lt;/span&gt;))

**Threads**

* <https://www.reddit.com/r/Pentesting/comments/1yrdg5u/>
* <https://www.reddit.com/r/codex/comments/1yco930/>

Label: Community. A personal repository; no independent article yet. Score 16.69.

---

### 5\. #541 t3code ✅ _Official_

[pingdotgg/t3code](https://github.com/pingdotgg/t3code) · 🗓 Created 322 days ago · <https://t3.codes>

_Open-source control plane for Claude Code, Codex and other coding agents._

![t3code](images/05.png)

**115k stars (+14k in 14 days, +6.7k last 7) · 19k forks (+100+) · 76 upvotes · 45 comments · 1 X post** · in the last 14 days

**What it is.** T3 Code is an open-source control plane that runs coding agents on your machine and lets you control them from a unified interface. Made by Ping.gg (T3 Tools, Inc.), an organization led by Theo and others. It needs at least one agent already installed and signed in on your computer, such as Claude Code or Codex CLI.

**How it works.** A local server runs the agents and serves desktop, web, and mobile clients so every device shows the same threads. It wraps outside agents through packages, supports ACP providers, and includes built-in Git worktrees, permission modes, and remote access over local network, Tailscale, or T3 Connect.

**Why use it.** It replaces juggling multiple separate agent CLIs and losing context when you switch devices. You can start a thread at your desk and approve the next step from your phone. It also lets you change models mid-thread or hand a task from Claude to Codex, and it monitors cache usage to compact context before hitting limits.

**What people said.** Users praise the ability to fork and modify the tool to fit their workflow, and multi-machine syncing is a standout feature compared to CLI-only setups. Some say it helps manage lower-end subscriptions by spreading tasks across providers. Concerns include that pull requests from outsiders are rarely accepted despite the MIT license, and one user wished for a way to view PDF outputs without typing commands. There was little GitHub issue discussion provided.

**Likes**

* Fork and change it to fit your workflow
* Multi-machine syncing
* Open in VS Code button

**Pause**

* They very rarely allow contributions from non team members
* No built-in PDF output viewer mentioned
* Requires agent already installed and signed in

**Safety.** MIT licence, last commit today (2026-12-28), 2005 contributors. It can run any coding agent installed on your machine, read and change files in your repositories, and connect to remote machines.

**My take.** Best for developers already using Claude Code or Codex who want one interface across desktop and phone. Watch whether the project remains open to external contributions or stays a forkable but team-controlled codebase.

**What was checked**

* ✅ confirmed: T3 Code is an open-source control plane for coding agents. ([source](https://github.com/pingdotgg/t3code))
* 🔸 stated by the tool only: It supports Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, GitHub Copilot, and any ACP agent. ([source](https://github.com/pingdotgg/t3code))
* 🔸 stated by the tool only: It does not resell tokens; it drives agents you are already signed in to. ([source](https://github.com/pingdotgg/t3code))
* 👥 reported by users: Users report it handles cache/context well and monitors cache usage to compact earlier. ([source](https://www.reddit.com/r/t3code/comments/1y7lf8u/))
* 👥 reported by users: The team rarely accepts contributions from non-team members. ([source](https://www.reddit.com/r/t3code/comments/1y7lf8u/))
* ✅ confirmed: It is MIT licensed but trademarks are restricted; forks must use their own branding. ([source](https://github.com/pingdotgg/t3code))
* 🔸 stated by the tool only: Performance is measured and dropped frames are treated as bugs. ([source](https://github.com/pingdotgg/t3code))

**Threads**

* <https://www.reddit.com/r/t3code/comments/1y7lf8u/>
* <https://www.reddit.com/r/t3code/comments/1y7vz16/>

Label: Official. Published by Ping.gg (ping.gg), domain verified on GitHub. Score 17.74.

---

### 6\. #529 sculta 👥 _Community_

[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · 🗓 Created 25 days ago

_Pure-Rust headless 3D modeling engine for AI agents with MCP server._

![sculta](images/06.png)

**41k stars (+14k in 14 days, +5.2k last 7) · 3.1k forks (+100+) · 283 upvotes · 37 comments · 4 X posts** · in the last 14 days

**What it is.** A compact pure-Rust headless 3D polyhedral modeling engine built for AI agents, with CLI, WASM, and MCP server. Made by Nebula, a user on GitHub. It needs Rust 1.82+ to build natively, or Node.js for the zero-install WASM path via npm.

**How it works.** It uses a declarative pipe language called Sculta-Pipe to chain primitives and operations, with semantic selectors and strict-by-default manifold CSG booleans. It includes a built-in zero-GPU studio renderer, supports 20 import/export formats, and exposes a 4-tool MCP server for one-turn eval-and-export.

**Why use it.** It replaces headless Blender for programmatic 3D tasks, trading a 953 MB stack for a \~5.7–7.2 MB native binary or \~2.96 MB WASM. Example: \`npx -y sculta-3d eval --out flange.glb --render flange.png --draw flange.svg\` runs a pipe script and outputs model, render, and blueprint in one command.

**What people said.** Users on Reddit praise the idea of headless software built specifically for agentic work and call it a great example of dedicated AI software.

**Likes**

* Headless software specifically for agentic work
* Great example of agent-driven vertical rewrites
* \~30 ms CAD/mesh conversion across formats

**Pause**

* GPL-3.0 licence may limit commercial use
* Relicensing to MIT OR Apache-2.0 pending contributor consent
* Not for character sculpting or complex organic surfaces

**Safety.** GPL-3.0 licence, last commit today (2026-12-28), 47 contributors. It can read and write files on the local filesystem and process arbitrary 3D models.

**My take.** Worth trying for developers automating parametric parts or 3D-print geometry. Watch the relicensing issue if you need permissive terms.

**What was checked**

* ✅ confirmed: A pure-Rust headless 3D modeling engine for AI agents. ([source](https://github.com/wrong-nebula/sculta))
* 🔸 stated by the tool only: \~77×–89× faster cold-start eval than headless Blender. ([source](https://github.com/wrong-nebula/sculta))
* 🔸 stated by the tool only: \~5.7–7.2 MB native binary, 2.96 MB WASM. ([source](https://github.com/wrong-nebula/sculta))
* ✅ confirmed: Supports 20 import/export formats including GLB, STEP, 3MF, STL. ([source](https://github.com/wrong-nebula/sculta))
* ✅ confirmed: Built-in zero-GPU studio renderer. ([source](https://github.com/wrong-nebula/sculta))
* ✅ confirmed: 4-tool MCP server for agent integration. ([source](https://github.com/wrong-nebula/sculta))
* ✅ confirmed: GPL-3.0 licence. ([source](https://github.com/wrong-nebula/sculta))
* ✅ confirmed: Relicensing to MIT OR Apache-2.0 in progress. ([source](https://github.com/wrong-nebula/sculta/issues/362))

**Threads**

* <https://www.reddit.com/r/BestGitHubRepos/comments/1yheg2d/>
* <https://www.reddit.com/r/accelerate/comments/1ygykjw/>

Label: Community. A personal repository; no independent article yet. Score 18.63.

---

### 7\. #555 NOCA ✅ _Official_

[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · 🗓 Created 159 days ago · <https://docs.nvidia.com/noca/docs/overview>

_Runs AI agents on isolated desktops, browsers and terminals from one CLI._

![NOCA](images/07.png)

**14k stars (+14k in 14 days, +6.9k last 7) · 1.2k forks (+100+) · 2.1k upvotes · 91 comments · 1 X post** · in the last 14 days

**What it is.** NVIDIA-Labs Open Computer Agent (NOCA) is an open-source research toolkit for studying secure computer-use agents. Made by NVIDIA Corporation. It needs Docker, a target machine (Multipass or your own over SSH), an OpenShell sandbox, and an OpenAI-compatible model endpoint.

**How it works.** The CLI provisions a target VM and starts HTTPS services for screen, browser and terminal control. It then creates an OpenShell sandbox running the agent, which calls the VM services over HTTPS while the CLI router keeps provider credentials outside the sandbox. Task state and events are saved for inspection.

**Why use it.** It lets researchers run and inspect AI agents on isolated machines with sandboxed credentials and configurable tool approvals, replacing ad-hoc setups for studying agent behavior. Example: one command starts eight VMs, eight sandboxes and eight tasks in parallel, then you inspect the recorded actions and the benchmark score.

**What people said.** Users on Reddit praise the open-source Apache 2.0 release and the ability to point it at local uncensored models, though some note the published benchmarks use proprietary frontier models and the demo videos are sped up. Several compare it to Skydive, a live video and audio agent, and debate the difference. On GitHub, the top open issues are bugs: wrong element indexes stopping tasks, Windows BYOVM SSH deployment failures, router returning incomplete JSON, macOS screenshot timeouts and Ubuntu arm64 credential failures.

**Likes**

* Open-source under Apache 2.0
* Can use local uncensored models
* Separates agent sandbox from target machine

**Pause**

* Windows BYOVM SSH issues
* macOS screenshot timeouts
* Ubuntu 24.04 arm64 credential failures

**Safety.** Apache-2.0 licence, last commit 23 December 2026, 6 contributors. It can read and change every file on the target machine, control its screen, browser and terminal, and access any credentials the target user has.

**My take.** Worth trying for researchers and engineers already experimenting with computer-use agents. Watch the Windows and macOS platform bugs before relying on it for cross-platform automation.

**What was checked**

* ✅ confirmed: NOCA is an open-source research toolkit for secure computer-use agents. ([source](https://github.com/NVIDIA/NOCA))
* 🔸 stated by the tool only: It reaches 90.8% mean partial credit on OSWorld 1.0 and 83.0% on OSWorld 2.1\. ([source](https://github.com/NVIDIA/NOCA))
* ✅ confirmed: It can use any OpenAI-compatible endpoint including local models. ([source](https://github.com/NVIDIA/NOCA))
* 👥 reported by users: The demo videos are sped up. ([source](https://www.reddit.com/r/accelerate/comments/1yqr96c/))
* ✅ confirmed: It is not related to noca.ai. ([source](https://noca.ai/nvidia-noca-not-what-you-thought/))

**📰 Covered by**

* [arxiv.org](https://arxiv.org/abs/2612.29645) · 2026-12-17

**Threads**

* <https://www.reddit.com/r/accelerate/comments/1yqr96c/>
* <https://www.reddit.com/r/NvidiaStock/comments/1ypg9e0/>
* <https://news.ycombinator.com/item?id=50986171>

Label: Official. Published by NVIDIA Corporation (docs.nvidia.com), domain verified on GitHub; covered by arxiv.org. Score 21.62.

---

### 8\. #532 ARTEX 👥 _Community_

[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) · 🗓 Created 80 days ago

_Self-hosted AI agents that run real penetration-testing tools and keep evidence._

![ARTEX](images/08.png)

**55k stars (+14k in 14 days, +6.4k last 7) · 20k forks (+100+) · 1.1k upvotes · 186 comments · 3 X posts** · in the last 14 days

**What it is.** ARTEX is a self-hosted, LLM-driven penetration testing platform written in Go with a Next.js UI. Made by BaaRai, a solo maintainer who forked it from Autumn-27/ARTEX. It needs Docker, PostgreSQL, and an API key for an Anthropic, OpenAI, or Ollama-compatible endpoint.

**How it works.** A planner splits a goal into intents, workers run real tools, and results are written into two linked graphs: a shared asset graph for what exists on the target and a per-task exploration graph for what was tried and why. A recording MITM proxy and browser extension capture real traffic so findings stay tied to request/response evidence.

**Why use it.** It replaces manual pen-test workflows where findings lack proof. Example: a task decomposes into intents, a worker claims one, runs nmap or curl, and writes back a finding anchored to the exact HTTP traffic that proves it.

**What people said.** Users on Reddit and Hacker News debate whether ARTEX introduces new attacks or just scales old ones. Some praise its speed and chaining of low-level vulnerabilities into attack paths. Others call it noisy and say it is nmap and hydra run by LLM agents, not magic. Several note that its loud execution is detectable by EDR, and one Microsoft threat-intelligence commenter says speed and scale are the main impacts. There is little discussion in GitHub issues; the top issues list is empty.

**Likes**

* Workers run real tools, not chat wrappers
* Findings tied to captured traffic
* Self-hosted and model-agnostic

**Pause**

* Noisy and detectable by EDR
* Docker Desktop needs extra overlay on Windows/macOS
* Empty top issues list makes support unclear

**Safety.** AGPL-3.0 licence, last commit today (2026-12-28), 239 contributors. It can read and change every file in the target repository or system, and runs arbitrary tools in Docker containers with access to the Docker socket.

**My take.** A red-teamer or security engineer with solid Docker skills should try it for repeatable, evidence-backed testing. Watch the scope rules and approval gates closely because a misconfigured task can touch production assets.

**What was checked**

* ✅ confirmed: ARTEX is a self-hosted, LLM-driven penetration testing platform. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: Workers run real tools such as nmap, curl, and hydra. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: confirmed ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: It is a community continuation of Autumn-27/ARTEX. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: Microsoft and CrowdStrike report that ARTEX does not introduce new vulnerabilities, only speed and scale. ([source](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/))
* 👥 reported by users: Users say it is noisy and detectable by EDR. ([source](https://www.reddit.com/r/cybersecurity/comments/1ys0b6i/))
* ✅ confirmed: Docker Desktop on Windows or macOS needs an extra overlay file. ([source](https://github.com/BaaRai/ARTEX))

**📰 Covered by**

* [sophos.com](https://www.sophos.com/en-us/cybersecurity-explained/what-is-artex) · 2026-12-17

**Threads**

* <https://www.reddit.com/r/cybersecurity/comments/1ytbbgl/>
* <https://www.reddit.com/r/cybersecurity/comments/1ys0b6i/>
* <https://news.ycombinator.com/item?id=50846892>
* <https://news.ycombinator.com/item?id=51064137>

Label: Community. A personal repository; covered by sophos.com. Score 21.13.

---

### 9\. #556 cinetic 👥 _Community_

[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · 🗓 Created 90 days ago

_Motion design skill that lets coding agents write, animate and cut launch films from a brief._

![cinetic](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3.1-launch.gif)

**15k stars (+13k in 14 days, +5.2k last 7) · 927 forks (+100+) · 4 X posts** · in the last 14 days

⚠️ Stars far ahead of use: +12,789 stars in 14 days, but only 4 comments found.

**What it is.** Cinetic Studio is a motion design skill for coding agents such as Claude Code and Codex. Made by Leon Lin, an individual developer. It needs Python 3.10+, FFmpeg with libx264 and ffprobe, and optionally Python packages including numpy, scipy, skia-python, uharfbuzz, opencv-python-headless and Playwright with Chromium for frame-by-frame Canvas export.

**How it works.** The user copies the skill into the agent’s skills directory or installs it via npx or plugin commands. The agent then writes a script, animates artwork, cuts to music and checks the export using bundled local Python tools. Output is a rendered film plus editable source code.

**Why use it.** It replaces manual motion-design workflows by letting an agent turn a text brief into a finished film. Example: the user prompts "Use $cinetic-studio to explain why we don't see a solar eclipse every month. Show me what the Moon's shadow does." and the agent codes the shot.

**What people said.** There was little discussion in threads. The top open issues show two concrete problems: CJK and Thai text cannot be grouped because the phrasing logic assumes whitespace-delimited words, and CFF (.otf) fonts drop outline-less glyphs causing overlapping text after spaces. Both issues have comments but no resolution from the owner yet.

**Likes**

* Agent writes script, animates and cuts to music
* Keeps editable source code
* New 3.1 features: video inside a word, text on a path, voice sync

**Pause**

* CJK/Thai text grouping broken
* CFF font overlap bug
* Requires local Python toolchain and FFmpeg

**Safety.** MIT licence, last commit 26 December 2026, 3 contributors. It can read local font files, run Python scripts, execute FFmpeg and write files to the project directory and out/ folder.

**My take.** Worth trying for developers who already use Claude Code or Codex and want repeatable, version-controlled motion design. Watch the CJK and font issues if your content is not English.

**What was checked**

* ✅ confirmed: Cinetic Studio is a motion design skill for coding agents. ([source](https://github.com/Leonxlnx/cinetic))
* ✅ confirmed: Supports Claude Code and Codex plugins. ([source](https://github.com/Leonxlnx/cinetic))
* ✅ confirmed: Needs Python 3.10+, FFmpeg with libx264 and ffprobe. ([source](https://github.com/Leonxlnx/cinetic))
* ✅ confirmed: New in 3.1: put video inside a word, bend text along a path, sync words to voice. ([source](https://github.com/Leonxlnx/cinetic))
* 👥 reported by users: kinetic.Phrase assumes whitespace-delimited words, breaking CJK/Thai grouping. ([source](https://github.com/Leonxlnx/cinetic/issues/25))
* 👥 reported by users: CFF (.otf) fonts drop outline-less glyphs, causing overlap. ([source](https://github.com/Leonxlnx/cinetic/issues/40))
* ✅ confirmed: Reached #1 on GitHub Trending on 19 Dec 2026\. ([source](https://www.star-history.com/leonxlnx/cinetic))
* ✅ confirmed: 14,645 stars as of 28 Dec 2026\. ([source](https://github.com/Leonxlnx/cinetic))

Label: Community. A personal repository; no independent article yet. Score 17.14.

---

### 10\. #543 Decepticon ✅ _Official_

[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · 🗓 Created 569 days ago · <https://decepticon.red>

_Autonomous red-team agent that chains 16 specialist agents from recon to C2._

![Decepticon](images/10.png)

**26k stars (+12k in 14 days, +4.4k last 7) · 4.6k forks (+100+) · 2 upvotes · 7 comments · 3 X posts** · in the last 14 days

**What it is.** Decepticon is an open-source autonomous hacking agent for red-team operations. Made by Bitter Security, an organization. It needs Docker, an LLM API key via LiteLLM, and runs inside a disposable Kali container with Neo4j as the graph store.

**How it works.** It is a LangGraph state machine that orchestrates 16 agents through phases such as reconnaissance, exploitation, privilege escalation, lateral movement, and command-and-control. Users install the latest OSS release as a terminal CLI with a Docker Compose stack; the live source Compose also starts a quantum-agent server.

**Why use it.** It replaces manual chaining of separate pentest tools by automating the full kill chain in one flow. Example: one command deploys the stack and the agents proceed from scanning to C2 without switching tools.

**What people said.** On Reddit, users worry that customer IPs and hostnames sent into the tool could create legal liability, and that beginners relying on a fully automated "cyber weapon" risk causing damage. On Hacker News there was little discussion beyond a link post. Top GitHub issues focus on v3.0.0 release gating around Rust/Quantum Agent parity and checkpoint migration helpers.

**Likes**

* 16-agent full kill-chain automation
* Disposable Kali container sandbox
* MCP integration with Claude Code/Codex

**Pause**

* Legal risk if client data enters third-party LLM APIs
* Desktop app not yet released
* High v3.0.0 migration complexity with Rust/Quantum parity

**Safety.** Apache-2.0 licence, last commit today (2026-12-28), 42 contributors, 90 open issues. It can run network scans, exploits, privilege escalation, and C2 operations inside the target environment; it also sends data to user-configured LLM APIs via LiteLLM.

**My take.** Seasoned red-teamers with isolated lab environments should try it for automated kill-chain exercises. Watch the default setting for human approval on high-risk actions before running against any production target.

**What was checked**

* ✅ confirmed: It orchestrates 16 specialist agents from recon to C2\. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: It runs in a disposable Kali container. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: It uses Neo4j as the graph store and LiteLLM for model routing. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: Desktop app is coming soon and not part of the current OSS installer. ([source](https://github.com/BitterSecurity/Decepticon))
* 👥 reported by users: Human approval for high-risk actions is default-off. ([source](https://x.com/jinchengwu888/status/2134915655107576068))
* 🔸 stated by the tool only: It gained 8.5K stars in one week. ([source](https://x.com/RoundtableSpace/status/2135114333382234258))

**Threads**

* <https://www.reddit.com/r/Pentesting/comments/1ybo4d6/>
* <https://news.ycombinator.com/item?id=50883883>

Label: Official. Published by Bitter Security (decepticon.red), homepage on its own site. Score 16.95.

## 🚀 Top 5 born this week: created and taking off in the last 7 days

### 1\. #557 alma 👥 _Community_

[yetone/alma](https://github.com/yetone/alma) · 🗓 Created 3 days ago · <https://alma.now>

_GUI client and harness for AI agents across desktop and mobile._

![alma](images/11.png)

**7.2k stars (+7.2k in 14 days, +7.2k last 7) · 1.1k forks (+100+) · 1 X post** · in the last 14 days

⚠️ Stars far ahead of use: +7,217 stars in 14 days, but only 1 comment found.

**What it is.** Alma is an AI agent harness and GUI client for herdr on macOS, Windows, Linux, iPhone and Android. Made by yetone, an individual developer. It needs an installer download from alma.now; no build is required for end users.

**How it works.** The desktop app is built in Go with native windows, while a Node.js backend (alma-server) provides REST and WebSocket APIs, SQLite storage, AI SDK providers, channels, relay and push. A Go port of the server is in progress. Mobile apps are native Swift and Kotlin. An end-to-end encrypted relay connects phones to a desktop instance.

**Why use it.** It shows every Claude Code, Codex and pi agent as a chat, tells you which one needs you, and lets you answer from your desk or your phone. It also bundles its own agent with major model providers, skills, MCP, a built-in browser and local memory.

**What people said.** Users report that per-turn system/tools changes break the prompt prefix and force full re-prefill on long threads. Several Windows users note rendering issues, including LaTeX sqrt overlines missing and NVIDIA Overlay triggering on first settings open. One user reports a settings.Put loop pegging CPU at 130–173% when opening localhost:23001\. Others ask for tool schema size reduction, multi-account Claude Code isolation, and bot conversation status transitions.

**Likes**

* Shows every agent as a chat and alerts when one needs you
* Own agent with skills, MCP, built-in browser, local memory
* Cross-platform: macOS, Windows, Linux, iPhone, Android

**Pause**

* Per-turn prefix breaks and full re-prefill on long threads
* Windows rendering and NVIDIA Overlay glitches
* Settings loop can spike CPU to 130–173%

**Safety.** MIT licence, last commit 2026-12-28, 71 contributors. It can read and change files via agent actions, access AI provider APIs with user keys, and run a local server on port 23001+. Report security issues privately per SECURITY.md.

**My take.** Worth trying if you run multiple coding agents and want a single inbox across devices. Watch the CPU usage of the local server and the cost of sending large tool schemas every turn.

**What was checked**

* ✅ confirmed: Alma is an AI agent harness and GUI client for herdr. ([source](https://github.com/yetone/alma))
* ✅ confirmed: Supports macOS, Windows, Linux, iPhone and Android. ([source](https://github.com/yetone/alma))
* ✅ confirmed: Built with Go desktop app, Node.js backend, Swift iOS, Kotlin Android. ([source](https://github.com/yetone/alma))
* 👥 reported by users: Per-turn system/tools changes break prompt prefix and force full re-prefill. ([source](https://github.com/yetone/alma/issues/670))
* 👥 reported by users: Opening localhost:23001 triggers \~200/s settings.Put loop, pegging CPU at 130–173%. ([source](https://github.com/yetone/alma/issues/680))
* 👥 reported by users: 64 tool schemas (\~92,756 chars) sent every turn. ([source](https://github.com/yetone/alma/issues/650))
* 👥 reported by users: Windows: NVIDIA Overlay triggers on first settings open, main window turns blue after closing settings. ([source](https://github.com/yetone/alma/issues/582))
* ✅ confirmed: MIT licence. ([source](https://github.com/yetone/alma))

Label: Community. A personal repository; no independent article yet. Score 15.22.

---

### 2\. #558 LiteloaderCC 👥 _Community_

[LiteLoaderCC/LiteloaderCC](https://github.com/LiteLoaderCC/LiteloaderCC) · 🗓 Created 5 days ago · <https://liteloadercc.github.io/LiteloaderCC/>

_Plugin framework for Claude Desktop that blocks telemetry and device checks._

![LiteloaderCC](images/12.png)

**1.4k stars (+1.4k in 14 days, +1.4k last 7) · 180 forks (+100+) · 34 upvotes · 8 comments** · in the last 14 days

**What it is.** LiteLoaderCC is an open-source plugin framework for Claude Desktop, created by the LiteLoaderCC organization. It runs on Windows and macOS (Apple silicon) and modifies local Claude Desktop files to inject plugins. It needs no API keys.

**How it works.** An installer patches the local Claude Desktop application. Once injected, a panel inside Claude shows loaded plugins, toggles, and updates. The built-in Anti Check plugin exposes the device-check fields Claude collects, and the framework automatically disables telemetry, error reporting, satisfaction surveys, auto-updates, and remote control on first launch.

**Why use it.** It is for users who want to see and control what Claude Desktop reports about their system. The README shows Claude checks 26 server-specified items and queries the system 153 times offline, including key/mouse counts in 5 seconds, whether port 7890 is open (flagged as "Clash" proxy use), timezone, locale, country code, and preferred languages. LiteLoaderCC disables that telemetry and lets users inspect the raw values.

**What people said.** There was little discussion on GitHub. One issue says the user had three accounts banned and hopes the plugin prevents bans. Another asks about Windows desktop SSH to a Linux server and a Linux version of Claude Code, with no answer. A third issue invites users to a WeChat group. On Hacker News, some commenters ask whether a desktop replacement makes sense versus web/API use, and one notes new or throwaway accounts posting about the topic.

**Likes**

* Exposes exact device-check fields Claude collects
* Auto-disables telemetry on first run
* Built-in plugin panel inside Claude

**Pause**

* Modifies local app files; unsigned on Windows, ad-hoc signed on macOS
* No Linux version yet
* May violate Anthropic's terms; no promise of anti-ban

**Safety.** AGPL-3.0 + No-Claude Addendum licence, last commit today (2026-12-28), 1 contributor. It patches Claude Desktop files and can read/modify the application. Plugins run with main-process privileges. The README warns it is unofficial, modifies local files, and is unsigned/unnotarized.

**My take.** Only for users who already accept the risk of modifying a closed-source desktop app and potentially breaching terms of service. The one thing to watch is whether future Claude updates break the patch or trigger detection anyway.

**What was checked**

* 🔸 stated by the tool only: Claude Desktop performs 26 server-specified checks and 153 offline system queries. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* 🔸 stated by the tool only: It reports key/mouse counts within 5 seconds and flags port 7890 as Clash proxy use. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* ✅ confirmed: LiteLoaderCC disables telemetry, error reporting, surveys, auto-update, and remote control on first launch. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* ✅ confirmed: The installer is unsigned on Windows and uses ad-hoc signing on macOS without Apple notarization. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* 👥 reported by users: A user reported three banned accounts and hopes the tool prevents further bans. ([source](https://github.com/LiteLoaderCC/LiteloaderCC/issues/8))
* 👥 reported by users: Users ask for Linux support and SSH-to-Linux workflows, with no answer from the owner. ([source](https://github.com/LiteLoaderCC/LiteloaderCC/issues/4))

**Threads**

* <https://news.ycombinator.com/item?id=51081082>

Label: Community. An organisation without a verified domain or a homepage on its own site; no independent article yet. Score 13.72.

7 more checked tools were left out (fewer stars gained, unverified, disputed or not AI).

## 🧪 What's worth testing

**What's new:** The clever part is isolation and evidence: NOCA runs the agent inside a sandbox while credentials stay outside, and ARTEX keeps a linked graph of what was tried and why. sculta gives agents a headless 3D engine they can script with a pipe language, and cinetic lets them write and render films from a brief.

**If you are…**

* 🖥️ **a developer using Claude Code or Codex daily** → **t3code** ✅ ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)): One interface across desktop, web, and mobile with synced threads.
* 📱 **managing agents from a phone or tablet** → **dsh-Go** 👥 ([ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)): Native mobile client for DeepSeek Harness and other coding agents.
* 🔒 **running red-team exercises in isolated labs** → **ARTEX** 👥 ([BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)): Self-hosted pentest agents that keep evidence graphs and recordings.
* 🎬 **automating motion design from code** → **cinetic** 👥 ([Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)): Agents write scripts, animate artwork, and cut films from a brief.
* 🧊 **building parametric 3D parts with agents** → **sculta** 👥 ([wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)): Headless Rust engine with a declarative pipe language and MCP server.

**Start here:** **t3code** ✅ ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)): It installs around existing Claude Code or Codex setups and gives you synced desktop, web, and mobile clients.
