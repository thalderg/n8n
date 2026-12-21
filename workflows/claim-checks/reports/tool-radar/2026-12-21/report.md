![Tool Radar  |  7 Dec – 21 Dec 2026](thumbnail.png)

# Tool Radar · 21 Dec 2026

7 Dec – 21 Dec 2026 · 17 tools checked

Desktop agents and coding-agent control planes are the main thread this week: tools that let AI see your screen, move the mouse, and run across devices. Freefall and DeskDive handle local desktop control, while Orca and T3 Code unify coding agents behind one interface.

🔥 Top 10 growing: most stars gained in the last 14 days on all of GitHub (found in GitHub’s public star feed, counted up to 2026-12-20; the numbers come from each repository’s own star history). ✅ Official: an organisation whose domain GitHub shows as verified, or whose repository homepage is on its own site. 👥 Community: every other author. 📰 Covered by: independent articles about the tool inside the window. 🚀 Born this week: created in the last 7 days with at least 200 stars, most stars gained first; it can also sit in the top list. 🗓 Created: the age of the repository. Unverified, disputed and non-AI tools are left out. ⚠️ A warning on a card (no discussion found, or stars far ahead of use: no code change for 3+ weeks, or very few comments) never removes a tool. Marks inside a card: ✅ confirmed, 🔸 stated by the tool only, 👥 reported by users, ❔ not confirmed, ❌ contradicted.

## 🔥 Top 10 growing: Official and Community, any age, most stars gained in the last 14 days

### 1\. #476 freefall 👥 _Community_

[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · 🗓 Created 6 days ago · <freefall.run>

_Voice and screen agent for macOS that controls apps via any LLM._

![freefall](images/01.png)

**37k stars (+37k in 14 days, +36k last 7) · 6.2k forks (+100+) · 35 upvotes · 8 comments** · in the last 14 days

**What it is.** Freefall is an open-source voice and screen agent created by Boulanouar Walid, a France-based engineer. It runs on macOS 14+ (Apple silicon) with Windows and Linux in preview, and requires an API key for cloud models or a local model such as Ollama.

**How it works.** It streams the screen and voice and voice to a planner model that outputs one command per line, while a fast decision model handles quick judgments so the large model only plans. Each line passes a safety gate before the executor controls the mouse and keyboard. Esc twice stops everything, and touching the mouse or keyboard pauses it.

**Why use it.** It replaces OpenAI Skydive with a free, open-source option that works with any model provider. Users can run a dry run without any key to see where it would click, or use the scripted Demo mode when no network or key is available. The README also notes it can help users who cannot use a mouse and keyboard, such as someone with a wrist injury.

**What people said.** Users on Reddit report that it can be slow, fail to open Safari or Chrome, duplicate URLs in the address bar, and that background typing sometimes targets the wrong app. A blind musician praised its promise for accessibility but asked for VoiceOver and accessibility-tree support. The top GitHub issue with 115 comments is a call for Windows and Linux help, and another top issue notes that Intel Macs are unsupported. There is also an open issue about the MCP observe tool lacking an element table and Linux/Windows clients dropping MCP connections.

**Likes**

* Works with any model (OpenAI, Anthropic, Gemini, local)
* Open-source and free under MIT
* Dry-run and Demo modes need no key or network

**Pause**

* Windows and Linux are preview only and need community help
* Intel Macs not supported
* Background type can report success while typing nothing

**Safety.** MIT licence. Last commit 2026-12-21\. 12 contributors. No open security issues reported in the provided inputs. The app requires macOS Screen Recording, Accessibility and Microphone permissions, and streams screen and audio to the chosen model provider; the README warns users to read what leaves the computer during onboarding.

**My take.** Mac users with Apple silicon who want a free Skydive alternative should try the dry run first. The main thing to watch is whether the preview Windows and Linux builds mature or remain stuck on community help.

**What was checked**

* 🔸 stated by the tool only: Freefall is the #1 open-source alternative to OpenAI Skydive. ([source](https://github.com/walidboulanouar/freefall))
* ✅ confirmed: Works with any model, including OpenAI, Anthropic, Google Gemini, OpenRouter or local models. ([source](https://github.com/walidboumac/freefall))
* ✅ confirmed: Windows and Linux are in preview. ([source](https://github.com/walidboulanouar/freefall))
* ✅ confirmed: Intel Macs are not supported. ([source](https://github.com/walidboulanouar/freefall/issues/1238))
* ✅ confirmed: Background type can report ok while nothing was typed. ([source](https://github.com/walidboulanouar/freefall/issues/214))
* 🔸 stated by the tool only: Developer claims he built it in less than 24 hours after Skydive launch. ([source](https://cybernews.com/ai-news/skydive-alternative-freefall/))
* ✅ confirmed: Cybernews researchers warn screen-watching AI agents can expose credentials and confidential data. ([source](https://cybernews.com/ai-news/skydive-alternative-freefall))
* 👥 reported by users: A blind musician asked for VoiceOver and accessibility-tree support. ([source](https://www.reddit.com/r/opensourcealternative/comments/1ym9g4i/))

**📰 Covered by**

* [lucijatomsic.substack.com](https://lucijatomsic.substack.com/p/freefall-openai-skydive-alternative) · 2026-12-20
* [cybernews.com](https://cybernews.com/ai-news/skydive-alternative-freefall/) · 2026-12-15

**Threads**

* <https://www.reddit.com/r/accelerate/comments/1ylk5bh/>
* <https://www.reddit.com/r/opensourcealternative/comments/1ym9g4i/>
* <https://news.ycombinator.com/item?id=50928492>

Label: Community. A personal repository; covered by lucijatomsic.substack.com, cybernews.com. Score 20.98.

---

### 2\. #378 orca ✅ _Official_

[stablyai/orca](https://github.com/stablyai/orca) · 🗓 Created 279 days ago · <https://orca.dev>

_Coordinates coding agents across workspaces, chat, terminal, and remote machines._

![orca](images/02.jpg)

**200k stars (+36k in 14 days, +16k last 7) · 13k forks (+100+) · 121 upvotes · 87 comments** · in the last 14 days

**What it is.** Orca is an open-source agent development environment for running coding agents and bots. It is made by Stably and uses agents such as Claude Code or Codex; it can run on macOS, Windows, and Linux, with mobile and remote-machine options described in the README.

**How it works.** Use agents in Orca’s chat interface or their CLI, and move conversations between the two. Orca can split tasks among worker agents in separate workspaces, while its desktop, mobile, and remote options let you review work and respond when an agent needs input.

**Why use it.** It brings parallel agent work, code review, GitHub and Linear tasks, and agent follow-up into one environment. For example, a bot can take a bug request from Slack, Linear, or GitHub and work toward a tested pull request.

**What people said.** Some Reddit commenters praised Orca’s visibility, setup, and worktree and pull-request features. Others said the bots added little value for their own setup, and one switched back to Herdr. People asked how bots fit into day-to-day work and how Orca compares with alternatives; the supplied comments do not show clear answers to those questions.

**Likes**

* Users praised the worktree and PR workflow.
* Some commenters called the setup smooth.
* Users said Orca is a proper agent development environment.

**Pause**

* One user found no benefit for their setup.
* Bot value was described as uneven.
* Questions about day-to-day bot use remain open.

**Safety.** The repository uses the MIT license, was last pushed on 2026-12-21, and lists 1,228 contributors. No open security issues were supplied; the README says agents can work in local or remote workspaces and connect with services such as Slack, Linear, and GitHub, but does not specify the full scope of access.

**My take.** Worth a look for developers managing several coding agents and worktrees, especially if they want a mobile or remote workflow. Check whether its bots fit your workflow: one commenter found them unhelpful for their setup.

**What was checked**

* ✅ confirmed: Orca is an open-source agent development environment for coding agents. ([source](https://github.com/stablyai/orca))
* 🔸 stated by the tool only: The README lists macOS, Windows, and Linux support. ([source](https://github.com/stablyai/orca))
* 🔸 stated by the tool only: The README describes coordinating worker agents in separate workspaces. ([source](https://github.com/stablyai/orca))
* 👥 reported by users: A user said Orca’s bots offered no value for their setup. ([source](https://www.reddit.com/r/OrcaADE/comments/1youeba/))
* 👥 reported by users: A user said Orca’s worktree and PR features were what kept them using it. ([source](https://www.reddit.com/r/OrcaADE/comments/1youeba/))

**Threads**

* <https://www.reddit.com/r/OrcaADE/comments/1y3eaty/>
* <https://www.reddit.com/r/OrcaADE/comments/1youeba/>

Label: Official. Published by Stably (stably.ai), domain verified on GitHub. Score 19.3.

---

### 3\. #382 dsh-Go 👥 _Community_

[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) · 🗓 Created 56 days ago

_Use coding agents from a phone or desktop, locally or through a remote computer._

![dsh-Go](images/03.gif)

**68k stars (+28k in 14 days, +13k last 7) · 2.6k forks (+100+)** · in the last 14 days

⚠️ No discussion found on Reddit, Hacker News or X.

**What it is.** dsh-Go is a community app for DeepSeek Harness and other coding agents, created by Chimney. The README lists Android, iOS, HarmonyOS, Windows and Linux; it can run agents locally or connect over SSH, and supports API keys through Model Channels for compatible agents.

**How it works.** The app brings several agents into one interface, where you can chat, steer or queue messages during a run, and switch between its native interface and the agent’s web UI. It can also connect to agents on other computers and offers optional device automation, plugins and MCP server management.

**Why use it.** It lets you use coding agents from a phone and connect them to computers without switching between separate agent interfaces. For example, start a task on your phone and connect over SSH to a machine running an agent.

**What people said.** There were no user comments or X posts in the supplied material. The issue list shows questions about Android system control and reports of companion sessions being archived unexpectedly. Other reports describe failed local-engine startup on some HarmonyOS setups, a relay connection that does not recover automatically, and Windows SSH detection problems. Issues also raise concerns about installation checks and missing developer certificates; the supplied data does not show whether these were resolved.

**Likes**

* One interface supports several coding agents.
* Can connect to remote machines over SSH.
* Optional device automation; sensitive actions blocked by default.

**Pause**

* HarmonyOS local-engine startup failures reported.
* Windows SSH detection and relay recovery issues reported.
* Installer certificate and update concerns raised.

**Safety.** The repository is licensed AGPL-3.0; the latest push shown is 2026-12-21, and there are 4 contributors. The README describes optional device automation using Android Accessibility/Shizuku, iOS CoreDevice/XCTest and HarmonyOS system actions, with passwords and payments blocked by default; it also supports SSH connections and API keys. No open security issue is identified in the supplied issue list.

**My take.** Worth considering if you want to manage coding agents from a phone or work across devices. Check compatibility and installation guidance for your particular platform, especially on HarmonyOS or Windows.

**What was checked**

* ✅ confirmed: The app supports Android, iOS, HarmonyOS, Windows and Linux. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* 🔸 stated by the tool only: The README says the app supports DeepSeek Harness and other coding agents in one interface. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* 🔸 stated by the tool only: The README describes SSH connections to agents on remote machines. ([source](https://github.com/ccch1mneyyy/dsh-Go))
* 👥 reported by users: An issue reports local-engine startup failures on HarmonyOS 7 with 卓易通. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/24))
* 👥 reported by users: An issue reports that a failed direct connection can leave the app stuck on Relay. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/328))
* 👥 reported by users: An issue reports Windows SSH host detection and connection problems. ([source](https://github.com/ccch1mneyyy/dsh-Go/issues/326))
* 🔸 stated by the tool only: The README says sensitive actions such as passwords and payments are blocked by default. ([source](https://github.com/ccch1mneyyy/dsh-Go))

Label: Community. A personal repository; no independent article yet. Score 14.36.

---

### 4\. #477 t3code ✅ _Official_

[pingdotgg/t3code](https://github.com/pingdotgg/t3code) · 🗓 Created 315 days ago · <https://t3.codes>

_Open-source control plane that unifies coding agents behind one interface on desktop, web, and phone._

![t3code](images/04.png)

**107k stars (+14k in 14 days, +6k last 7) · 18k forks (+100+) · 414 upvotes · 98 comments** · in the last 14 days

**What it is.** T3 Code is an open-source control plane for coding agents, built by Ping.gg (Theo and team). It requires already-installed and signed-in agents such as Claude Code or Codex CLI, and runs a local server with clients for macOS, Windows, Linux, iOS, Android, and web.

**How it works.** A local server runs on your machine and drives the agents you are already signed in to. Desktop, web, and mobile clients connect to this server to show the same threads, with support for remote access over local network, Tailscale, or T3 Connect. Each thread can use its own Git worktree, and you can review diffs, commit, push, and open pull requests from the app.

**Why use it.** It solves the problem of juggling multiple coding agents and interfaces by putting Claude Code, Codex, OpenCode, Grok Build, and others behind one fast interface. You can start a thread at your desk and approve the next step from your phone. It also lets you change models mid-thread or hand a task from one agent to another.

**What people said.** A Reddit thread with 361 upvotes accused T3 Code of secretly collecting telemetry despite claims of privacy-friendliness, sparking debate about hypocrisy versus disclosed data collection. Users in another thread praised the ability to fork the project and customize workflows with Claude Mods, though some noted the project rarely accepts outside contributions. One user expressed concern about compatibility with lower-end subscriptions and cache miss protection, while another recommended alternatives like Coral Terminal for privacy. On Hacker News, a user said multi-repo support was the feature keeping people on legacy Cursor.

**Likes**

* Can fork and change to fit your workflow
* Multi-repo project support
* Helps manage hourly limits across providers

**Pause**

* Telemetry privacy concerns raised by users
* Rarely accepts contributions from non-team members
* Needs already-installed and signed-in agents

**Safety.** MIT licensed, last commit pushed on 2026-12-21, 1815 contributors. No open security issues mentioned in the inputs. The tool runs a local server and connects to your existing agent accounts (Claude, Codex, etc.), so it can reach your code, agent credentials, and Git repositories.

**My take.** Developers who already use multiple coding agents and want a unified, remote-capable interface should try it, but privacy-conscious users should audit the telemetry settings carefully.

**What was checked**

* ✅ confirmed: T3 Code is an open-source control plane for coding agents. ([source](https://github.com/pingdotgg/t3code))
* ✅ confirmed: Supports Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, and ACP agents. ([source](https://github.com/pingdotgg/t3code))
* ✅ confirmed: Has desktop apps for macOS, Windows, Linux and mobile apps for iOS and Android. ([source](https://github.com/pingdotgg/t3code))
* 🔸 stated by the tool only: Does not resell tokens; drives agents the user is already signed in to. ([source](https://github.com/pingdotgg/t3code))
* 👥 reported by users: Secretly collected telemetry despite claiming to be privacy-friendly. ([source](https://www.reddit.com/r/tech%5Fx/comments/1y4cyu5/))
* 👥 reported by users: Rarely accepts contributions from non-team members. ([source](https://www.reddit.com/r/t3code/comments/1y7lf8u/))
* 👥 reported by users: Multi-repo support was the feature keeping people on legacy Cursor. ([source](https://news.ycombinator.com/item?id=50588007))

**Threads**

* <https://www.reddit.com/r/tech%5Fx/comments/1y4cyu5/>
* <https://www.reddit.com/r/t3code/comments/1y7lf8u/>
* <https://news.ycombinator.com/item?id=50588007>

Label: Official. Published by Ping.gg (ping.gg), domain verified on GitHub. Score 18.9.

---

### 5\. #386 hyperframes ✅ _Official_

[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · 🗓 Created 286 days ago · <https://hyperframes.studio>

_Open-source AI video editor that turns HTML, CSS and JS into MP4 videos._

![hyperframes](images/05.png)

**111k stars (+14k in 14 days, +6.1k last 7) · 10k forks (+100+) · 2 upvotes · 7 comments** · in the last 14 days

**What it is.** HyperFrames is an open-source AI video editor from HeyGen (heygen-com). It lets users create, edit and remake videos by describing them in plain language, or by writing HTML, CSS and JavaScript. It runs locally via CLI, inside AI coding agents with skills, or through a hosted Studio app and browser interface. It requires Node.js >=22.19 and a free HeyGen account for the hosted Studio and agent features.

**How it works.** The framework renders HTML, CSS, JavaScript, media and seekable animations into deterministic MP4 videos using Puppeteer and FFmpeg. Users can describe a video in an AI assistant chat, use the visual Studio app, or run the \`hyperframes\` CLI directly. It also integrates as an MCP server with Claude, ChatGPT and Grok.

**Why use it.** It replaces manual timeline editing for designed, animated videos like product launches, explainers, social clips and motion graphics. A user can describe a video in plain language and get an editable project, then ask for changes such as a bigger title or faster cut. One example use case is script-based editing: edit the transcript text and the video updates automatically.

**What people said.** A Reddit user compared HyperFrames to Remotion on an 8-second video and found HyperFrames rendered in 4.8 seconds versus Remotion's 8.2 seconds, with no visible quality difference. Another user reported that Remotion renders of longer videos with background footage took 30-40 minutes on a MacBook and required re-encoding clips with keyframes. A different Reddit thread complained about the HyperFrames app interface feeling cluttered and experiencing speed issues and glitches, with a HeyGen team member responding to ask for more details. There was little other discussion; the top issues list was empty in the provided data.

**Likes**

* Fast render times compared to Remotion on short videos
* Script-based editing: change text to update the video
* Multiple interfaces: browser, desktop app, CLI, AI chat

**Pause**

* App interface described as cluttered by a user
* Speed glitches and freezes reported by a user
* Requires HeyGen account and credits for hosted features

**Safety.** Apache-2.0 licence. Last commit pushed on 2026-12-21\. 194 contributors. No open security issues were provided in the input. The tool can render local HTML/JS and access media files; the Studio app and MCP server connect to HeyGen's hosted services and require a HeyGen account.

**My take.** People who make designed, animated videos for social media or product launches should try it, especially if they already use Claude Code or Cursor. The one thing to watch is whether the free credit tier and Pro pricing fit your render volume before committing to the hosted Studio.

**What was checked**

* ✅ confirmed: HyperFrames is an open-source AI video editor from HeyGen. ([source](https://github.com/heygen-com/hyperframes))
* ✅ confirmed: It renders HTML, CSS, JavaScript and media into deterministic MP4 videos. ([source](https://github.com/heygen-com/hyperframes))
* ✅ confirmed: It can be used via CLI, AI coding agents, browser Studio, or as an MCP server in Claude, ChatGPT and Grok. ([source](https://github.com/heygen-com/hyperframes))
* 👥 reported by users: A user-reported render comparison showed HyperFrames at 4.8 s versus Remotion at 8.2 s for an 8-second video. ([source](https://www.reddit.com/r/ClaudeAI/comments/1yhkjj8/))
* 🔸 stated by the tool only: The Studio app has a free plan with up to 20,000 credits for new accounts and a Pro plan at $25/month. ([source](https://github.com/heygen-com/hyperframes))
* 👥 reported by users: Users have reported interface clutter and speed glitches in the app. ([source](https://www.reddit.com/r/heygen/comments/1ykc3pz/))

**Threads**

* <https://www.reddit.com/r/ClaudeAI/comments/1yhkjj8/>
* <https://www.reddit.com/r/heygen/comments/1ykc3pz/>

Label: Official. Published by HeyGen (heygen.com), domain verified on GitHub. Score 15.45.

---

### 6\. #478 rea 👥 _Community_

[morluto/rea](https://github.com/morluto/rea) · 🗓 Created 251 days ago · <https://rea.tools>

_Lets AI agents reverse-engineer apps, binaries, and websites locally._

![rea](images/06.png)

**506k stars (+14k in 14 days, +6.4k last 7) · 121k forks (+100+) · 15 upvotes · 9 comments** · in the last 14 days

**What it is.** REA is a local reverse-engineering toolkit by the user morluto, distributed as the npm package rea-agents. It connects to AI coding agents via MCP or a CLI, and requires Node.js. Optional native decompilation uses Hopper, Ghidra, IDA, or Kuna if installed.

**How it works.** The agent asks a specific question about a local target. REA translates the question into operations for the chosen analysis engine, inspects the artifact, and returns evidence such as decompiled pseudocode, module relationships, or network requests together with stated unknowns and limits. Each CLI invocation runs one command; evidence can be saved for later use.

**Why use it.** It answers "how does this app implement feature X?" without source code. For example, it can open a program in Hopper, find the entry point, show the instructions behind a behavior, and let the agent rebuild the feature with evidence-backed confidence. Everything runs locally; the target is never uploaded.

**What people said.** There was little direct discussion of REA in the provided threads. The Reddit threads found are unrelated to the tool (GTA 6 model extraction and general decompiling advice). The GitHub issues list is empty in the input, so no main questions, praise, or complaints are visible from users.

**Likes**

* Evidence-first results with stated unknowns
* Runs entirely locally without uploading targets
* Supports many targets: native, JS/Electron, .NET, Android, firmware

**Pause**

* Requires installing or owning a native decompiler for deep analysis
* Setup must be run from a trusted folder outside the target project
* Large surface area of supported targets may mean uneven maturity

**Safety.** MIT licence. Last commit pushed on 2026-12-21\. 573 contributors. No open security issues are listed in the input. The tool can read and analyze local binaries, app packages, and runtime memory via Frida, GDB, or Rizin, so it reaches files and processes the user explicitly points it at.

**My take.** Developers and security researchers who want to understand closed-source behavior through their AI agent should try it. The one thing to watch is whether the evidence quality stays high across all supported target types, since the breadth is very large.

**What was checked**

* ✅ confirmed: REA is a local reverse-engineering toolkit distributed as the npm package rea-agents. ([source](https://github.com/morluto/rea))
* ✅ confirmed: It supports analysis of native binaries, JavaScript/Electron apps, .NET assemblies, Android apps, websites, firmware, and recorded runtime/network activity. ([source](https://github.com/morluto/rea))
* 🔸 stated by the tool only: It uses an evidence-first contract that distinguishes observations from derivations and preserves limitations. ([source](https://github.com/morluto/rea))
* ✅ confirmed: It can install Hopper for you after asking during setup. ([source](https://github.com/morluto/rea))
* ✅ confirmed: The project has 505,901 stars and 120,828 forks on GitHub. ([source](https://github.com/morluto/rea))
* ✅ confirmed: It has 573 contributors. ([source](https://github.com/morluto/rea))
* ✅ confirmed: The last commit was pushed on 2026-12-21\. ([source](https://github.com/morluto/rea))

**Threads**

* <https://www.reddit.com/r/GTA6unmoderated/comments/1y18xab/>
* <https://www.reddit.com/r/codex/comments/1yco930/>

Label: Community. A personal repository; no independent article yet. Score 16.22.

---

### 7\. #479 ARTEX 👥 _Community_

[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) · 🗓 Created 73 days ago

_Self-hosted AI-driven penetration testing platform with evidence-backed findings._

![ARTEX](images/07.png)

**48k stars (+14k in 14 days, +6k last 7) · 17k forks (+100+) · 426 upvotes · 187 comments** · in the last 14 days

**What it is.** ARTEX is a self-hosted, LLM-driven penetration testing platform written in Go with a Next.js UI. It was created by BaaRai as a community continuation of Autumn-27/ARTEX and is licensed under AGPL-3.0\. It requires Docker, PostgreSQL, and an Anthropic/OpenAI-compatible LLM endpoint or local Ollama.

**How it works.** A planner decomposes goals into intents, workers execute them with real security tools, and results are written into two linked graphs: a shared asset graph for target knowledge and a per-task exploration graph for test progress. A recording MITM proxy and browser extension capture traffic to bind findings to evidence. Human-in-the-loop approvals, scope rules, and budgets act as brakes on autonomy.

**Why use it.** It replaces manual coordination of multiple pentest tools by automating goal decomposition and execution while keeping audit trails tied to captured traffic. Users can configure multi-provider LLM worker rotation in System settings to distribute intents across different models.

**What people said.** Users on Reddit praised its client-side vulnerability discovery but noted it misses server-side issues without added context. Several raised data privacy concerns about sending client data to third-party LLM providers, while others defended its open-source auditability. One user reported ARTEX missed about 30% of high-risk issues compared to a commercial platform. On Hacker News, commenters debated whether complex harnesses add instability through context pollution, with some recommending specific models like GLM-5.3 or DeepSeek V4.1 Flash. A Microsoft security blog confirmed threat actors including state-sponsored groups have actively abused ARTEX since its release.

**Likes**

* Findings backed by captured request/response evidence
* Self-hosted and model-agnostic
* Multi-provider LLM worker rotation

**Pause**

* Data privacy risks with third-party LLM providers
* Misses server-side issues without manual context
* Can lock out domain users during automated loops

**Safety.** Licensed under AGPL-3.0\. Last commit pushed on 2026-12-21\. 189 contributors. Microsoft Threat Intelligence has confirmed active abuse by threat actors including state-sponsored groups. The tool runs real offensive security tools against targets and can capture traffic via a MITM proxy; it requires careful scoping and approval gates to prevent unauthorized or destructive actions.

**My take.** Security teams with isolated lab environments should evaluate it for automated reconnaissance, but the confirmed threat-actor abuse means defenders should also study its indicators to detect malicious use.

**What was checked**

* ✅ confirmed: ARTEX is a self-hosted, LLM-driven penetration testing platform. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: A planner splits goals into intents and workers execute them with real tools. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: Every finding can carry captured request and response traffic as evidence. ([source](https://github.com/BaaRai/ARTEX))
* ✅ confirmed: Multi-provider LLM worker rotation is supported. ([source](https://github.com/BaaRai/ARTEX))
* 👥 reported by users: ARTEX missed about 30% of high-risk issues compared to a commercial AI testing platform. ([source](https://www.reddit.com/r/Pentesting/comments/1yncbed/))
* ✅ confirmed: Threat actors including state-sponsored groups have abused ARTEX since July 2026\. ([source](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/))
* 👥 reported by users: It can lock out all domain users during automated loops. ([source](https://www.reddit.com/r/Pentesting/comments/1yncbed/))

**Threads**

* <https://www.reddit.com/r/Pentesting/comments/1yncbed/>
* <https://www.reddit.com/r/StopBadBots/comments/1y8cdu1/>
* <https://news.ycombinator.com/item?id=50846892>

Label: Community. A personal repository; no independent article yet. Score 18.99.

---

### 8\. #480 Decepticon ✅ _Official_

[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · 🗓 Created 562 days ago · <https://decepticon.red>

_Autonomous red-team agent that runs penetration tests via terminal CLI._

![Decepticon](images/08.png)

**21k stars (+13k in 14 days, +6.9k last 7) · 3.6k forks (+100+) · 2 upvotes · 7 comments** · in the last 14 days

**What it is.** Decepticon is an open-source autonomous hacking agent for red-team operations, built by Bitter Security. It installs as a terminal CLI with a Docker Compose stack, and requires Docker, an API key for a chosen LLM provider, and a supported model profile.

**How it works.** The launcher starts local core services (LiteLLM, PostgreSQL, Neo4j, Skillogy, LangGraph, and sandbox) and drops the user into a terminal CLI. Specialist workloads such as BloodHound CE, Sliver C2, and REA/Ghidra start on demand. The default runtime uses Python LangGraph; a Rust runtime and Quantum Agent rewrite are in progress as source previews but are not in the current installer.

**Why use it.** It replaces manual reconnaissance and reporting pipelines for security testers who want an LLM-driven agent to plan and execute operations. After running \`decepticon onboard\` to set the provider, API key, and model profile, \`decepticon\` starts the stack and opens the CLI for interactive engagement.

**What people said.** Discussion was sparse. On Reddit, users raised liability concerns about sending customer IPs and hostnames into an AI tool, and one commenter argued that beginners relying on a fully automated tool will not learn pentesting fundamentals. Another Hacker News post only linked the repository with no further discussion. The top GitHub issues focus on porting components to the Rust/Quantum runtime, restoring CLI contracts, and making artifact storage thread-safe and atomic, suggesting the project is mid-rewrite with several subsystems not yet migrated.

**Likes**

* Active development with frequent releases
* Large star growth (21k stars, 12.5k in 14 days)
* Docker Compose stack simplifies local setup

**Pause**

* Rust/Quantum runtime is not yet in the installer
* Desktop and mobile apps are not released
* Open questions about data privacy with customer IPs

**Safety.** Licensed under Apache-2.0\. Last commit pushed on 2026-12-21\. 31 contributors. 82 open issues, none flagged as security vulnerabilities in the provided data. The tool starts local services and sandboxes, and can launch offensive workloads (BloodHound CE, Sliver C2) and interact with target networks, so it can reach user machines and any hosts the operator points it at.

**My take.** Experienced red-teamers who want an LLM-assisted CLI workflow should try the current Python release, but should treat the Rust/Quantum rewrite as experimental and expect breaking changes until v3.0.0 parity is reached.

**What was checked**

* ✅ confirmed: Decepticon is an autonomous red-team agent. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: The installable release is the Python CLI and Docker Compose stack. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: The Rust runtime is an opt-in source preview, not in the installer. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: The desktop app is not released and there is no mobile app. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: Default Compose still uses Python LangGraph. ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: The project has 21,250 GitHub stars. ([source](https://github.com/BitterSecurity/Decepticon))
* 👥 reported by users: Users are concerned about sending customer IPs and hostnames into the tool. ([source](https://www.reddit.com/r/Pentesting/comments/1ybo4d6/))
* 👥 reported by users: Beginners won't learn pentesting fundamentals from a fully automated tool. ([source](https://www.reddit.com/r/Pentesting/comments/1ybo4d6/))

**Threads**

* <https://www.reddit.com/r/Pentesting/comments/1ybo4d6/>
* <https://news.ycombinator.com/item?id=50883883>

Label: Official. Published by Bitter Security (decepticon.red), homepage on its own site. Score 15.3.

---

### 9\. #381 skills 👥 _Community_

[mattpocock/skills](https://github.com/mattpocock/skills) · 🗓 Created 320 days ago · <https://aihero.dev/skills>

_Prompt-based agent skills for structured AI-assisted engineering workflows._

![skills](images/09.png)

**354k stars (+12k in 14 days, +6.8k last 7) · 30k forks (+100+) · 773 upvotes · 239 comments** · in the last 14 days

**What it is.** A.

**How it works.** B.

**Why use it.** C.

**What people said.** D.

**Likes**

* E

**Pause**

* F

**Safety.** G.

**My take.** H.

**What was checked**

* ✅ confirmed: I ([source](J))

**Threads**

* <https://www.reddit.com/r/ClaudeCode/comments/1ydjaim/>
* <https://www.reddit.com/r/claudeskills/comments/1ym9jso/>
* <https://news.ycombinator.com/item?id=50669765>

Label: Community. A personal repository; no independent article yet. Score 19.27.

---

### 10\. #481 hindsight ✅ _Official_

[hindsightai/hindsight](https://github.com/hindsightai/hindsight) · 🗓 Created 416 days ago · <https://hindsight.ai/oss>

_Open-source agent memory system that learns across sessions._

![hindsight](images/10.png)

**75k stars (+10k in 14 days, +2.2k last 7) · 9.3k forks (+100+) · 34 upvotes · 44 comments** · in the last 14 days

**What it is.** Hindsight is an open-source agent memory system built by Hindsight AI (formerly Vectorize). It stores, retrieves and reasons over long-term memory for AI agents. It needs an LLM API key (OpenAI, Anthropic, Gemini, Groq, local models via Ollama, and many others) and runs as a Docker container, a pip-installed server, or a managed cloud service.

**How it works.** Agents send memories to a Hindsight server via retain/recall/reflect APIs. The server extracts typed facts, links entities and fuses semantic, keyword, graph and temporal search. Clients are available for Python, Node.js, Go and CLI.

**Why use it.** Most agent memory only recalls conversation history; Hindsight aims to make agents learn, not just remember. It replaces RAG and knowledge-graph approaches for long-term memory tasks. Users can store a fact with client.retain(bank\_id='my-bank', content='Alice works at Google') and later ask client.recall(bank\_id='my-bank', query='What does Alice do?') or client.reflect(bank\_id='my-bank', query='Tell me about Alice').

**What people said.** Users on Reddit discuss which local models work best as Hindsight backends, with some reporting good results from Gemma 4 and GPT-OSS 20B/120B, and noting that a small decision model can improve recall accuracy and efficiency. Several users run Hindsight on CPU with quantized models. The top GitHub issues show an active security-sweep backlog with 52 comments, temporal-provenance bugs in coding-agent integrations, and open requests for access control and document search. Two Hermes-plugin issues about preserving original event times and runtime-notification handling are marked waiting-for-external.

**Likes**

* Works with 25+ LLM providers and local models
* Small decision model runs on CPU
* MCP server and multi-language SDKs

**Pause**

* Security sweep backlog has 52 comments
* Intel Mac bare-metal install needs slim image
* Access control not yet implemented

**Safety.** MIT licence. Last commit 2026-12-19\. 291 contributors. No open security issues are flagged in the provided issues. The server stores memory data in a local PostgreSQL-compatible database (pg0) or external PostgreSQL/Oracle, and requires an LLM API key that it sends to the configured provider.

**My take.** Teams building long-lived agents that need memory across sessions should try it, especially if they want a self-hosted option. Watch the open security backlog and whether the temporal-provenance fixes land for coding-agent workflows.

**What was checked**

* 🔸 stated by the tool only: Hindsight is the most popular open-source agent memory by GitHub stars. ([source](https://github.com/hindsightai/hindsight))
* 🔸 stated by the tool only: Achieved state-of-the-art performance on the LongMemEval benchmark. ([source](https://github.com/hindsightai/hindsight))
* 🔸 stated by the tool only: Benchmark performance independently reproduced by Virginia Tech Sanghani Center and The Washington Post. ([source](https://github.com/hindsightai/hindsight))
* 🔸 stated by the tool only: Used in production at Fortune 500 enterprises and AI startups. ([source](https://github.com/hindsightai/hindsight))
* ✅ confirmed: Works with 25+ LLM providers including local models via Ollama. ([source](https://github.com/hindsightai/hindsight))
* ✅ confirmed: Has a security sweep backlog with 52 comments. ([source](https://github.com/hindsightai/hindsight/issues/4061))
* 👥 reported by users: Users report running Hindsight with Gemma 4 and GPT-OSS on CPU. ([source](https://www.reddit.com/r/LocalLLaMA/comments/1yjfjku/))
* ✅ confirmed: Delta-mode mental models can grow to 3-4x max\_tokens with no enforcement. ([source](https://github.com/hindsightai/hindsight/issues/5574))

**📰 Covered by**

* [docs.litellm.ai](https://docs.litellm.ai/docs/projects/hindsight) · 2026-12-18
* [devhints.io](https://devhints.io/hindsight) · 2026-12-11

**Threads**

* <https://www.reddit.com/r/LocalLLaMA/comments/1yjfjku/>
* <https://www.reddit.com/r/hermesagent/comments/1yb9lri/>

Label: Official. Published by Hindsight (hindsight.ai), domain verified on GitHub; covered by docs.litellm.ai, devhints.io. Score 19.85.

## 🚀 Top 5 born this week: created and taking off in the last 7 days

### 1\. #476 freefall 👥 _Community_

[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · 🗓 Created 6 days ago

**37k stars (+37k in 14 days, +36k last 7) · 6.2k forks (+100+) · 35 upvotes · 8 comments** · in the last 14 days

_Full card above: also in Top 10, #1._

---

### 2\. #482 opensky 👥 _Community_

[saadkamal/opensky](https://github.com/saadkamal/opensky) · 🗓 Created 6 days ago · <https://saadkamal.github.io/opensky/>

_Free AI desktop agent that controls your computer by voice or text._

![opensky](images/11.png)

**6.7k stars (+6.7k in 14 days, +6.5k last 7) · 972 forks (+100+) · 619 upvotes · 162 comments** · in the last 14 days

**What it is.** Opensky is a free, open-source AI desktop agent for macOS, Windows and Linux created by Saad Kamal. It lets users control their desktop by voice or text using ChatGPT, Gemini Live, or local models via Ollama and Whisper. It needs an AI connection (sign-in, API key or local server) and microphone access for voice.

**How it works.** Opensky runs as an Electron app with a floating bar. Press Ctrl+Space to open it, then speak or type commands. It can open apps, point to buttons, click, scroll and type across windows. Voice is included on Mac and Windows; Linux requires adding Whisper manually.

**Why use it.** It replaces OpenAI Skydive for users who want a free or local option. You can try it without any account by typing commands like \`label Hello\` or \`open downloads\` which run locally.

**What people said.** Hacker News discussion was large (613 upvotes, 157 comments) but skeptical. Some praised the speed of development (356 commits in two days, 35 contributors). Others called it slop code, noting an untyped JavaScript root folder with HTML files mixed in and most commits going to marketing. One user said there is no moat. On Reddit, low-end local AI users discussed which small models to run. Top issues show Linux Hyprland screen sharing and voice setup are broken, Windows Bitdefender quarantines files, and a Windows monitor capture bug after scrolling exists.

**Likes**

* Free and open-source alternative to Skydive
* Can run fully offline with Ollama
* Fast development with many contributors

**Pause**

* Linux Hyprland screen sharing broken
* Windows antivirus false positives
* Code quality concerns from reviewers

**Safety.** MIT licence. Last commit 2026-12-21\. 35 contributors. One open issue reports Bitdefender quarantining files as Atc4.Detection. The app requires screen recording and microphone access, and sends voice/screenshots to the chosen AI provider unless running fully local.

**My take.** Worth trying for macOS and Windows users who want a free Skydive-like experience, but Linux users should expect rough edges. Watch whether the rapid commit pace translates to stable releases.

**What was checked**

* ✅ confirmed: Opensky is an open-source alternative to OpenAI Skydive ([source](https://github.com/saadkamal/opensky))
* ✅ confirmed: Supports macOS, Windows and Linux ([source](https://github.com/saadkamal/opensky))
* 🔸 stated by the tool only: Can run fully offline with Ollama and the app ([source](https://github.com/saadkamal/opensky))
* 👥 reported by users: 356 commits in two days from multiple contributors ([source](https://news.ycombinator.com/item?id=50920909))
* 👥 reported by users: Folder hierarchy is poor, untyped JavaScript with HTML files in root ([source](https://news.ycombinator.com/item?id=50920909))
* 👥 reported by users: Bitdefender quarantines files as Atc4.Det the app only ([source](https://github.com/saadkamal/opensky/issues/575))
* 👥 reported by users: Hyprland screen sharing never turns on ([source](https://github.com/saadkamal/opensky/issues/587))
* 👥 reported by users: Most commits went to marketing part of repo ([source](https://news.ycombinator.com/item?id=50920909))

**Threads**

* <https://www.reddit.com/r/LowEndLocalAI/comments/1yn9ygw/>
* <https://www.reddit.com/r/AIBreaking/comments/1ymfo45/>
* <https://news.ycombinator.com/item?id=50920909>
* <https://news.ycombinator.com/item?id=50902613>

Label: Community. A personal repository; no independent article yet. Score 18.27.

---

### 3\. #483 DeskDive 👥 _Community_

[lymvista/DeskDive](https://github.com/lymvista/DeskDive) · 🗓 Created 5 days ago · <https://lymvista.github.io/DeskDive/>

_Native Rust desktop automation agent with local safety gating for any AI model._

![DeskDive](images/12.png)

**4.6k stars (+4.6k in 14 days, +4.6k last 7) · 504 forks (+100+) · 127 upvotes · 30 comments** · in the last 14 days

**What it is.** DeskDive is an open-source Rust desktop control tool created by lymvista. It runs as a single \~10–14 MB binary on Linux, macOS, and Windows, and works with any model (DeepSeek, Gemini Live, Ollama, or OpenAI-compatible APIs). It requires API keys for cloud models, or runs fully local with Ollama.

**How it works.** It captures the screen in under 6 ms, routes decisions through a 5-role inference layer (Speech, Brain, Decide, Motor, Verify), and executes real pointer and keyboard actions via native OS backends. A resident daemon handles safety gating: physical input pauses execution, and risky actions wait for a local on-screen confirmation that remote MCP clients cannot bypass. It exposes an MCP server for coding agents and a TUI for standalone use.

**Why use it.** It replaces proprietary alternatives like OpenAI Skydive without locking you to one vendor or a $100–$500/mo subscription. You keep control of which model plans actions while millisecond-fast local code handles clicks and keystrokes. Example: \`deskdive connect claude-code\` registers six MCP tools so Claude Code can observe and act on your desktop without changing existing providers.

**What people said.** Users on Reddit and Hacker News praised the speed claims and local safety model, with some calling it a genuine alternative to locked-in services. Several asked how latency can be low when cloud models are still involved, and whether a small local decision model could speed up routing. On GitHub, the top issue with 15 comments is about Wayland and custom Linux desktop compatibility. Other active issues report macOS pausing after confirmation clicks without explanation, Windows browser windows opening behind others and stalling sessions, and config parsing papercuts where docs list \`tray\_only\` but only \`tray-only\` works.

**Likes**

* Single \~10–14 MB binary with no Electron
* Physical input immediately pauses automation
* Works with any model, not just OpenAI

**Pause**

* Wayland and custom Linux desktop compatibility unclear
* macOS confirmation-click bug stalls tasks
* Config docs mismatched with actual parser

**Safety.** Licensed MIT OR Apache-2.0\. Last commit pushed 2026-12-21\. 26 contributors. No open security issues reported in the provided inputs. The tool captures screenshots, controls mouse and keyboard, and can send screen data and audio to configured cloud endpoints; local-only mode keeps traffic on 127.0.0.1.

**My take.** Worth trying if you want a local-first, model-agnostic desktop agent and are comfortable granting screen recording and accessibility permissions. Watch whether the Wayland and macOS confirmation issues affect your daily workflow.

**What was checked**

* ✅ confirmed: DeskDive is a native Rust open-source desktop control tool for Linux, macOS, and Windows. ([source](https://github.com/lymvista/DeskDive))
* 🔸 stated by the tool only: Single binary size is \~10–14 MB. ([source](https://github.com/lymvista/DeskDive))
* 🔸 stated by the tool only: Screen capture latency is under 6 ms on Linux X11 at 1080p. ([source](https://github.com/lymvista/DeskDive))
* ✅ confirmed: Works with DeepSeek, Gemini Live, Ollama, and any OpenAI-compatible API. ([source](https://github.com/lymvista/DeskDive))
* ✅ confirmed: Physical mouse or keyboard input pauses automation immediately. ([source](https://github.com/lymvista/DeskDive))
* ✅ confirmed: Risky actions require a local Confirm click that MCP callers cannot bypass. ([source](https://github.com/lymvista/DeskDive))
* ✅ confirmed: Windows binaries are not Authenticode-signed yet. ([source](https://github.com/lymvista/DeskDive))
* ✅ confirmed: First commit was on 2026-12-15\. ([source](https://github.com/lymvista/DeskDive))

**Threads**

* <https://www.reddit.com/r/DeepSeek/comments/1yldqbd/>
* <https://www.reddit.com/r/OpenSourceAI/comments/1yljazu/>
* <https://news.ycombinator.com/item?id=50905062>

Label: Community. A personal repository; no independent article yet. Score 16.4.

---

### 4\. #484 bob 👥 _Community_

[Bndrwe/bob](https://github.com/Bndrwe/bob) · 🗓 Created 2 days ago · <https://github.com/bndrwe/bob/releases/latest>

_A 1.15 MB 3D modeling and path-tracing engine for AI agents._

![bob](images/13.png)

**2.5k stars (+2.5k in 14 days, +2.5k last 7) · 217 forks (+100+) · 97 upvotes · 15 comments** · in the last 14 days

**What it is.** Bob is a 3D modeling, lighting and rendering engine built for AI agents, created by Andrew (Bndrwe). It is a single static binary with no dependencies, running natively on Linux and through Docker/WSL on macOS and Windows.

**How it works.** The agent writes a short Bob script in a domain-specific language (about 1,000 tokens), runs it, and Bob returns compact checks on each part (watertightness, volume, holes, gaps). The agent reads these, fixes mistakes, and re-runs. It outputs PNG, GIF, GLB, STL or OBJ. It can also run as an MCP server for batch variants.

**Why use it.** It replaces the slow loop of an agent writing Python for Blender or another heavy tool. On its benchmark set it is up to 652x faster than Blender and 1.9x faster than Sculta on average, building complex parts in milliseconds. The built-in checks let an agent see and fix its own geometry mistakes without human help. For example, a 384x192 sphere with 268 overlapping crater cuts builds in about 2 seconds and stays watertight.

**What people said.** A Reddit thread with 97 upvotes and 15 comments shows mixed reactions. Several users asked how it handles more complex parts and whether outputs are closed and manifold. One top comment simply said "It doesn't." Others praised the speed but questioned the real bottleneck: "The bottleneck is the model thinking and renders, not the 1 second it takes for it to process a script." Some called it "rough estimations in non manifold" and said it was "strictly for game engines or 3d anims." Another complained that "you spend more tokens exporting it to texture it after." On GitHub, the top issue "Bob Feature Gaps" has 13 comments, and a second issue requests AMD support with no answer yet.

**Likes**

* One 1.15 MB file with no dependencies
* Up to 652x faster than Blender on its benchmark
* Compact agent-readable geometry checks

**Pause**

* Apple Silicon needs Docker/QEMU or an unproved Metal build
* AMD GPU support requested, no answer yet
* Questions about manifold quality on complex parts unanswered

**Safety.** MIT licence. Last commit pushed 2026-12-21\. 21 contributors. 41 open issues. No open security issues reported. The tool runs as a local binary and can read/write files (models, images) to the user's filesystem; the MCP server integration may expose it to the agent's environment.

**My take.** Worth trying for anyone building agentic 3D workflows on Linux, but not on Apple Silicon.

**What was checked**

* ✅ confirmed: Bob is a single 1.15 MB static binary with no dependencies. ([source](https://github.com/Bndrwe/bob))
* 🔸 stated by the tool only: On its 31-part benchmark set, Bob is up to 652x faster than Blender and 1.9x faster than Sculta on average. ([source](https://github.com/Bndrwe/bob))
* 🔸 stated by the tool only: A 384x192 sphere with 268 overlapping crater cuts builds in about 2 seconds and stays watertight. ([source](https://github.com/Bndrwe/bob))
* ❔ not confirmed: Outputs are closed and manifold.
* 👥 reported by users: The bottleneck is model thinking and renders, not script processing time. ([source](https://www.reddit.com/r/TopologyAI/comments/1yoipeh/))
* 👥 reported by users: It produces rough estimations in non-manifold geometry. ([source](https://www.reddit.com/r/TopologyAI/comments/1yoipeh/))
* ✅ confirmed: AMD GPU support is requested. ([source](https://github.com/Bndrwe/bob/issues/112))

**Threads**

* <https://www.reddit.com/r/TopologyAI/comments/1yoipeh/>

Label: Community. A personal repository; no independent article yet. Score 15.31.

4 more checked tools were left out (fewer stars gained, unverified, disputed or not AI).

## 🧪 What's worth testing

**What's new:** The clever part is layered safety and routing: DeskDive splits decisions across five roles and gates risky actions with a resident daemon, while Freefall uses a fast decision model so the large planner only plans. Hindsight turns memory into typed facts with fused search, and Bob gives agents compact engineering checks so they iterate on 3D geometry.

**If you are…**

* 🖥️ **a developer who wants one interface for all coding agents** → **t3code** ✅ ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)): Unifies Claude Code, Codex CLI and others on desktop, web and phone.
* 🧠 **building agents that need memory across sessions** → **hindsight** ✅ ([hindsightai/hindsight](https://github.com/hindsightai/hindsight)): Stores, retrieves and reasons over long-term memory with typed facts.
* 🎬 **making designed videos from code or prompts** → **hyperframes** ✅ ([heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)): Renders HTML, CSS and JS into deterministic MP4 videos locally.
* 🔒 **running red-team tests in an isolated lab** → **ARTEX** 👥 ([BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)): Decomposes pentest goals into worker tasks with evidence-backed findings.

**Start here:** **DeskDive** 👥 ([lymvista/DeskDive](https://github.com/lymvista/DeskDive)): Single Rust binary, no install dependencies, works with local Ollama or cloud APIs.
