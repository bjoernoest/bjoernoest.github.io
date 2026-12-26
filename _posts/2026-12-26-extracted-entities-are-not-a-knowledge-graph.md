---
title: A collection of extracted entities is not a knowledge graph
description: LLMs make entity extraction easy. Without normalization and entity resolution, graph analytics measures extraction artefacts, not knowledge.
date: 2026-12-26 12:00:00 +0100
topics: [knowledge graphs, entity resolution, GraphRAG, LLMs]
---
A lot of people think they have a knowledge graph. In reality, they have a very large collection of extracted entities.

I've been seeing a lot of excitement around using LLMs to extract entities and relationships from text. Especially for building knowledge graphs. And that's probably great. But honestly, the extraction part is the easy bit.

Take a simple example:

- Maize / Corn
- Germany / Deutschland
- EU / European Union

These all refer to the same concept. Yet I regularly see graphs where they would end up as separate nodes.

In plant science it gets even messier. Genes often have multiple names, and sometimes the same symbol means different things in different organisms.

What I've learned is that extracting entities is relatively straightforward. Making sense of them is much harder.

## What happens if you skip it

If you skip normalization and entity resolution, you don't get a knowledge graph. You get a large collection of disconnected data.

And then people start running graph analytics on it. Finding hubs, detecting communities, calculating shortest paths. But if the graph doesn't consistently represent reality, the results become questionable.

## Many representations → one concept

We use LLMs for some of this part as well, alongside embeddings, synonym matching, identifier mapping and some old-fashioned sanity checks.

The goal is simple: **many representations → one concept**.

Because without that foundation, the graph quickly becomes noise. Without normalization, you are often analyzing extraction artefacts rather than knowledge.
