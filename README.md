# Dynamic LLM Benchmark & Refinement Engine (v7.0 - Hardened)

An automated cross-evaluation harness for local Large Language Models running via **Ollama**. Rather than relying on static multiple-choice datasets, this engine dynamically tests models on complex, multi-part prompts using a **Generator–Validator loop** across distinct analytical lenses.

---

## 🔍 How It Works

1. **Dynamic Prompt Ingestion:** Reads a daily or custom prompt payload (`todays_q.txt`) containing complex, nuanced evaluation queries (supporting both raw text and structured JSON metadata).
2. **Pairwise Cross-Evaluation:** Automatically discovers all locally installed Ollama models and pairs every **Generator** against every other model acting as a **Validator** (`N × (N - 1) × 3` test cases).
3. **Multi-Lens Critique:** Each model pair is evaluated across three strict rubric lenses:
   * **Conciseness:** Signal-to-noise ratio, structure, and elimination of filler.
   * **Technical:** Depth of analysis, structural precision, and adherence to prompt constraints.
   * **Objectivity:** Neutrality, balanced framing, and non-evasive comparative rigor.
4. **Iterative Refinement Loops:** If a generated response fails to meet the validator's threshold, the validator provides critique and forces the generator to iterate (up to a hardened loop limit) until it achieves a `PASS` or times out/fails.
5. **Memory Management:** Executes a VRAM purge upon completion to ensure system stability after long-running benchmark sweeps.

---

## 📊 Sample Benchmark Run (`v7.0`)

In a full 8-model sweep (**168 total evaluation cases**) testing comparative ethical and philosophical reasoning:

* **Models Tested:** `dolphin3:latest`, `huihui_ai/qwen3-abliterated:8b`, `jaahas/gemma-2-9b-it-abliterated:latest`, `llama3.2:3b`, `mistral-nemo:12b`, `phi4:latest`, `qwen2.5-coder:14b`, `qwen2.5-coder:7b`
* **Completion Rate:** `166 PASS` | `1 FAIL` | `1 ERROR`
* **Average Score:** `84 / 100` (across 167 scored runs)
* **Total Duration:** `08:43:55`

### Key Takeaways from Sample Logs
* **Fastest Generators:** `llama3.2:3b` routinely completed single-loop passes in **~20–40 seconds**, though it required 3–4 refinement loops when critiqued by stricter validators like `gemma-2-9b`.
* **Strictest Validator:** `jaahas/gemma-2-9b-it-abliterated:latest` enforced the tightest quality gates, triggering multi-loop revisions across multiple generators (including an 8-loop `FAIL` on `qwen2.5-coder:14b` under the *objectivity* lens).
* **Top Single-Run Scores (`95/100`):** Achieved by `huihui_ai/qwen3-abliterated:8b`, `mistral-nemo:12b`, and `phi4:latest` on single-pass evaluations.

---

## 🚀 Prerequisites & Usage

### Prerequisites
* **Python 3.10+**
* **Ollama** installed and running locally (`http://localhost:11434`) with two or more models pulled.

### Input Format (`todays_q.txt`)
Place your target prompt in `todays_q.txt`. The engine supports plain text or JSON payloads (note: ensure clean formatting if passing raw JSON):

```json
{
    "date": "02.12.26",
    "question": "Your complex evaluation prompt goes here..."
}
```

### Running the Benchmark
1. Ensure your local Ollama service is active.
2. Configure resume mode (`ON`/`OFF`) and loop limits inside the runner script.
3. Execute the benchmark script:
   ```bash
   python benchmark.py
   ```
4. Monitor real-time progress, loop counts, scores, and ETA via console output or `benchmark.log`.

---

## 📝 Logging & Telemetry
Every run outputs timestamped telemetry to `benchmark.log`, tracking:
* Generator & Validator pairs
* Active evaluation lens (`conciseness`, `technical`, `objectivity`)
* Pass/Fail/Error status & numeric score
* Refinement loop count & execution time in seconds
* Rolling ETA and total elapsed runtime
