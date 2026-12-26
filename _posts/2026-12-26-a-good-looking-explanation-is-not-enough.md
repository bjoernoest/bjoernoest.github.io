---
title: A good-looking explanation is not enough
description: In a small graph model demo, 11 of 24 predictions came with an explanation the model did not need. Test explanations before you trust them.
topics: [explainable AI, graph neural networks]
---
Graph models can highlight the connections behind a prediction. It looks convincing: here is the answer, and here is why.

So I tested the "why". In a small demo on Cora, a public citation dataset, I removed the connections each explanation pointed to and ran the model again. For 11 of 24 predictions, the answer stayed the same. The model did not need the evidence it was showing.

That doesn't make those predictions wrong. It means the explanation can't be used as a reason to believe them.

Two simple checks help:

- **Is it enough?** Keep only the highlighted connections. Does the prediction hold?
- **Is it needed?** Remove them. Does the prediction change?

An explanation that passes both is worth showing to a scientist. One that fails should say so, right next to the score.

You can click through all 24 cases in the [gnninspect demo](https://bjoernoest.dk/gnninspect/). The [code](https://github.com/bjoernoest/gnninspect) is open source.
