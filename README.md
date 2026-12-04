<p align="right"><a href="./README.de.md">🇩🇪 Deutsch</a> · <a href="./README.md">🇬🇧 English</a></p>

# Christoph Ludwig genannt Grosse

## Applied AI & Agent Systems Engineer

I design and implement AI systems that remain understandable under real-world
constraints: edge hardware, local execution, changing state, model failures,
and the need to explain what happened after a run.

My focus is engineering that can be inspected and tested: deterministic agent
orchestration, local edge AI, provenance-aware data pipelines, security
boundaries, and verification tooling.

My work connects applied AI with serious systems engineering:

- deterministic control planes for AI agents
- provenance-first data preparation and training workflows
- local LLM runtime architecture and explicit security boundaries
- hardware-agnostic voice-assistant architecture
- reproducible tests, receipts, state transitions, and recovery paths

## Roles I am targeting

AI Engineer, LLM Infrastructure Engineer, Applied AI Engineer, Agent Systems
Engineer, Edge AI Engineer, or AI Platform Engineer roles where reliable model
integration and strong software engineering matter equally.

## Selected projects

| Project | What it demonstrates |
|---|---|
| [Optimismus Prime](https://github.com/Chappie-2Pac/optimismus-prime) | SQLite CAS state transitions, lease fencing, deterministic dispatch, receipts, replay handling, and recovery |
| [Chappie](https://github.com/Chappie-2Pac/chappie-public) | Integrated provenance-first data curation, deterministic teaching units, quality gates, and Unsloth/QLoRA training orchestration |
| [Seniorbot](https://github.com/Chappie-2Pac/seniorbot) | ASR → dialogue → local LLM → TTS orchestration with replaceable adapters and bounded state |

Chappie combines its orchestration core with an integrated data-curation layer: source extraction, provenance-aware chunking, teaching-unit generation, validation, review, and export continue into a GPU-first Unsloth/QLoRA training path. The public repository presents the reproducible engineering surface; private datasets, model weights, and runtime artifacts remain outside the public snapshot.

## Verification

- [![Optimismus Prime CI](https://github.com/Chappie-2Pac/optimismus-prime/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chappie-2Pac/optimismus-prime/actions/workflows/ci.yml) Full control-plane verification suite: 1,131 tests passing locally; CI runs the same suite under Python 3.11
- [![Chappie CI](https://github.com/Chappie-2Pac/chappie-public/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chappie-2Pac/chappie-public/actions/workflows/ci.yml) [Public v1.0.4 release](https://github.com/Chappie-2Pac/chappie-public/releases/tag/v1.0.4) with 618 offline tests passing, 9 skipped, a workflow demo receipt, and Rust engine smoke tests
- [![Seniorbot CI](https://github.com/Chappie-2Pac/seniorbot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chappie-2Pac/seniorbot/actions/workflows/ci.yml) [Seniorbot v0.1.1 release](https://github.com/Chappie-2Pac/seniorbot/releases/tag/v0.1.1) with a Python 3.10–3.12 test matrix

## Proof gallery

| Chappie CLI and tmux sidebar | Optimismus Prime release gate | Seniorbot pipeline contract |
|---|---|---|
| ![Chappie tmux proof](https://raw.githubusercontent.com/Chappie-2Pac/chappie-public/v1.0.4/docs/assets/chappie-tmux-proof.svg) | ![Optimismus verification proof](https://raw.githubusercontent.com/Chappie-2Pac/optimismus-prime/v1.0.1/docs/assets/optimismus-verification-proof.svg) | ![Seniorbot pipeline proof](https://raw.githubusercontent.com/Chappie-2Pac/seniorbot/v0.1.1/docs/assets/seniorbot-pipeline-proof.svg) |

These are illustrative terminal transcript cards based on real local runs, not
screenshots or generated product mockups.

## How to frame the work

> Developed a deterministic, auditable LLM data-engineering and fine-tuning
> framework in Python and Rust, with CUDA/QLoRA training paths, provenance and
> quality gates, an explicit Access Guard security layer, and edge-deployment
> contracts for Jetson-class hardware.

The public repositories use curated release snapshots so a reviewer can
read the engineering surface quickly. In an interview, I can walk through the
design decisions, failure modes, and verification evidence behind each release.
The implementation was developed iteratively in a private workspace with
hundreds of commits; these public repositories are intentionally curated
source-only release snapshots, not the complete private development history.

## How I approach AI engineering

1. Define the state, contracts, and failure modes before adding model
   capabilities.
2. Keep provenance and evidence close to the data and the execution path.
3. Make safety decisions explicit in code instead of relying on prompt
   conventions.
4. Build the test harness and recovery path as part of the feature.
5. Separate reusable engineering from deployment-specific hardware, data, and
   operations.

## Core technologies

Python · POSIX shell · SQLite · Git · Linux · pytest · local LLM runtimes ·
Unsloth/QLoRA · ASR/TTS adapter design · YAML/JSON workflow contracts ·
provenance and data quality tooling · explicit security boundaries

## Portfolio case studies

- [Chappie — data and QLoRA pipeline](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/chappie)
- [Seniorbot — local edge voice assistant](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/seniorbot)
- [Optimismus Prime — agent orchestration](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/optimismus-prime)
- [About my engineering approach](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/about)

## Start here

- Read the [Optimismus Prime architecture](https://github.com/Chappie-2Pac/optimismus-prime#architecture) for the control-plane design.
- Run the [Chappie v1.0.4 quickstart](https://github.com/Chappie-2Pac/chappie-public#quick-start) for integrated provenance-aware data preparation and training orchestration.
- Try the [Chappie offline demo](https://github.com/Chappie-2Pac/chappie-public#offline-demo) for a model-free, GPU-free first proof.
- Open the [Chappie CLI entrypoint](https://github.com/Chappie-2Pac/chappie-public/blob/v1.0.4/scripts/run_chappie_tmux.py) to see the supported launcher.
- Review the [Seniorbot pipeline](https://github.com/Chappie-2Pac/seniorbot#architecture) for edge voice-AI boundaries.

## Contact

Portfolio: [Werkstatt Core on ChatGPT](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/)

LinkedIn: [Christoph Ludwig genannt Grosse](https://linkedin.com/in/christoph-ludwig-enannt-grosse-a7b830452)

Email: [ludwig-grosse@gmx.de](mailto:ludwig-grosse@gmx.de)
