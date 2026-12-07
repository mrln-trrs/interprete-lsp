---
id: cUZkuZByuckkh5zqHqBF
title: Peruvian Sign Language (LSP) Interpreter with AI
excerpt: Academic prototype that turns camera signs into glosses and Spanish text: hand detection, an LSTM/GRU network, stability rules and templates. It does not have a model trained on real signs yet.
status: published
name: LSP Interpreter
summary: Peruvian Sign Language interpretation prototype from a regular camera, with a closed vocabulary and no trained model yet.
projectStatus: active
stack: [Python 3.11, MediaPipe, TensorFlow/Keras, Flask, Prolog, Arduino]
repoUrl: https://github.com/mrln-trrs/interprete-lsp
startedAt: 2026-09-08
sections: [architecture, decisions]
---

Most hearing people in Peru do not know Peruvian Sign Language. **LSP Interpreter** is an academic prototype that takes video from a regular camera, extracts hand landmarks with MediaPipe and proposes a gloss for each sign. Accepted glosses are assembled into a Spanish sentence, shown on screen and, if the user turns it on, read aloud.

The capture, training and inference code and the API work end to end. **There is no model trained on real signs yet**: the corpus is missing. Training on the open PeruSIL corpus is planned on another PC through Docker (`scripts/entrenar_perusil.sh`). Meanwhile, the demo uses a prototype bank and a geometric rule for the «Hola» greeting.

- **Vision:** 21 landmarks per hand, 126 values per frame, normalized to the wrist.
- **Model:** a one-second window resampled to 30 steps and an LSTM/GRU network, not trained yet.
- **Supervision:** a gloss is accepted only with confidence of at least 0.85 for 10 consecutive frames.
- **Output:** text, optional local speech and optional Arduino.
- **Quality:** automated test suite; the repo audit keeps the verdict «not fit for release».

Course project for Artificial Intelligence (UPSJB, 2026). The source code is public on GitHub.
