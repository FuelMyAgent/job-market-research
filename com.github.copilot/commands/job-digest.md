---
description: "Run a saved job search and show only the jobs that are new since the last run, or save a new one"
argument-hint: "<saved search name> | <role> [in <place> | remote] to save a new search"
---

Run a job digest using the `job-alert-digest` skill from this plugin for: $ARGUMENTS

If a saved search of that name exists (`job-digest-<name>.json` in the working folder, or attached in chat), load it; otherwise build a new one from the role, place and filters with the user. Work out the cost of one run from the price table. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate per run and wait for a yes; never exceed the per-run budget saved with the search without a new yes. Then run with the date limits since the last run, wait, compare with the jobs seen before, write the digest (new, changed, and for company boards no longer listed), update the saved file and give the Apify cost line.
