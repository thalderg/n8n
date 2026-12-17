![Tool Radar  |  3 Dec – 17 Dec 2026](thumbnail.png)

# Tool Radar · 17 Dec 2026

3 Dec – 17 Dec 2026 · 19 tools checked

Coding agents get new ways to see and control the world around them. T3 Code unifies multiple agents across devices, while DeskDive and Opensky let them operate your desktop by voice or text. Memory systems like Hindsight and ECC help agents learn across sessions.

🔥 Top 10 growing: most stars gained in the last 14 days on all of GitHub (found in GitHub’s public star feed, counted up to 2026-12-17; the numbers come from each repository’s own star history). ✅ Official: an organisation whose domain GitHub shows as verified, or whose repository homepage is on its own site. 👥 Community: every other author. 📰 Covered by: independent articles about the tool inside the window. 🚀 Born this week: created in the last 7 days with at least 200 stars, most stars gained first; it can also sit in the top list. 🗓 Created: the age of the repository. Unverified, disputed and non-AI tools are left out. ⚠️ A warning on a card (no discussion found, or stars far ahead of use: no code change for 3+ weeks, or very few comments) never removes a tool. Marks inside a card: ✅ confirmed, 🔸 stated by the tool only, 👥 reported by users, ❔ not confirmed, ❌ contradicted.

## 🔥 Top 10 growing: Official and Community, any age, most stars gained in the last 14 days

### 1\. #541 t3code ✅ _Official_

[pingdotgg/t3code](https://github.com/pingdotgg/t3code) · 🗓 Created 311 days ago · <https://t3.codes>

_Remote control plane for Claude Code, Codex and other coding agents._

![t3code](images/01.png)

**103k stars (+15k in 14 days, +7.3k last 7) · 17k forks (+100+) · 413 upvotes · 97 comments** · in the last 14 days

**What it is.** T3 Code is an open-source control plane for coding agents, built by Ping.gg (Theo and team). It runs as a server on your machine and provides a unified interface to control agents you already have installed and signed into, such as Claude Code, Codex, OpenCode, Grok Build, and others via ACP. It requires macOS, Windows, or Linux for the server, with desktop, web, iOS and Android clients available.

**How it works.** A local server starts the agents you have installed, while desktop, browser, or phone clients connect to show the same threads. Each thread can run in its own Git worktree, with built-in diff review, commit, push, and pull request actions. Users can change models mid-thread or hand off tasks between agents. Remote access works over local network, Tailscale, or T3 Connect.

**Why use it.** It solves the problem of being tied to one agent interface or one machine: you can start a thread at your desk and approve the next step from your phone. The README notes it was built because existing solutions like the Codex desktop app, Conductor, Claude Desktop and Cursor Glass did not meet the team's bar for performance, remote access, and openness.

**What people said.** A Reddit thread with 360 upvotes accused T3 Code of secretly collecting telemetry data despite homepage claims of no telemetry unless opted in, sparking debate about hypocrisy versus the actual severity of the data collected. Another Reddit thread with 49 upvotes praised the ability to fork and customize, though one user noted PRs are rarely accepted from non-team members. A Hacker News comment said multi-repo support was the feature keeping people on legacy Cursor. Several users mentioned alternatives like Coral Terminal and OpenCrude for those concerned about privacy.

**Likes**

* Forkable under MIT license
* Multi-provider orchestration in one thread
* Remote approval from phone

**Pause**

* Telemetry privacy concerns raised by users
* PR contributions rarely accepted from outsiders
* Very new project with rapid nightly releases

**Safety.** MIT licensed, last committed 2026-12-17, with 1,741 contributors. No open security issues mentioned in inputs. The tool runs agents on your local machine with full access to your code, filesystem, and Git repositories; remote access requires pairing and network configuration. Agents run with the permissions of the user account.

**My take.** Developers who already use multiple coding agents and want one cross-device interface should try it, but audit the telemetry settings carefully given the community scrutiny.

**What was checked**

* ✅ confirmed: T3 Code is open source under MIT license ([source](https://github.com/pingdotgg/t3code))
* ✅ confirmed: Supports Claude Code, Codex, OpenCode, Grok Build, and other ACP agents ([source](https://github.com/pingdotgg/t3code))
* ✅ confirmed: Has desktop, web, iOS, and Android clients ([source](https://github.com/pingdotgg/t3code))
* 🔸 stated by the tool only: Does not resell tokens; drives existing subscriptions ([source](https://github.com/pingdotgg/t3code))
* 👥 reported by users: Secretly collected telemetry despite claiming no telemetry unless opted in ([source](https://www.reddit.com/r/tech%5Fx/comments/1y4cyu5/))
* 👥 reported by users: Multi-repo support was feature keeping people on legacy Cursor ([source](https://news.ycombinator.com/item?id=50588007))
* 👥 reported by users: PRs from non-team members rarely accepted ([source](https://www.reddit.com/r/t3code/comments/1y7lf8u/))
* ✅ confirmed: Over 100,000 GitHub stars ([source](https://github.com/pingdotgg/t3code))

**Threads**

* <https://www.reddit.com/r/tech%5Fx/comments/1y4cyu5/>
* <https://www.reddit.com/r/t3code/comments/1y7lf8u/>
* <https://news.ycombinator.com/item?id=50588007>

Label: Official. Published by Ping.gg (ping.gg), domain verified on GitHub. Score 18.94.

---

### 2\. #542 rea 👥 _Community_

[morluto/rea](https://github.com/morluto/rea) · 🗓 Created 247 days ago · <https://rea.tools>

_Lets coding agents reverse-engineer apps, games and binaries with evidence._

![rea](images/02.png)

**502k stars (+14k in 14 days, +6.7k last 7) · 120k forks (+100+) · 15 upvotes · 9 comments** · in the last 14 days

**What it is.** REA is a reverse-engineering toolkit by solo developer morluto that connects AI coding agents to disassemblers and analysis tools. It runs locally on your computer and requires Node.js; native analysis optionally uses Hopper, Ghidra, IDA or Kuna.

**How it works.** Agents connect through MCP to REA, which inspects target binaries or apps using tools like Hopper or Ghidra. REA finds the code behind a feature, returns evidence with locations and limitations, and the agent can ask follow-up questions. The same workflow works from the command line via \`npx rea-agents\`.

**Why use it.** It solves the problem of asking an agent "how does this app do X?" and getting a hallucinated answer. REA grounds the agent in actual disassembly or decompiled code. The dinosaur game example shows finding the speed rule (starts at 6, grows by 0.001) and rebuilding it with a slider; the Notion example traces copy through Electron preload, main process and clipboard channel.

**What people said.** There was little direct discussion of REA in the provided threads. Reddit comments about reverse engineering in general asked how to extract models from games and how to bypass guardrails when decompiling, with no REA-specific answers. The repository has 1,091 open issues but none were provided.

**Likes**

* Returns evidence with code locations and limitations
* Works with multiple disassemblers (Hopper, Ghidra, IDA, Kuna)
* Same tools usable from terminal or agent

**Pause**

* Requires local install of analysis tools
* Native analysis needs paid tools or Hopper install
* 1,091 open issues suggest scale of support load

**Safety.** MIT licence. Last commit 2026-12-17\. 566 contributors. No security issues mentioned in inputs. REA runs analysis locally on your machine and can inspect any binary or app you point it at, including reading native code, JavaScript, Electron internals and network activity.

**My take.** Security researchers and product builders who want to understand competitor features without source code should try it. Watch whether the agent correctly interprets disassembly limits versus making confident guesses.

**What was checked**

* ✅ confirmed: REA connects agents to Hopper, Ghidra, IDA and Kuna for native analysis ([source](https://github.com/morluto/rea))
* ✅ confirmed: Analysis runs locally on the user's computer ([source](https://github.com/morluto/rea))
* ✅ confirmed: Setup can install Hopper automatically after asking ([source](https://github.com/morluto/rea))
* ✅ confirmed: REA has over 500,000 GitHub stars ([source](https://github.com/morluto/rea))
* 🔸 stated by the tool only: REA can explain how features work and rebuild them for your project ([source](https://github.com/morluto/rea))
* 🔸 stated by the tool only: The dinosaur game speed starts at 6 and grows by 0.001 each update ([source](https://github.com/morluto/rea))
* 🔸 stated by the tool only: Notion copy uses the notion:clipboard:write channel ([source](https://github.com/morluto/rea))

**Threads**

* <https://www.reddit.com/r/GTA6unmoderated/comments/1y18xab/>
* <https://www.reddit.com/r/codex/comments/1yco930/>

Label: Community. A personal repository; no independent article yet. Score 16.26.

---

### 3\. #86 skills 👥 _Community_

[mattpocock/skills](https://github.com/mattpocock/skills) · 🗓 Created 316 days ago · <https://aihero.dev/skills>

_Agent skill prompts for structured coding workflows in Claude, Codex, and Copilot._

![skills](images/03.png)

**350k stars (+12k in 14 days, +5.8k last 7) · 30k forks (+100+) · 635 upvotes · 248 comments** · in the last 14 days

**What it is.** A public collection of markdown-based agent skills by Matt Pocock (AI Hero) for coding agents like Claude Code, Codex, and GitHub Copilot. Users install it as a plugin or via CLI; it needs no API keys, but requires one of the supported agents.

**How it works.** Each skill is a small, typed or auto-triggered markdown file that the agent reads as instructions. The core flow runs from grilling (alignment questions), through spec writing, ticket cutting, test-first implementation, review, and retrospective. Users run \`/setup-matt-pocock-skills\` once per repo to configure issue tracker and labels.

**Why use it.** The skills aim to fix common agent failure modes: misalignment, verbosity, missing feedback loops, and architectural decay. \`/grill-with-docs\` builds a shared glossary so agents use concise project terms instead of verbose descriptions. \`/tdd\` enforces red-green-refactor. \`/diagnosing-bugs\` wraps debugging in a gated loop. Example: a glossary turns "lesson inside a section made real" into "materialization cascade," saving tokens session after session.

**What people said.** A Reddit user reported their Claude Code bill doubled running the skills as a "software factory" but questioned if pass rates improved; another replied that the extra cost bought maintainability in six months. Several users said the skills waste tokens compared with well-written prompts, and one noted that locking down repos with too many constraints makes future agents write convoluted workarounds. Others praised them as a good starting point to customize. On GitHub, the top issues concern traceability of grill answers through PRDs, install problems for Claude, and the plugin staying stuck on version 1.2.3 despite newer releases.

**Likes**

* Small, composable skills you can adapt
* Builds a shared glossary to cut verbosity
* Test-first skill gives agents feedback loops

**Pause**

* Plugin update lagging behind repo releases
* Grill-with-docs can churn mid-round on glossary misuse
* New install instructions failing for some Claude users

**Safety.** MIT licence. Last commit 2026-12-17\. Ten contributors. No open security issues reported in the inputs. The tool itself is only markdown prompts; it does not access user accounts or run code, though the agent it guides may execute shell commands or edit files.

**My take.** Worth trying if you want guardrails rather than vibe coding, but treat it as a template to edit, not a factory to run untouched. Watch the plugin version lag if you install via marketplace.

**What was checked**

* ✅ confirmed: The repository contains 27 skills in the Claude Code plugin. ([source](https://roughworks.ca/blog/matt-pocock-claude-skills/))
* 🔸 stated by the tool only: The skills work with any model. ([source](https://github.com/mattpocock/skills))
* ✅ confirmed: The Claude Code plugin was stuck on version 1.2.3 while the repo had moved to 1.3.2\. ([source](https://github.com/mattpocock/skills/issues/1164))
* 👥 reported by users: A user's Claude Code bill doubled when running the skills as a software factory. ([source](https://www.reddit.com/r/ClaudeCode/comments/1ydjaim/))
* 🔸 stated by the tool only: The skills are based on decades of engineering experience. ([source](https://github.com/mattpocock/skills))
* 🔸 stated by the tool only: The skills are small, easy to adapt, and composable. ([source](https://github.com/mattpocock/skills))

**Threads**

* <https://www.reddit.com/r/ClaudeCode/comments/1ydjaim/>
* <https://www.reddit.com/r/claudeskills/comments/1y4dcni/>
* <https://news.ycombinator.com/item?id=50669765>

Label: Community. A personal repository; no independent article yet. Score 19.12.

---

### 4\. #543 Decepticon ✅ _Official_

[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · 🗓 Created 558 days ago · <https://decepticon.red>

_Autonomous red-team agent that runs penetration tests via terminal CLI._

![Decepticon](images/04.png)

**18k stars (+11k in 14 days, +7.8k last 7) · 3.2k forks (+100+) · 2 upvotes · 7 comments** · in the last 14 days

**What it is.** Decepticon is an autonomous hacking agent for red-team operations built by Bitter Security, an organization. It installs as a terminal CLI with a Docker Compose stack and requires Docker, an API key for a chosen LLM provider, and a model profile configured through an interactive onboarding wizard.

**How it works.** The tool launches local core services including LiteLLM, PostgreSQL, Neo4j, Skillogy, LangGraph, and a sandbox, then drops the user into an interactive terminal CLI. Users type slash commands like \`/plan\`, \`/mode red\`, and \`/new\` to direct autonomous agents that can run specialist workloads such as BloodHound CE, Sliver C2, and Ghidra on demand. A Rust-based 'Quantum' runtime is in development as an opt-in source preview.

**Why use it.** It replaces manual coordination across multiple pentesting tools by bringing terminal, browser, Ghidra, and BloodHound into one workspace where agents operate live. The \`/plan\` command lets operators enter an optional planning mode before sending messages, and \`/sessions\` with \`/resume\` allows pausing and continuing work across engagements.

**What people said.** Discussion in threads was sparse. On Reddit, one user warned that customer IPs and hostnames sent into the tool could create legal liability, while another questioned whether beginners should use a 'fully automated tool' for learning. A Hacker News post linked the repository with no further comment. On GitHub, active issues show the project is mid-migration: users and maintainers are focused on porting components to a new Rust 'Quantum' runtime, with open questions about CLI/TUI parity, thread-safe artifact writes, and sandbox lifecycle management.

**Likes**

* Brings multiple pentest tools into one workspace
* Interactive CLI with slash commands and session resume
* Self-hosted web workspace coming as free Docker image

**Pause**

* Rust/Quantum runtime not yet at parity with Python
* Legal risk of feeding customer data into LLM APIs
* Thread-safe artifact writes still being worked out

**Safety.** Licensed under Apache-2.0, last committed today (2026-12-17), with 31 contributors and 95 open issues. No open security issues were flagged in the provided threads. The tool runs Docker containers including sandboxes and can execute offensive security tools; it reaches local networks, target systems, and external LLM APIs with user-provided keys.

**My take.** Experienced red-teamers with isolated lab environments should try it for coordinated multi-tool engagements. The one thing to watch is whether the Rust runtime achieves feature parity before the project splits maintenance across two stacks.

**What was checked**

* ✅ confirmed: Decepticon is an autonomous red-team agent with interactive CLI and Docker Compose stack ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: Rust Quantum runtime is an opt-in source preview not yet at parity ([source](https://github.com/BitterSecurity/Decepticon/issues/1254))
* 🔸 stated by the tool only: Self-hosted web workspace will be released as free Docker image ([source](https://github.com/BitterSecurity/Decepticon))
* ✅ confirmed: Reached #1 on GitHub Trending on December 10, 2026 ([source](https://www.star-history.com/bittersecurity/decepticon))
* 👥 reported by users: Customer IPs and hostnames going into the tool create legal liability risk ([source](https://www.reddit.com/r/Pentesting/comments/1ybo4d6/))
* 👥 reported by users: Beginners should not use fully automated tools for learning pentesting ([source](https://www.reddit.com/r/Pentesting/comments/1ybo4d6/))

**📰 Covered by**

* [star-history.com](https://www.star-history.com/bittersecurity/decepticon) · 2026-12-10

**Threads**

* <https://www.reddit.com/r/Pentesting/comments/1ybo4d6/>
* <https://news.ycombinator.com/item?id=50883883>

Label: Official. Published by Bitter Security (decepticon.red), homepage on its own site; covered by star-history.com. Score 16.67.

---

### 5\. #544 hindsight ✅ _Official_

[hindsightai/hindsight](https://github.com/hindsightai/hindsight) · 🗓 Created 412 days ago · <https://hindsight.ai/oss>

_Agent memory system that learns over time, not just recalls history._

![hindsight](images/05.png)

**74k stars (+9.9k in 14 days, +4.5k last 7) · 9.2k forks (+100+) · 34 upvotes · 44 comments** · in the last 14 days

**What it is.** Hindsight is an open-source agent memory system built by Hindsight AI (formerly Vectorize AI, Inc.), an organization now at hindsight.ai. It requires an LLM API key to run (OpenAI by default, or 25+ other providers including local options like Ollama), and stores data in PostgreSQL or an embedded database.

**How it works.** Agents use three operations: retain to store observations into memory banks, recall to search memories, and reflect to generate disposition-aware responses. It runs as a Docker container or bare-metal server with clients in Python, Node.js, Go, and CLI. A built-in decision model routes memory operations, and it supports integrations with coding agents, MCP servers, and plugins like Obsidian and Hermes.

**Why use it.** Most agent memory systems only recall conversation history; Hindsight aims to make agents actually learn. It replaces RAG and knowledge graphs with a system that consolidates observations over time. Users can store a fact like "Alice works at Google as a software engineer" and later recall or reflect on it with natural queries. Benchmarks at benchmarks.hindsight.ai claim state-of-the-art LongMemEval scores, independently reproduced by Virginia Tech and The Washington Post.

**What people said.** Users on Reddit discuss which local models work best for Hindsight backends, with some reporting good results from Gemma 4-e4b-it on CPU and GPT-OSS 20B locally. One user noted that adding a small decision model (d3-lite, \~1.1GB VRAM) improved both efficiency and recall accuracy. Several users asked how to integrate decision models into memory workflows, with detailed explanations provided. A Telegram launch using Hermes + Hindsight drew criticism for its branding name "Dictator," with commenters calling it a bad brand choice. On GitHub, the top issue is a long-running daily security sweep backlog with 48 comments. Active issues include temporal provenance bugs in coding agents, unbounded semantic ANN scans in the vchord backend causing \~100 second selective recalls, and consolidation incorrectly storing older facts as earlier states of later observations.

**Likes**

* Works with local models on CPU (Gemma 4-e4b-it)
* Small decision model improves efficiency and accuracy
* 25+ LLM providers supported including fully local options

**Pause**

* vchord backend ANN scan unbounded, selective recall \~100s
* Consolidation stores older facts incorrectly
* Temporal provenance collapses to conversation timestamp

**Safety.** MIT licensed, last commit 2026-12-17, 291 contributors. No open security issues explicitly flagged in top issues. The tool requires LLM API keys and can store user data in memory banks; Docker runs with volume mounts and network ports exposed.

**My take.** Teams building persistent agents that need to accumulate knowledge across sessions should try this, especially if they're outgrowing simple RAG. Watch the backend scan performance with large memory banks — the vchord unbounded ANN issue suggests scaling needs tuning.

**What was checked**

* ✅ confirmed: Hindsight is an agent memory system that learns over time, not just recalls conversation history. ([source](https://github.com/hindsightai/hindsight))
* 🔸 stated by the tool only: Achieved state-of-the-art performance on LongMemEval benchmark. ([source](https://github.com/hindsightai/hindsight))
* 🔸 stated by the tool only: Benchmark performance independently reproduced by Virginia Tech Sanghani Center and The Washington Post. ([source](https://github.com/hindsightai/hindsight))
* ✅ confirmed: Works with 25+ LLM providers including local options (Ollama, LM Studio, llama.cpp). ([source](https://github.com/hindsightai/hindsight))
* 👥 reported by users: vchord backend semantic ANN scan is unbounded, causing selective recall to take \~100 seconds. ([source](https://github.com/hindsightai/hindsight/issues/7005))
* 👥 reported by users: Consolidation stores older facts incorrectly as earlier states of later observations. ([source](https://github.com/hindsightai/hindsight/issues/7302))
* ✅ confirmed: Company rebranded from Vectorize AI to Hindsight AI in late 2025/early 2026\. ([source](https://www.streetinsider.com/Globe+Newswire/Vectorize+AI%2C+Inc.+Becomes+Hindsight+AI%2C+Bringing+Its+Agent+Memory+Platform+Under+a+New+Name/27420478.html))
* 👥 reported by users: Users report running Gemma 4-e4b-it on CPU successfully. ([source](https://www.reddit.com/r/LocalLLaMA/comments/1yjfjku/))

**Threads**

* <https://www.reddit.com/r/LocalLLaMA/comments/1yjfjku/>
* <https://www.reddit.com/r/hermesagent/comments/1yb9lri/>

Label: Official. Published by Hindsight (hindsight.ai), domain verified on GitHub. Score 16.79.

---

### 6\. #80 awesome-design-md ✅ _Official_

[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) · 🗓 Created 260 days ago · <https://getdesign.md/design-md-pro>

_Provides brand-based DESIGN.md files for AI agents to follow when generating UI._

![awesome-design-md](images/06.png)

**142k stars (+9.7k in 14 days, +3k last 7) · 15k forks (+100+) · 1 X post** · in the last 14 days

⚠️ Stars far ahead of use: +9,687 stars in 14 days, but only 1 comment found.

**What it is.** A curated collection of DESIGN.md files analyzing the visual styles of developer-focused websites. It is maintained by VoltAgent and is intended for AI coding agents or Google Stitch; the README says it requires no special tooling, keys, or model setup.

**How it works.** Each DESIGN.md is a plain-text design system document with analyzed patterns, tokens, and rules. Copy one into your project and ask your agent to build a page using its design language.

**Why use it.** It gives an AI agent visual guidance instead of leaving it to invent a design from scratch. For example, copy a brand’s DESIGN.md into your project and ask the agent to build a matching page.

**What people said.** There was little discussion in the supplied threads. The top issues are mainly requests for files for particular brands, including ui.shadcn, Cloudflare, ChatGPT, and antd. One issue reports broken external links to getdesign.md; the supplied issue summaries do not show whether it was resolved. The request issues show demand, but their titles alone do not reveal whether any requests were fulfilled.

**Likes**

* Plain-text files; README says no special tooling is needed
* Requests for additional brand design files
* MIT-licensed collection

**Pause**

* Issue reports broken getdesign.md links
* Issue summaries do not show request outcomes
* Design guidance may not match every project

**Safety.** MIT licensed; last pushed 2026-12-11; 4 contributors. The supplied facts do not identify any open security issues. The README describes copying Markdown files into a project; it does not describe the collection accessing the user's machine or accounts.

**My take.** Worth trying if you want an AI coding agent to follow a recognizable brand style. Check that the linked file is available and that its design rules fit your project.

**What was checked**

* ✅ confirmed: The repository is a collection of DESIGN.md files based on real websites. ([source](https://github.com/VoltAgent/awesome-design-md))
* 🔸 stated by the tool only: The README says the files include analyzed patterns, tokens, and rules for UI generation. ([source](https://github.com/VoltAgent/awesome-design-md))
* 🔸 stated by the tool only: The README says users can copy a file into a project and ask an AI agent to follow its design language. ([source](https://github.com/VoltAgent/awesome-design-md))
* 👥 reported by users: Top issues include requests for DESIGN.md files for specific brands. ([source](https://github.com/VoltAgent/awesome-design-md/issues/247))
* 👥 reported by users: An issue reports broken external links to getdesign.md. ([source](https://github.com/VoltAgent/awesome-design-md/issues/377))
* ✅ confirmed: The repository uses the MIT license and has 4 contributors. ([source](https://github.com/VoltAgent/awesome-design-md))

Label: Official. Published by VoltAgent (voltagent.dev), domain verified on GitHub. Score 15.61.

---

### 7\. #545 archify 👥 _Community_

[tt-a1i/archify](https://github.com/tt-a1i/archify) · 🗓 Created 246 days ago · <https://archify.si>

_Turns prompts and code repositories into interactive diagrams and explainer pages through AI coding agents._

![archify](images/07.png)

**112k stars (+8.8k in 14 days, +4.2k last 7) · 7.6k forks (+100+) · 242 upvotes · 4 comments** · in the last 14 days

⚠️ Stars far ahead of use: +8,795 stars in 14 days, but only 4 comments found.

**What it is.** Archify is an open-source agent skill for creating interactive diagrams, one-page explainers, architecture diagnoses, and walkthroughs. It was made by GitHub user tt-a1i and is designed for AI coding agents such as Claude Code, Codex, Cursor, and OpenCode; it requires an agent to use it.

**How it works.** You describe what you want or ask the agent to examine a repository, and Archify guides it to create an interactive HTML result. The README describes diagram types, explainer pages with cited sources, and exports such as images or PDF.

**Why use it.** Use it to turn a system description or repository evidence into a visual you can explore and share. For example, ask it to diagram a web request flowing through an API, Redis, and PostgreSQL, then highlight the cache-miss path.

**What people said.** The Reddit post drew a few comments, mostly joking that the name sounded like a way to make an Arch Linux distribution. One commenter said the diagrams worked well for their DDD use; another clarified that Archify needs an AI coding agent and is not a drag-and-drop editor. The top-issues input was empty, so it provides no issue discussion or unanswered issue questions.

**Likes**

* A user said its DDD diagrams were solid
* Open-source under Apache-2.0
* Supports repository-based, source-backed diagrams

**Pause**

* Requires an AI coding agent
* Not a traditional drag-and-drop editor
* No top issues were supplied

**Safety.** The repository uses the Apache-2.0 license, was last pushed on 2026-12-17, and lists 114 contributors; no open security issues were supplied. The README describes an agent skill that can inspect repositories and create files, but the supplied excerpt does not detail its full local access or network behavior.

**My take.** Worth trying for developers who already use a supported coding agent and want diagrams tied to repository evidence. Check the generated visual and its sources before sharing; it is not a standalone diagram editor.

**What was checked**

* ✅ confirmed: Archify is an open-source agent skill for producing interactive diagrams and explainers. ([source](https://github.com/tt-a1i/archify))
* 🔸 stated by the tool only: The README lists compatibility with Claude Code, Codex, Cursor, and OpenCode. ([source](https://github.com/tt-a1i/archify))
* 🔸 stated by the tool only: The README describes source-cited explainer pages and image or PDF export. ([source](https://github.com/tt-a1i/archify))
* 👥 reported by users: A commenter said the diagrams were solid for DDD. ([source](https://www.reddit.com/r/DigitalEscapeTools/comments/1yb8vkn/))
* 👥 reported by users: A commenter noted it requires an AI coding agent rather than working as a traditional drag-and-drop editor. ([source](https://www.reddit.com/r/DigitalEscapeTools/comments/1yb8vkn/))

**Threads**

* <https://www.reddit.com/r/DigitalEscapeTools/comments/1yb8vkn/>

Label: Community. A personal repository; no independent article yet. Score 17.62.

---

### 8\. #546 ECC 👥 _Community_

[affaan-m/ECC](https://github.com/affaan-m/ECC) · 🗓 Created 333 days ago · <https://ecc.tools>

_Gives coding agents a planning, testing, and memory system._

![ECC](images/08.png)

**324k stars (+8.5k in 14 days, +3.3k last 7) · 47k forks (+100+) · 17 upvotes · 55 comments** · in the last 14 days

**What it is.** ECC is an open-source agent harness by Affaan Mustafa (affaan-m) at Jump Trading. It installs as a plugin for Claude Code, Codex, Opencode, Cursor and others, and offers a GitHub App for private repos.

**How it works.** It wraps the agent with a workflow loop: plan, test, implement, review, verify, remember, improve. The tool persists memory and turns repeated tasks into reusable skills. Users install it via npm packages or a native plugin command for Claude Code.

**Why use it.** Instead of prompting an agent to plan and test every time, ECC bakes that into how the agent works. The README shows the loop as a reusable system, and warns users to install only from verified channels to avoid malware in third-party mirrors.

**What people said.** There was little discussion in the provided threads. The Reddit threads found were about ECC memory for servers and a static eBay tracker, not this tool. The repository shows 278 open issues but no issue text was provided.

**Likes**

* Open source and MIT-licensed
* Works across multiple agent platforms
* Weekly releases with active maintenance

**Pause**

* 278 open issues with unknown severity
* Warning about third-party malware mirrors
* Pro tier required for private repos via GitHub App

**Safety.** MIT license, last commit 2026-12-17, 566 contributors. The tool can access code repositories and run in the agent's environment; the README warns that unofficial mirrors may contain malware.

**My take.** Developers using Claude Code daily should try the free OSS version first. Watch whether the 278 open issues affect stability for your stack.

**What was checked**

* ✅ confirmed: ECC is an agent harness for Claude Code, Codex, Opencode, Cursor and beyond ([source](https://github.com/affaan-m/ECC))
* ✅ confirmed: The workflow is plan -> test -> implement -> review -> verify -> remember -> improve ([source](https://github.com/affaan-m/ECC))
* ✅ confirmed: Install only from verified channels to avoid malware ([source](https://github.com/affaan-m/ECC))
* 🔸 stated by the tool only: ECC Pro is required for private repos ([source](https://github.com/affaan-m/ECC))
* 🔸 stated by the tool only: A single maintainer ships weekly across 7 harnesses ([source](https://github.com/affaan-m/ECC))
* ✅ confirmed: 324,105 stars and 47,402 forks ([source](https://github.com/affaan-m/ECC))
* ✅ confirmed: 566 contributors ([source](https://github.com/affaan-m/ECC))

**Threads**

* <https://www.reddit.com/r/homelab/comments/1ycb9xa/>
* <https://www.reddit.com/r/LocalLLM/comments/1ye9rt3/>

Label: Community. A personal repository; no independent article yet. Score 16.52.

---

### 9\. #547 Game-Anything 👥 _Community_

[HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) · 🗓 Created 11 days ago · <https://agx.cool>

_Builds browser games that teach a topic through player decisions and feedback._

![Game-Anything](images/09.png)

**8.1k stars (+8.1k in 14 days, +2.2k last 7) · 779 forks (+100+) · 2 upvotes · 5 comments** · in the last 14 days

⚠️ Stars far ahead of use: +8,135 stars in 14 days, but only 5 comments found.

**What it is.** Game-Anything is an open-source toolkit and collection of learning games from HKUDS, the Data Intelligence Lab at HKU. It is for developers using AI coding assistants to create browser games; the README specifies Node.js 20.10 or later and Python 3.10 or later.

**How it works.** The README describes a workflow for making games from templates, then playing, reviewing, verifying and publishing them. The same games can also run as headless environments for agent training and evaluation.

**Why use it.** It aims to put the learning concept into the game’s rules rather than present it as a passive quiz. For example, Big-O Warehouse has players choose sorting methods and see comparison costs play out.

**What people said.** A Reddit commenter sharply criticized the launch games as unpolished, while another worried that a player could win without understanding the concept. The Reddit discussion also noted that the proposed learning checks were questions, not evidence of student gains. The issues include a question about the project’s use case, a classroom AI-literacy game showcase, and a request about Turkish translation; the supplied issue data does not show whether those questions were answered.

**Likes**

* Examples connect concepts to game decisions
* Supports browser play and agent environments
* MIT license; active repository updates

**Pause**

* A Reddit commenter called the games unpolished
* Learning gains are not established in supplied discussion
* Use-case question appears among top issues

**Safety.** The repository is MIT-licensed, last pushed 2026-12-17, and lists 27 contributors. No open security issues are identified in the supplied data; the README describes local game creation and serving, but does not specify broader access to the user’s machine or accounts.

**My take.** It may suit educators and developers who want to prototype interactive learning games or agent environments. Check whether the game’s rules actually teach the intended concept, rather than treating a successful run as proof of learning.

**What was checked**

* ✅ confirmed: Game-Anything is an AI-oriented toolkit for creating browser learning games. ([source](https://github.com/HKUDS/Game-Anything))
* ✅ confirmed: The README requires Node.js 20.10 or later and Python 3.10 or later. ([source](https://github.com/HKUDS/Game-Anything))
* ✅ confirmed: The project provides headless game environments for agent training and evaluation. ([source](https://github.com/HKUDS/Game-Anything))
* 👥 reported by users: A Reddit commenter described the games they tried as unpolished and low quality. ([source](https://www.reddit.com/r/artificial/comments/1yfq6nn/))
* 👥 reported by users: A Reddit commenter raised concern that winning might not demonstrate understanding. ([source](https://www.reddit.com/r/artificial/comments/1yfq6nn/))
* ✅ confirmed: The supplied discussion does not establish student learning gains. ([source](https://www.reddit.com/r/artificial/comments/1yfq6nn/))

**📰 Covered by**

* [wink.run](https://wink.run/pings/content/242681) · 2026-12-07
* [lifehubber.com](https://lifehubber.com/ai/resources/game-anything/) · 2026-12-11

**Threads**

* <https://www.reddit.com/r/artificial/comments/1yfq6nn/>

Label: Community. An organisation without a verified domain or a homepage on its own site; covered by wink.run, lifehubber.com. Score 17.54.

---

### 10\. #548 openui ✅ _Official_

[thesysdev/openui](https://github.com/thesysdev/openui) · 🗓 Created 745 days ago · <https://www.openui.com>

_Turns model output into streaming, interactive interfaces across web, mobile, and chat platforms._

![openui](images/10.png)

**24k stars (+7.6k in 14 days, +1.7k last 7) · 1.6k forks (+100+)** · in the last 14 days

⚠️ No discussion found on Reddit, Hacker News or X.

**What it is.** OpenUI is a generative-UI framework built around OpenUI Lang, a compact format for model-generated interfaces. It is made by Thesys and provides runtimes for several frontend and mobile frameworks; the README describes sending generated output from an LLM through a renderer.

**How it works.** You define or choose a component library, then generate model instructions from the components you allow. The model streams OpenUI Lang output, which OpenUI parses and renders progressively using the relevant runtime.

**Why use it.** It is intended to simplify building interfaces from model responses without wiring the component instructions, streaming parser, and renderer yourself. For example, the CLI can scaffold a chat app with streaming and OpenUI Lang support.

**What people said.** There are no user threads or X posts in the supplied material, so discussion is limited to issues. Feature requests ask for custom form validation, Markdown conversion, and subagent support; recent bug reports describe GFM Markdown rendering and tool-result extraction problems. The supplied issue summaries do not show whether those requests or bugs were resolved, and the name-clash question’s outcome is also unclear.

**Likes**

* Progressive rendering as model output streams
* Component-library prompts and built-in UI options
* Runtimes listed for web, mobile, and chat

**Pause**

* Recent reports flag Markdown and tool-result bugs
* Custom form validation requested
* No user comments or X posts supplied

**Safety.** The repository is MIT-licensed, was last pushed on 2026-12-17, and lists 66 contributors. The supplied materials show no open security issue; the README describes rendering model output in application interfaces but does not detail access to local files or user accounts.

**My take.** It may suit teams building model-driven interfaces across multiple UI platforms. Check the current status of the reported Markdown and tool-result bugs before relying on those paths.

**What was checked**

* ✅ confirmed: OpenUI is an MIT-licensed generative-UI framework maintained by Thesys. ([source](https://github.com/thesysdev/openui))
* ✅ confirmed: It streams model-generated OpenUI Lang and renders it progressively. ([source](https://github.com/thesysdev/openui))
* 🔸 stated by the tool only: The README says OpenUI Lang uses up to 67% fewer tokens than JSON. ([source](https://github.com/thesysdev/openui))
* ✅ confirmed: The README lists runtimes for React, Vue, Svelte, Angular, SwiftUI, and Jetpack Compose. ([source](https://github.com/thesysdev/openui))
* 👥 reported by users: An open issue reports GFM tables, strikethrough, and bare links rendering as raw text. ([source](https://github.com/thesysdev/openui/issues/1968))
* 👥 reported by users: An open issue reports image, audio, and resource tool results returning null from extractToolResult. ([source](https://github.com/thesysdev/openui/issues/1866))

**📰 Covered by**

* [dev.to](https://dev.to/noor4tech/openui-an-open-language-that-lets-the-model-build-the-interface-not-a-wall-of-text-8fa) · 2026-12-14

Label: Official. Published by Thesys (thesys.dev), domain verified on GitHub; covered by dev.to. Score 14.15.

## 🚀 Top 5 born this week: created and taking off in the last 7 days

### 1\. #549 opensky 👥 _Community_

[saadkamal/opensky](https://github.com/saadkamal/opensky) · 🗓 Created 2 days ago · <https://saadkamal.github.io/opensky/>

_Free voice-and-text desktop AI agent for macOS, Windows and Linux._

![opensky](images/11.png)

**4k stars (+4k in 14 days, +4k last 7) · 577 forks (+100+) · 529 upvotes · 137 comments** · in the last 14 days

**What it is.** Opensky is a free, open-source desktop AI agent built by Saad Kamal (Haxo Pty Ltd) that controls computers by voice or text. It runs on macOS, Windows and Linux, and works with ChatGPT, Gemini Live, OpenRouter, or fully offline via Ollama and Whisper. No account is needed for built-in commands like opening folders or labeling the screen.

**How it works.** The app appears as a floating bar triggered by Ctrl+Space. Users type or speak commands, and the AI interprets them to open apps, click buttons, scroll, and type across windows. It captures the screen and sends it to the chosen AI provider, except in local mode where Ollama and Whisper process everything on-device. The app is built with Electron and JavaScript.

**Why use it.** Opensky solves the problem of OpenAI Skydive being macOS-only and locked behind ChatGPT Pro subscriptions. It replaces that with cross-platform installers, free offline options, and multiple AI backends. For example, typing \`label Hello\` or \`open downloads\` runs instantly without any account or API key.

**What people said.** Hacker News users praised the rapid multi-contributor development, with one calling it "pretty wild we're at the point you can make something at this level this quick." Others were skeptical: one called it "the first vibe-coded copy" and another noted "intense slop code generation" with "untyped JavaScript" and a flat folder structure. The top GitHub issue with 14 comments reports constant "Paused - You Took Control" or "Unsupported App" errors, suggesting stability problems. Reddit had minimal discussion.

**Likes**

* Cross-platform support including Linux
* Fully offline mode with Ollama
* No account needed for basic commands

**Pause**

* Frequent "Paused" and unsupported app errors
* Flat codebase criticized by reviewers
* Linux voice requires manual Whisper setup

**Safety.** MIT license. Last commit 2026-12-17\. 33 contributors. 115 open issues. The app captures the primary screen and microphone audio during live conversations, sending them to the chosen AI provider unless in local mode. Users should review Settings → Voice to confirm who receives audio.

**My take.** Good for users who want Skydive-like desktop control on Windows or Linux, or who need offline operation. The one thing to watch is whether the "Paused" errors get fixed quickly, as they appear to block basic functionality for many users right now.

**What was checked**

* ✅ confirmed: Opensky is an open-source alternative to OpenAI Skydive ([source](https://github.com/saadkamal/opensky))
* ✅ confirmed: Supports macOS, Windows, and Linux ([source](https://github.com/saadkamal/opensky))
* ✅ confirmed: Works offline with Ollama and Whisper ([source](https://github.com/saadkamal/opensky))
* ✅ confirmed: Built with Electron and JavaScript ([source](https://news.ycombinator.com/item?id=50920909))
* 🔸 stated by the tool only: 356 commits in two days from multiple contributors ([source](https://news.ycombinator.com/item?id=50920909))
* 🔸 stated by the tool only: Voice works immediately on Mac and Windows ([source](https://github.com/saadkamal/opensky))
* 👥 reported by users: Constant "Paused - You Took Control" errors reported ([source](https://github.com/saadkamal/opensky/issues/79))
* 👥 reported by users: Code quality criticized as "slop" with flat folder structure ([source](https://news.ycombinator.com/item?id=50920909))

**📰 Covered by**

* [mlq.ai](https://mlq.ai/news/opensky-080-launches-as-open-source-alternative-to-openai-skydive/) · 2026-12-16

**Threads**

* <https://www.reddit.com/r/AIBreaking/comments/1ymfo45/>
* <https://news.ycombinator.com/item?id=50920909>
* <https://news.ycombinator.com/item?id=50902613>

Label: Community. A personal repository; covered by mlq.ai. Score 18.96.

---

### 2\. #550 DeskDive 👥 _Community_

[lymvista/DeskDive](https://github.com/lymvista/DeskDive) · 🗓 Created 2 days ago · <https://lymvista.github.io/DeskDive/>

_Lets AI models inspect and control desktop apps through voice, text, or coding-agent tools._

![DeskDive](images/12.png)

**1.7k stars (+1.7k in 14 days, +1.7k last 7) · 192 forks (+100+) · 116 upvotes · 27 comments** · in the last 14 days

**What it is.** DeskDive is a Rust desktop-automation tool by GitHub user lymvista, offered for Linux, Windows, and macOS. It can connect to cloud APIs or local models such as Ollama; cloud providers may require API keys, while local setups can run without them.

**How it works.** The native app captures the screen and carries out desktop actions locally, while a model plans what to do. Its stdio MCP server lets coding agents request desktop observations and actions; the README also describes voice and text sessions, plus confirmation gates for destructive actions.

**Why use it.** It offers an alternative to desktop agents tied to one model provider and can expose a live desktop to coding agents. For example, a coding agent can use MCP to reproduce a browser layout bug, apply a fix, and check the rendered result.

**What people said.** Reddit commenters liked the idea of routing quick decisions to a small local model, and discussed possible screen-diff improvements. Other commenters asked about AMD GPU support and integration into their own tools; the author replied that the optional GPU worker is not required for the default setup. Hacker News commenters questioned the project’s newness, whether local actions meaningfully reduce end-to-end latency, and how it compares with other similar projects; those questions received no clear answer in the supplied comments. The top issues flag Wayland capture compatibility, microphone failures with Bluetooth audio, and accepted bug reports for black frames on GNOME Wayland and inaccurate Windows pointer positions on mixed-DPI monitors.

**Likes**

* Works with local and cloud model options
* MCP integration for coding agents
* Local confirmation gate for destructive actions

**Pause**

* GNOME Wayland capture can return black frames
* Bluetooth microphone glitches can end sessions
* Windows mixed-DPI pointer bug is accepted

**Safety.** The repository lists Apache-2.0, while the README badge says MIT OR Apache-2.0; the last push was 2026-12-17, with 9 contributors. No open security issue is listed in the supplied issue data. DeskDive can capture the screen and control mouse and keyboard input; the README says these operations run locally, while cloud model use can send data to the chosen provider, and local Ollama plus local Whisper can keep frames and audio on the machine.

**My take.** Worth trying for developers who want to connect a desktop to a coding agent or choose their own model. Check your desktop environment and monitor setup first, and review what data your chosen model provider receives.

**What was checked**

* ✅ confirmed: DeskDive is written in Rust and targets Linux, Windows, and macOS. ([source](https://github.com/lymvista/DeskDive))
* ✅ confirmed: The README describes a stdio MCP server for exposing desktop observation and actions to coding agents. ([source](https://github.com/lymvista/DeskDive))
* 🔸 stated by the tool only: The default direct runtime does not require CUDA, according to the README. ([source](https://github.com/lymvista/DeskDive))
* 👥 reported by users: A commenter asked whether the optional Dexter worker supports AMD GPUs; the author said they had not tested it on AMD. ([source](https://www.reddit.com/r/DeepSeek/comments/1yldqbd/))
* 👥 reported by users: A GNOME Wayland issue reports black screen captures despite the diagnostic tool reporting everything is okay. ([source](https://github.com/lymvista/DeskDive/issues/74))
* 👥 reported by users: A Windows issue reports pointer actions missing their targets on mixed-DPI multi-monitor layouts. ([source](https://github.com/lymvista/DeskDive/issues/70))

**Threads**

* <https://www.reddit.com/r/DeepSeek/comments/1yldqbd/>
* <https://www.reddit.com/r/OpenSourceAI/comments/1yljazu/>
* <https://news.ycombinator.com/item?id=50905062>

Label: Community. A personal repository; no independent article yet. Score 15.04.

---

### 3\. #551 awesome-chatgpt-trading 👥 _Community_

[51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) · 🗓 Created 5 days ago

_Teaches quant trading and provides AI-agent workflows for backtesting and paper trading._

![awesome-chatgpt-trading](images/13.png)

**1.2k stars (+1.2k in 14 days, +1.2k last 7) · 137 forks (+100+)** · in the last 14 days

⚠️ No discussion found on Reddit, Hacker News or X.

**What it is.** A learning resource and trading toolkit by GitHub user bodila, combining a quant-trading course with an AI trading desk. The desk needs Python and either an OpenAI API key or Codex login; paper trading uses Alpaca, while live trading must be enabled separately.

**How it works.** The repository includes a learning map, strategies, prompts, runnable Python backtests, and guides for ChatGPT and Codex. In the trading-desk path, GPT-6.3 Astra proposes a trade, Vibe-Trading backtests it, and a bull/bear committee and judge produce a decision; the default is paper trading on Alpaca.

**Why use it.** It brings beginner learning materials, strategy examples, backtesting, and an AI-agent trading workflow together. For example, run the desk on a stock ticker in dry-run mode to see its steps without making calls.

**What people said.** There were no GitHub issue details or user-comment threads in the supplied inputs. The external listing describes the repository as a course plus AI trading tool and notes that users without comfort installing Python or using a command line may find it unsuitable. The supplied social post repeats the project’s feature claims but also makes an unsupported prediction about agents replacing human traders; there is little actual user feedback here.

**Likes**

* Learning map and 30-day plan
* Runnable backtests and strategy examples
* Paper trading is the default

**Pause**

* Live trading can be enabled
* Requires Python and command-line setup for desk
* No user comments or issue details supplied

**Safety.** The README advertises MIT and CC BY 4.0, while GitHub facts list the license as NOASSERTION, so check the repository’s license files before reuse. Last pushed 2026-12-14; one contributor; no open security issues were supplied. The desk can make API calls and interact with Alpaca for paper trading; live trading is off by default and requires deliberate enabling.

**My take.** It may suit learners who want course materials and a paper-trading agent workflow in one repository. Treat its trade outputs as experimental, and verify the license and live-trading safeguards before using it with real funds.

**What was checked**

* ✅ confirmed: The repository combines quant-trading learning resources with an AI trading desk. ([source](https://github.com/51bodila/awesome-chatgpt-trading))
* 🔸 stated by the tool only: The README describes a trading desk that uses GPT-6.3 Astra, Vibe-Trading, and a bull/bear committee. ([source](https://github.com/51bodila/awesome-chatgpt-trading))
* 🔸 stated by the tool only: The README says paper trading is the default and live trading must be enabled. ([source](https://github.com/51bodila/awesome-chatgpt-trading))
* 👥 reported by users: The external listing says command-line and Python setup may be a barrier for some users. ([source](https://mozhenzhen.com/software/awesome-chatgpt-trading))
* ✅ confirmed: GitHub facts list one contributor and a last push on 2026-12-14\. ([source](https://github.com/51bodila/awesome-chatgpt-trading))
* ✅ confirmed: The repository license is not asserted in GitHub facts, despite README badges describing MIT and CC BY 4.0\. ([source](https://github.com/51bodila/awesome-chatgpt-trading))

**📰 Covered by**

* [mozhenzhen.com](https://mozhenzhen.com/software/awesome-chatgpt-trading) · 2026-12-12

Label: Community. A personal repository; covered by mozhenzhen.com. Score 11.69.

---

### 4\. #552 GPT-code-video-skills 👥 _Community_

[zhenbai123/GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills) · 🗓 Created 5 days ago

_Curated catalog of 662 AI video skills with reverse-engineering scripts._

![GPT-code-video-skills](images/14.png)

**1.1k stars (+1.1k in 14 days, +1.1k last 7) · 132 forks (+100+)** · in the last 14 days

⚠️ No discussion found on Reddit, Hacker News or X.

**What it is.** A Chinese-language knowledge base and skill pack by GitHub user zhenbai123 that organizes 662 open-source AI video tools into 10 categories with bilingual metadata. It includes two zero-dependency Python CLI scripts for local video analysis and skill querying, plus a SKILL.md file for loading into AI coding assistants. Requires only Python 3 and ffmpeg/ffprobe.

**How it works.** The repository is structured as a progressive-disclosure agent skill: users clone it into their AI assistant's skill directory (GPT Codex, Claude, Gemini, etc.) and can then ask natural-language questions to route through 662 catalogued tools. The \`scripts/reverse\_video\_probe.py\` script performs shot detection, keyframe extraction, and generates a \`VIDEO.md\` reverse-engineering template from any input video. The \`scripts/query\_skills.py\` script filters the JSON catalog by category, safety rating, or keyword.

**Why use it.** It solves the fragmentation problem of finding the right open-source video tool for a specific task—promo, explainer, shorts, motion graphics, etc.—by providing a single searchable index with safety ratings and tested benchmarks. The reverse-engineering feature lets users decompose reference videos into reusable prompts or code specifications, avoiding the 're-roll' problem of generative video models. Example: drop a competitor's product video into the probe script to get shot-by-shot storyboards and frame-accurate remake specs.

**What people said.** There was very little user discussion in the issues. The single open issue reports a bug where storyboards miss the ending on videos over 200 seconds, with short shots bleeding tail frames into the next cut—unanswered since December 14\. No comments or threads were found. The 1,062 stars and 132 forks in five days suggest rapid interest but not yet deep community engagement.

**Likes**

* Massive 662-skill catalog with safety ratings
* Zero-dependency local scripts (no pip install)
* Reverse-engineers reference videos to prompts

**Pause**

* Only 1 contributor (owner)
* Unanswered bug on long videos >200s
* Very new: created December 12, 2026

**Safety.** MIT licensed, last commit December 12, 2026, 1 contributor. No open security issues reported. The reverse probe script reads local video files and writes storyboards to disk; it does not call external APIs or access user accounts. The SKILL.md instructs AI assistants to prefer SAFE-rated tools and require human confirmation before running CAUTION-rated scripts.

**My take.** Anyone already using Claude Code, Codex, or similar AI coding assistants to make video content should try this as a structured starting point. The one thing to watch is whether the owner can keep the 662-skill catalog updated as the underlying repositories change or are abandoned.

**What was checked**

* ✅ confirmed: Contains 662 open-source AI video skills in 10 categories ([source](https://github.com/zhenbai123/GPT-code-video-skills))
* ✅ confirmed: Includes reverse-engineering script derived from rea-video ([source](https://github.com/zhenbai123/GPT-code-video-skills))
* 🔸 stated by the tool only: 640 SAFE-rated and 22 CAUTION-rated skills ([source](https://github.com/zhenbai123/GPT-code-video-skills))
* 🔸 stated by the tool only: 16 end-to-end benchmark tests performed ([source](https://github.com/zhenbai123/GPT-code-video-skills))
* 🔸 stated by the tool only: Works with GPT, Claude, Gemini, Muse, Doubao, Qwen, MiniMax ([source](https://github.com/zhenbai123/GPT-code-video-skills))
* 👥 reported by users: Storyboard misses ending on videos over 200 seconds ([source](https://github.com/zhenbai123/GPT-code-video-skills/issues/1))
* ✅ confirmed: Gained 1062 stars in first 5 days ([source](https://github.com/zhenbai123/GPT-code-video-skills))

**📰 Covered by**

* [sina.cn](https://www.sina.cn/news/detail/5376074629251873.html) · 2026-12-14

Label: Community. A personal repository; covered by sina.cn. Score 11.58.

5 more checked tools were left out (fewer stars gained, unverified, disputed or not AI).

## 🧪 What's worth testing

**What's new:** The clever part is where agents run and how they remember. T3 Code keeps agents on your machine but lets you steer them from your phone. Hindsight adds a decision model that routes memory operations, not just stores them. REA connects agents to disassemblers so they reason about binaries with evidence, not guesses.

**If you are…**

* 🧑‍💻 **a developer using multiple coding agents daily** → **t3code** ✅ ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)): Control Claude Code, Codex, and others from one cross-device interface.
* 🖥️ **building persistent agents that need memory across sessions** → **hindsight** ✅ ([hindsightai/hindsight](https://github.com/hindsightai/hindsight)): Agents retain observations and reflect with disposition-aware responses.
* 🔍 **reverse-engineering binaries or competitor apps** → **rea** 👥 ([morluto/rea](https://github.com/morluto/rea)): Agents inspect binaries with evidence from Hopper, Ghidra, or IDA.
* 🎙️ **wanting desktop control by voice on any OS** → **opensky** 👥 ([saadkamal/opensky](https://github.com/saadkamal/opensky)): Free voice-and-text desktop agent running local or cloud models.
* 📐 **turning code into diagrams and explainers** → **archify** 👥 ([tt-a1i/archify](https://github.com/tt-a1i/archify)): Interactive HTML diagrams and walkthroughs from repository analysis.

**Start here:** **t3code** ✅ ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)): It installs as a local server and works with agents you already have and use today.
