![Tool Radar  |  14 Dec – 28 Dec 2026](thumbnail.png)

# Tool Radar · 28 Dec 2026

14 Dec – 28 Dec 2026 · 19 tools checked

Coding agents are spreading across devices and gaining specialized skills. Tools like t3code and alma let you from your desk and phone, while cinetic and sculta give agents creative and 3D modeling skills.

🔥 Top 10 growing: most stars gained in the last 14 days on all of GitHub (found in GitHub’s public star feed, counted up to 2026-12-27; the numbers come from each repository’s own star history). ✅ Official: an organisation whose domain GitHub shows as verified, or whose repository homepage is on its own site. 👥 Community: every other author. 📰 Covered by: independent articles about the tool inside the window. 🚀 Born this week: created in the last 7 days with at least 200 stars, most stars gained first; it can also sit in the top list. 🗓 Created: the age of the repository. Unverified, disputed and non-AI tools are left out. ⚠️ A warning on a card (no discussion found, or stars far ahead of use: no code change for 3+ weeks, or very few comments) never removes a tool. Marks inside a card: ✅ confirmed, 🔸 stated by the tool only, 👥 reported by users, ❔ not confirmed, ❌ contradicted.

## 🔥 Top 10 growing: Official and Community, any age, most stars gained in the last 14 days

### 1\. #378 orca ✅ _Official_

[stablyai/orca](https://github.com/stablyai/orca) · 🗓 Created 286 days ago · <https://orca.dev>

_Runs coding agents in parallel worktrees on desktop, mobile or remote machines._

![orca](images/01.jpg)

**218k stars (+34k in 14 days, +15k last 7) · 14k forks (+100+) · 133 upvotes · 140 comments · 1 X post** · in the last 14 days

**What it is.** Orca is an open-source agent development environment (ADE) made by Stably, a YC-backed organization. It lets users run their own Claude Code, Codex, Grok and other bots in isolated Git worktrees. It needs the user to bring their own subscriptions and API keys for the agents they want to use.

**How it works.** Each task gets its own Git worktree with its own checkout, agents and browser tabs, so multiple agents can work side by side without interfering. Users can chat with agents in a UI or raw terminal, move conversations between the two, and hand big tasks to a coordinator agent that starts worker agents in separate workspaces. A mobile app and Relay connect back to the desktop or a remote server so agents keep running when the laptop sleeps.

**Why use it.** It replaces switching branches and terminals by hand when several coding agents run at once. Example: ask a bot in Slack to fix a bug, and come back to a tested pull request; open its work in Orca to review diffs, leave line-level notes, and send focused feedback back to the agent.

**What people said.** Users on Reddit praise the worktree and PR workflow as the reason they stay, and some call it a proper ADE compared with terminal multiplexers. Others say the bots felt like a novelty and switched back to simpler tools. A major concern is Anthropic's terms of service: several users warn that routing Claude Code through third-party apps may risk account suspension, while others argue Orca uses the Claude ACP and does not collect credentials. There is no clear answer from Stably in the threads.

**Likes**

* Worktree and PR workflow keeps users around
* Relay across devices and remote runtime
* Smooth setup and agent coordination

**Pause**

* Claude ToS risk debated with no official answer
* Bots feel like a novelty to some users
* Mobile still in prerelease (0.0.85)

**Safety.** MIT licence, last commit today (2026-12-28), 1520 contributors. It can read and change every file in the repository, drive the browser and desktop apps, and run agents on remote machines via SSH. No open security issues are mentioned in the inputs.

**My take.** Worth trying if you already pay for Claude Code or Codex and want a single place to manage several agents. Watch the Anthropic terms-of-service discussion before routing your subscription through it.

**What was checked**

* ✅ confirmed: Orca is an open-source agent development environment. ([source](https://github.com/stablyai/orca))
* ✅ confirmed: It runs Claude Code, Codex, Grok and other bots in parallel Git worktrees. ([source](https://github.com/stablyai/orca))
* 🔸 stated by the tool only: Relay connects the mobile app back to the desktop over cellular or any Wi-Fi. ([source](https://github.com/stablyai/orca))
* 👥 reported by users: Routing Claude Code through Orca may violate Anthropic ToS and risk account suspension. ([source](https://www.reddit.com/r/Jetbrains/comments/1yq7hoy/))
* 👥 reported by users: Orca uses the Claude ACP and does not collect credentials. ([source](https://www.reddit.com/r/Jetbrains/comments/1yq7hoy/))
* ✅ confirmed: The mobile app is version 0.0.85 and still prerelease. ([source](https://github.com/stablyai/orca))
* 👥 reported by users: Bots felt like a novelty and provided no value for some workflows. ([source](https://www.reddit.com/r/OrcaADE/comments/1youeba/))

**📰 Covered by**

* [jimmysong.io](https://jimmysong.io/blog/orca-balanced-recommendation/) · 2026-12-25

**Threads**

* <https://www.reddit.com/r/Jetbrains/comments/1yq7hoy/>
* <https://www.reddit.com/r/OrcaADE/comments/1youeba/>

Label: Official. Published by Stably (stably.ai), domain verified on GitHub; covered by jimmysong.io. Score 21.05.

---

### 2\. #382 dsh-Go 👥 _Community_

[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · 🗓 Created 63 days ago · <go.chimneys.ai>

_Mobile and desktop client for DeepSeek Harness and other coding agents._

![dsh-Go](images/02.gif)

**82k stars (+28k in 14 days, +13k last 7) · 3.4k forks (+100+) · 3 X posts** · in the last 14 days

⚠️ Stars far ahead of use: +28,093 stars in 14 days, but only 3 comments found.

**What it is.** A community client for DeepSeek Harness, Claude Code, Codex, Antigravity and other coding agents. Made by Chimney, an individual developer. It needs Android 8+, iOS 15+, HarmonyOS 7+, Windows x64, macOS 13+, or Linux x64, plus API keys for model channels.

**How it works.** The app bundles DSH locally on mobile (via Ubuntu on Android, NodeMobile on iOS, Node on HarmonyOS) and bundles Node 22 with an encrypted LAN gateway on desktop. Users chat natively or switch to the official Web UI, connect agents over SSH, and manage them in a cross-device Agent Hive with shared task boards and a command queue.

**Why use it.** It puts multiple coding agents in one pocket app instead of running each from separate terminals or web pages. Example: enter an API key once under Model Channels to share it across DSH, Claude Code, Codex and others, then start a Hive room to split work between your phone and computer.

**What people said.** Users report that version 2.3.1 crashes on launch for some devices and has a Dart/JNI initialization timing bug. Several ask how to make the Android version control the OS like the Linux agent does. HarmonyOS 7 users with ZhuoYiTong cannot start the local engine due to getcwd and exec errors. Windows users note SSH host detection fails in Git Bash because /proc and ps -o are unavailable, and it cannot connect to an already-running desktop instance.

**Likes**

* One app for many agents
* Cross-device Hive with task boards
* Live2D companion and themes

**Pause**

* 2.3.1 crash and JNI timing bugs
* HarmonyOS local engine fails on some setups
* Windows SSH detection broken in Git Bash

**Safety.** AGPL-3.0 licence, last commit one day ago (2026-12-27), 4 contributors. It can read and change files on connected machines, run shell commands via SSH, and control the phone through Android Accessibility / Shizuku, iOS CoreDevice / XCTest, or HarmonyOS system actions. Sensitive steps like passwords and payments are blocked by default.

**My take.** Worth trying for developers who want to manage coding agents from a phone or tablet. Watch the 2.3.x stability issues before relying on it for critical work.

**What was checked**

* ✅ confirmed: Supports Android, iOS, HarmonyOS, Windows, macOS, and Linux. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* ✅ confirmed: Bundles DSH 0.3.0-rc.2 locally on mobile and Node 22 on desktop. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* ✅ confirmed: Can control the phone via Android Accessibility / Shizuku, iOS CoreDevice / XCTest, and HarmonyOS system actions. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* 👥 reported by users: Version 2.3.1 has Dart/JNI initialization timing issues and crash-on-launch reports. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/4280))
* 👥 reported by users: HarmonyOS 7 with ZhuoYiTong cannot start the local engine due to getcwd ENOSYS / exec EFAULT. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/24))
* 👥 reported by users: Windows SSH host detection fails in Git Bash because /proc and ps -o are unavailable. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/326))

Label: Community. A personal repository; no independent article yet. Score 17.92.

---

### 3\. #478 rea 👥 _Community_

[morluto/rea](https://github.com/morluto/rea) · 🗓 Created 258 days ago · <https://rea.tools>

_Lets AI agents reverse-engineer apps, binaries and websites locally._

![rea](images/03.png)

**513k stars (+14k in 14 days, +6.3k last 7) · 122k forks (+100+) · 11 upvotes · 10 comments · 1 X post** · in the last 14 days

**What it is.** REA is an open-source reverse-engineering toolkit for AI coding agents. Made by morluto, an individual developer. It needs Node.js and works with Claude Code and other MCP-compatible agents; native analysis can use Hopper, Ghidra, IDA or Kuna if installed.

**How it works.** The agent asks a specific question about a local target. REA translates the question into operations for analysis engines or built-in offline parsers, then returns decompiled code, references, and explicitly stated unknowns. Each CLI invocation runs one command, and evidence can be saved for later use.

**Why use it.** It replaces guessing how a feature works by letting an agent inspect the actual compiled artifact or recording. Example: ask how the Chrome dinosaur game speeds up, and REA returns the rule (starts at 6, grows by 0.001) so you can rebuild it with a slider.

**What people said.** There was little direct discussion of REA in the provided threads. One Reddit thread about AI pentesting praised the idea but noted agents often claim they are one step away while looping. Another thread on decompilation gave generic advice. The X post praised REA as a free alternative to paid reverse-engineering tools.

**Likes**

* Free open-source alternative to paid RE tools
* Evidence-first results with cited observations
* Works entirely locally without uploading targets

**Pause**

* Requires installing or owning a native decompiler for deep analysis
* Agent may loop or hallucinate progress on complex tasks
* Setup and provider choice can be involved

**Safety.** MIT licence, last commit today (2026-12-28), 598 contributors. It can read and inspect any local file, binary, or network traffic the user points it at, and can install Hopper after asking.

**My take.** Useful for developers and security researchers who already use AI agents and want to understand or rebuild features from compiled software. Watch that the agent does not treat an inferred guess as confirmed fact.

**What was checked**

* ✅ confirmed: REA lets an AI agent inspect compiled binaries, JavaScript/Electron apps, .NET assemblies, websites, Android apps, and firmware locally. ([source](https://github.com/morluto/rea))

**Threads**

* <https://www.reddit.com/r/Pentesting/comments/1yrdg5u/>
* <https://www.reddit.com/r/codex/comments/1yco930/>

Label: Community. A personal repository; no independent article yet. Score 16.69.

---

### 4\. #477 t3code ✅ _Official_

[pingdotgg/t3code](https://github.com/pingdotgg/t3code) · 🗓 Created 322 days ago · <https://t3.codes>

_Control plane for Claude Code, Codex and other coding agents across devices._

![t3code](images/04.png)

**115k stars (+14k in 14 days, +6.7k last 7) · 19k forks (+100+) · 76 upvotes · 45 comments · 1 X post** · in the last 14 days

**What it is.** T3 Code is an open-source control plane for coding agents. Made by Ping.gg (T3 Tools, Inc.), an organization. It needs an already-installed and signed-in agent such as Claude Code or Codex CLI, and runs a local server that desktop, web, and phone clients connect to.

**How it works.** A server runs on your machine and connects to each agent through an adapter. Every client shows the same threads, so you can start a thread at your desk and approve the next step from your phone. It supports remote access over local network, Tailscale, or T3 Connect.

**Why use it.** It replaces switching between multiple agent CLIs and losing context when you move devices. You can change models mid-thread and hand tasks between agents. Example: start work with Claude on your laptop, then approve a Codex command from your phone.

**What people said.** Users praise the ability to fork and modify the tool to fit their workflow, and multi-machine syncing. Some say it helps manage lower-end subscription limits by spreading tasks across models. Concerns include that the project rarely accepts external contributions despite being open source, and one user wished for better PDF output display in sessions.

**Likes**

* Fork and change it to fit your workflow
* Multi-machine syncing
* Helps manage lower-end subscription limits

**Pause**

* Rarely accepts contributions from non-team members
* No built-in PDF output display in sessions

**Safety.** MIT licence, last commit today (2026-12-28), 2005 contributors. It can read and change every file in the repository, and connects to agents that may have broad system access.

**My take.** Worth trying if you already use multiple coding agents and want one interface across devices. Watch whether the project remains open to community contributions or stays a company-controlled fork.

**What was checked**

* ✅ confirmed: T3 Code is an open-source control plane for coding agents. ([source](https://github.com/pingdotgg/t3code))
* 🔸 stated by the tool only: It supports Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, GitHub Copilot, and any ACP agent. ([source](https://github.com/pingdotgg/t3code))
* 🔸 stated by the tool only: It does not resell tokens; it drives agents you are already signed in to. ([source](https://github.com/pingdotgg/t3code))
* 👥 reported by users: Users report it helps manage lower-end subscription limits by spreading tasks across models. ([source](https://www.reddit.com/r/t3code/comments/1y7lf8u/))
* 👥 reported by users: The project rarely accepts contributions from non-team members. ([source](https://www.reddit.com/r/t3code/comments/1y7lf8u/))
* ✅ confirmed: It has 114,550 stars and 2,005 contributors. ([source](https://github.com/pingdotgg/t3code))
* ✅ confirmed: The last commit was on 2026-12-28\. ([source](https://github.com/pingdotgg/t3code))

**Threads**

* <https://www.reddit.com/r/t3code/comments/1y7lf8u/>
* <https://www.reddit.com/r/t3code/comments/1y7vz16/>

Label: Official. Published by Ping.gg (ping.gg), domain verified on GitHub. Score 17.74.

---

### 5\. #379 sculta 👥 _Community_

[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · 🗓 Created 25 days ago

_Pure-Rust headless 3D modeling engine for AI agents with MCP server._

![sculta](images/05.png)

**41k stars (+14k in 14 days, +5.2k last 7) · 3.1k forks (+100+) · 613 upvotes · 51 comments · 3 X posts** · in the last 14 days

**What it is.** Sculta is a compact pure-Rust 3D polyhedral modeling engine built for AI agents, offering an alternative to headless Blender. Made by Nebula (wrong-nebula), an individual developer. It needs Rust 1.82+ to build from source, or it runs via npx with no install. It supports API usage through MCP, CLI, and WASM.

**How it works.** It uses a declarative pipe language called Sculta-Pipe to chain primitives and operations with semantic selectors. It includes a double-precision polyhedral mesh kernel with BVH4-accelerated booleans, a built-in zero-GPU studio renderer, and can export to over 20 formats including GLB, STEP, 3MF, and STL. It also provides an optional HTTP server and a 4-tool MCP server for agent integration.

**Why use it.** It replaces headless Blender's bulky 953 MB stack and brittle bpy scripting with a \~1.2-7 MB binary that starts faster and uses less memory. Example: a single command can evaluate a flange model, export GLB, render a PNG preview, and draw an SVG blueprint. The README claims it is \~77-89x faster on cold-start, uses 3.49x fewer completion tokens, and has a higher pass rate for agent tasks.

**What people said.** Users on Reddit praise the idea of headless software built specifically for agentic work and call it a great example of agent-driven vertical rewrites. Some compare it to Forma and build123d, asking how it differs. One user reports using it as primary in their pipeline for modular asset kits. Several note the project has too many incoming PRs and open issues, with one complaining their pull request cannot get merged after rebasing twice. On X, users highlight the small footprint and low RAM usage. There is little discussion directly in GitHub issues.

**Likes**

* \~77-89x faster cold-start than headless Blender
* Built-in zero-GPU studio renderer
* Declarative pipe language with semantic selectors

**Pause**

* Too many open issues and PRs, merge backlog
* GPL-3.0 license, relicensing discussion ongoing
* Some geometry bugs like flat-sided outlines tagged as cylinders

**Safety.** GPL-3.0 license, last commit today (2026-12-28), 47 contributors. The tool can read and write files on the local filesystem, execute scripts, and access the network via the optional HTTP server.

**My take.** Worth trying for developers building AI agents that need fast, programmatic 3D modeling without Blender overhead. Watch the license: it is currently GPL-3.0 with an open relicensing discussion to MIT/Apache-2.0.

**What was checked**

* ✅ confirmed: Pure-Rust headless 3D modeling engine for AI agents. ([source](https://github.com/wrong-nebula/sculta))
* 🔸 stated by the tool only: \~1.2 MB WASM, \~5.7-7.2 MB native binary. ([source](https://github.com/wrong-nebula/sculta))
* 🔸 stated by the tool only: \~77-89x faster cold-start than headless Blender. ([source](https://github.com/wrong-nebula/sculta))
* ✅ confirmed: Supports 20+ import/export formats including GLB, STEP, 3MF, STL. ([source](https://github.com/wrong-nebula/sculta))
* ✅ confirmed: Built-in zero-GPU studio renderer with 4-view PNG output. ([source](https://github.com/wrong-nebula/sculta))
* 👥 reported by users: Relicensing to MIT OR Apache-2.0 under discussion. 23 comments. ([source](https://github.com/wrong-nebula/sculta/issues/362))
* 👥 reported by users: Users report too many open issues and PRs, difficulty getting PRs merged. ([source](https://www.reddit.com/r/BestGitHubRepos/comments/1yheg2d/))
* ✅ confirmed: GPL-3.0 license. ([source](https://github.com/wrong-nebula/sculta))

**Threads**

* <https://www.reddit.com/r/BestGitHubRepos/comments/1yheg2d/>
* <https://www.reddit.com/r/accelerate/comments/1ygykjw/>

Label: Community. A personal repository; no independent article yet. Score 19.15.

---

### 6\. #544 NOCA ✅ _Official_

[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · 🗓 Created 159 days ago · <https://docs.nvidia.com/noca/docs/overview>

_Runs AI agents on isolated desktops, browsers and terminals from one CLI._

![NOCA](images/06.png)

**14k stars (+14k in 14 days, +6.9k last 7) · 1.2k forks (+100+) · 2.1k upvotes · 91 comments · 3 X posts** · in the last 14 days

**What it is.** NVIDIA-Labs Open Computer Agent (NOCA) is an open-source research toolkit for studying secure computer-use AI agents. Made by NVIDIA Corporation. It needs Docker, a target machine (Multipass or your own over SSH), an OpenShell sandbox, and an OpenAI-compatible model endpoint you provide.

**How it works.** The CLI provisions a target VM and starts HTTPS services on it for screen, browser and terminal control. It then creates an OpenShell sandbox, runs the agent inside it, and routes model requests through the CLI so that provider credentials stay outside the sandbox. The agent proposes plans and actions; the runtime outside the model decides which proposals take effect, records actions, and checks completion against recorded observations.

**Why use it.** It lets researchers run and inspect AI agent experiments across desktop apps, browsers and shells on isolated machines, with configurable sandbox policies, tool approvals and model comparisons. Example: one command starts eight VMs, eight sandboxes and eight tasks in parallel, then you inspect recorded actions and outcomes.

**What people said.** Users on Reddit praise the open-source Apache 2.0 release and the ability to point it at local uncensored. Several note it is a traditional screenshot-based agent, not a continuous live-video system like Skydive, and that NVIDIA's published benchmarks use proprietary frontier models. On GitHub, the top open issues report bugs: wrong element indexes stopping tasks as unknown outcomes, Windows BYOVM interactive launcher failing after SSH deployment, and macOS screenshot failures when apps stall accessibility enumeration.

**Likes**

* Open source under Apache 2.0
* Can use local or any OpenAI-compatible model
* Separates agent authority from model proposals

**Pause**

* Windows BYOVM issues after SSH deployment
* macOS screenshot hangs on stalled apps
* Benchmarks rely on proprietary frontier models

**Safety.** Apache-2.0 licence, last commit 23 December 2026, 6 contributors. It can read and change every file on the target machine, control the screen, browser and terminal, and access any network the target machine can reach. The CLI keeps model provider credentials out of the sandbox, but the agent still acts through the target user's session.

**My take.** Worth trying for researchers or engineers who need to benchmark or study computer-use agents under controlled, isolated conditions. Watch the Windows and macOS target-machine stability before relying on it for cross-platform experiments.

**What was checked**

* ✅ confirmed: NOCA is an open-source research toolkit for secure computer-use agents. ([source](https://github.com/NVIDIA/NOCA))
* ✅ confirmed: It runs the agent in an OpenShell sandbox with credentials kept on the host. ([source](https://github.com/NVIDIA/NOCA))
* 🔸 stated by the tool only: NOCA reaches 90.8% mean partial credit on OSWorld 1.0\. ([source](https://github.com/NVIDIA/NOCA))
* 🔸 stated by the tool only: It ranks first by mean partial score on OSWorld 2.1 among leaderboard entries reviewed. ([source](https://github.com/NVIDIA/NOCA))
* 👥 reported by users: Users report it is a traditional screenshot-based agent, not continuous live-video. ([source](https://www.reddit.com/r/accelerate/comments/1yqr96c/))
* 👥 reported by users: Windows BYOVM interactive launcher fails after SSH deployment. ([source](https://github.com/NVIDIA/NOCA/issues/86))
* 👥 reported by users: macOS screenshot fails when an app stalls AX root enumeration. ([source](https://github.com/NVIDIA/NOCA/issues/71))

**📰 Covered by**

* [arxiv.org](https://arxiv.org/abs/2612.29645) · 2026-12-17
* [noca.ai](https://noca.ai/nvidia-noca-not-what-you-thought/) · 2026-12-24

**Threads**

* <https://www.reddit.com/r/accelerate/comments/1yqr96c/>
* <https://www.reddit.com/r/NvidiaStock/comments/1ypg9e0/>
* <https://news.ycombinator.com/item?id=50986171>

Label: Official. Published by NVIDIA Corporation (docs.nvidia.com), domain verified on GitHub; covered by arxiv.org, noca.ai. Score 23.14.

---

### 7\. #479 ARTEX 👥 _Community_

[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) · 🗓 Created 80 days ago

_Self-hosted AI agents that autonomously run real penetration-testing tools._

![ARTEX](images/07.png)

**55k stars (+14k in 14 days, +6.4k last 7) · 20k forks (+100+) · 1.1k upvotes · 186 comments · 3 X posts** · in the last 14 days

**What it is.** ARTEX is a self-hosted, LLM-driven penetration testing platform written in Go with a Next.js UI. Made by BaaRai, an individual user on GitHub. It needs Docker, PostgreSQL, and an API key for an Anthropic/OpenAI-compatible endpoint or a local Ollama instance.

**How it works.** A planner agent decomposes a goal into intents, worker agents claim intents and execute them with real tools such as nmap and curl, and results are written back into two linked graphs: a shared asset graph for what exists on the target and a per-task exploration graph for what was tried and found. A recording MITM proxy and browser extension capture request/response traffic as evidence for every finding.

**Why use it.** It replaces manual pen-test scripting and branch-switching when several tasks run at once. Example: one command starts a bug fix and a test update side by side.

**What people said.** Users on Reddit and Hacker News note that ARTEX is noisy and fast rather than introducing new exploits, with one Microsoft threat-intelligence commenter confirming speed and scale are the main impacts. Several defenders say it helps them find and fix vulnerabilities before attackers do. Complaints include that it is loud and easy to detect, and that its speed can overwhelm sparse security teams. One Hacker News thread links it to the Railway breach postmortem.

**Likes**

* Findings carry captured request/response evidence
* Human-in-the-loop approvals and scope gates
* Multi-provider worker rotation

**Pause**

* Noisy and detectable execution
* Docker Desktop on Windows/macOS needs extra overlay
* High model costs when many agents run together

**Safety.** AGPL-3.0 licence, last commit today (2026-12-28), 239 contributors. It can read and change every file in the repository and runs real offensive tools against targets; it requires Docker socket access to spawn worker containers and can capture all HTTP traffic through its MITM proxy.

**My take.** Useful for red teams and security teams who already run continuous offensive testing. Set a spending limit before starting many tasks, and run it only against infrastructure you own or have explicit permission to test.

**What was checked**

* ✅ confirmed: ARTEX is a self-hosted, LLM-driven penetration testing platform. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: A planner splits goals into intents and workers execute them with real tools. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: Every finding can carry captured request and response traffic as evidence. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: It supports multi-provider worker rotation across LLM profiles. ([source](https://github.com/BaaRai/ARTEX))
* 👥 reported by users: ARTEX does not introduce new techniques, only speed and scale. ([source](https://www.reddit.com/r/cybersecurity/comments/1ys0b6i/))
* 👥 reported by users: It was mentioned in the Railway breach postmortem. ([source](https://news.ycombinator.com/item?id=51064137))
* 🔸 stated by the tool only: Even a grandmother can use it. ([source](https://abcnews.com/US/artex-ai-powered-hacking-tool-threat/story?id=138653403))

**📰 Covered by**

* [sophos.com](https://www.sophos.com/en-us/cybersecurity-explained/what-is-artex) · 2026-12-17

**Threads**

* <https://www.reddit.com/r/cybersecurity/comments/1ytbbgl/>
* <https://www.reddit.com/r/cybersecurity/comments/1ys0b6i/>
* <https://news.ycombinator.com/item?id=50846892>
* <https://news.ycombinator.com/item?id=51064137>

Label: Community. A personal repository; covered by sophos.com. Score 21.13.

---

### 8\. #545 cinetic 👥 _Community_

[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · 🗓 Created 90 days ago

_Motion design skill that lets coding agents write, animate and cut launch films from a brief._

![cinetic](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3.1-launch.gif)

**15k stars (+13k in 14 days, +5.2k last 7) · 927 forks (+100+) · 5 X posts** · in the last 14 days

⚠️ Stars far ahead of use: +12,789 stars in 14 days, but only 5 comments found.

**What it is.** Cinetic Studio is a motion design skill for coding agents such as Claude Code and Codex. Made by Leon Lin, an individual developer. It needs Python 3.10+, FFmpeg with libx264 and ffprobe, and optionally Python packages like numpy, scipy, skia-python, uharfbuzz and opencv-python-headless for local rendering.

**How it works.** The user copies the skill into the agent’s skills directory or installs it via npx. The agent receives a brief, then writes a script, animates artwork, cuts to music and checks the export using bundled local Python tools. Output is a rendered film plus editable source code.

**Why use it.** It replaces manual motion-design workflows by letting an agent generate the film and the code to change it. Example: one command briefs the agent to make a 20-second feature film, and the agent delivers the movie with music, sound effects, credits and editable source.

**What people said.** There was little discussion in threads. The top open issues show two concrete problems: grouping fails for Chinese, Japanese and Thai text because the code assumes whitespace-delimited words, and CFF (.otf) fonts cause overlapping text after spaces because outline-less glyphs are dropped. Both issues have comments but no resolution yet.

**Likes**

* Editable source code for every film
* Built-in timing editor for voiceover sync
* Local rendering with open tools

**Pause**

* CJK/Thai text grouping broken
* CFF font overlap bug open
* Requires Python and FFmpeg setup

**Safety.** MIT licence, last commit 26 December 2026, 3 contributors. It can read local font files, run Python scripts, execute FFmpeg and write files to the project directory. No open security issues reported.

**My take.** Worth trying for developers who already use Claude Code or Codex and want reusable launch videos. Watch whether the CJK and font issues affect your project before relying on it for production type.

**What was checked**

* ✅ confirmed: Cinetic Studio is a motion design skill for coding agents. ([source](https://github.com/Leonxlnx/cinetic))
* ✅ confirmed: It supports Claude Code and Codex plugins. ([source](https://github.com/Leonxlnx/cinetic))
* ✅ confirmed: Local rendering requires Python 3.10+, FFmpeg with libx264 and ffprobe. ([source](https://github.com/Leonxlnx/cinetic))
* ✅ confirmed: It reached #1 on GitHub Trending on 19 December 2026\. ([source](https://www.star-history.com/leonxlnx/cinetic))
* ✅ confirmed: Chinese, Japanese and Thai text cannot be grouped because the code assumes whitespace-delimited words. ([source](https://github.com/Leonxlnx/cinetic/issues/25))
* ✅ confirmed: CFF (.otf) fonts cause overlapping text after spaces. ([source](https://github.com/Leonxlnx/cinetic/issues/40))

**📰 Covered by**

* [star-history.com](https://www.star-history.com/leonxlnx/cinetic) · 2026-12-19

Label: Community. A personal repository; covered by star-history.com. Score 18.83.

---

### 9\. #546 ui-ux-pro-max-skill 👥 _Community_

[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · 🗓 Created 392 days ago · <https://www.uupm.cc/>

_Gives AI coding agents a searchable design library to generate design systems._

![ui-ux-pro-max-skill](images/09.png)

**174k stars (+10k in 14 days, +7.6k last 7) · 18k forks (+100+) · 794 upvotes · 33 comments · 2 X posts** · in the last 14 days

**What it is.** An open-source AI skill by Next Level Builder, an organization. It provides a searchable library of design reference data (styles, palettes, fonts, UX guidelines) that AI coding agents use to generate design systems. It needs Python 3.x installed on the user's machine.

**How it works.** The skill contains CSV files with design data and Python scripts that search across domains like product type, style, color, landing patterns, and typography. The agent runs a search command with a product description, and the tool returns a complete design system recommendation including pattern, style, colors, typography, effects, and anti-patterns to avoid.

**Why use it.** It replaces manually specifying design systems or relying on generic AI-generated UIs. Example: running \`python3 skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service" --design-system\` returns a tailored design system with recommended colors, fonts, and patterns for that specific product type.

**What people said.** Reddit users heavily criticized the project's own landing page and demo screenshots, calling them "AI slop" and "generic." Multiple comments said the UI shown looks bad and that the skill produces results as generic as no skill would. One top comment noted they should have used the skill on their own landing page. On GitHub, the top issue with 21 comments reports an install bug with \`--global\` flag. Users also report dead documentation links and ask about WordPress support without clear answers.

**Likes**

* 194 reasoning rules for design decisions
* 80 searchable UI styles
* Generates complete design systems with anti-patterns

**Pause**

* Landing page criticized as generic AI slop
* Install bug with --global flag unresolved
* Dead documentation links in stack CSVs

**Safety.** MIT licence, last commit 2026-12-27, 161 contributors. It runs Python scripts on the user's local machine and can read/write files in the project directory where it is installed.

**My take.** Worth trying for developers who want AI agents to produce less generic UIs, but verify the output yourself since users report the results can still look like standard AI-generated designs. Watch whether the install issues get fixed.

**What was checked**

* ✅ confirmed: Provides 194 reasoning rules for design decisions. ([source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill))
* ✅ confirmed: Contains 80 searchable UI styles. ([source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill))
* ✅ confirmed: Generates complete design systems with pattern, style, colors, typography, and anti-patterns ([source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill))
* 👥 reported by users: Users report the skill produces generic AI slop results ([source](https://www.reddit.com/r/BestGitHubRepos/comments/1yddhnl/))
* 👥 reported by users: Install fails with unknown option --global ([source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/215))
* 👥 reported by users: Dead documentation links in stack CSVs ([source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/660))

**📰 Covered by**

* [skillsdirectory.com](https://www.skillsdirectory.com/skills/ivanli-cn-ui-ux-pro-max) · 2026-12-19
* [inspireca.design](https://inspireca.design/skills/nextlevelbuilder/ui-ux-pro-max) · 2026-12-23

**Threads**

* <https://www.reddit.com/r/BestGitHubRepos/comments/1yddhnl/>

Label: Community. An organisation without a verified domain or a homepage on its own site; covered by skillsdirectory.com, inspireca.design. Score 21.94.

---

### 10\. #547 GNM ✅ _Official_

[google/GNM](https://github.com/google/GNM) · 🗓 Created 279 days ago · <https://google.github.io/GNM/>

_Parametric 3D human head and body models with monocular video-to-mesh prediction._

![GNM](images/10.png)

**11k stars (+9.1k in 14 days, +3.4k last 7) · 990 forks (+100+) · 2k upvotes · 232 comments · 1 X post** · in the last 14 days

**What it is.** GNM is an open ecosystem of parametric statistical human models and perception tools from Google. It currently includes GNM Head (a high-fidelity 3D head model), a preview of GNM Body (a unified full-body model), and GNM Head Prediction (a monocular inference suite). It needs Python 3.12+, LLVM for CPU rendering, and optional CUDA for GPU rendering.

**How it works.** The shape library provides controllable 3D human geometry with semantic parameter sampling across NumPy, JAX, PyTorch, and TensorFlow backends. GNM Prediction takes RGB images or monocular video and reconstructs expressive 3D GNM Head.

**Why use it.** It replaces building or licensing proprietary 3D human models and face-tracking pipelines. A single photo or video yields a controllable 3D head mesh with separately drivable skin, eyeballs, teeth, and tongue, and the body preview adds skeletal identity and soft-tissue parameters.

**What people said.** Users on Reddit and Hacker News praise the quality of face mocap and the Apache 2.0 license, with some calling it next-level compared to MetaHuman Animator. Several threads note it is a practical tool rather than a full replacement for artists. Issues show active interest in a MediaPipe landmark correspondence file, a 620-point face landmark detector, and web delivery via glTF morph targets. A recent issue reports unimplemented PTX intrinsics errors, and another notes visual artifacts in the Expression Sampling example.

**Likes**

* Apache 2.0 license
* Quality of face mocap is pretty insane
* Practical tool for VFX

**Pause**

* Unimplemented PTX intrinsics error
* Visual artifacts in Expression Sampling
* No shipped MediaPipe landmark correspondence yet

**Safety.** Apache-2.0 license, last commit 2026-12-21, 18 contributors, 79 open issues. It can reconstruct 3D head geometry from user photos and video, and the rendering stack can read and write mesh files and access the camera/ video input.

**My take.** Worth trying for VFX artists, game developers, and researchers who need a commercially usable, controllable 3D human model. Watch for the PTX/CUDA compatibility issues on newer GPUs and the body model remaining in preview.

**What was checked**

* ✅ confirmed: GNM is an open ecosystem of parametric human models and perception stacks. ([source](https://github.com/google/GNM))
* ✅ confirmed: GNM Head Prediction reconstructs 3D head meshes from monocular RGB images and video. ([source](https://github.com/google/GNM))
* ✅ confirmed: GNM Body is currently a preview release. ([source](https://github.com/google/GNM))
* ✅ confirmed: Supports NumPy, JAX, PyTorch, and TensorFlow backends. ([source](https://github.com/google/GNM))
* 👥 reported by users: Users report face mocap quality exceeds MetaHuman Animator. ([source](https://www.reddit.com/r/TopologyAI/comments/1ynmq7r/))
* 👥 reported by users: Unimplemented PTX intrinsics error on some GPUs. ([source](https://github.com/google/GNM/issues/393))
* 👥 reported by users: Visual artifacts in the Expression Sampling example. ([source](https://github.com/google/GNM/issues/103))

**📰 Covered by**

* [80.lv](https://80.lv/articles/google-has-released-a-preview-of-its-3d-parametric-model-gnm-body) · 2026-12-24

**Threads**

* <https://www.reddit.com/r/TopologyAI/comments/1ynmq7r/>
* <https://www.reddit.com/r/vfx/comments/1ynx8bn/>
* <https://news.ycombinator.com/item?id=50997015>
* <https://news.ycombinator.com/item?id=50963174>

Label: Official. Published by Google (opensource.google), domain verified on GitHub; covered by 80.lv. Score 21.08.

## 🚀 Top 5 born this week: created and taking off in the last 7 days

### 1\. #548 alma 👥 _Community_

[yetone/alma](https://github.com/yetone/alma) · 🗓 Created 3 days ago · <https://alma.now>

_GUI client and harness for Claude Code, Codex and pi agents across desktop and phone._

![alma](images/11.png)

**7.2k stars (+7.2k in 14 days, +7.2k last 7) · 1.1k forks (+100+) · 3 X posts** · in the last 14 days

⚠️ Stars far ahead of use: +7,219 stars in 14 days, but only 3 comments found.

**What it is.** Alma is an AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android. Made by yetone, an individual developer. It needs an installer download from alma.now; no build is required for end users.

**How it works.** The desktop app is built in Go with Mygo for native windows, while a headless Node.js backend (alma-server) provides REST and WebSocket APIs, SQLite storage, AI SDK providers, channels, relay and push. A Go port of the server is in progress. Mobile apps are native Swift and Kotlin. An end-to-end encrypted relay connects phones to the desktop.

**Why use it.** It replaces checking multiple agent sessions separately by showing every Claude Code, Codex and pi agent as a single chat view and flagging which one needs you, so you can answer from your desk or phone. It also has its own agent with every major model provider, skills, MCP, a built-in browser and local memory.

**What people said.** There was little discussion in threads. Top issues show users reporting that per-turn system/tools changes force full re-prefill on long threads, a settings.Put loop pegging CPU at 130–173%, and large tool schemas sent every turn. Windows users report NVIDIA Overlay triggering on first settings open and the main window turning blue after closing settings. Users also ask for multi-account Claude Code isolation and real bot status transitions in the message stream.

**Likes**

* Shows every agent as a chat and flags which needs you
* Cross-platform: desktop and phone
* MIT licence, fully open source

**Pause**

* High CPU loop in settings on Web UI
* Windows rendering bugs with NVIDIA Overlay
* Large tool schemas sent every turn inflate context

**Safety.** MIT licence, last commit 2026-12-28, 71 contributors. It can read and change files in the repository and connect to AI model providers via API keys. No open security issues are mentioned in the provided inputs.

**My take.** Worth trying for developers already using Claude Code or Codex who want to supervise agents from mobile. Watch the CPU usage of the local server and the tool context size on long threads.

**What was checked**

* ✅ confirmed: Alma is an AI agent harness and GUI client for herdr. ([source](https://github.com/yetone/alma))
* ✅ confirmed: Supports macOS, Windows, Linux, iPhone and Android. ([source](https://github.com/yetone/alma))
* ✅ confirmed: Shows every Claude Code, Codex and pi agent as a chat. ([source](https://github.com/yetone/alma))
* ✅ confirmed: MIT licence. ([source](https://github.com/yetone/alma))
* ✅ confirmed: 71 contributors. ([source](https://github.com/yetone/alma))
* 👥 reported by users: Opening localhost:23001 triggers \~200/s settings.Put loop, pegging alma-server CPU. ([source](https://github.com/yetone/alma/issues/680))
* 👥 reported by users: Windows NVIDIA Overlay triggers on first settings open. ([source](https://github.com/yetone/alma/issues/582))

Label: Community. A personal repository; no independent article yet. Score 16.15.

---

### 2\. #549 LiteloaderCC 👥 _Community_

[LiteLoaderCC/LiteloaderCC](https://github.com/LiteLoaderCC/LiteloaderCC) · 🗓 Created 5 days ago · <https://liteloadercc.github.io/LiteloaderCC/>

_Plugin framework for Claude Desktop that blocks telemetry and device checks._

![LiteloaderCC](images/12.png)

**1.4k stars (+1.4k in 14 days, +1.4k last 7) · 180 forks (+100+) · 34 upvotes · 8 comments** · in the last 14 days

**What it is.** LiteLoaderCC is an open-source plugin framework for the Claude Desktop app. Made by the LiteLoaderCC organization. It needs Claude Desktop installed on Windows or macOS (Apple silicon); the installer modifies local application files.

**How it works.** The installer injects into Claude Desktop and adds a plugin panel inside the app. A built-in plugin called Anti Check exposes the device-check items Claude collects and lets users see raw local values. Another built-in plugin adds a settings page for privacy toggles and update checks.

**Why use it.** It replaces the stock Claude Desktop experience for users who want to see and limit what the app reports. On first launch it disables usage statistics, error reports, satisfaction surveys, /feedback, auto-updates and remote control by writing to \~/.claude/settings.json. Example: open the Anti Check panel to view the 26 server-side checks and 153 local queries Claude runs.

**What people said.** Users on GitHub say they have had multiple Claude accounts banned and hope the tool helps avoid bans. One issue asks about Windows Desktop SSH to Linux servers and a Linux version of Claude Code, with no answer yet. Another issue invites users to a WeChat group. On Hacker News, commenters ask whether it makes more sense to use the web or API instead, and one notes that new or throwaway accounts are posting about the topic.

**Likes**

* Disables telemetry automatically on first run
* Exposes Claude's device checks and raw values
* Open-source plugin system for custom panels

**Pause**

* Modifies local app files; unsigned on Windows, ad-hoc signed on macOS
* No Linux version of Claude Code supported yet
* May violate Anthropic's terms of service; no guarantee against bans

**Safety.** AGPL-3.0 + No-Claude Addendum licence, last commit today (2026-12-28), 1 contributor. It can read and modify Claude Desktop's local files and intercept its network requests. The installer changes application files on disk.

**My take.** Worth a look for Claude Desktop users who want transparency into device fingerprinting, but be aware it actively modifies a closed-source app and the anti-ban claim is not guaranteed.

**What was checked**

* ✅ confirmed: LiteLoaderCC is a plugin framework for Claude Desktop. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* ✅ confirmed: It disables usage statistics, error reports, satisfaction surveys, /feedback, auto-updates and remote control on first launch. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* ✅ confirmed: Anti Check exposes 26 server-side checks and 153 local queries. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* ✅ confirmed: The installer is unsigned on Windows and uses ad-hoc signing on macOS. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* 🔸 stated by the tool only: It can prevent Claude account bans. ([source](https://github.com/LiteLoaderCC/LiteloaderCC))
* 👥 reported by users: Users report having had three accounts banned before using it. ([source](https://github.com/LiteLoaderCC/LiteloaderCC/issues/8))

**Threads**

* <https://news.ycombinator.com/item?id=51081082>

Label: Community. An organisation without a verified domain or a homepage on its own site; no independent article yet. Score 13.72.

6 more checked tools were left out (fewer stars gained, unverified, disputed or not AI).

## 🧪 What's worth testing

**What's new:** The clever part is isolation and specialization: NOCA runs agents inside a sandbox so credentials stay outside, and sculta uses a declarative pipe language so agents can model 3D objects without touching Blender. REA lets agents reverse-engineer binaries by translating questions into engine operations.

**If you are…**

* 🧑‍💻 **a developer using coding agents daily** → **t3code** ✅ ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)): Start a thread at your desk and approve the next step from your phone.
* 📱 **managing agents from a phone or tablet** → **dsh-Go** 👥 ([ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)): A mobile and desktop client for DeepSeek Harness and other coding agents.
* 🎬 **building launch videos with coding agents** → **cinetic** 👥 ([Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)): Your agent writes, animates and cuts launch films from a brief.
* 🔒 **running red-team or security testing** → **ARTEX** 👥 ([BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)): Self-hosted agents autonomously run real penetration-testing tools.
* 🎨 **building AI agents that need 3D modeling** → **sculta** 👥 ([wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)): A pure-Rust headless 3D modeling engine with MCP server.

**Start here:** **t3code** ✅ ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)): It installs as a local server and works with Claude Code or Codex you already have signed in.
