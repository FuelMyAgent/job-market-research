# Job Market Research: Job Search, Hiring & Salary Data

Search open jobs, check what a company is hiring for, and benchmark pay from your AI agent. Ask for a role in a city, a country or remote, and get the postings from the right job board with pay, company, work mode, posting date and link. See every open role on a company's Greenhouse or Ashby careers board, grouped by department and location, with its Glassdoor and Blind ratings. Get published pay ranges and hiring demand for a role and region (top employers, skills asked for, remote share), save a search as a digest that shows only new postings next time, and find edX courses for the skills a role asks for. The plugin covers **13 job boards** (Dice, Glassdoor, StepStone, Werk.nl, InfoJobs, No Fluff Jobs, JustJoin.it, Djinni, Naukri, Wuzzuf, We Work Remotely, Jobspresso, Working Nomads), **company careers boards on Greenhouse and Ashby**, **Blind** company pages and **edX**.

It works in Claude (chat, Cowork and Claude Code) and installs as a native plugin in OpenAI Codex, Gemini CLI, GitHub Copilot, Grok, Cursor, Hermes Agent and OpenCode, with the skills usable in many more agents (see [Other AI agents](#other-ai-agents-codex-gemini-cli-copilot-and-more)). There are no developer accounts to set up. Searches run as pay-per-result Apify Actors on your own Apify account, and you only pay for results that come back plus a small start fee per run.

The Actors are published on Apify Store by the plugin's author (FuelMyAgent; the Store lists the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid when they run. Before the first paid run in a conversation, the agent names the Actor, shows the estimated cost and waits for your yes. You can also search every board by hand on its own site, without Apify.

## Jobs and companies, not people

This plugin returns **job and company data**: postings, published pay, employer ratings and aggregated figures. Some sources name people: Werk.nl postings carry a contact person's name, phone and email, and Blind's reviews and posts come from employees with a masked alias, job title and location. The skills **never look up, track or list individual people** (recruiters, hiring managers, employees), never show contact details from postings (not in answers, tables, CSV files or digests), never request Blind's discussion posts, and keep Blind reviews and self-reported pay aggregated, without authors. Requests to profile a person or screen a candidate are declined. See [Data and privacy](#data-and-privacy).

## What you can ask

- "Find 25 data engineer jobs in Austin, TX, remote or hybrid, posted this week."
- "Remote senior Python jobs open to Europe, with pay where it is published."
- "Product manager jobs in London on Glassdoor, with the company ratings."
- "Softwareentwickler jobs in München on StepStone."
- "Data analist vacatures in Utrecht."
- "Python backend jobs in Warsaw on B2B contracts, mid or senior."
- "React jobs in Bangalore for 3 to 6 years of experience."
- "Accountant jobs in Cairo with the salary range."
- "What is GitLab hiring for right now, by department and location?"
- "Does this company publish salary ranges on its Ashby board?"
- "What do employees say about working at Google, and how is it rated?"
- "How much does a senior data engineer earn in Berlin? Which skills do the postings ask for?"
- "I have an offer of PLN 22,000 a month B2B for a senior Java role in Kraków. Where does that sit?"
- "Save a weekly digest of new remote product designer jobs, and run it again next Monday."
- "Which edX courses cover the skills DevOps postings ask for most?"
- "What would 100 jobs from Naukri and a weekly digest cost?"

The agent picks the right board for the country, runs it, waits for the result, removes duplicates across boards and shows one table or report, with the Apify cost worked out from the published prices. When a board shows a pay figure that is the site's own estimate (Glassdoor, StepStone), the answer says so; published, estimated and self-reported pay are never mixed in one figure.

## Sources covered

Every source below is an Apify Actor published by FuelMyAgent under the `muhammadafzal` account. Prices are in [Pricing](#pricing).

**Job boards** (`job-search`, `salary-research`, `job-alert-digest`)

| Country or need | Board | Actor | What it adds |
|---|---|---|---|
| United States, tech roles | Dice | `dice-jobs-scraper` | structured pay (including hourly), skills, work mode, apply link |
| United States (places abroad, such as London or Toronto, after a 5-job test search) | Glassdoor | `glassdoor-jobs-scraper` | pay range (Glassdoor's estimate), employer rating, size, industry |
| Germany, Austria, Belgium | StepStone | `stepstone-jobs-scraper` | work-from-home flag, pay text with an estimate flag |
| Netherlands | Werk.nl | `werk-nl-job-scraper` | contract, hours and education filters, pay text |
| Spain | InfoJobs | `infojobs-spain-jobs` | parsed yearly pay where published |
| Poland, Czech Republic, Slovakia, Hungary, Ukraine | No Fluff Jobs | `nofluffjobs-scraper` | every pay range per contract type, skills, seniority, remote filter |
| Poland | JustJoin.it | `justjoin-it-scraper` | pay per contract type, skills, seniority, full description |
| Djinni markets (Ukraine and others), tech roles | Djinni | `djinni-co-jobs-scraper` | pay range, experience, English level |
| India | Naukri | `naukri-jobs-scraper` | yearly INR pay, experience range, skills, employer rating |
| Egypt and the region Wuzzuf lists | Wuzzuf | `wuzzuf-jobs-scraper` | pay with currency and period, skills, career level |
| Remote | We Work Remotely | `we-work-remotely-jobs-scraper` | category feeds, region eligibility, skills |
| Remote | Jobspresso | `jobspresso-remote-jobs-scraper` | full description, pay text, apply link |
| Remote, newest | Working Nomads | `working-nomads-scraper` | the newest remote jobs (about 40 in the feed), tags |

**Company careers boards and employer data** (`company-hiring-check`)

| Need | Source | Actor |
|---|---|---|
| Every open role at a company on Greenhouse, with published pay ranges | the company's Greenhouse job board | `greenhouse-jobs-scraper` |
| Every open role at a company on Ashby, with structured pay and remote flag | the company's Ashby job board | `ashby-jobs-api` |
| Company rating and review count, employee review themes, self-reported pay | Blind company pages | `blind-by-guidepoint-scraper` |

**Courses** (`skills-to-learn`)

| Need | Source | Actor |
|---|---|---|
| Courses for a skill, with provider, level, length and weekly effort | edX | `edx-course-scraper` |

Not covered as a dedicated source: France, Italy, Ireland, Portugal, the Nordics, Switzerland, Latin America, Asia outside India, Africa outside Egypt, Australia and New Zealand (Glassdoor may return some of these; the agent tests with a small search first), LinkedIn, Indeed, and company careers systems other than Greenhouse and Ashby. The agent says so instead of guessing.

## How to set it up

1. Install the plugin. In Claude Code (2.1.292 or newer), one command adds the FuelMyAgent marketplace and installs it:

   ```bash
   claude plugin install job-market-research --marketplace FuelMyAgent/fuelmyagent
   ```

   On an older version, run `claude plugin marketplace add FuelMyAgent/fuelmyagent`, then `claude plugin install job-market-research@fuelmyagent`. Claude Code downloads plugins with Git, so Git must be installed.

   If you installed the plugin earlier from this repository, remove that copy first so it does not load twice; the [changelog](CHANGELOG.md) has the command.

   In the Claude app (chat and Cowork), [open the plugin in Claude](https://claude.ai/customize/plugins/new?marketplace=FuelMyAgent%2Ffuelmyagent&plugin=job-market-research). The **Add marketplace** window comes up with the address filled in: press **Sync**, then **Add** on the plugin. To do it by hand, open **Customize > Plugins**, choose **Add > Add marketplace > Add from a repository** and enter `FuelMyAgent/fuelmyagent`, then choose the plugin and press **Add**.
2. Connect Apify. In Claude Code the plugin brings its own **job-market-data** server; connect it with `/mcp` as described below this list. In the Claude app (chat and Cowork), add the FuelMyAgent connector once: open **Customize > Connectors**, choose **Add custom connector**, name it `FuelMyAgent` and paste `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`. On a Team or Enterprise plan, an owner adds it once for the organization in **Organization settings > Connectors**, and each member then presses **Connect**. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. Both are Apify's official MCP server (`mcp.apify.com`): the plugin's server is limited to its 17 Actors. The FuelMyAgent connector has no such limit: it can start any Actor on Apify, and the plugin's skills tell your AI to use only FuelMyAgent's. A browser window opens for you to sign in or create a free Apify account. Free accounts include monthly usage credit, so you can try it without adding a card. Claude may note that the server is not a separately registered directory connector; that is expected, because it is Apify's hosted server rather than one FuelMyAgent runs. If the plugin's page in Claude shows an Apify connector under **Connectors**, its **Connect** button may lead to Apify's general connector, which cannot start these Actors: add the FuelMyAgent connector as described above.

   In the browser, click your account on the page **Sign in with Apify**, then **Allow access** on the next page. Both pages ask for full access to your Apify account. This access goes to your AI app, not to FuelMyAgent, and you can remove it at any time in Apify, under **Settings > API & Integrations**. With Claude Code, the second page has an orange notice that Apify has not verified the application. It is about Claude Code, not about this plugin.
3. Ask for jobs, a company check, a pay benchmark or a digest.

In Claude Code, connect the server with `/mcp`: choose **job-market-data**, then **Authenticate**. Before the sign-in, `/mcp` can show "couldn't load tools" beside it; that is normal. `/job-market-research:find-jobs data engineer in Berlin` runs a search directly.

## Other AI agents: Codex, Gemini CLI, Copilot and more

The skills and the **job-market-data** server are the same in every app; only the manifest each app reads differs. Every app signs you in to Apify in the browser, and searches are billed to your own Apify account exactly as in Claude.

| App | Install | What loads |
|---|---|---|
| Claude (chat, Cowork, Claude Code) | [How to set it up](#how-to-set-it-up) | skills, commands, job-market-report-writer agent, job-market-data server |
| OpenAI Codex (CLI and app) | [OpenAI Codex](#openai-codex) | skills, job-market-data server |
| Gemini CLI (and Qwen Code) | [Gemini CLI](#gemini-cli) | skills, commands, job-market-report-writer subagent, job-market-data server |
| GitHub Copilot CLI and VS Code | [GitHub Copilot](#github-copilot-cli-and-vs-code) | skills, commands, job-market-report-writer agent, job-market-data server |
| Grok Build | [Grok Build](#grok-build) | skills, commands, job-market-report-writer agent, job-market-data server |
| Cursor and Grok Bot | [Grok Bot and Cursor](#grok-bot-and-cursor) | skills, commands, job-market-report-writer agent, job-market-data server |
| Hermes Agent | [Hermes Agent](#hermes-agent) | skills, job-market-data server |
| OpenCode | [OpenCode](#opencode) | skills, commands, job-market-report-writer subagent, job-market-data server |
| Antigravity, Kiro, Devin, Factory Droid, Augment, Junie, Mistral Vibe | [More agents](#more-agents) | skills and job-market-data server, plus commands and agent where the app supports them |
| Any other agent with skills support | [More agents](#more-agents) | skills, plus the server URL added by hand |

Version 1.0.2 passes the plugin validators of Claude Code 2.1.354 and Hermes Agent 1.0.3. On 2026-12-23 the install commands for Claude Code, Codex, GitHub Copilot CLI, Grok Build and Qwen Code were run, and the plugin installed in each. The commands for the other apps follow each app's published plugin format and were not run for this release.

### OpenAI Codex

Needs Codex CLI 0.142 or newer (`codex update`). The Codex app uses the same settings, so the plugin appears there too.

```bash
codex plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
codex plugin add job-market-research@fuelmyagent
```

```bash
codex mcp login job-market-data
```

The last command opens Apify's sign-in page in your browser. You can also call a skill by name, for example `$job-search`. Codex loads the skills and the job-market-data server, but not the commands or the job-market-report-writer agent, so ask for a full report in plain words there.

### Gemini CLI

```bash
gemini extensions install https://github.com/FuelMyAgent/job-market-research
```

When Gemini CLI first connects to the job-market-data server it opens Apify's sign-in page in your browser; if it does not, run `/mcp auth job-market-data` inside Gemini CLI. The extension adds the skills, the `/find-jobs`, `/company-jobs`, `/salary-check`, `/job-digest` and `/job-report` commands and the job-market-report-writer subagent. Update it later with `gemini extensions update job-market-research`.

Qwen Code installs the same extension: `qwen extensions install FuelMyAgent/job-market-research:job-market-research`.

### GitHub Copilot CLI and VS Code

```bash
copilot plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
copilot plugin install job-market-research@fuelmyagent
```

In a Copilot CLI session, run `/mcp auth job-market-data` to sign in to Apify. The plugin adds the skills, the five commands, the job-market-report-writer agent and the job-market-data server.

In VS Code, turn on the `chat.plugins.enabled` setting, run **Chat: Install Plugin from Source** from the Command Palette and enter `FuelMyAgent/job-market-research`.

### Grok Build

```bash
grok plugin install FuelMyAgent/job-market-research --trust
```

`--trust` confirms that you trust the plugin; without it, Grok installs nothing. Then open `/mcps`, select **job-market-data** and press `i` to sign in to Apify.

### Grok Bot and Cursor

The plugin is not listed in their marketplaces yet. Once it is, add it from the marketplace and sign in to Apify when the job-market-data server asks.

On grok.com you can use the Actors today without the skills: open Connectors, add a custom connector and paste the server URL below.

### Hermes Agent

Needs Hermes 0.21.6 or newer, which loads Agent Plugins packages (a root `plugin.json`).

```bash
hermes plugins install FuelMyAgent/job-market-research --enable
```

The package declares the job-market-data server, but Hermes signs in to a remote server only when your own configuration asks for it. Register the server under the same name with browser sign-in, so Hermes uses your Apify account for it. Run this in a terminal, not from a script, because Hermes starts the sign-in only when it can talk to you:

```bash
hermes mcp add job-market-data --auth oauth --url "https://mcp.apify.com/?tools=muhammadafzal/dice-jobs-scraper,muhammadafzal/glassdoor-jobs-scraper,muhammadafzal/stepstone-jobs-scraper,muhammadafzal/infojobs-spain-jobs,muhammadafzal/werk-nl-job-scraper,muhammadafzal/nofluffjobs-scraper,muhammadafzal/justjoin-it-scraper,muhammadafzal/djinni-co-jobs-scraper,muhammadafzal/naukri-jobs-scraper,muhammadafzal/wuzzuf-jobs-scraper,muhammadafzal/we-work-remotely-jobs-scraper,muhammadafzal/jobspresso-remote-jobs-scraper,muhammadafzal/working-nomads-scraper,muhammadafzal/greenhouse-jobs-scraper,muhammadafzal/ashby-jobs-api,muhammadafzal/blind-by-guidepoint-scraper,muhammadafzal/edx-course-scraper"
```

Hermes opens Apify's consent page in your browser. After you allow access it lists the server's tools (the 17 Actors plus the run, dataset and record tools); press Enter to enable them all. `hermes mcp test job-market-data` confirms the connection, and `hermes mcp login job-market-data` signs in again later if the access is ever revoked.

Every search is a paid Actor run on your Apify account, so the package marks the server `untrusted`: Hermes asks before each call and refuses them in unattended runs. Your own server entry replaces the package's entry, including that setting; add `trust: untrusted` under `mcp_servers.job-market-data` in `~/.hermes/config.yaml` to keep the prompts.

To install only one skill instead of the whole package: `hermes skills install FuelMyAgent/job-market-research/skills/job-search`. The job-market-data server still has to be added as above.

### OpenCode

OpenCode has no plugin bundle, so the skills, the server and the extras are added separately:

```bash
npx skills add FuelMyAgent/job-market-research -a opencode -g
```

```bash
opencode mcp add job-market-data --url "https://mcp.apify.com/?tools=muhammadafzal/dice-jobs-scraper,muhammadafzal/glassdoor-jobs-scraper,muhammadafzal/stepstone-jobs-scraper,muhammadafzal/infojobs-spain-jobs,muhammadafzal/werk-nl-job-scraper,muhammadafzal/nofluffjobs-scraper,muhammadafzal/justjoin-it-scraper,muhammadafzal/djinni-co-jobs-scraper,muhammadafzal/naukri-jobs-scraper,muhammadafzal/wuzzuf-jobs-scraper,muhammadafzal/we-work-remotely-jobs-scraper,muhammadafzal/jobspresso-remote-jobs-scraper,muhammadafzal/working-nomads-scraper,muhammadafzal/greenhouse-jobs-scraper,muhammadafzal/ashby-jobs-api,muhammadafzal/blind-by-guidepoint-scraper,muhammadafzal/edx-course-scraper"
```

```bash
opencode mcp auth job-market-data
```

For the commands and the job-market-report-writer subagent, copy the `opencode/commands` and `opencode/agents` folders of this repository into `~/.config/opencode/`.

### More agents

| App | How to install |
|---|---|
| Google Antigravity | `agy plugin install https://github.com/FuelMyAgent/job-market-research` |
| Kiro | Powers panel, **Add Custom Power**, **Import power from GitHub**, then `https://github.com/FuelMyAgent/job-market-research` |
| Devin (formerly Windsurf) | `devin plugins install FuelMyAgent/job-market-research` |
| Factory Droid | `droid plugin marketplace add FuelMyAgent/fuelmyagent`, then `droid plugin install job-market-research@fuelmyagent --scope user` |
| Augment (Auggie CLI) | `auggie plugin marketplace add FuelMyAgent/fuelmyagent`, then enable the plugin in `/plugins` |
| JetBrains Junie CLI | `/extensions marketplace add FuelMyAgent/job-market-research`, then `/extensions install job-market-research` |
| Mistral Vibe | clone this repository into `~/.vibe/plugins/job-market-research`, run `/reload-plugins`, then `/mcp login job-market-data` |
| Cline, Kilo Code, Amp, Goose and other agents that read Agent Skills | `npx skills add FuelMyAgent/job-market-research` installs the skills; then add the server URL below as a remote MCP server with OAuth in that app |

### Server URL

Any MCP client can use the Actors directly by adding this URL as a remote (streamable HTTP) server with OAuth:

```
https://mcp.apify.com/?tools=muhammadafzal/dice-jobs-scraper,muhammadafzal/glassdoor-jobs-scraper,muhammadafzal/stepstone-jobs-scraper,muhammadafzal/infojobs-spain-jobs,muhammadafzal/werk-nl-job-scraper,muhammadafzal/nofluffjobs-scraper,muhammadafzal/justjoin-it-scraper,muhammadafzal/djinni-co-jobs-scraper,muhammadafzal/naukri-jobs-scraper,muhammadafzal/wuzzuf-jobs-scraper,muhammadafzal/we-work-remotely-jobs-scraper,muhammadafzal/jobspresso-remote-jobs-scraper,muhammadafzal/working-nomads-scraper,muhammadafzal/greenhouse-jobs-scraper,muhammadafzal/ashby-jobs-api,muhammadafzal/blind-by-guidepoint-scraper,muhammadafzal/edx-course-scraper
```

## Pricing

The plugin itself is free. Each result is billed by Apify on your account at the Actor's pay-per-event price, plus a start fee per run. Prices below are the Apify Store prices on the FREE tier as of 2026-12-17; paid Apify plans pay the same or less (on the top tiers, about 20 percent less per result for most Actors, about half for Dice, about a third less for Ashby and Blind, and about 15 percent less for Jobspresso). A search that finds nothing normally charges only the start fee.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| Dice | `dice-jobs-scraper` | USD 0.002 | USD 0.005 | 25 jobs: about USD 0.06 |
| Glassdoor | `glassdoor-jobs-scraper` | USD 0.005 | USD 0.005 | 20 jobs: about USD 0.11 |
| StepStone | `stepstone-jobs-scraper` | USD 0.02 | USD 0.006 | 25 jobs: about USD 0.51 |
| Werk.nl | `werk-nl-job-scraper` | USD 0.0025 | USD 0.006 | 20 vacancies: about USD 0.06 |
| InfoJobs | `infojobs-spain-jobs` | USD 0.0025 | USD 0.006 | 20 jobs: about USD 0.06 |
| No Fluff Jobs | `nofluffjobs-scraper` | USD 0.0025 | USD 0.006 | 25 jobs: about USD 0.07 |
| JustJoin.it | `justjoin-it-scraper` | USD 0.0025 | USD 0.006 | 30 jobs: about USD 0.08 |
| Djinni | `djinni-co-jobs-scraper` | USD 0.0025 | USD 0.006 | 20 jobs: about USD 0.06 |
| Naukri | `naukri-jobs-scraper` | USD 0.01 | USD 0.006 | 25 jobs: about USD 0.26 |
| Wuzzuf | `wuzzuf-jobs-scraper` | USD 0.001 | USD 0.005 | 20 jobs: about USD 0.03 |
| We Work Remotely | `we-work-remotely-jobs-scraper` | USD 0.0025 | USD 0.006 | 25 jobs: about USD 0.07 |
| Jobspresso | `jobspresso-remote-jobs-scraper` | USD 0.02 | USD 0.005 | 15 jobs: about USD 0.31 |
| Working Nomads | `working-nomads-scraper` | USD 0.0025 | USD 0.006 | 20 jobs: about USD 0.06 |
| Greenhouse boards | `greenhouse-jobs-scraper` | USD 0.002 | USD 0.005 | 50 jobs: about USD 0.11 |
| Ashby boards | `ashby-jobs-api` | USD 0.0015 | USD 0.005 | 50 jobs: about USD 0.08 |
| Blind | `blind-by-guidepoint-scraper` | USD 0.031 per record | USD 0.005 | company figures: about USD 0.04; with 10 reviews about USD 0.35 |
| edX | `edx-course-scraper` | USD 0.005 per course | USD 0.006 | 10 courses: about USD 0.06 |

A company hiring check (its careers board up to 50 jobs and the Blind company figures) costs about USD 0.12 to 0.14. A pay benchmark from 100 postings costs about USD 0.21 to 0.51 on most boards, about USD 1.01 on Naukri and about USD 2.01 on StepStone. A weekly digest of two boards at 25 jobs each costs about USD 0.10 to 0.15 a run. Before the first paid run in a conversation, and again before anything estimated above USD 0.50, the agent tells you the estimate and waits for your yes. Ask "what will this cost" to get an estimate without running anything.

## Data and privacy

- Your request (a role, a place, a company name or board, a skill) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public job boards, public company careers boards on Greenhouse and Ashby, public Blind company pages and the public edX catalogue.
- Results are stored in your Apify account's datasets for your plan's retention period, where you can download them as CSV, Excel or JSON. The plugin stores nothing itself and sends nothing to any other service. The `/job-report` and `/job-digest` commands and the `job-market-report-writer` agent write report and digest files only to your working folder; a saved digest keeps job titles, companies, pay and links, never contact details or descriptions.
- **People in the data.** Werk.nl returns a contact person's name, phone, email and address on many vacancies, and the Actor has no setting to turn them off: the skills drop those fields before showing or saving anything, though the Actor still writes them to the run's dataset in your Apify account. Blind returns employees' reviews and salary submissions with a masked author alias, employer, job title, location and level labels: the skills show only company-level averages, counts, short themes and aggregated pay, never authors or single submissions, and never request Blind's discussion posts (the author fields stay in the run's dataset in your Apify account). The plugin does not search for, track or list recruiters, hiring managers or employees, and is not a candidate screening or background-check tool.
- **Pay figures.** Published ranges are what employers advertised; Glassdoor and StepStone may show their own estimates; Blind figures are self-reported. Answers say which is which, and none of them is a statement of what you will be offered.
- **Fair use.** The skills do not filter or rank jobs by age, sex, race, religion, national origin, disability or any other protected characteristic.
- Postings may be closed already; check the employer's page before applying. Postings, reviews and pay figures belong to the sites that publish them: use them for your own research.
- You authorize Apify through OAuth in your app's connector or MCP settings. The plugin itself holds no Apify account details.
- Questions and requests: https://github.com/FuelMyAgent/job-market-research/issues

## Frequently asked questions

**Is this an official tool of these job boards?** No. The plugin and the Actors are independent and not affiliated with Dice, Glassdoor, StepStone, Werk.nl or UWV, InfoJobs, No Fluff Jobs, JustJoin.it, Djinni, Naukri, Wuzzuf, We Work Remotely, Jobspresso, Working Nomads, Greenhouse, Ashby, Blind, edX, or with Apify.

**Does it cover LinkedIn or Indeed?** No. The plugin covers the boards listed in [Sources covered](#sources-covered).

**Can it tell me who the recruiter or hiring manager is?** No. It returns job and company data only and does not look up people.

**Why do some jobs have no pay?** Many employers do not publish a range. The agent shows "not stated" rather than a guess and says how many postings had pay.

**Why does a Glassdoor salary look high or low?** The Actor describes Glassdoor's figures as the 10th percentile or minimum, and the 90th percentile or maximum, of estimated pay: Glassdoor's estimates, not the employer's range. The agent labels them as estimates and keeps them apart from published ranges.

**How does the digest know what is new?** It keeps the job IDs it has already shown in a small JSON file in your working folder and shows only postings it has not seen before. Nothing is stored anywhere else.

**Do I need API keys?** No. Apify signs you in through your browser, and the Actors need no other keys.

## Skills and commands in this plugin

- **job-search**: open jobs by role, place and remote across 13 job boards, deduplicated into one table.
- **company-hiring-check**: every open role on a company's Greenhouse or Ashby careers board, grouped by department and location, with published pay and Glassdoor and Blind ratings.
- **salary-research**: published pay ranges, site estimates and self-reported pay kept apart, plus demand signals (top employers, skills, remote share, recency) for a role and region.
- **job-alert-digest**: saved searches that show only new and changed postings on each re-run.
- **skills-to-learn**: edX courses for the skills a role asks for.
- **job-market-cost-estimate**: the Apify cost of any of the above before running it.
- **/job-market-research:find-jobs**, **/job-market-research:company-jobs**, **/job-market-research:salary-check**, **/job-market-research:job-digest** and **/job-market-research:job-report** commands (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode; without the prefix outside Claude).
- **job-market-report-writer** agent (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode): unattended job market reports and digest re-runs within the budget you approve (USD 3 by default, never above USD 10 without an explicit budget), with a Markdown report and a jobs CSV on disk.

Codex and Hermes Agent load the skills and the job-market-data server only; there, ask for a report in plain words. In Codex the skills can also be called by name, for example `$job-search`.

## Source and support

Source: https://github.com/FuelMyAgent/job-market-research. Changes in each version: [CHANGELOG.md](CHANGELOG.md). Issues and feature requests: https://github.com/FuelMyAgent/job-market-research/issues. The Actors are published on Apify Store under the `muhammadafzal` account.

Last verified: 2026-12-17. Every Actor's input schema, output fields and price were read from its live Apify listing that day. Version 1.0.0 was built from the published schemas and READMEs without live runs. On 2026-12-17 every Actor was then run once with the plugin's own inputs at one result each (version 1.0.1 has the corrections): 16 of 17 returned a row with the documented fields. Wuzzuf refused the Actor's job requests on that run (HTTP 403), and JustJoin.it returned its pay-per-contract, skills and work-mode fields empty for the offer it read; the skills now say what to do in both cases. URL forms were checked on the live sites the same day for JustJoin.it (city, category and remote pages), We Work Remotely (the programming category feed), Greenhouse boards and the public Greenhouse and Ashby board APIs, Blind company pages, edX topic pages and the Working Nomads feed; Ashby's job-board pages and Jobspresso's listings load only with JavaScript, and Djinni and No Fluff Jobs refused automated reading, so their URL and filter forms come from the Actors' documentation only. Known gaps: Djinni's pay has no currency or period field; whether Glassdoor bills listings without pay or rating is not documented. The plugin passes the plugin validators of Claude Code 2.1.345 and Hermes Agent 1.0.3.
