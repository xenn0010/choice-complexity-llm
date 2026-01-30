# Experiments: How to Run and Expected Outputs

This document describes how to run the experiments included in this repository and the expected outputs. It assumes you have installed dependencies listed in `requirements.txt`.

Prerequisites
- Python 3.9+
- Install requirements: `pip install -r requirements.txt`
- Optional: Set `OPENAI_API_KEY` env var if running with real LLMs.

Available experiment scripts (in `experiments/`)
- `demo_with_results.py`: Synthetic demo using mock LLM backend. No API needed. Produces `results/demo/` with CSV, JSON summary, and plots. Use this to quickly verify reproducibility.
- `run_benchmark.py`: Runs full benchmark (can use OpenAI if API key set). Reads `configs/default.yaml` for settings and saves results to `results/run_TIMESTAMP/`.
- `ablation_study.py`: Runs CCI/ILDC component ablations and saves aggregated tables and plots.
- `plotting.py`: Utility to generate plots from results CSV files.

Running the demo (recommended first)
1. From repository root, run:

   python experiments/demo_with_results.py

2. Expected outputs (directory `results/demo/`):

   - `demo_results.csv`: Per-sample experiment data (choices, cci, ildc, controller action, latency)
   - `summary.json`: Aggregate metrics (mean CCI, mean ILDC, accuracy by strategy)
   - `plots/`: Figures described in `README.md` (CCI vs ILDC, controller effects)

Running full benchmark with OpenAI
1. Export API key:

   export OPENAI_API_KEY="sk-..."

2. Run benchmark with config:

   python experiments/run_benchmark.py --config configs/default.yaml

3. Expected outputs (e.g., `results/run_20260129_1530/`):

   - `benchmark_results.csv`
   - `aggregate_metrics.json`
   - `plots/` (performance and correlation figures)
   - `logs/` (detailed run logs)

Running ablation studies

   python experiments/ablation_study.py --config configs/ablation.yaml

Outputs
- CSV files for each ablation condition
- Aggregated summary tables (mean/SEM)
- Plots comparing controller strategies and metric contributions

Notes on reproducibility
- Each script accepts a `--seed` argument to fix RNGs for synthetic datasets.
- All outputs include config metadata (in JSON) so runs can be replayed exactly.
- Experimental runtime will vary by model backend; demo (mock) runs should complete in <1 minute.

Troubleshooting
- Missing dependencies: ensure `requirements.txt` installed in the same Python environment.
- OpenAI errors: check API key and rate limits. Consider using `backend=mock` for offline testing.
