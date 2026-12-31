---
description: "Find open jobs by role and place (or remote) across job boards, with pay, company, work mode and link"
argument-hint: "<role> [in <place> | remote] [filters such as senior, contract, posted this week] [count]"
---

Search jobs using the `job-search` skill from this plugin for: $ARGUMENTS

Work out the role, the place or "remote", the filters and the count (default 25), route to the right Apify Actor with the skill's routing table, and send the role, the place and the result cap in every input. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then start it as the skill's "How to start an Actor" section says, wait for the run to finish, read the dataset, drop contact fields, filter and deduplicate, and present one table plus the Apify cost line. If no role was given, ask for it.
