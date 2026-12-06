# AI Labo — Agent Harness Engineering Open Benchmark Dataset & Full Reports

* **Interactive Trial Explorer (GitHub Pages):** https://tappers-labo.github.io/ai-labo-benchmark-data
* **Block 5 Bill of Design (JA Viewer):** https://tappers-labo.github.io/ai-labo-benchmark-data/#doc=bill-of-design
* **Isolated Sandbox Architecture (JA Viewer):** https://tappers-labo.github.io/ai-labo-benchmark-data/#doc=sandbox-architecture
* **Dataset Repository:** https://github.com/tappers-labo/ai-labo-benchmark-data
* **YouTube Walkthroughs (Lv.1):** [English (Tappers AI Labo)](https://www.youtube.com/@tappers-labo-en) | [日本語 (Tappers AI Labo 日本語)](https://www.youtube.com/@tappers-labo-jp)
* **Experiments Covered:** `104` (`E01–E103 + E56A`) | **Full Reports (JA):** `104` | **Sanitized Raw Runs:** `103` | **Raw JSON Files:** `1978`

## Directory Structure

- `index.html` — Self-contained bilingual (EN / 日本語) Trial Explorer + built-in Markdown reader (lazy-loaded Mermaid.js diagrams with offline fallback)
- `data/experiments_master.csv` / `.json` / `.jsonl` — Unified ledger of all 104 benchmarks + per-trial digest
- `data/bill_of_design.json` & `data/bill_of_design_ja.md` — Frozen Block 5 (v2.0) Design Criteria, immutable requirements, subtraction list, & traceability ledger
- `data/sandbox_architecture_ja.md` — Sanitized Proxmox + systemd isolated benchmark infrastructure design & security boundary notes
- `data/reports/<exp_id>.md` — Sanitized full Japanese lab reports for all 104 experiments (`E01`–`E103` + `E56A`)
- `data/runs/<exp_id>/evidence/*.json` — Aggregate `usage.json`, `comparison-summary.json`, `independent-tests.json`, `run-summary.json`, `execution-traces.json`, and `actions.json`
- `data/runs/<exp_id>/trials/trial-XX/*.json` — Per-trial raw artifacts from counterbalanced runs
- `data/manifest.json` — SHA-256 checksums and zero-leak verification receipt

## Methodology Notes

- **Isolation:** Zero-NIC Debian Proxmox VMs with 3-UID OS isolation (agent / runner / hidden grader) and QGA serial relay.
- **Primary Cost Metric (`effective_cached_usd`):** Applies Google's 90% implicit prefix-cache discount (`0.1x` cached prompt rate, `1.0x` uncached input).
- **Sanitization:** Host usernames, local filesystem paths, `file://` URIs, private IPs, and token-shaped strings are automatically scrubbed before export.

## Feedback, Questions & Experiment Ideas

- 💬 **Questions, Discussions & Benchmark Requests:** [https://github.com/tappers-labo/ai-labo-benchmark-data/discussions](https://github.com/tappers-labo/ai-labo-benchmark-data/discussions) *(English & 日本語 welcome!)*
- 🐛 **Data / Report / Viewer Issues:** [https://github.com/tappers-labo/ai-labo-benchmark-data/issues](https://github.com/tappers-labo/ai-labo-benchmark-data/issues)

## Quick Local Inspection

```bash
python3 -m http.server 8080
# Open http://localhost:8080/#report=E103 or http://localhost:8080/#doc=bill-of-design
```
