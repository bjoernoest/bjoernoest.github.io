---
title: Five citations can be one source
description: AI agents count citations. They should count independent evidence, because five papers can all trace back to one experiment.
topics: [AI agents, knowledge graphs]
---
An AI agent that finds five papers supporting a claim sounds confident. But if all five trace back to the same experiment, it has one piece of evidence, not five.

Plain retrieval can't see this. It returns text that looks similar, and five papers repeating one result look very similar indeed.

A graph can. If each claim points to its source, and each source to what it relied on, you can follow the paths back and count how many end in different places. That number is far more useful to an agent than the number of hits.

That is the idea behind [Keystone](https://github.com/bjoernoest/keystone), an open-source tool I built for the Relate by Neo4j Hackathon. It counts the independent lines of support behind a claim, and holds the agent back until the weak ones are checked.

**The rule I use:** before an agent acts on something, ask how many sources would have to be wrong for the claim to fail. If the answer is one, check that one first.
