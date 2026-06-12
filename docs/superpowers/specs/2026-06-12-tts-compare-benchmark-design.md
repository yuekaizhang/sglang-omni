# Qwen3-TTS Cross-Server Benchmark — Design

**Date:** 2026-06-12
**Status:** Approved
**Author:** Yuekai Zhang

## Goal

One benchmark codebase that measures and compares the serving performance of
the **same Qwen3-TTS model** across **two different servers** — sglang-omni
and vllm-omni — over the **same OpenAI-compatible `/v1/audio/speech` endpoint**,
under a concurrency sweep.

Scope is intentionally narrow:

- **Model:** Qwen3-TTS (e.g. `Qwen/Qwen3-TTS-12Hz-1.7B-Base`), `voice_clone` task.
- **Servers:** sglang-omni and vllm-omni, both serving the same checkpoint.
- **Metrics:** performance only (TTFP, RTF, E2E latency, QPS, audio throughput,
  ITL, failures). **No** WER / SIM / UTMOS quality eval.
- **Dimension swept:** request concurrency (1, 2, 4, 8, 16, 32).

## Why this is feasible

Both servers expose `POST /v1/audio/speech` and natively serve Qwen3-TTS:

| | sglang-omni | vllm-omni |
|---|---|---|
| Launch | `sgl-omni serve --model-path Qwen/Qwen3-TTS-12Hz-1.7B-Base --config examples/configs/qwen3_tts_1_7b.yaml --port 8000` | `vllm serve Qwen/Qwen3-TTS-12Hz-1.7B-Base --omni --port 8000` |
| Endpoint | `/v1/audio/speech` (`sglang_omni/serve/openai_api.py:503`) | `/v1/audio/speech` (`vllm_omni/entrypoints/openai/serving_speech.py`) |
| Streaming | `sse` and `audio` (raw PCM) | **`audio` (raw PCM) only** — rejects `sse` |
| Ref-audio fields | `references:[{audio_path,text}]` (native); `ref_audio`/`ref_text` shorthand | `ref_audio`/`ref_text` (native); `references` accepted via alias |
| PCM default | 24 kHz / mono / 16-bit | 24 kHz / mono / 16-bit |

The **common streaming protocol** both servers accept is
`stream=true, response_format=pcm, stream_format=audio`. PCM framing defaults
match on both sides, so a single raw-PCM client decodes both.

## Base chosen: sglang-omni benchmark framework

sglang-omni's benchmark is a **self-contained aiohttp client** with zero server
internals coupling:

- `benchmarks/benchmarker/runner.py` — `BenchmarkRunner`: asyncio + `Semaphore(max_concurrency)` + Poisson arrival rate.
- `benchmarks/tasks/tts.py` — `/v1/audio/speech` payload builder (`_build_tts_payload`, `make_tts_send_fn`) and raw-PCM streaming handler (`_handle_raw_pcm_streaming_response`). Already supports `ref_format` ∈ {`flat`, `references`}.
- `benchmarks/metrics/performance.py` — `compute_speed_metrics` / `build_speed_results` produce all the metrics we need.
- `benchmarks/dataset/seedtts.py` — `load_seedtts_samples`.

vllm-omni's benchmark, by contrast, is a thin wrapper over `vllm bench serve`
that monkey-patches upstream vLLM internals (`vllm_omni/benchmarks/patch/patch.py`)
— tightly coupled, not portable. So we build on sglang's framework and simply
point it at either server's URL.

## Architecture

Two new files in the sglang-omni repo; **no existing files modified**:

```
benchmarks/eval/benchmark_tts_compare.py   # driver: `run` + `compare` subcommands
benchmarks/tts_compare/README.md           # usage + launch commands for both servers
```

The driver reuses the framework above. We add a separate driver (rather than
extending `benchmark_tts_seedtts.py`) because that script is a single-run,
generate+WER pipeline; we want a concurrency sweep plus cross-server summary.

## CLI

### `run` — benchmark one server across a concurrency sweep

```bash
python -m benchmarks.eval.benchmark_tts_compare run \
    --target {sglang|vllm} \
    --base-url http://127.0.0.1:8000 \
    --model Qwen/Qwen3-TTS-12Hz-1.7B-Base \
    --meta zhaochenyang20/seed-tts-eval-arrow \
    --lang en \
    --concurrency 1 2 4 8 16 32 \
    --num-prompts 50 \
    --warmup 2 \
    --output-dir results/compare
```

- One server per invocation (the two servers need not be online simultaneously —
  fits GPU-exclusive setups).
- `--target` selects the server-native ref-audio field form automatically:
  - `sglang` → `ref_format=references`
  - `vllm`   → `ref_format=flat` (`ref_audio` + `ref_text`)
- Always streams raw PCM: `stream=true, response_format=pcm, stream_format=audio`.
- For each concurrency level, run the full sample set and write one result
  file: `results/compare/{target}_{model-slug}_voice_clone_c{c}_{ts}.json`.
  Each file embeds `_target` and `_concurrency` keys for the compare step.

### `compare` — offline cross-server summary

```bash
python -m benchmarks.eval.benchmark_tts_compare compare \
    results/compare/*.json \
    --output results/compare/compare_summary
```

Reads N result JSONs, groups by `(target, concurrency)`, prints a side-by-side
table, and writes `compare_summary.json` + `compare_summary.md`.

## Data flow

```
run --target T --base-url U --concurrency [c1..cn]:
  samples = load_seedtts_samples(meta, num_prompts, split=lang)
  ref_format = "references" if T=="sglang" else "flat"
  for c in [c1..cn]:
      send_fn = make_tts_send_fn(U + "/v1/audio/speech",
                                 stream=True, response_format="pcm",
                                 stream_format="audio", ref_format=ref_format,
                                 no_ref_audio=False)
      outputs = BenchmarkRunner(RunConfig(max_concurrency=c, warmup=W)).run(samples, send_fn)
      metrics = compute_speed_metrics(outputs, wall_clock_s=runner.wall_clock_s)
      result  = build_speed_results(outputs, metrics, results_config)
      result["_target"] = T; result["_concurrency"] = c
      write results/compare/{T}_..._c{c}_{ts}.json

compare files...:
  load each json -> (target, concurrency, summary)
  group, sort by (concurrency, target)
  print table; write compare_summary.{json,md}
```

## Comparison table

Columns (all keys exist in `compute_speed_metrics` output):

| Source key | Column |
|---|---|
| `audio_ttfp_median_s` ×1000 | TTFP_med (ms) |
| `rtf_median` | RTF_med |
| `rtf_p95` | RTF_p95 |
| `latency_median_s` | E2E_med (s) |
| `throughput_qps` | QPS |
| `audio_throughput_s_per_s` | AudioThru (×realtime) |
| `inter_chunk_p95_s` ×1000 | ITL_p95 (ms) |
| `failed_requests` | Fail |

Example:

```
Qwen3-TTS-1.7B-Base  voice_clone  seed-tts en  n=50

Target  Conc  TTFP_med(ms)  RTF_med  RTF_p95  E2E_med(s)  QPS   AudioThru(x)  ITL_p95(ms)  Fail
sglang   1        165        0.150    0.18      1.02       0.98     6.5          45          0
vllm     1        142        0.138    0.16      0.95       1.05     6.9          38          0
sglang   8       1701        0.490    0.62      3.40       4.10     7.2         120          0
vllm     8       1450        0.470    0.59      3.10       4.40     7.5         110          0
...
```

A trailing block prints the relative delta (vllm vs sglang, %) per concurrency
for the headline metrics (TTFP_med, RTF_med, QPS).

## Error handling

- `run`: a server connection failure surfaces per-request via existing
  `RequestResult.error`; failed requests are counted in `failed_requests` and
  excluded from percentile computations (existing framework behavior).
  `--warmup` requests run first and are excluded from metrics.
- `compare`: skip files missing `_target`/`_concurrency` with a warning rather
  than aborting; if a `(target, concurrency)` cell is missing it renders as
  `n/a` so partial sweeps still produce a table.

## Testing

- Smallest smoke per server: `--concurrency 1 --num-prompts 5` against a live
  server; assert a result JSON is written with non-empty `summary`.
- `compare` unit-level check: feed two hand-written minimal JSONs and assert the
  table groups them and computes the delta block. (No server needed.)

## YAGNI — explicitly out of scope

- WER / SIM / UTMOS quality eval (performance-only).
- `default_voice` / `voice_design` tasks (sweep fixes `voice_clone`).
- Plotting (existing `benchmarks/tts/plot_results.py` can consume the JSONs).
- One-shot "run both servers at once" mode (single-server-per-run + offline compare).

## File layout

```
benchmarks/
├── eval/benchmark_tts_compare.py   (new) run + compare driver
└── tts_compare/README.md           (new) usage + launch commands
```

Reused unchanged: `benchmarker/runner.py`, `tasks/tts.py`,
`metrics/performance.py`, `dataset/seedtts.py`.
