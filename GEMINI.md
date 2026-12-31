# Job Market Research: Job Search, Hiring & Salary Data

This extension researches jobs and hiring markets with FuelMyAgent's Actors on Apify: open jobs on 13 job boards (Dice, Glassdoor, StepStone, Werk.nl, InfoJobs, No Fluff Jobs, JustJoin.it, Djinni, Naukri, Wuzzuf, We Work Remotely, Jobspresso, Working Nomads), named companies' Greenhouse and Ashby careers boards, Blind company ratings, reviews and self-reported pay, and edX courses. The full instructions live in the extension's skills. The extension brings the `job-market-data` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `job-search`: open jobs by role, place and remote, routed to the right board for the country.
- `company-hiring-check`: what a named company is hiring for on its careers board, with its employer ratings.
- `salary-research`: published pay ranges, estimates and hiring demand for a role and region.
- `job-alert-digest`: saved searches that show only new postings on each re-run.
- `skills-to-learn`: edX courses for the skills a role asks for.
- `job-market-cost-estimate`: the Apify cost of any of the above before running it.

The extension returns job and company data only. Never look up, track or list individual people (recruiters, hiring managers, employees), never show contact names, phones or emails from postings anywhere, and keep Blind reviews and pay aggregated without authors.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account, and the Actors are published by this extension's author. Before the first paid run in a conversation, name the Actor, say it is the author's paid Actor, give the estimate from the skill's price table and wait for the user's yes; a request for jobs or pay data is not a yes. Always send the search field, the place or company and the result cap, because every Actor's defaults are billed sample searches. Wait for each run to finish, never quote a cost from a run's usage figures, and never invent a job or figure.

If the job-market-data tools are missing, the server is not signed in yet: ask the user to run `/mcp auth job-market-data` and approve Apify's sign-in page in the browser.

Commands: `/find-jobs`, `/company-jobs`, `/salary-check`, `/job-digest`, `/job-report`. Subagent for unattended reports and digest re-runs that leave files on disk: `job-market-report-writer`.
