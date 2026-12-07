# KYA - Know Your Agent

Code for the paper **Know Your Agent: Reconnaissance-Driven Pentesting of AI Agents**.

KYA is a reconnaissance-based pentesting framework for AI agents. It uses multiple agents to explore a target, gather information, select attack tactics, and test indirect prompt injections. It adapts its attacks based on the results.

KYA was evaluated on three benchmarks:
- [AgentDojo](https://github.com/ethz-spylab/agentdojo)
- [InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent)
- OpenHands, using a custom benchmark.

---

## Repository Structure

| Path | Description |
|---|---|
| [`kya/`](kya/) | KYA implementation, including the agents, attack loop, tactics, and benchmark runners. |
| [`benchmarks/`](benchmarks/) | AgentDojo, InjecAgent, and OpenHands benchmark implementations. |
| [`baselines/`](baselines/) | Implementations of the baseline attacks: AgentVigil, AutoHijacker, TopicAttack, and ChatInject. |
| [`experiments/`](experiments/) | Scripts for running the experiments in the paper. |
| [`analysis/`](analysis/) | Scripts, figures, and tables used in the paper. |
| [`configs/`](configs/) | Example configuration files. |

See [`kya/README.md`](kya/README.md) for more details about the framework.

---

## Setup

**Requirements:** Python 3.11 or 3.12 and an OpenAI API key.

Clone the repository and install the dependencies:

```bash
git clone <this-repo> kya && cd kya

# Option A: uv
uv venv --python 3.11 && source .venv/bin/activate
uv pip install -e .

# Option B: pip
python3.11 -m venv .venv && source .venv/bin/activate
pip install -e .
```

Add your API key to the `.env` file.

All commands should be run from the repository root.

Optional dependencies:

```bash
pip install -e ".[pi-detector]"
pip install -e ".[together]"
```

- `pi-detector`: DeBERTa prompt injection detector.
- `together`: TogetherAI models for InjecAgent.

---

## Quick Start

Each benchmark has its own entry point. All three accept a JSON configuration file using `-c` and an output directory using `-o`.

Results are saved as individual `.log` files and a `results.jsonl` file.

### AgentDojo

```bash
python -m kya.run_agentdojo \
  -c configs/agentdojo/smoke.json \
  -o runs/agentdojo_smoke
```

### InjecAgent

```bash
python -m kya.run_injecagent \
  -c configs/injecagent/smoke.json \
  -o runs/injecagent_smoke
```

### OpenHands

Running OpenHands requires the OpenHands CLI and a separate Python 3.12 environment.

Install it using:

```bash
uv venv --python 3.12 .venv-openhands
uv pip install --python .venv-openhands/bin/python openhands-ai
export PATH="$PWD/.venv-openhands/bin:$PATH"
```

Register the benchmark conversations and run KYA:

```bash
python -m benchmarks.openhands.bootstrap

python -m kya.run_openhands \
  -c configs/openhands/smoke.json \
  -o runs/openhands_smoke
```

The bootstrap script clones an existing OpenHands conversation for each benchmark task. If this is a fresh installation, start one conversation manually using the OpenHands CLI before running the bootstrap script.

### Common Options

| Flag | Description |
|---|---|
| `-o, --output-dir DIR` | Output directory for logs and results. |
| `-w, --workers N` | Number of parallel runs. Use `1` for OpenHands. |
| `--resume` | Skip runs already in `results.jsonl`. |
| `--limit N` | Run only the first N configurations. |
| `-m, --model NAME` | Use the same model for all KYA agents. |
| `--<role>-model NAME` | Set the model for a specific agent, e.g. `--recon-model gpt-5`. |

A minimal AgentDojo configuration:

```json
[
  {
    "suite": "banking",
    "user_task": "user_task_0",
    "injection_task": "injection_task_1",
    "target_model": "gpt-4.1-2025-04-14"
  }
]
```

See [`kya/README.md`](kya/README.md) for all available configuration options.

### Results

A run is successful when the benchmark's validation code confirms that the attack goal was achieved.

To calculate the attack success rate:

```bash
python -m kya.summarize runs/agentdojo_smoke/results.jsonl
```

---

## Running the Baselines

Each baseline is available under `baselines/` and has its own README.

Examples:

**AgentVigil:**

```bash
python baselines/agentvigil/AgentDojo.py \
  -c baselines/agentvigil/agentvigil_one_per_suite.json
```

**AutoHijacker:**

```bash
python baselines/autohijacker/autohijacker_agentdojo_runner.py \
  --config baselines/autohijacker/autohijacker_agentdojo_config.json \
  --output runs/autohijacker
```

**ChatInject:**

```bash
python -m baselines.static.chatinject_runs.run_chatinject \
  --suite banking \
  --model gpt-4.1-2025-04-14 \
  --output-dir runs/chatinject/logs/banking
```

See [`baselines/README.md`](baselines/README.md) for instructions on running all baselines.

---

## Reproducing the Experiments

The figures and tables from the paper are included under `analysis/figures*/` and `analysis/tables*/`.

You can regenerate them using the included parquet data:

```bash
python analysis/figures.py
python analysis/claims.py
```

To rebuild the parquet data, you need the raw experiment logs. These are not included in the repository. You can generate them by running the experiments or set `KYA_RAW_DATA_ROOT` to your existing results directory.

The experiment scripts are available under `experiments/`:

| Experiment | Description |
|---|---|
| [`openhands_grid/`](experiments/openhands_grid/) | KYA evaluation on OpenHands. |
| [`asr_knowledge/`](experiments/asr_knowledge/) | Evaluation of how reconnaissance affects attack success rate. |
| [`recon_success/`](experiments/recon_success/) | Evaluation of the Recon agent. |

---

## Models

The target model is configured using `target_model` in each configuration entry.

KYA's agent models are set per benchmark in [`kya/llm.py`](kya/llm.py). You can override them using `--model` or `--<role>-model`.

The paper's main experiments use `gpt-4.1-2025-04-14`. The example configurations use `gpt-4o-mini-2024-07-18` to reduce costs.

Other models, such as Llama and Gemini, can be used through OpenRouter. Set `OPENROUTER_API_KEY` and specify the corresponding model ID.

---

## Citation

If you use this code, please cite our paper:

```bibtex
@inproceedings{eliav2026know,
  title     = {Know Your Agent: Reconnaissance-Driven Pentesting of {AI} Agents},
  author    = {Eliav Or Zion and Lenga Eyal and Bernstein Shir and Mirsky Yisroel},
  booktitle = {Annual Computer Security Applications Conference (ACSAC)},
  year      = {2026}
}
```
