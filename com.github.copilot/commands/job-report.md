---
description: "Build a job market report for a role in one or more places (jobs, pay, demand, top employers) and save it as Markdown and CSV"
argument-hint: "<role> in <place>[, <place> ...] [companies to profile] [budget in USD]"
---

Build a job market report for: $ARGUMENTS

Plan the parts with this plugin's skills: current jobs per place with the `job-search` skill (default 50 per place), pay and demand figures from the same rows with the `salary-research` skill, and, when companies are named, a hiring check of each with the `company-hiring-check` skill. Show the run plan as a table (part, Actor, rows, runs, estimated cost) with the total, say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; never exceed the budget the user gives. After the runs finish, write `<role>-job-market-<YYYY-MM-DD>.md` (summary per place, pay table, demand signals, top employers, company checks, what was not covered, Apify cost) and `<role>-jobs-<YYYY-MM-DD>.csv` in the working folder, or as downloadable files in chat. Finish with the key figures and the file paths. For an unattended or scheduled report, hand the approved plan and budget to the `job-market-report-writer` agent.
