# GreedyBear learning journal

This is my personal record of learning while contributing to GreedyBear. It collects the investigations, design decisions, tests, and lessons behind a few issues I have worked through.

The goal is not just to show what changed. It is to explain how I understood the codebase, identified the root cause, considered alternatives, and verified the result.

## Journal structure

The issues folder contains focused writeups for individual issues. Each entry covers the problem, relevant system behavior, my investigation, technical concepts, implementation reasoning, testing, feedback, and takeaways.

The reflections folder contains broader notes about the contribution process and what I am learning along the way.

## Issue entries

1. **CommandSequence timestamps**

   Issue 1717 documents repeated sightings in CommandSequence records and why timestamps in event processing should reflect event time. Pull request 1945 is open and contains the implementation.

2. **Multi value feature encoding**

   Issue 1726 and pull request 1730 document a preprocessing bug that appeared when scoring more than one multi value feature. The pull request is merged.

3. **Classifier training safeguards**

   Issue 1809 and pull request 1863 document how insufficient target classes can break random forest classifier training and why unsafe retraining should be skipped. The pull request is merged.

## Reflection

My first contributions reflection covers entering an unfamiliar codebase, reproducing issues, reading project discussions, interpreting maintainer feedback, and developing useful testing habits.

## Reading the entries

These writeups are meant to read like a learning record, not a final patch summary. They explain uncertain points and misunderstandings where they are part of the investigation.

Some pull request status details can change over time. The corresponding GitHub issue and pull request pages provide the current source of truth.
