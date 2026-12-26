---
title: Are we falling into the n=1 trap when evaluating LLM-based information extraction?
description: LLMs are probabilistic. Run an extraction pipeline once and you measure a sample, not its performance. Ask how reproducible it is.
date: 2026-12-26 13:00:00 +0100
topics: [LLMs, information extraction, evaluation, reproducibility]
---
I don't post much, but this time I can't help it.

I've noticed a huge excitement around using LLMs for information extraction. Especially in research, where papers often report that they successfully extracted thousands or even millions of entities and relationships from text.

What surprises me is how often the evaluation looks like this:

- Run the extraction once
- Report precision and recall on a small test set
- Declare success

But LLMs are probabilistic systems. If you only run an extraction pipeline once, your evaluation is effectively n=1.

You don't know:

- How stable the extraction is
- How much the results vary between runs
- Which entities are extracted consistently
- Which relationships appear only occasionally

Imagine evaluating a scientific experiment with a single replicate. That would never be accepted.

## A different approach

In one of our projects, we took a different approach:

1. Use frontier LLMs to generate candidate training examples
2. Have domain experts curate and correct them
3. Fine-tune a smaller model specifically for NER

The result?

- Reproducible outputs
- Predictable behaviour
- Easier evaluation
- Significantly lower inference costs (literally cents on the dollar)

Don't get me wrong. The frontier models were incredibly useful. But they were useful as a tool to generate training data, not necessarily as the final solution.

## Better questions to ask

I hope we can move away from the hype phase of "Look, model XYZ successfully extracted ABC" and spend more time answering questions like:

- How reproducible is it?
- How robust is it?
- How much variation do we see between runs?
- How would it perform tomorrow?

Because in the end, what we want are not flashy demos made in a matter of minutes. We want extraction systems we can trust. Or at least that's what we need in science.

**If you only evaluate an LLM extraction system once, you're not measuring performance. You're measuring a sample.**
