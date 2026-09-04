# AGENTS.md — NemoClaw

## Project

**NemoClaw** — Governed shell for evaluating NVIDIA NemoClaw on Anvil.

## Scope

- In scope: Evaluation manifests, benchmarking scripts, test harness configurations, and hygiene reports.
- Out of scope: Upstream proprietary NVIDIA binary blobs.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Conventions

- Follow Conventional Commits format (`feat:`, `fix:`, `chore:`, `docs:`, etc.)
- Branch naming: `type/agent/short-desc`
- Strict secret hygiene: never commit credentials, tokens, or private keys
- License: Apache 2.0

## Governance

This repository adheres to the HUMMBL fleet governance standard and Crab Protocol.
