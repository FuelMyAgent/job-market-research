# Changelog

## 1.0.0 (2026-12-17)

- First release under FuelMyAgent, wrapping 17 Apify Actors through Apify's hosted MCP server (`job-market-data`).
- Job search on 13 boards: Dice and Glassdoor (United States; Glassdoor also takes places abroad after a small test search), StepStone (Germany, Austria, Belgium), Werk.nl (Netherlands), InfoJobs (Spain), No Fluff Jobs (Poland, Czech Republic, Slovakia, Hungary, Ukraine), JustJoin.it (Poland), Djinni, Naukri (India), Wuzzuf (Egypt) and the remote boards We Work Remotely, Jobspresso and Working Nomads.
- Company hiring checks: open roles on a named company's Greenhouse or Ashby careers board with departments, locations, dates and published pay, plus Glassdoor and Blind employer ratings, Blind review themes and aggregated self-reported pay.
- Salary and demand research: published pay ranges kept apart from site estimates and self-reported figures, per currency, period, contract type and level, with top employers, skills asked for, remote share and recency.
- Job alert digests: saved searches that show only new, changed and (for company boards) removed postings on each re-run.
- edX course suggestions for the skills a role asks for.
- Six skills (job-search, company-hiring-check, salary-research, job-alert-digest, skills-to-learn, job-market-cost-estimate), five commands (find-jobs, company-jobs, salary-check, job-digest, job-report) and the job-market-report-writer agent.
- Every skill names the Actor as the plugin author's paid Actor, shows the estimate and waits for a yes before the first paid run in a conversation. Job and company data only: no profiles of recruiters, hiring managers or employees.
- Actor inputs, outputs and prices were read from the live Apify listings on 2026-12-17; no Actor was run through the plugin before release.
