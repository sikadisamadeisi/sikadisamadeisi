# Hi, I'm Chenjie Si 👋

[![School](https://img.shields.io/badge/Xiamen%20University-School%20of%20AI-1e3a8a?style=flat-square)](https://ai.xmu.edu.cn/)
[![Focus](https://img.shields.io/badge/Focus-MoE%20%7C%20Graph%20Learning%20%7C%20Embodied%20AI%20%7C%20LLM%20Agents-0f766e?style=flat-square)](https://github.com/sikadisamadeisi)
[![Email](https://img.shields.io/badge/Email-1436450784abc%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:1436450784abc@gmail.com)

🎓 Undergraduate in **Artificial Intelligence** at **Xiamen University**  
🔬 Researching **Mixture-of-Experts (MoE)**, **Graph Learning**, **Efficient Inference**, and **Embodied AI**  
🤖 Building **LLM Agent** runtimes and contributing to open-source AI & data infrastructure

---

## 🌟 Open-Source Contributions

| Project | Domain | Contribution | Status |
| :--- | :--- | :--- | :--- |
| **[pandas-dev/pandas](https://github.com/pandas-dev/pandas)**<br>![Stars](https://img.shields.io/github/stars/pandas-dev/pandas?style=flat-square&color=f59e0b) | Data Analysis & Tabular Computing | • Guarded zero-observation groups in Numba-accelerated `GroupBy.mean(engine="numba")` so all-`NaN` and unobserved categorical groups return `NaN` instead of raising `ZeroDivisionError` | [![PR #73340](https://img.shields.io/github/pulls/detail/state/pandas-dev/pandas/73340?style=flat-square&label=PR%20%2373340)](https://github.com/pandas-dev/pandas/pull/73340) |
| **[Arize-ai/phoenix](https://github.com/Arize-ai/phoenix)**<br>![Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=flat-square&color=f59e0b) | AI Observability & Tracing | • Reclaimed uvicorn logger handlers in `setup_logging()` when a prior `uvicorn.Config` already initialized loggers, restoring structured log formatting and level propagation | [![PR #18848](https://img.shields.io/github/pulls/detail/state/Arize-ai/phoenix/18848?style=flat-square&label=PR%20%2318848)](https://github.com/Arize-ai/phoenix/pull/18848) |
| **[UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai)**<br>![Stars](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?style=flat-square&color=f59e0b) | LLM Agent Evaluation | • Stopped forwarding generation `reasoning` parameters to OpenAI's `responses.input_tokens.count` endpoint to prevent HTTP 400 errors during native compaction token counting while preserving encrypted reasoning block accounting | [![PR #7464](https://img.shields.io/github/pulls/detail/state/UKGovernmentBEIS/inspect_ai/7464?style=flat-square&label=PR%20%237464)](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7464) |
| **[harbor-framework/harbor](https://github.com/harbor-framework/harbor)**<br>![Stars](https://img.shields.io/github/stars/harbor-framework/harbor?style=flat-square&color=f59e0b) | Sandboxed Agent Evaluation | • Bounded Daytona session command-status polling and log-fetch RPCs with per-call timeouts and transient-error retry recovery so stalled control-plane calls do not hang evaluation trials indefinitely | [![PR #4660](https://img.shields.io/github/pulls/detail/state/harbor-framework/harbor/4660?style=flat-square&label=PR%20%234660)](https://github.com/harbor-framework/harbor/pull/4660) |
| **[mnemosyne-oss/mnemosyne](https://github.com/mnemosyne-oss/mnemosyne)**<br>![Stars](https://img.shields.io/github/stars/mnemosyne-oss/mnemosyne?style=flat-square&color=f59e0b) | Local-First LLM Agent Memory | • Verified exclusive temporal expiration boundaries (`valid_until > as_of`) for knowledge-graph triple lifecycle queries<br>• Built an interactive CLI pending-write approval workflow (`hermes mnemosyne pending list/apply/discard`) with SHA-256 tamper checks, visible control/Unicode-tag escaping, and literal bank binding while keeping agent-side replay fail-closed<br>• Scoped Hermes initialization routing per context and re-verified read-only context policies across mixed-isolation home switches and deferred auto-sleep workers<br>• Purged deleted plaintext across SQLite free pages (`secure_delete`), FTS5 shadow segments, and WAL files on `forget` with atomic cache-generation guards<br>• Isolated `session`-scoped and `global`-scoped working memories sharing a source during `sleep()` episodic consolidation to prevent cross-session privacy leaks | [![PR #1628](https://img.shields.io/github/pulls/detail/state/mnemosyne-oss/mnemosyne/1628?style=flat-square&label=PR%20%231628)](https://github.com/mnemosyne-oss/mnemosyne/pull/1628)<br>[![PR #1599](https://img.shields.io/github/pulls/detail/state/mnemosyne-oss/mnemosyne/1599?style=flat-square&label=PR%20%231599)](https://github.com/mnemosyne-oss/mnemosyne/pull/1599)<br>[![PR #1567](https://img.shields.io/github/pulls/detail/state/mnemosyne-oss/mnemosyne/1567?style=flat-square&label=PR%20%231567)](https://github.com/mnemosyne-oss/mnemosyne/pull/1567)<br>[![PR #1441](https://img.shields.io/github/pulls/detail/state/mnemosyne-oss/mnemosyne/1441?style=flat-square&label=PR%20%231441)](https://github.com/mnemosyne-oss/mnemosyne/pull/1441)<br>[![PR #1432](https://img.shields.io/github/pulls/detail/state/mnemosyne-oss/mnemosyne/1432?style=flat-square&label=PR%20%231432)](https://github.com/mnemosyne-oss/mnemosyne/pull/1432) |
| **[xdit-project/xDiT](https://github.com/xdit-project/xDiT)**<br>![Stars](https://img.shields.io/github/stars/xdit-project/xDiT?style=flat-square&color=f59e0b) | Distributed Diffusion Inference | • Trimmed `yunchang`-backed attention unit and multi-GPU tests down to active production callers while preserving test-layout checks<br>• Modularized fast-attention calibration and step-state management into `xfuser.core.fast_attention` with lazy re-exports and backward-compatible `reset_attention_stepi` semantics<br>• Refactored `xFuserArgs.create_config()` into modular per-config builders while preserving lazy-import and distributed validation ordering<br>• Fixed 5D latent tensor memory-format selection (`channels_last_3d` vs `channels_last`) in 3D VAE decoding for `Qwen-Image` models | [![PR #1206](https://img.shields.io/github/pulls/detail/state/xdit-project/xDiT/1206?style=flat-square&label=PR%20%231206)](https://github.com/xdit-project/xDiT/pull/1206)<br>[![PR #1116](https://img.shields.io/github/pulls/detail/state/xdit-project/xDiT/1116?style=flat-square&label=PR%20%231116)](https://github.com/xdit-project/xDiT/pull/1116)<br>[![PR #1069](https://img.shields.io/github/pulls/detail/state/xdit-project/xDiT/1069?style=flat-square&label=PR%20%231069)](https://github.com/xdit-project/xDiT/pull/1069)<br>[![PR #1038](https://img.shields.io/github/pulls/detail/state/xdit-project/xDiT/1038?style=flat-square&label=PR%20%231038)](https://github.com/xdit-project/xDiT/pull/1038) |

---

## 🔬 About Me & Research

I am an undergraduate researcher at the School of Artificial Intelligence, Xiamen University, experienced in end-to-end deep learning research from literature review, architecture design, and PyTorch implementation to baseline reproduction, ablation studies, and academic writing.

- **Core Research Areas:** Mixture-of-Experts (MoE) · Graph MoE & Hypergraph Learning · Model Quantization & Efficient Inference · Vision-Language-Action (VLA) & Embodied AI
- **Engineering Expansion:** Production-grade **LLM Agent** architectures, memory consolidation, tool execution, and distributed AI systems

---

## 🛠️ Current Project

### 🤖 [Research-Coding-Agent](https://github.com/sikadisamadeisi/research-coding-agent) *(In Active Development)*

A lightweight, modular Agent Runtime designed for automated research and repository-level coding tasks:
- **Core Loop:** Planning · Tool Calling · Context & Episodic Memory Management
- **Execution:** Repository Understanding · Sandboxed Python / Shell Execution · Automatic Testing & Retry
- **Interfaces:** MCP Integration · FastAPI / CLI · Docker

---

## 💻 Tech Stack

**Languages & Systems**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**AI & Machine Learning**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
`Mixture-of-Experts` · `Graph Neural Networks` · `Model Quantization` · `Efficient Inference` · `VLA / Embodied AI` · `LLM Agents & MCP`

---

## 📫 Contact & Opportunities

- 🚀 Open to **AI / LLM Agent / AI Infra** research & engineering internship opportunities
- 🎓 School of Artificial Intelligence, Xiamen University
- 📧 Email: [1436450784abc@gmail.com](mailto:1436450784abc@gmail.com)
