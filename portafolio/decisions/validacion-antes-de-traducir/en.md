---
id: rTcnqHwEFMs4qho9zedN
title: Validate the gloss before translating it
excerpt: Why a network prediction does not go straight to the text: threshold, stability and templates.
status: draft
order: 1
tags: [decisión, calidad]
---

## Context

A classification network returns a class for every window, even when the hand is only passing by or confidence is low. If every prediction reached the text, the output would be noisy and would suggest more recognition than there is.

## Decision

A validator sits between the recognition engine and the translator. It accepts a gloss only if its confidence is at least 0.85 for 10 consecutive frames. A class change, a confidence drop or a gap longer than 200 ms resets the count. Translation uses reviewed templates and does not generate free-form sentences.

## Consequences

- Output is slower but more stable.
- The three engines share the same validator and translator.
- The rules are deterministic and tested at the boundaries (0.8499, 0.85 and 0.8501; 9, 10 and 11 frames).
- Vocabulary and phrases depend on templates; extending them requires linguistic review.
- The thresholds are initial values and remain to be calibrated once a real model exists.
