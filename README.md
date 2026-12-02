# AI Labo — Agent Harness Engineering Open Benchmark Dataset

* **Interactive Trial Explorer (GitHub Pages):** https://tappers-labo.github.io/ai-labo-benchmark-data
* **Dataset Repository:** https://github.com/tappers-labo/ai-labo-benchmark-data
* **Experiments Covered:** `104` (`E01`–`E95` + `E56A`) | **Sanitized Raw Runs:** `103` | **Raw JSON Files:** `1978`

## Directory Structure

- `index.html` — Self-contained bilingual (EN / 日本語) Trial Explorer (works offline over `file://` and live on GitHub Pages)
- `data/experiments_master.csv` / `.json` / `.jsonl` — Unified ledger of all 96 benchmarks + per-trial digest
- `data/bill_of_design.json` — Frozen Block 5 (v2.0) Design Criteria & experiment verdicts
- `data/runs/<exp_id>/evidence/*.json` — Aggregate `usage.json`, `comparison-summary.json`, `independent-tests.json`, `run-summary.json`, `execution-traces.json`, and `actions.json`
- `data/runs/<exp_id>/trials/trial-XX/*.json` — Per-trial raw artifacts from counterbalanced `AB`/`BA` runs
- `data/manifest.json` — SHA-256 checksums and zero-leak verification receipt

## Methodology Notes

- **Isolation:** Zero-NIC Debian Proxmox VMs with 3-UID OS isolation (agent / runner / hidden grader) and QGA serial relay.
- **Primary Cost Metric (`effective_cached_usd`):** Applies Google's 90% implicit prefix-cache discount (`0.1x` cached prompt rate, `1.0x` uncached input).
- **Sanitization:** Host usernames, local filesystem paths, `file://` URIs, private IPs, and token-shaped strings are automatically scrubbed before export.

## Quick Local Inspection

```bash
python3 -m http.server 8080
# Open http://localhost:8080/#cluster=CLUSTER1&exp=E95
```
