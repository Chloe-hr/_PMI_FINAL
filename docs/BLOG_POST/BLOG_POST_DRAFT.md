# From model revision to decision: what we learned building PMI

*Draft. Not published. Authors: Chloe Hraibeh, Ahmed Belahcen, Nandini Sunil Rathod. IAAC Master in AI for Architecture, Operable Futures studio.*

## Context
A revision to an architectural model looks like a small thing: a wider column, a thicker slab. Its consequences travel through quantities, information, time and cost, and are usually traced by hand, late.

## The problem
We placed the question at Stage 02, procurement and off-site manufacturing, where design turns into commitments. Can a change between two models be turned into something a project manager can act on, without pretending to know more than the evidence shows?

## Methodology
We zoomed out to design, procurement and execution, then zoomed in to one testable chain: element change, quantity, activity, information, decision.

## How the pipeline evolved
We began by looking for datasets and training models to predict durations. We then represented construction relationships as graphs. Both taught us that the labels linking a model change to real site time were missing. The working prototype therefore computes explicitly, and keeps learning as research.

## What we tried with AI
Neural networks, random forests and graph networks were compared with simple baselines. Simple baselines were often as good or better. One graph experiment met its criterion; a later one, with a different protocol, did not. We report both.

## Deterministic methods
Model elements are compared by identity. Concrete quantities follow declared rules. Schedules come from critical path and constraint solving. Information needs come from documented RIBA rules.

## Harness engineering
AI assistants helped build PMI inside written boundaries: protected files, specialist roles, hashes and independent review. Writing a rule is not the same as enforcing it, and some of our verifications failed or were withheld.

## Findings
The most useful result was not a model. It was a traceable chain in which every number says what kind of evidence it is.

## Controlled demonstration
A synthetic multistorey building, a baseline and two revisions, three recovery options for each, and a human choice.

> **Awaiting final application:** results and screenshots.

## Limitations
Synthetic models, concrete only, hypothetical durations and costs, no validation on a built project, no deployed machine learning.

## Future work
Traceable project datasets, reinforcement and formwork, approved resource assumptions, verified environmental factors and trials with industry partners.

---
Draft prepared 14 December 2026 for team review. Not cleared for publication.
