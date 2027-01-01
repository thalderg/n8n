# Claim Checks

**A research desk in Telegram: what people are saying about your topics, checked against real sources, every morning.**

Pick a few topics (for example "New discoveries made with AI" or "crypto hacks and exploits"). Every morning Claim Checks reads what people posted about them on Reddit, Hacker News and X, groups the posts into claims, checks each claim against official sources and reliable news, and gives every claim a label: **Corroborated**, **Single source**, **Disputed**, **Unverified** or **Opinion**. You get a short summary in Telegram and a PDF report. Every story keeps a permanent number, so you can dig into it, ask questions about it and look for news on it later. Ask it a question instead of a topic ("what are the best projects at the NEAR hackathon?") and it also looks the answer up on the web, marking each item confirmed, claimed or unverified.

Built with n8n: 13 workflows, one Airtable base, one Postgres database and one Telegram bot.

<!-- SCREENSHOTS TO ADD (coming from the user):
     images/telegram-summary.png  - the morning summary in Telegram
     images/telegram-dig.png      - the card of one story (dig <number>)
     images/telegram-chat.png     - a question and its answer in the story chat
     images/pdf-page-1.png, pdf-page-2.png - the sample PDF report -->

---

## In 30 seconds

1. **You set the topics** in an Airtable table: keyword, daily or weekly, who gets the report. Or you send `search <topic>` to the bot, or a question: `search what are the best projects at the NEAR hackathon?`
2. **Plan:** every topic keeps its own saved search plan: 6 search angles, each with every way people phrase it. The plans refresh by themselves every Monday from what the searches caught. A topic written as a question also gets its answer looked up on the web.
3. **Collect:** Reddit, Hacker News and X are searched for the posts of the last 24 hours (or 7 days); Google Trends adds what people are searching for right now. Only posts with real engagement pass.
4. **Group:** posts about the same thing become one claim. On scheduled runs, a claim that is the same story as one reported in the last 30 days (even told another way) is skipped as "already reported", unless the posts bring a real new development: a new fact from the source, a changed outcome, new numbers, a newly named party or a correction.
5. **Check:** each claim is searched on Google and Venice web search; every page found is read, dated and judged (supports, contradicts or only mentions the claim; official, reliable or other).
6. **Label:** fixed rules, not the model, turn those judgements into one of six labels.
7. **Deliver:** for a question, the answer from the web comes first; then a PDF briefing in Google Drive, a summary in Telegram, an email for weekly runs, and every story saved to a searchable archive with a permanent number.
8. **Ask:** `dig 214` shows a story in full, `update 214` looks for news on it, and any question opens a conversation with a research assistant that knows the story.

---

## The big picture

```mermaid
flowchart TD
    K[("Airtable · Keywords<br/>your topics")] --> WF1["WF1 · Scheduled Entry<br/>every day 07:00"]
    U["You in Telegram<br/>search &lt;topic&gt;"] --> WF2["WF2 · Telegram Bot"]
    WF1 --> WF3["WF3 · Research Pipeline"]
    WF2 --> WF3
    WF3 --> CF["Collect Findings<br/>Reddit · Hacker News · X · Google Trends"]
    WF3 --> AQ["Answer Question<br/>questions: the answer from the web"]
    WF3 --> VS["Verify Story<br/>search, read, judge, label, explain"]
    AQ --> RP["Read Web Pages<br/>direct · Bright Data · scripts"]
    VS --> RP
    WF3 --> OUT["PDF in Google Drive<br/>summary in Telegram<br/>email (weekly runs)"]
    WF3 --> AR[("Postgres · Story archive<br/>permanent story numbers")]
    WF2 --> BC["Bot Commands<br/>list · dig · reports"]
    WF2 --> SC["Story Chat<br/>questions about a story"]
    SC --> FU["Follow Up Story<br/>update &lt;number&gt;"]
    BC --> AR
    SC --> AR
    FU --> AR
```

| Workflow | Started by | Does |
|---|---|---|
| **WF1** Scheduled Entry | every day at 07:00 | reads the active keywords, one run per recipient and mode (`today` every day, `7days` on Mondays) |
| **WF2** Telegram Bot | a message to the bot | allowed chats only; routes commands, searches and questions |
| **WF3** Research Pipeline | WF1 or WF2 | one whole run: plan, collect, group, check, write, deliver, archive |
| **Collect Findings** | WF3: Google Trends once per topic, then once per angle and source | searches one source, keeps the posts with real engagement, filters the rest with a model, saves everything to Airtable |
| **Verify Story** | WF3, once per claim (up to 7 per topic) | finds and reads sources, judges them, gives the label, writes the explainer |
| **Answer Question** | WF3, when a topic is a question | finds the answer on the web and marks each item confirmed, claimed or unverified |
| **Read Web Pages** | Verify Story, Answer Question | reads pages and dates them; blocked pages through Bright Data, once more with the page's scripts run |
| **Ask Venice** | every model step | asks the main model, and a backup model if the first one fails |
| **Report Run Problems** | WF3, at the end | sends ONE alert if a source or a claim failed |
| **Bot Commands** | WF2 | `list`, `dig`, `reports`, `provide`, the pinned how-to |
| **Story Chat** | WF2 | the research assistant: answers questions about a story, saves or forgets conversations |
| **Follow Up Story** | Story Chat (`update`) | looks for reliable news published after the story and saves it as an update |
| **Clean Old Records** | every day at 06:30, or by hand | deletes Airtable rows no workflow reads any more, to stay under the Free plan's 1,000 records |
| **Plan Topic** | WF3 (a topic without a plan), Manage Topics, Refresh Topic Plans | writes the search plan of one topic and checks it by fixed rules; one more try with the backup model if the check fails |
| **Manage Topics** | WF2 | the topic commands: `list ds`, `add`, `update`, `on`, `off` |
| **Refresh Topic Plans** | every Monday at 06:15, or by hand | refreshes every topic's plan from last week's posts and tells you in Telegram what changed |

---

## What you set: the Keywords table

The scheduled topics live in one Airtable table. One row per topic:

| keyword | active | mode | recipient | plan | plan_updated |
|---|---|---|---|---|---|
| New discovery and breakthrough made using AI and LLM | ✅ | today | you@example.com | (written by the workflows) | 2026-11-26 |
| crypto hacks and exploits | ✅ | today | you@example.com | (written by the workflows) | 2026-11-26 |
| AI regulation in the EU | ✅ | 7days | team@example.com | (written by the workflows) | 2026-11-26 |

- **mode `today`** runs every day at 07:00 and looks at the last 24 hours. **mode `7days`** runs on Mondays and looks at the last 7 days. Hacker News moves slowly, so daily runs read it over 48 hours (and say so on a claim found only there); weekly runs read 7 days. Posts older than the window are never used.
- Topics with the same recipient and mode go into **one run and one report**.
- **active** off = paused, nothing deleted.
- **plan** and **plan_updated** are written by the workflows: the topic's 6 search angles and when they last changed. You never fill them in.
- **recipient** gets the PDF of weekly runs by email; the Telegram summary goes to the chat paired with that email in WF3's settings.

Topics can be broad or narrow and written in plain words: "Plan Topic" turns them into proper searches (next section). You can manage them from the bot too: `list ds` (daily) or `list ws` (weekly) shows them numbered, ON or OFF, with their angles; `add ds "topic"`, `update ds 2 "new topic"`, `off ds 2` and `on ds 2` change them. From the bot, `search <topic>` starts a one-off run on anything, with no row needed.

---

## How a run works

```mermaid
flowchart LR
    A["Saved plan: 6 angles per topic<br/>(refreshed every Monday)"] --> B["Google Trends<br/>once per topic, 7-day runs only"]
    B --> C["Reddit · Hacker News · X<br/>per angle"]
    C --> D["Keep posts with<br/>real engagement"]
    D --> E["Filter<br/>(model)"]
    E --> Q{"Topic is a<br/>question?"}
    Q -- yes --> QA["Answer from the web<br/>(Answer Question)"]
    QA --> F
    Q -- no --> F["Group into claims<br/>(model)"]
    F --> G["Verify the top 5 claims<br/>of each topic (Verify Story)"]
    G --> H["Write the briefing<br/>(model)"]
    H --> I["PDF · Telegram ·<br/>email · archive"]
```

A run with two topics takes about 20-30 minutes (29.5 in the test of 18 Nov: 69 posts kept and 10 claims checked, each check 1-3 minutes). Model and search costs grow with the number of topics, since each one gets its own 6 angles and up to 7 checks; a question adds 2 model calls, 6 Google searches and up to 8 page reads.

---

## The clever parts

### 1. Complete searches: word groups, not phrases

A search for one phrase finds only the posts that use those exact words. People write about the same event in many ways: "hacked", "drained", "exploit", "$15M stolen". So the planner never writes a phrase. For each angle it writes **2-3 word groups**, each one idea in all its common wordings, and a post is found when it contains **one word from every group**.

```mermaid
flowchart LR
    T["Topic<br/>crypto hacks and exploits"] --> P["Planner"]
    P --> G1["Group 1 · the subject<br/>crypto, DeFi, exchange, protocol,<br/>bridge, wallet, token, BTC, ETH"]
    P --> G2["Group 2 · the event, every word form<br/>hack, hacks, hacked, hacker, hackers,<br/>attack, attacks, backdoor, backdoored,<br/>exploit, exploited, drained, stolen"]
    G1 --> Q1["X and Reddit<br/>(crypto OR DeFi OR …) (hack OR drained OR …)"]
    G2 --> Q1
    G1 --> Q2["Hacker News (no OR)<br/>every word as an optional word,<br/>best matches first"]
    G2 --> Q2
```

The **first angle of every topic is its wide angle** ("All news on crypto hacks and exploits"), so a post the narrower angles miss is still found. The engagement minimums and the model filter keep the wider searches clean.

**Every word form, because X matches whole words.** A post that says "hackers backdoored crypto teams" contains none of "hack, hacked, exploit…": X does not match "hackers" to "hack". The planner writes each form as its own word (hack, hacks, hacked, hacker, hackers; attack, attacks; backdoor, backdoored). X also returns only 20 posts per search, ranked by engagement, so the day's biggest story fills them; the main query therefore runs twice, by engagement (**Top**) and by time (**Latest**), and a newer post with fewer likes still gets in. (Found on 18 Nov: the story of North Korean hackers backdooring crypto teams through a Claude Code config file was on X with 78 likes and never reached the top 20.)

**Each angle adds new posts.** Up to 12 posts per source go to the filter; posts another angle already kept, or reported in the last 7 days, are removed first; then the best are kept, up to 5 Reddit, 4 Hacker News and 5 X posts per angle. The filter judges a post against the **topic**, not the angle, so a crypto-skimmer attack is not dropped for being "not a bridge hack".

Why it matters: with one phrase per angle, X returned 0-5 posts per crypto search and a $15.5M exchange hack slipped through. With word groups the same run returned 20 posts per search, found 78 mentions of the hack and checked it as a claim.

### 2. Every topic gets its own searches and checks

The limits are per topic: each topic gets 6 angles and its 7 most impactful claims are checked. With one shared limit, a busy topic (a big hack) took the searches and checks of a quiet one (AI research), which then got 2 narrow angles and almost no stories.

**Each topic keeps its own plan, and the plan learns.** Planning all topics in one model call every morning dropped whole topics on three days of one week. Now each topic's plan is written once, checked by fixed rules (a wide angle first, at least 4 usable angles, no one-letter words), and saved. Every Monday "Refresh Topic Plans" looks at what each angle caught last week: angles that found posts stay, angles that found nothing are replaced, and a sub-topic that only the wide angle kept finding gets its own angle. You get one Telegram message with what changed. A plan that fails the check is never used: the model gets one more try with the backup model, and the old plan stays if that fails too.

### 3. Yesterday's story is not today's news

Hacker News used to be searched over 7 days even for daily runs, and a fresh article can be about an old event, so a daily report could present a week-old story as news (it did: a model release of 12 Nov in the report of 18 Nov). Now every checked claim gets the date it **first appeared**: the earliest date of its posts and of the pages that back it. If that is before the run's window:

- the model must name a **new fact** about the event (a new figure, decision, ruling, seizure, result, release, a statement by the party involved), with its date and the page that reports it. New coverage, a social post, commentary or a recap is not new;
- code then checks it: the fact's date and the page's own date must be inside the window, the page must have been read, and it must not be a social platform;
- **nothing new:** the story is left out of the report, the Telegram summary and the archive, and the PDF footer lists it under "Earlier news with nothing new";
- **something new:** it is reported as **"Update on news first seen 12 Nov: …"**, never as a new event.

```mermaid
flowchart LR
    C["Checked claim"] --> D{"First appeared<br/>inside the window?"}
    D -- yes --> N["Today's news"]
    D -- no --> F{"A new fact,<br/>dated inside the window,<br/>on a page that was read?"}
    F -- yes --> U["Reported as<br/>'Update on news first seen …'"]
    F -- no --> O["Left out<br/>(listed in the footer)"]
```

In a test on 18 Nov this left out a CERN result of 9 Nov, a claim about a Maya site of 12 Nov and an FBI seizure of 12 Nov, and kept an LLM benchmark of July as an update, because its author published new results on 17 Nov.

**Only today's news, the most important first.** Posts published before the run's window are never used. The grouping model gives every claim an impact score from 1 to 10: how much it matters for people in general (safety, health, money, rights, many people affected); rumours, opinions and self-promotion score low. Each topic's 7 highest scores are checked. **Nothing fresh is thrown away:** every claim over the check limit is listed, highest impact first, under "Also discussed (not checked)" with its first post, in the PDF, in the Telegram summary (up to 8) and in the saved briefing.

### 4. A question gets an answer, not just a check

Posts rarely hold the answer to a question such as "what are the best projects at the NEAR hackathon?": the organiser's project list, results pages and coverage do. When a topic starts with a question word or ends with "?", the planner aims its angles at the answer, and **Answer Question** writes 3 Google queries (the official source, the answer in people's words, coverage), reads up to 8 pages and lists the answers. Each one is marked **confirmed** (the organiser, an official source or a news outlet says it), **claimed** (only its own team says it) or **unverified** (blogs, forums, a search snippet), with dated links. The answer opens the PDF and the Telegram summary; the posts are still checked as usual.

```mermaid
flowchart LR
    Q["Topic is a question"] --> P["3 Google queries<br/>(model)"]
    P --> G["Google results<br/>last month, then any date"]
    G --> R["Read up to 8 pages<br/>(Read Web Pages)"]
    R --> A["Answer from the pages only<br/>confirmed · claimed · unverified"]
    A --> O["Answer first in the PDF<br/>and the Telegram summary"]
```

### 5. Google Trends with a short term

Google Trends has no data for long phrases, so each topic's wide angle gets a 1-2 word **Trends term** ("crypto hack", "drug discovery"). The rising searches around it are offered to a small model that keeps at most 2 that really belong to the topic ("crypto hack north korea" stays, "blooket join" goes). Those terms become extra searches for the run.

**Only for 7-day searches.** Google Trends is asked only on Monday's weekly run and on searches from the bot, never on the daily run: over 16 runs in November a 1-day window gave rising searches only 3 times, all weak, while using most of SerpApi's free monthly allowance. The word groups already cover the ways people write about a topic.

### 6. The label comes from rules, not from the model

The model only judges each page: does it **support**, **contradict** or **only mention** the claim, and is it **official**, a **reliable outlet** (an editable list of newsrooms) or **other**. Then fixed rules give the label:

| Label | Rule |
|---|---|
| **Corroborated** ✅✅ | 2+ sources support it, at least one official or reliable, plus independent confirmation (one reliable outlet, or two other separate sites); nothing trustworthy contradicts it |
| **Official** ✅ | only official sources say it so far (the subject's own site, its own account, its press release, the paper or the regulator): the usual label on the day of a release, a deal or a decision |
| **Single source** | exactly one supporting source, a reliable outlet |
| **Disputed** | an official or reliable source contradicts it |
| **Unverified** | a checkable claim with no trustworthy support |
| **Opinion** | a view, not a checkable fact; picks, rankings, price targets, predictions and buy or hold advice from posters are views |

Pages are counted as **sources**, not pages: pages on one site, or pages with the same article text (copies of one press release), count once. Links on the platforms where the story was found (Reddit, Hacker News, X), Facebook and Instagram posts, and copies of the original post never count as evidence, except a post on the subject's own account, which is official. An old event comes back as an update only with a new fact (something the subject shipped, launched, signed or decided), never for an advert or a recap of its past work.

```mermaid
flowchart TD
    C["Claim"] --> S1["State the claim<br/>+ checkable or opinion"]
    S1 --> S2["Search: Google (recent first,<br/>then without a date limit)<br/>+ Venice web search"]
    S2 --> S3["Read each page<br/>blocked? Bright Data,<br/>then once more with scripts"]
    S3 --> S4["Date each page<br/>recent or background"]
    S4 --> S5["Judge each page<br/>stance + tier (model)"]
    S5 --> S6["Label by fixed rules"]
    S6 --> S7["Write the explainer<br/>(model, facts only from the pages)"]
```

### 7. Every source has a date; old pages are marked "background"

Each page gets its publication date from its own metadata, else from its address, else from Google's date; never guessed from the text. A page older than the run's window (7 days for a daily run, 30 for a weekly one) is shown as **background**, and the writers may use it only as earlier context, never as the news. Google is searched for recent pages first, so fresh coverage comes before old articles about the same subject.

### 8. Pages that block automated reading

Every page is first read directly. Only a page that refuses (blocked, rate-limited, empty) is read again through **Bright Data's Web Unlocker**. Some pages load their text with scripts (an official blog, for example), so the unlocker returns an empty shell: those get **one more try with `render`**, where Bright Data runs the page's scripts first. It is slower, so it is used only for pages still without text, and never for video or LinkedIn pages. A page that still cannot be read is listed as blocked, so you can open it yourself, but it never counts. One shared workflow, "Read Web Pages", does this for both the claim checks and the answers.

```mermaid
flowchart LR
    P["Page"] --> D{"Read directly:<br/>real text?"}
    D -- yes --> OK["Read<br/>+ its date"]
    D -- no --> U{"Bright Data<br/>Web Unlocker:<br/>real text?"}
    U -- yes --> OK
    U -- no --> R{"Video or<br/>LinkedIn?"}
    R -- no --> RS{"Bright Data again,<br/>page scripts run:<br/>real text?"}
    RS -- yes --> OK
    RS -- no --> B["Blocked<br/>listed, never counted"]
    R -- yes --> B
```

### 9. One story, one number, forever

Every checked claim is saved to the story archive with a **permanent story number**: story 214 is the same story in the morning summary, in `list`, `dig` and `update`, at any time. When a later run finds a post (or the article a post links to) that an archived story already has, or cites the exact same official or supporting source page, it is the **same story**: it keeps its number, gets the new label, and a dated "checked again" entry is added to its history. Stories are never merged on a guess.

### 10. A conversation about each story

After `dig` or `update`, any message is a question about that story. The answer comes from a reasoning model (Kimi K2.6 on Venice, with a backup model) that can search the web, read pages, search the archive with read-only SQL and look up the run records. Its order of trust: the checked story and its updates first, then your saved conversations, then fresh web results; a fresh source that contradicts the story is shown with both sides. It never presents another post as the story's original post.

Nothing is saved automatically. `save` keeps a summary of the conversation, `close` saves and ends it, `forget` drops it. Replying to any old message brings that conversation back, with its story.

### 11. Built to survive failures

- Every model call goes through **Ask Venice**: the main model, then a backup model if the first fails or returns broken output.
- A source that fails does not stop the run: the report says which source failed.
- **No silent failures:** see the next part.
- **One alert per run** (Report Run Problems), not one per failure.


### 12. No silent failures

A report that quietly misses a source looks exactly like a good one, so every failure is named:

- A source that is down (a service error, a network drop) does not stop its search: "Collect Findings" returns **failed** with the error, the run goes on with the other sources, and the alert and the PDF footer say which source, for which angle, and why (for example `X for "All news on crypto hacks and exploits" failed: getaddrinfo ENOTFOUND …`). When only some searches of a source fail, the alert says how many, and the rest are used.
- n8n itself can lose the results of a whole step when one sub-workflow fails inside it (it hands back its inputs instead). The run checks that every result has a status; if results are missing, it says so ("results of 6 of 6 source calls lost") instead of looking clean.
- A question that could not be answered, and a claim that could not be checked, are listed the same way.

```mermaid
flowchart LR
    S["Source search"] --> F{"Failed?"}
    F -- no --> R["Posts kept"]
    F -- yes --> E["Result: failed + error"]
    R --> C["WF3 checks every result<br/>has a status"]
    E --> C
    C -- "failed" --> A["Named in the ONE alert<br/>and the PDF footer"]
    C -- "status missing" --> L["'Results lost' line<br/>in the alert"]
```
---

## The Telegram bot

Commands work with or without a symbol in front: `search`, `/search` and `#search` are the same.

| You send | What happens |
|---|---|
| `/start` or `help` | the how-to message, pinned in the chat |
| `search <topic>` | a run on that topic (last 7 days; add "today" for the last 24 hours). The summary and the PDF link arrive when it is done |
| `search <question>` | the same run, plus an answer from the web at the top of the summary and the PDF, e.g. `search what are the most revolutionary projects submitted to the NEAR hackathon?` |
| `list` | the stories of the last 7 days, by day: number, label, title |
| `list <dates>` | the stories in a date range, e.g. `list 13 October - 21 October 2026` (dates read by fixed rules, not a model) |
| `list ds` / `list ws` | your daily (ds) or weekly (ws) topics, numbered, each ON or OFF, with its search angles |
| `add ds "topic"`, `update ds 2 "new topic"` | a new topic, or topic 2 replaced; both get a fresh search plan and are ON (`create` = add, `change` = update) |
| `off ds 2`, `on ds 2` | stop topic 2 or start it again; nothing is deleted (`remove` and `stop` = off) |
| `dig <number>` or `dig <words>` | the full story: where it came from (the original posts, with dates), what happened, what is confirmed and what is not, why it matters, every source with its date, every update, your saved conversations |
| `update <number>` | looks for reliable news published since the story or its last update, and saves what it finds |
| `reports` | the reports of the last 14 days; a number alone opens one |
| `provide`, `provide-all` | the summary or the full version of a report |
| `tools` | runs Tool Radar now; the cards come to this chat, the PDF by email |
| `save`, `close`, `forget` | keep or drop the current conversation |
| anything else | a question in the current conversation |

Only the chat ids listed in WF2's settings can use the bot; any other chat is ignored.

<!-- images/telegram-dig.png and images/telegram-chat.png go here -->

---

## The report

One PDF per run, saved in a Google Drive folder:

- a short front page that explains the labels and lists the topics, the window and the search terms used (Google Trends terms included);
- for a question, the **Answer** first: a direct answer, then each item (a project, a team, a reason) with its status (confirmed, claimed by its team, unverified) and its dated links, and what could not be found;
- the **briefing**, by topic, with the label next to each statement, and "the other side" for each topic;
- one entry per story: its number, label, where it came from (the original posts first, with author and date), what happened, what is confirmed and what is not, why it matters, the open question, and every source with its date;
- the numbered source list, and a footer with the sources that returned nothing or failed, each failure with its error.

<!-- images/pdf-page-1.png and images/pdf-page-2.png go here -->

---

## Tool Radar (weekly AI tools)

A second weekly report, built from the same parts. Every Monday at 07:00, or when you send `tools` to the bot, **Tool Radar** reports the AI tools growing fastest on GitHub (most stars gained) in the last 14 days: Claude skills and plugins, MCP servers, agents, apps and dev tools, guides and learning repositories. Being new does not count; stars gained do.

1. **Posts.** 15 Collect Findings calls (5 angles × Reddit, Hacker News, X) over 14 days, plus candidates from GitHub: two searches without a topic filter (repositories created in the last 60 days, top 100 by stars, and in the last 7 days, top 200; only those with AI words in name, description or topics) and GitHub Trending this week, any age (the main page and 6 language pages; there is no API, the HTML node reads the pages). GitHub search cannot sort by stars gained, so it finds young fast repositories (their total stars are their recent growth); Trending, GitHub's own ranking by stars gained this week, brings older fast growers. None of the sources ranks anything: the star history of every candidate decides (step 3).
2. **Tools.** The model lists the tools the posts name. A tool named without a link gets a GitHub search by name and is kept only on an exact name match, never guessed. One entry per repository.
3. **Pick.** Each repository is read once, with its star history (free GitHub API), so the run knows every candidate's 14-day growth before it spends anything on checks. A tool from last week's report comes back only when it gained more stars since then than in its 7 days before: the run is weekly on a 14-day window, so without this one star spike would count twice. The 14 with the most stars gained are checked, plus up to 5 repositories created in the last 7 days with at least 200 stars (most stars gained first). Only Monday runs count as "last week's report": a run started with the bot command `tools` gets the run id `TR-BOT-…`, is saved as history, and is ignored by this rule, so testing during the week never hides a tool from Monday (user, 2026-12-10).
4. **Check Tool** (one call per tool): GitHub numbers (stars gained per day from GitHub's star history, forks, releases, top issues, README, contributors), up to 2 Reddit and 2 Hacker News threads, Google articles of the last month (directories, listings and auto-generated repository pages never count), the card, and the label and score by fixed rules.
5. **Two lists.** 🔥 **Top 10 growing**: Official and Community tools of any age, most stars gained in the last 14 days, each tool labelled ✅ **Official** (an organisation whose domain GitHub shows as verified, or whose repository homepage is on its own site; npm, PyPI and GitHub Pages never count) or 👥 **Community** (everyone else). 🚀 **Top 5 born this week**: tools created in the last 7 days with at least 200 stars, most stars gained in the last 7 days first; a tool already in the top 10 gets a short "also in" entry, not a second card. Every card shows the repository's age (🗓 Created N days ago): an old repository that still grows fast is news too. Independent articles show on the card as a 📰 **Covered by** line. Unverified (missing, archived, no README, signs of bought stars), Disputed and Not AI tools are left out. Inside each PDF card every statement is marked: confirmed, stated by the tool only, reported by users, not confirmed, contradicted.
6. **Output.** A detailed PDF by email and short cards in Telegram. Listed tools are saved in the story archive with a number, so `dig <number>` and questions work like for any story. Every checked tool gets a row in `claim_checks.tool_snapshots`.

Rank: stars gained in 14 days. A score (stars gained, discussion, articles, forks, each on a log scale) only breaks ties. The label never comes from the model.

---

## Weekly Summaries (what the week means)

Every Tuesday at 08:00, **Weekly Summaries** turns the week's checked news into at most 5 topic summaries. Related stories become one topic: an OpenAI drug result and an Anthropic Alzheimer trial are both "AI in drug discovery".

1. **Only confirmed news.** A story is used only when it has an official source (the organisation itself, the paper or a regulator). Opinions count only from X accounts with at least 100,000 followers, and they are shown as opinions, never as facts.
2. **Grouped into topics.** One model call groups the stories; a topic that continues one of the last 4 weeks keeps its name, so the weeks link up.
3. **Where the topic stands now.** For each topic, a Google search reads up to 8 pages. The model lists the facts and marks every page official or not; code keeps only facts that an official page states.
4. **One summary per topic:** This week (a dated timeline with story numbers, so `dig N` works), How it connects (to the last 4 weeks' summaries), Where it stands now, and big-account opinions.
5. **One mark: ✅** = an official source. A topic is sent only with at least one ✅. PDF by email, a short Telegram version, one row per topic in the archive for the next weeks.

## Where the data lives

```mermaid
flowchart LR
    subgraph AT["Airtable · working data of each run"]
        KW["Keywords"]
        RU["Runs"]
        FI["Findings<br/>every kept post"]
        CL["Clusters<br/>every claim with its evidence"]
    end
    subgraph PG["Postgres · the story archive"]
        ST["stories"]
        UP["story_updates"]
        CO["story_conversations"]
        EX["conversation_exchanges"]
        ME["conversation_messages"]
    end
    RU --> ST
    CL --> ST
    ST --> UP
    ST --> CO
    CO --> EX
    CO --> ME
```

**Airtable** keeps the working data of each run, readable by a person: the topics, each run, every post kept and every claim with its evidence. You can open it and see why a post was dropped.

**Airtable stays small, on the Free plan.** Its Free plan allows 1,000 records per base, and a run with two topics saves about 95 rows. **Clean Old Records** runs every day at 06:30, before the morning run, and deletes the rows no workflow reads any more; the archive in Postgres keeps everything that lasts:

| Rows | Kept for | Why that long |
|---|---|---|
| dropped posts | not saved | nothing reads them after the run (since 18 Nov) |
| kept posts | 7 days | the "already reported" check looks back 7 days |
| Clusters (claims) | 14 days | the bot's `reports` list goes back 14 days |
| Runs | 14 days | same |
| Keywords | always | your topics |

That holds the base at about 500 rows with two daily topics (room for about four). The days are settings; `count_only` shows what would be deleted without deleting. It finds old rows page by page and deletes 10 per request, 4 requests a second (Airtable allows 5), each table in its own execution (the workflow calls its own block), so it scales with the data. Deleted rows go to Airtable's trash.

**Postgres** keeps the **story archive**: what the bot reads and what lasts.

| Table | One row per | What it is for |
|---|---|---|
| `stories` | checked story | the permanent number, label, claim, explainer, sources with their dates, the original posts, the PDF link; a full-text index (title, claim, summary, keywords, search words, explainer) so `dig <words>` finds a story by its words |
| `story_updates` | follow-up or "checked again" | the story's history, shown by `dig` |
| `story_conversations` | conversation with the bot | which story it is about, whether it is the active one, the saved summary |
| `conversation_exchanges` | question and answer | the conversation itself, so a later question has its context |
| `conversation_messages` | Telegram message | links each message to its conversation, so replying to an old message continues it |

Why Postgres and not more Airtable tables: the archive grows every day and is searched with SQL (word search, date ranges, a story's whole history in one query), and the chat agent searches it with **read-only SQL** through its own login (`cc_reader`), which can read the archive and nothing else.

---

## Setup

### 1. Airtable

Create a base with four tables. Field names exactly as written (snake_case); select options as listed.

| Table | Fields |
|---|---|
| **Keywords** | keyword (text), active (checkbox), mode (single select: today, 7days), recipient (email), plan (long text), plan_updated (date with time) |
| **Runs** | run_id (text), started_at (date-time), status (single select: started, collecting, merging, verifying, delivered, failed), keywords (long text), mode (single select: today, 7days), recipient (email), pdf_link (url), last_opened_at (date-time), briefing (long text) |
| **Findings** | title (text), run_id (text), angle (text), source (single select: reddit, hacker_news, x), url (url), linked_url (url), published_at (date-time), summary (long text), kept (checkbox), drop_reason (text), cluster_id (text) |
| **Clusters** | title (text), run_id (text), cluster_id (text), sources (multiple select: reddit, hacker_news, x), independent_domains (number), label (single select: Corroborated, Official, Single source, Disputed, Unverified, Opinion), official_links (long text), supporting_links (long text), evidence (long text), reason (long text), gist (long text), explainer (long text), story_number (number, 0 decimals) |

### 2. Postgres: the story archive

Any Postgres works; the commands below are for Postgres in Docker. The script `database/claim-checks-database.sql` creates the `claim_checks` schema with its five tables, keys and indexes (the same layout as the running system), and the read-only login `cc_reader`. It runs in one transaction: all or nothing.

Find your container and database (the database your n8n Postgres credential uses):

```bash
docker ps --format '{{.Names}}' | grep -i postgres
```

Create the tables (replace `n8n-postgres` and `n8n_memory` with your container and database):

```bash
docker exec -i n8n-postgres psql -U "$(docker exec n8n-postgres printenv POSTGRES_USER)" -d n8n_memory -v ON_ERROR_STOP=1 < database/claim-checks-database.sql
```

Give the read-only login a password (you type it twice, hidden):

```bash
docker exec -it n8n-postgres psql -U "$(docker exec n8n-postgres printenv POSTGRES_USER)" -d n8n_memory -c "\password cc_reader"
```

Check that the five tables exist:

```bash
docker exec n8n-postgres psql -U "$(docker exec n8n-postgres printenv POSTGRES_USER)" -d n8n_memory -c "\dt claim_checks.*"
```

Back up the database first if it already holds other data:

```bash
docker exec n8n-postgres pg_dump -U "$(docker exec n8n-postgres printenv POSTGRES_USER)" -d n8n_memory > backup-before-claim-checks.sql
```

### 3. Credentials

| Credential (n8n type) | Used by |
|---|---|
| Airtable Personal Access Token | every Airtable call |
| Postgres (owner login) | saving and reading the archive |
| Postgres (`cc_reader`, the password from step 2) | the chat agent's read-only archive search |
| Telegram (a new bot from @BotFather) | WF2, summaries, alerts |
| OpenAI API pointed at Venice (`https://api.venice.ai/api/v1`) | every model step (Ask Venice) and the chat agent |
| SerpApi | Google Trends |
| Header Auth `x-api-key` (ScrapeCreators) | Reddit search |
| Header Auth `x-api-key` (twitterapi.io; closed on 19 December 2026, so the X search of the public version no longer works) | X search |
| Header Auth `X-API-KEY` (Serper) | Google search in Verify Story, Follow Up Story and the chat |
| Header Auth `Authorization: Bearer …` (Bright Data) | reading blocked pages (Web Unlocker zone) |
| Google Drive OAuth2 | the PDF report |
| Gmail OAuth2 | the weekly email |
| GitHub API (a read-only token for public repositories) | Tool Radar and Check Tool |

Hacker News needs no key.

### 4. Import and link the workflows

Import the sixteen JSON files. Every node that calls another workflow is named `… (via <Workflow Name>)`: open each one and choose that workflow from the list (imported workflows get new ids). In the settings of each called workflow, "This workflow can be called by" lists its callers: add the new ids of its callers there.

### 5. Placeholders

| Placeholder | Where | What to put |
|---|---|---|
| `REPLACE_WITH_YOUR_CREDENTIAL_ID` | every credentialed node | pick your credential in the node |
| `YOUR_AIRTABLE_BASE_ID` | every Airtable call | the `app…` id from your base's URL |
| `YOUR_AIRTABLE_KEYWORDS_TABLE_ID`, `..._RUNS_...`, `..._FINDINGS_...`, `..._CLUSTERS_...` | the Airtable calls | each table's `tbl…` id from its URL |
| `YOUR_DRIVE_REPORTS_FOLDER_ID` | WF3 Store Settings | the Drive folder for the PDFs: `.../folders/THIS_PART` |
| `YOUR_TELEGRAM_CHAT_ID` and `you@example.com` | WF2 Store Settings (`allowed_chats`), WF3 Store Settings (`recipient_chats`) | your chat id and the email paired with it; add one pair per person |
| `mcp_unlocker` | Store Settings of Verify Story, Follow Up Story and Story Chat | the name of your Bright Data Web Unlocker zone |
| `YOUR_ERROR_WORKFLOW_ID` | workflow settings → Error workflow, in 7 of the 10 workflows | your error handler (for example the [Error Handling](../error-handling/) system), or leave it empty. Collect Findings, Verify Story and Ask Venice have none on purpose: their failures are reported once by the run (Report Run Problems) |

### 6. Start

1. Activate WF2 and send `/start` to the bot: the how-to message is pinned.
2. Send `search <any topic> today` for a first run.
3. Add your topics to Keywords and activate WF1 for the daily runs.

---

## Settings you may want to change

| Setting | Where | Default |
|---|---|---|
| reliable outlets (the newsroom list) | Verify Story · Store Settings | Reuters, AP, BBC, Guardian, NYT, FT, Bloomberg, The Verge, TechCrunch, Nature, Science and others |
| angles per topic | WF3 · Store Settings `max_angles` | 6 |
| claims checked per topic | WF3 · Store Settings `max_verify` | 7 |
| pages read for an answer | Answer Question · Store Settings `max_pages` | 8 |
| days Airtable rows are kept | Clean Old Records · Store Settings | dropped posts 1, kept posts 7, Clusters 14, Runs 14 |
| posts kept per angle | Collect Findings · Store Settings | Reddit 5, Hacker News 4, X 5 (from a pool of 12 per source) |
| engagement minimums | Collect Findings · Store Settings | Reddit score 20 and 5 comments (daily), X 50 likes and 2 reposts (daily); doubled for weekly runs |
| pages read per claim | Verify Story · Store Settings `max_candidates` | 8 |
| tools checked, top list, rising list | Tool Radar · Store Settings `max_checks`, `top_size`, `list_size` | 14, 10, 5 |
| Born this week: age, extra checks (minimum stars: `min_new_repo_stars`, 200) | Tool Radar · Store Settings `rising_days`, `rising_checks` | 7, 5 |
| Candidates: search age, candidates, Trending languages | Tool Radar · Store Settings `new_repo_days`, `max_candidates`, `trending_languages` | 60, 120, python typescript rust go javascript jupyter-notebook |
| sites that never count as articles | Check Tool · Store Settings `directory_domains` | deepwiki, alternatives sites, MCP and skill directories and others |

---

## Known limits

- **Only what people discuss.** A story nobody posts about with some engagement is not found; that is the point (what people talk about), but it means quiet official news can be missed.
- **A run is a snapshot.** News that breaks after the 07:00 run is found by the next run, or by `search` in the bot.
- **Some pages cannot be read or dated**: Facebook and Instagram posts, and a few publishers that block even the unlocker. They are listed, never counted.
- **One question per run.** If several topics of one run are questions, only the first gets an answer from the web; the others are searched as topics.
- **Tool Radar sees GitHub tools only.** A tool without a public repository is not checked.
- **Labels describe the sources, not the truth.** "Corroborated" means independent trustworthy sources back the claim at the time of the run.

---

## What is public, what is private

The JSON files and the database file in this folder are the version of **8 December 2026**. They stay public under the MIT licence below, and they run as described in [Setup](#setup).

Changes made after that date are described in this README, but their workflow files are **private**. They are available on request (send me a message). Today that covers:

| Change (9 December 2026) | In the public files? |
|---|---|
| Tool Radar picks the 14 fastest-growing tools by reading every candidate's star history first | No: the public version picks by posts and total stars |
| 🔥 Top 10 growing: Official and Community in one list, any age | No: the public version has one list for Official or Corroborated and one for Community |
| 🚀 Top 5 born this week: repositories created in the last 7 days | No |
| 🗓 The age of the repository on every card | No |
| Stricter Official rule (a verified domain, or a homepage on the organisation's own site) and the 📰 Covered by line instead of the Corroborated label for tools | No |
| Directories and Google links never count as articles about a tool | No |
| Candidate search without topics (60 and 7 days, AI words only) and 6 more GitHub Trending pages (10 December 2026) | No: the public version searches 5 topics and reads one Trending page |
| Runs started with `tools` never count for the repeat rule; only Monday runs do (10 December 2026) | No |
| Weekly Summaries: weekly topic summaries from official sources, linked to past weeks (10 December 2026) | No |
| Airtable replaced by Postgres: the topics, runs, posts and claims are four tables in the same Postgres database as the story archive, so no Airtable account or Free-plan limit is needed (17 December 2026) | No: the public version keeps them in Airtable, set up as in [Setup](#setup) |
| X posts and follower counts read through ScrapeCreators, because twitterapi.io closed (21 December 2026) | No: the public version still calls twitterapi.io, so its X search fails; the other sources work |
| An answer filled with placeholder values goes to the backup model, and a nearly empty tool card is never published (21 December 2026) | No |
| Weekly posts pass on one points score instead of separate like, repost and bookmark limits (28 December 2026) | No |
| "What people said" on a tool card gives connected feedback from real users, or is left out (1 January 2027) | No |

Everything else in this README (the daily research desk, the story archive, the bot, the story chat) is in the public files.

## Files

| File | What it is |
|---|---|
| `wf1-scheduled-entry.json` | WF1 · Scheduled Entry: the daily and Monday runs from the Keywords table |
| `wf2-telegram-bot.json` | WF2 · Telegram Bot: allowed chats, commands, searches, questions |
| `wf3-research-pipeline.json` | WF3 · Research Pipeline: one whole run |
| `service-collect-findings.json` | Collect Findings: one source for one angle |
| `service-verify-story.json` | Verify Story: sources, judgement, label and explainer for one claim |
| `service-ask-venice.json` | Ask Venice: every model call, with a backup model |
| `service-report-run-problems.json` | Report Run Problems: one alert per run |
| `service-bot-commands.json` | Bot Commands: list, dig, reports, provide, help |
| `agent-story-chat.json` | Story Chat: the research assistant and its saved conversations |
| `service-follow-up-story.json` | Follow Up Story: `update`, news since the story |
| `service-answer-question.json` | Answer Question: the answer to a question topic, from the web |
| `service-read-web-pages.json` | Read Web Pages: page text and dates, Bright Data for blocked pages |
| `wf-clean-old-records.json` | Clean Old Records: daily Airtable cleanup (schedule or by hand) |
| `wf-tool-radar-weekly-run.json` | Tool Radar · Weekly Run: the Monday AI tools report |
| `service-check-tool.json` | Check Tool: GitHub numbers, threads, articles, card, label and score for one tool |
| `database/claim-checks-database.sql` | the Postgres tables of the story archive and the read-only login (8 December 2026 version) |
| `images/` | screenshots |

## License

[MIT](LICENSE), for the public files in this folder (the 8 December 2026 version). You may use, change and share these workflows, also for paid work. The later private versions are not covered by this licence. They come as is, with no warranty.
