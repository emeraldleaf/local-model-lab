# Local Coding Models on the M6

## Purpose

This repository records local model experiments on a 32 GB Apple Silicon Mac.
The goal is to find a coding model and runtime that can support repository
inspection, tool-driven development, and repeatable comparisons without relying
on a cloud model API.

## Machine

Verified locally on 2026-12-11:

- MacBook Pro
- Apple M6
- 12 CPU cores: 2 Super, 4 Performance, 6 Efficiency
- 32 GB unified memory
- macOS 27.2
- 1.8 TB filesystem with roughly 1.3 TB free

The available unified memory is the main constraint. A 32B 4-bit model can fit,
but there is limited room for long contexts, the IDE, build tools, and another
large model.

## Recommendation

For a 32 GB M6, test these three models as separate arms:

1. **Devstral Small 2 24B Instruct** — best current local coding-agent candidate.
2. **Qwen3-Coder 30B-A3B Instruct** — fastest practical 30B-class option.
3. **Olmo 3.1 32B Instruct 4-bit** — AI2 openness/reasoning comparison.

### Ranking for this machine

| Model | Role | Quantization | Practical context | Main tradeoff |
|---|---|---|---:|---|
| Devstral Small 2 24B | Agentic coding baseline | 4-bit / Q4_K_M | 32–48K | Best reliability evidence |
| Qwen3-Coder 30B-A3B | Fast coding incumbent | 4-bit / Q4_K_M | 16–32K | 18–19 GB package footprint |
| Olmo 3.1 32B Instruct | AI2/open-model arm | MLX 4-bit | 16–32K | Slower and fewer agentic benchmarks |
| Olmo 3 7B Instruct | Lightweight fallback | Q4_K_M | 32–64K | Much less capable than the 30B models |

Qwen3-Coder-Next 80B and Kimi K2.7 Code are not recommended for this machine.
MoE active-parameter counts do not reduce the resident weight footprint enough
for a comfortable 32 GB local run.

## AI2 Olmo

AI2's Olmo 3.1 family provides:

- `Olmo-3.1-32B-Instruct`
- `Olmo-3.1-32B-Think`
- `Olmo-3-7B-Instruct`
- Experimental 3.1 7B RL-Zero Code/Math checkpoints

There is not a normal `Olmo-3.1-7B-Instruct` counterpart matching the 32B
Instruct release.

Use **Olmo 3.1 32B Instruct** for coding-agent tests. The Think variant is useful
for difficult reasoning comparisons but spends more tokens and is slower for
iterative repository work.

Sources:

- [AI2 Olmo overview](https://allenai.org/olmo)
- [Olmo 3 announcement and 3.1 update](https://allenai.org/blog/olmo3)
- [OLMo 3.1 32B Instruct](https://huggingface.co/allenai/Olmo-3.1-32B-Instruct)
- [MLX 4-bit Olmo 3.1 32B Instruct](https://huggingface.co/mlx-community/Olmo-3.1-32B-Instruct-4bit)
- [Ollama Olmo 3.1](https://ollama.com/library/olmo-3.1)

## Tensward

Tensward is real, but it is **not a model**.

It is a local serving profiler and tuner. It measures inference, changes one
engine setting, reruns the workload, checks output/tool behavior, and keeps a
change only when it improves performance.

It supports llama.cpp on Apple Silicon/Metal and is useful after selecting a
model. It should not be treated as a reason to select one model over another.

- [Tensward](https://github.com/Tensward/tensward)

## Installed Local Runtimes

Verified:

- Ollama `0.40.21`
- llama.cpp `1.1.1`
- `uv` and `uvx`
- MLX-LM available through `uvx`

Installed Ollama models relevant to the lab:

```text
qwen3-coder:30b
qwen3:14b
phi4:14b
hf.co/lmstudio-community/Olmo-3-7B-Instruct-GGUF:Q4_K_M
hf.co/lmstudio-community/Olmo-3-7B-Think-GGUF:Q4_K_M
```

## Olmo 3.1 32B Setup

### Ollama result

The official Ollama package downloaded successfully:

```bash
ollama pull olmo-3.1:32b-instruct
```

However, the installed Ollama/llama.cpp runtime cannot load it:

```text
error loading model: unknown model architecture: 'olmo3'
```

The package is 19 GB, but this Ollama runtime lacks `olmo3` architecture
support. Do not use the downloaded Ollama model in the current configuration.

### Working MLX setup

MLX-LM can run the official MLX-community 4-bit conversion.

```bash
uvx --from mlx-lm mlx_lm.generate \
  --model mlx-community/Olmo-3.1-32B-Instruct-4bit \
  --prompt 'Reply with exactly: ready' \
  --max-tokens 8 \
  --temp 0
```

Initial measured result:

```text
Prompt: 71 tokens, 31.193 tokens/sec
Generation: 2 tokens, 11.780 tokens/sec
Peak memory: 18.270 GB
```

A 700-token coding generation measured:

```text
Prompt: 54 tokens, 32.801 tokens/sec
Generation: 700 tokens, 6.755 tokens/sec
Peak memory: 18.367 GB
```

Generation speed drops as the response grows, so expected interactive coding
speed is roughly 7 tokens/sec in this configuration.

By comparison, the installed `qwen3-coder:30b` generated a 700-token response at
about 29 tokens/sec. This is a major practical advantage for iterative work.

Do not load both large models simultaneously on 32 GB unified memory. Running
Olmo 32B beside an active Qwen 30B process caused a Metal out-of-memory failure.

## Local API Server

Start Olmo 32B with a constrained cache:

```bash
uvx --from mlx-lm mlx_lm.server \
  --model mlx-community/Olmo-3.1-32B-Instruct-4bit \
  --host 127.0.0.1 \
  --port 8081 \
  --max-tokens 2048 \
  --prompt-cache-size 2 \
  --prompt-cache-bytes 3221225472 \
  --kv-bits 8 \
  --quantized-kv-start 2048
```

This exposes an OpenAI-compatible API:

```text
Base URL: http://127.0.0.1:8081/v1
Model: mlx-community/Olmo-3.1-32B-Instruct-4bit
API key: dummy
```

Endpoint verification:

```bash
curl http://127.0.0.1:8081/v1/models
```

Chat completion smoke test:

```bash
curl http://127.0.0.1:8081/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Olmo-3.1-32B-Instruct-4bit",
    "messages": [{"role":"user","content":"Reply with exactly: olmo-online"}],
    "max_tokens": 12,
    "temperature": 0
  }'
```

The endpoint returned `olmo-online`.

## OpenCode Configuration

Use OpenCode's OpenAI-compatible/custom-provider support:

```json
{
  "provider": "openai",
  "baseURL": "http://127.0.0.1:8081/v1",
  "model": "mlx-community/Olmo-3.1-32B-Instruct-4bit",
  "apiKey": "dummy"
}
```

If OpenCode's current version uses a different provider schema, preserve the
same four values:

- provider transport: OpenAI-compatible
- base URL: `http://127.0.0.1:8081/v1`
- model: `mlx-community/Olmo-3.1-32B-Instruct-4bit`
- non-empty dummy API key

Use 16–32K context. Keep one large model loaded at a time.

## Fair Evaluation Protocol

Each model must be tested against the same conditions:

1. Same repository commit and clean worktree.
2. Same prompt.
3. Same tools available.
4. Same context limit.
5. Same maximum output budget.
6. Same timeout.
7. No manual hints beyond the shared task.
8. Tests and lint run independently after the model finishes.
9. Record:
   - success/failure
   - elapsed time
   - prompt and completion tokens
   - tool calls
   - files changed
   - tests run
   - final diff quality

Suggested task tiers:

### Tier 1 — Read-only

```text
Inspect this repository and identify its top three correctness risks.
Cite the files and line-level reasoning. Do not edit anything.
```

### Tier 2 — Focused fix

```text
Implement one focused behavior change and a regression test.
Run the smallest relevant test command, fix failures, and report changed
files and validation. Do not modify unrelated code.
```

### Tier 3 — Multi-file feature

```text
Implement this feature across the necessary files, update directly related
documentation, add focused tests, run targeted tests and lint, and report
anything that could not be validated.
```

### A/B arms

- Arm A: Olmo 3.1 32B Instruct, MLX 4-bit, 16K context.
- Arm B: Qwen3-Coder 30B, 16K context.
- Optional Arm C: Devstral Small 2 24B, 32K context.

Report task failure rate before any score. Equalize budgets and do not average
only over surviving runs.

## Next Work

1. Install/configure OpenCode for the MLX endpoint.
2. Run Tier 1 against a clean repository.
3. Stop the Olmo server, reload Qwen, and run the exact same Tier 1 prompt.
4. Repeat Tier 2 and Tier 3.
5. Evaluate Devstral Small 2 24B if Qwen and Olmo are operational.
6. Optionally use Tensward to tune llama.cpp/Metal flags after the model arm
   is selected.
7. Record every result as append-only JSON or Markdown rather than revising
   earlier measurements.

