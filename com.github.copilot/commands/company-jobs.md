---
description: "Check what a company is hiring for on its Greenhouse or Ashby careers board, with its employer rating"
argument-hint: "<company name or careers page link> [department, location or role filter] [reviews | salaries]"
---

Run a company hiring check using the `company-hiring-check` skill from this plugin for: $ARGUMENTS

Work out the company and its careers board (a Greenhouse or Ashby link; ask for the careers page link if it is unknown), any department, location or role filter, and whether the user also wants Blind review themes or self-reported pay. Plan the runs (the board up to 50 jobs and the Blind company figures by default), add up the estimate from the price table, say that these are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes. Then run, wait, check that the rows are the right company, and present the hiring summary, the roles table, the ratings and the Apify cost line. Never look up individual employees or recruiters. If no company was given, ask for it.
