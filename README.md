# To Run or Not to Run

This repository contains the public artifact for the ISSTA 2026 paper
"To Run or Not to Run: Analyzing the Cost-Effectiveness of Code Execution in
LLM-Based Program Repair".

The artifact studies how different execution policies affect LLM-based program
repair on SWE-bench Lite and SWE-bench Verified. The git tree keeps the
experiment runner, prompts, Docker/SWE-bench integration scripts, analysis code,
dashboard source, figures, and compact data files. Full raw execution
trajectories, generated patches, predictions, and SWE-bench CLI evaluation
reports are distributed as GitHub Release archives under
[`v1.0.0-trajectories`](https://github.com/mathieu0905/To_Run_Or_Not_To_Run/releases/tag/v1.0.0-trajectories)
to keep the git repository lightweight.

## Execution Trajectories & Evaluation Reports

All **3,865 execution trajectories** (`trace.jsonl`), prompts (`prompt.txt`),
generated patches (`patch.diff`), predictions, and `sb-cli` evaluation reports
are available in the
[`v1.0.0-trajectories`](https://github.com/mathieu0905/To_Run_Or_Not_To_Run/releases/tag/v1.0.0-trajectories)
GitHub Release:

| Asset | Size | Contents |
| --- | --- | --- |
| `trajectories-swebenchlite.tar.gz` | ~71 MB | **2,000 trajectories** (`output/swebenchlite/`): `claude_code`, `claude_code_glm`, `codex`, `opencode` × 5 modes × 100 instances |
| `trajectories-swebenchverified.tar.gz` | ~88 MB | **1,865 trajectories** (`output/swebenchverified/`): `claude_code` (500), `codex` (500), `opencode` (500), `claude_code_glm` (365) across all 5 modes |
| `predictions-and-reports.tar.gz` | ~8.2 MB | Aggregated predictions (`predictions/`, `sbcli_preds/`) and SWE-bench CLI evaluation reports (`sb-cli-reports/`) |
| `SHA256SUMS.txt` | — | SHA-256 checksums for archive verification |

Download and extract into the repository root:

```bash
gh release download v1.0.0-trajectories -R mathieu0905/To_Run_Or_Not_To_Run
sha256sum -c SHA256SUMS.txt
tar -xzf trajectories-swebenchlite.tar.gz
tar -xzf trajectories-swebenchverified.tar.gz
tar -xzf predictions-and-reports.tar.gz
```

Or with `curl`:

```bash
BASE="https://github.com/mathieu0905/To_Run_Or_Not_To_Run/releases/download/v1.0.0-trajectories"
for f in trajectories-swebenchlite.tar.gz trajectories-swebenchverified.tar.gz predictions-and-reports.tar.gz SHA256SUMS.txt; do
  curl -fLO "$BASE/$f"
done
sha256sum -c SHA256SUMS.txt
tar -xzf trajectories-swebenchlite.tar.gz
tar -xzf trajectories-swebenchverified.tar.gz
tar -xzf predictions-and-reports.tar.gz
```

After extraction, raw traces live at
`output/<dataset>/<agent>/<mode>/<instance>/trace.jsonl` (alongside `patch.diff`
and `prompt.txt`), matching the layout expected by the scripts under `analysis/`.

## Execution Policies

The code uses the following mode names:

| Mode | Description |
| --- | --- |
| `run_free` | Prohibited execution: the agent repairs using static reasoning only. |
| `run_less` | Quota-limited execution: the agent receives a small execution budget `k`. |
| `run_cost` | Budget-guided execution: the agent is prompted to trade off execution cost and expected information gain. |
| `run_full` | Unrestricted execution baseline. |

Some hard-limit experiments live under `experiments/hard_limit/` and remove
execution tools at the runner level for stricter policy enforcement.

## Repository Layout

```text
.
├── analysis/                 # Paper analysis scripts and compact summaries
├── dashboard/                # Next.js dashboard for inspecting runs
├── data/                     # SWE-bench Lite/Verified metadata used by scripts
├── docker/                   # Docker image build and test scripts
├── docs/                     # Usage notes for Docker, models, figures, and submission
├── experiments/              # Core runner, prompts, agent wrappers, tests
├── figures/                  # Figure-generation scripts and rendered figures
├── configs/queues/           # Batch queues used for release experiments
└── scripts/                  # Launchers, prediction generation, and submission helpers
```

SWE-bench and `sb-cli` are external dependencies. Install them from their
upstream projects when you need official evaluation or report submission.

## Setup

```bash
git clone https://github.com/mathieu0905/To_Run_Or_Not_To_Run.git
cd To_Run_Or_Not_To_Run
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install datasets pytest pyyaml numpy pandas scipy matplotlib seaborn
```

For Docker-based SWE-bench execution, install Docker and build the required
images with the scripts in `docker/`. Agent credentials are read from
environment variables such as `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, and
`OPENAI_API_KEY`; no credentials are stored in this repository.

The dashboard is optional:

```bash
cd dashboard
npm install
npm run dev
```

## Running Experiments

Single instance:

```bash
python experiments/runner.py django__django-11099 run_free
python experiments/runner.py django__django-11099 run_less 2
python experiments/runner.py django__django-11099 run_cost
python experiments/runner.py django__django-11099 run_full
```

You can choose the agent type and timeout through the optional positional
arguments accepted by `experiments/runner.py`.

Batch scripts are provided for larger runs:

```bash
bash scripts/run_codex.sh -f
bash scripts/run_claude.sh -f
bash scripts/run_codex_verified.sh -f
bash scripts/run_claude_verified.sh -f
```

Generated traces, prompts, patches, and result JSON files are written under
ignored output directories such as `output/` and `logs/`.

## Analysis

The public release includes compact analysis inputs and reports under
`analysis/`, plus the scripts used to regenerate paper tables and figures.
Examples:

```bash
python analysis/RQ2_effectiveness_cost/analyze_rq1.py
python analysis/RQ2_effectiveness_cost/analyze_rq2.py
python analysis/RQ3_why_limited_impact/rq3_comprehensive_analysis.py
python figures/fig1_passrate_ci.py
```

Prediction generation and SWE-bench submission helpers:

```bash
python experiments/prepare_sbcli_predictions.py
python scripts/generate_predictions.py
bash scripts/submit_to_swebench.sh
```

To run scripts that consume raw traces or evaluation reports directly, download
and extract the archives from the
[`v1.0.0-trajectories`](https://github.com/mathieu0905/To_Run_Or_Not_To_Run/releases/tag/v1.0.0-trajectories)
release into the repository root (or regenerate outputs locally).

## Public Release Notes

This repository was cleaned for public artifact release:

- kept source code, scripts, prompt templates, Docker helpers, dashboard source,
  figure scripts, compact datasets, and summarized analysis outputs in git;
- published the full raw trajectories (`output/`), predictions (`predictions/`,
  `sbcli_preds/`), and SWE-bench CLI reports (`sb-cli-reports/`) as downloadable
  archives in GitHub Release
  [`v1.0.0-trajectories`](https://github.com/mathieu0905/To_Run_Or_Not_To_Run/releases/tag/v1.0.0-trajectories);
- removed backups, `.next` builds, local logs, local Docker auth/config files,
  editor settings, and Python bytecode, and updated `.gitignore` so regenerated
  artifacts stay out of version control.

## Citation

If you use this artifact, please cite the corresponding ISSTA 2026 paper. The
final BibTeX entry will be added after the proceedings metadata is available.
