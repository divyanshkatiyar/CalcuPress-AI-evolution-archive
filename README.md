# 🤖 [CalcuPress-AI-evolution-archive](https://divyanshkatiyar.github.io/CalcuPress-AI-evolution-archive/) (V3 → V15.5.6)

[![Status](https://img.shields.io/badge/Status-End%20of%20Life-red)](#end-of-life-notice)
[![Range](https://img.shields.io/badge/Range-Evolution-blue)](#evolution-at-a-glance)
[![Peak Parameters](https://img.shields.io/badge/Peak%20Parameters-Checkpoints-brightgreen)](#architecture-checkpoints)
[![Final Parameters](https://img.shields.io/badge/Final%20Parameters-Checkpoints-informational)](#architecture-checkpoints)
[![PWA Ready](https://img.shields.io/badge/PWA-Ready-success)](#offline-pwa-archive)

> **A version-by-version technical record of TinyGPT, TinyML, and the later CalcuPress AI application line** — tracing the continuous evolution from a compact NumPy neural-chat foundation to the final archived **V15.5.6** implementation.

---

## Overview

This repository preserves the completed technical lineage of the **TinyGPT** project across **22 documented milestones** and **17 archived Python source files**. Beginning as a single-block, pure-NumPy GPT-style conversational model (`TinyGPT`), expanding through the `TinyML` local-model identity, and culminating in the `CalcuPress AI` application line, the archive documents how the neural core, byte-level BPE tokenizer, persistent knowledge graph, and mobile interface evolved together.

* **Documented Range:** `V3` → `V15.5.6`
* **Peak Capacity:** `8,501,760` parameters (`V14–V14.1`)
* **Final Architecture:** `7,358,208` parameters (`V15–V15.5.6`, six-block RoPE/RMSNorm transformer)
* **Final Vocabulary:** `4,096` BPE capacity

---

## Evolution at a Glance

The project developed across five distinct eras, with each era preserving prior capabilities while extending a specific layer of the system:

| Era | Version Range | Theme | Core Contributions |
| :--- | :--- | :--- | :--- |
| **Era 1** | `V3 – V5` | **Foundation** | Compact NumPy GPT baseline, manual backprop/Adam, file-fingerprinted memory routing, and creative sampling with deterministic persona protection. |
| **Era 2** | `V6 – V10` | **Learning & Reasoning** | Multi-format dataset ingestion (`TXT/JSON/JSONL/CSV`), structured subject–relation–object facts, transitive graph closure, AST-safe math, and long-form budgets up to 448 tokens. |
| **Era 3** | `V11 – V13.2` | **Capacity & Mobile** | Expansion to 2 blocks (`1.92M` params), validation-aware rollback training, priority-queue BPE encoding, streaming JSONL ingestion, and Android shared-storage discovery. |
| **Era 4** | `V14 – V14.1` | **Expanded Transformer** | Major scale-up to 6 blocks (`8.50M` params), 384-token context, 4K BPE vocabulary, KV-cached streaming, and strict response-integrity validation gates. |
| **Era 5** | `V15 – V15.5.6` | **Adaptive Chat & CPU Opt** | RoPE, RMSNorm, and tied embeddings (`7.36M` params), BM25 retrieval, atomic JSONL writes, Tkinter/mobile UI, fused QKV projections, and incremental BPE. |

---

## Architecture Checkpoints

| Model Family | Blocks | Embedding (d) | Heads | Feed-Forward | Context Window | Vocab Size | Parameters |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **V3 – V10** | 1 | 96 | 1 | 256 | 256 | 2,048 | `506,208` |
| **V11 – V13.2** | 2 | 192 | 2 | 1,024 | 256 | 2,048 | `1,921,408` |
| **V14 – V14.1** | 6 | 256 | 2 | 1,536 | 384 | 4,096 | `8,501,760` |
| **V15 – V15.5.6** | 6 | 256 | 2 | 1,536 | 384 | 4,096 *(capacity)* | `7,358,208` |

### Why Parameter Count Shifts from V14 (`8.50M`) to V15 (`7.36M`)
Rather than scaling down the network, **V15** retains the full six-block architecture (`d=256`, `FF=1,536`, `context=384`) while modernizing parameter sharing:
1. **Rotary Position Embeddings (RoPE):** Replaces the learned positional embedding table.
2. **Tied Embeddings:** Shares weights between the input token lookup matrix and the output vocabulary projection.
3. **RMSNorm:** Replaces standard layer normalization with root-mean-square feature normalization.

---

## Core Technical Systems

* **Byte-Level BPE Tokenizer:** Starts from UTF-8 byte fallback; upgraded in `V13` to a priority-queue encoder, extended in `V14` to 4,096 slots while preserving legacy IDs, and optimized in `V15.5.6` with incremental adjacent-pair count updates.
* **Manual NumPy Training Pipeline:** Implements explicit forward/backward passes, cross-entropy loss, and Adam/AdamW updates with corpus signatures, validation-loss rollback checks (`V12`), and reusable scratch buffers (`V15.5.6`).
* **Knowledge & Graph Reasoning:** Progresses from flat memory pairs to structured subject–relation–object records (`V7`), recursive graph reachability (`V8`), and BM25-ranked prompt-aware retrieval (`V15.5`).
* **Resilient Local Persistence:** Stores checkpoints, tokenizer state, and JSONL knowledge locally with Android shared-storage discovery (`V13.2`), lock-aware atomic file writes (`V15.5.2`), and checkpoint synchronization (`V15.5.6`).
* **Inference & Decoding Engine:** Features KV-cached autoregressive decoding (`V14`), no-repeat n-gram banning (`V15.5.1`), provisional streaming with post-validation rollback (`V15.5.3`), and fused Q/K/V projections (`V15.5.6`).

---

## Archive Inventory

### Primary Source Files (17 Python Implementations)

| Era | Archived Filenames |
| :--- | :--- |
| **Foundation** | `TinyGPT_Chatbot_v3.py`, `TinyGPT_Chatbot_v4.py`, `TinyGPT_v5_creative.py` |
| **Learning & Reasoning** | `TinyGPT_V6.py`, `TinyGPT_V7.py`, `TinyGPT_V8.py`, `TinyGPT_V9.py`, `TinyGPT_V10.py` |
| **Capacity & Mobile** | `TinyGPT_V11_Capacity.py`, `TinyGPT_V12_Balanced.py`, `TinyGPT_V13_2_MemoryStorageFix.py` |
| **Expanded Transformer** | `TinyGPT_V14_Expanded.py` |
| **Adaptive Chat (`CalcuPress AI`)** | `CalcuPress_AI_V15_5.py`, `CalcuPress_AI_V15_5_1.py`, `CalcuPress_AI_V15_5_2.py`, `CalcuPress_AI_V15_5_3.py`, `CalcuPress_AI_V15_5_6.py` |

### Supplementary Milestone Documentation
Intermediate milestones documented in the report include `TinyGPT_V13.py` (+ changelog), `TinyGPT_V13_1_MemoryFix.py`, `TinyGPT_V12_vs_V13_2_Complete_Comparison.md`, `TinyGPT_V14_1_LanguageIntegrity.py`, `TinyGPT_V15_AdaptiveChat.py` (+ README), `TinyGPT_V15_4_Material_Chat.py`, and `TinyGPT_V15_4_Alpaca_Training.py`.

---

## Offline PWA Archive

This repository hosts the interactive **TinyGPT Evolution Report** (`index.html`) configured as a self-contained **Progressive Web App (PWA)** for GitHub Pages:

* **Zero External Dependencies:** All CSS, interactive filtering, search, and architectural tables are embedded directly inside `index.html`.
* **Offline-First Caching:** Powered by `sw.js` and `manifest.json` so the entire technical archive can be installed and browsed offline on desktop and mobile devices.

```text
├── index.html      # Self-contained interactive evolution report
├── manifest.json   # PWA web app manifest (standalone mode)
├── sw.js           # Cache-first service worker for offline access
├── icon-192.png    # 192×192 PWA app icon
└── icon-512.png    # 512×512 PWA app icon
```

---

## End-of-Life Notice

> **REST IN PEACE, TINYGPT.**  
> From a compact NumPy neural model to an adaptive local chat system, the project leaves behind a complete record of experimentation, architecture, training, memory, retrieval, and mobile engineering. Development is closed; its history is preserved.

*Archive compiled 18 December 2026.*
