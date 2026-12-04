# Hindsight — memory for agents that learns

[![Hindsight — memory that learns](https://linnoff88-dev.github.io/arckhe-hindsight/guia/)](https://linnoff88-dev.github.io/arckhe-hindsight/

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Hindsight is a long-term memory system for AI agents, created by Vectorize and open source under the MIT license. It is for people who build agents, bots or assistants that need to remember conversations and decisions from one session to the next. Instead of only storing the history, it extracts facts, merges the repeated ones and forms beliefs with evidence, so the agent learns over time. To use it, you need Python 3.11 or Docker and a language model, which can be your Claude or Codex subscription or a local model.

## 📖 User guide

Full guide (landing + step by step): **https://linnoff88-dev.github.io/arckhe-hindsight/

## About this repository

This is a **mirror** of [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) (commit `d5b1d42`, 10/14/2026, version 1.0.0), maintained by ARCKHÉ with a guide in Portuguese, English and Spanish. All code and credit belong to **Vectorize AI, Inc.** ([LICENSE](LICENSE), MIT).

- The original README, in English, is at [README.upstream.md](README.upstream.md).
- The original project's CI workflows were removed from the mirror (only the guide deploy remains).
- To install the official plugin, use the original repository: `claude plugin marketplace add vectorize-io/hindsight`.

## Quick start (local, no API key)

```bash
pip install hindsight-embed
hindsight-embed configure \
  --env HINDSIGHT_API_LLM_PROVIDER=claude-code \
  --env HINDSIGHT_API_EMBEDDINGS_LOCAL_MODEL=BAAI/bge-m3
hindsight-embed memory retain default "The user prefers short answers"
hindsight-embed memory recall default "How does the user like answers?"
hindsight-embed memory reflect default "What patterns show up in the preferences?"
```

The `claude-code` provider uses your Claude Pro/Max subscription (personal, local use, according to the documentation). `BAAI/bge-m3` replaces the default vectors, which are English only, with a multilingual model.

---

[ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ai/) · open, free content about practical AI
