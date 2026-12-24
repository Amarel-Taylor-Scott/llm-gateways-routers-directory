---
name: llm-gateways-routers-directory
description: Pure-stdlib CLI and machine-readable directory of open-source and managed LLM gateways, proxies, and model routers with license metadata and JSON/CSV export.
---

# llm-gateways-routers-directory Skill

Use `llm-gateways-routers-directory` to compare, filter, and export metadata for open-source and managed LLM gateways and routing proxies (distinct from inference engines and raw endpoints).

## Core Commands

```bash
pip install -e .
gateway-dir list --open-source
gateway-dir search router
gateway-dir export --format json > gateways.json
python3 main.py generate
```

## Calibration and Multi-Silo Org Brain Integration

- Combine routed model calls with shared local Multi-Silo Org Brain memory in [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator) (`v0.8.0`) and continuous `0-100` analog confidence calibration (`70%` default usable confidence floor).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents.
