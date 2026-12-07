---
id: eYjvUmGHlHpjKFLhyjfu
title: From video to a Spanish sentence
excerpt: How a camera frame becomes text: detection, normalization, time window, recognition engine, validator and translator.
status: draft
order: 1
tags: [arquitectura, visión, python]
---

## Overview

The browser sends about 12 frames per second to the Flask server (`POST /api/v1/process-frame`). The server validates the session and the image, detects the hands and passes the result to a recognition engine. A validator then decides whether the proposed gloss is stable, and a translator turns it into Spanish.

```mermaid
flowchart LR
    A[Browser<br/>JPEG frames] --> B[Session API<br/>validates JSON and image]
    B --> C[MediaPipe Hands<br/>21 landmarks per hand]
    C -->|126 values| D{Session engine}
    D --> E[LSTM/GRU network]
    D --> F[Prototype bank]
    D --> G[Greeting rule]
    E & F & G -->|gloss and confidence| H[Validator<br/>0.85 and 10 frames]
    H --> I[Translator<br/>Spanish templates]
    I --> J[On-screen text<br/>optional local speech]
    H --> K[Optional Arduino]
```

## Sign representation

- **Detection:** MediaPipe Hands returns 21 landmarks (x, y, z) per hand, up to two hands.
- **Per-frame vector:** 126 values, 63 per hand. If a hand is missing, its 63 values are zero.
- **Normalization:** per hand, the wrist is subtracted and the result is divided by the distance between the wrist and the middle knuckle. Position and distance to the camera do not change the result.
- **Time window:** one second of frames is taken and resampled to 30 fixed steps. If two frames are more than 200 ms apart, the window is discarded. The result is a 30 × 126 matrix.

The format is versioned in the code (`hands-126-v1` and `wrist-palm-v1`). The model stores those versions and the server rejects a model that does not match. Changing the normalization means capturing and training again.

## Three engines, one contract

| Engine | Enabled with | What it recognizes | Trained? |
|---|---|---|---|
| LSTM/GRU network | `--model-dir` | Closed vocabulary of 9 classes | Yes, but there is no model on real signs yet |
| Prototype bank | `--media-demo` | Numbers, alphabet and months | No |
| Greeting rule | `--gesture-demo` | «Hola» with a waving open hand | No |

All three return a gloss and a confidence, so they share the validator, the translator and the interface. The server supports one engine at a time. Without `--model-dir`, the interface reports that there is no model and only shows hand detection.

## Validation and translation

The validator accepts a gloss when its confidence is at least 0.85 for 10 consecutive frames. A class change, a confidence drop or a gap longer than 200 ms resets the count. The rule is in Python (`src/logic/validator.py`) and there is a Prolog version (`src/logic/lsp_rules.pl`) as a proof of concept.

The translator uses reviewed templates: `[YO, QUERER, AGUA]` is shown as «Yo quiero agua.». If a sequence has no template, the glosses are shown with the notice «Sin plantilla disponible», without completing free-form sentences.

## Planned training

With the open PeruSIL corpus (PUCP, CC0), the script `scripts/entrenar_perusil.sh` downloads the data, imports the hand landmarks, validates the corpus, and trains and evaluates the model. The plan picks 12 glosses with 655 clips. No real training has been run and the repository publishes no recognition metrics.
