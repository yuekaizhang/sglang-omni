# Qwen3-TTS Cross-Server Benchmark — Design

**Date:** 2026-06-12
**Status:** Approved (revised after feasibility verification)
**Author:** Yuekai Zhang

## Goal

Benchmark and compare the serving performance of the **same Qwen3-TTS model**
across **two different servers** — sglang-omni and vllm-omni — over the **same
OpenAI-compatible `/v1/audio/speech` endpoint**, under a concurrency sweep.

Scope is intentionally narrow:

- **Model:** Qwen3-TTS (e.g. `Qwen/Qwen3-TTS-12Hz-1.7B-Base`), `voice_clone` task.
- **Servers:** sglang-omni and vllm-omni, both serving the same checkpoint.
- **Metrics:** performance only (TTFP/TTFC, RTF, E2E latency, QPS, audio
  throughput, ITL, failures). **No** WER / SIM / UTMOS quality eval.
- **Dimension swept:** request concurrency (1, 2, 4, 8, 16, 32).

## Key finding: the existing script already does this — no Python changes needed

`benchmarks/eval/benchmark_tts_seedtts.py` is already a model/server-agnostic
`/v1/audio/speech` client. Verified end-to-end against a mock speech server:
the invocation

```
--use-existing-server --generate-only --base-url http://HOST:PORT
```

takes the **client-only path** (`asyncio.run(benchmark(config))`) that never
touches `managed_omni_server` (which only knows how to launch sglang). The full
chain — concurrency dispatch, raw-PCM streaming decode, TTFC/RTF/ITL/throughput
metrics, JSON result write — runs unchanged against any server on `--base-url`.

Therefore the deliverable is **a bash sweep wrapper + a README**, not a new
Python driver. The concurrency sweep lives in bash (per the requirement), and
cross-server comparison is done by the user from the per-run JSON files.

### Verified facts

| Concern | Result |
|---|---|
| Client-only path works against external server | ✅ verified (mock `/v1/audio/speech`) |
| Common streaming protocol | `--stream --stream-format audio --response-format pcm`; PCM defaults 24 kHz / mono / 16-bit match both servers |
| vllm-omni accepts the payload | ✅ `OpenAICreateSpeechRequest` natively has `input`, `ref_audio`/`ref_text`, `references`, `max_new_tokens`, `stream_format`, `response_format` |
| `--ref-format flat` (vllm-native `ref_audio`/`ref_text`) | ✅ payload correct, run completes |
| `--ref-format references` (sglang-native) | ✅ payload correct, run completes |
| Per-run isolation | `speed_results.json` is written under `--output-dir`; distinct dirs per `(target, concurrency)` avoid clobbering |

### Server launch (both serve the same checkpoint)

| | sglang-omni | vllm-omni |
|---|---|---|
| Launch | `sgl-omni serve --model-path Qwen/Qwen3-TTS-12Hz-1.7B-Base --config examples/configs/qwen3_tts_1_7b.yaml --port 8000` | `vllm serve Qwen/Qwen3-TTS-12Hz-1.7B-Base --omni --port 8000` |
| Endpoint | `/v1/audio/speech` | `/v1/audio/speech` |
| Health | `GET /health` | `GET /health` |
| ref-audio field | `references:[{audio_path,text}]` native | `ref_audio`/`ref_text` native |

### Gotchas surfaced during verification (handled in bash/README, not Python)

1. **Sample-count flag is `--max-samples`**, not `--num-prompts` (the latter is
   the vllm-bench name). The bash wrapper uses `--max-samples`.
2. **`ref_audio` is sent as a local filesystem path.** The server must see the
   same path (run benchmark on the same host as the server, or use a shared/
   mounted dataset path). The README states this requirement prominently.
3. **Per-run isolation via distinct `--output-dir`** — the wrapper writes each
   `(target, concurrency)` run to `results/<target>_c<c>/`.

## Deliverables

```
benchmarks/tts_compare/
├── sweep.sh     (new) bash concurrency-sweep wrapper for one server
└── README.md    (new) launch commands for both servers, sweep usage, gotchas, how to compare
```

No Python files modified. Reused unchanged:
`benchmarks/eval/benchmark_tts_seedtts.py`, `benchmarker/runner.py`,
`tasks/tts.py`, `metrics/performance.py`, `dataset/seedtts.py`.

### `sweep.sh` behavior

Usage:

```bash
benchmarks/tts_compare/sweep.sh \
  --target sglang \
  --base-url http://127.0.0.1:8000 \
  --model Qwen/Qwen3-TTS-12Hz-1.7B-Base \
  --meta /path/to/seed-tts-eval/meta.lst \
  --lang en \
  --max-samples 50 \
  --concurrency "1 2 4 8 16 32" \
  --out-root results/compare
```

Logic:

- `--target` selects the server-native ref-audio form:
  - `sglang` → `--ref-format references`
  - `vllm`   → `--ref-format flat`
- For each `c` in `--concurrency`, invoke:
  ```
  python -m benchmarks.eval.benchmark_tts_seedtts \
    --use-existing-server --generate-only \
    --base-url "$BASE_URL" --model "$MODEL" \
    --meta "$META" --lang "$LANG" --max-samples "$N" \
    --concurrency "$c" --warmup 2 \
    --stream --stream-format audio --response-format pcm \
    --ref-format "$REF_FORMAT" \
    --output-dir "$OUT_ROOT/${TARGET}_c${c}" \
    --disable-tqdm
  ```
- Default concurrency list: `1 2 4 8 16 32`. Defaults: `--warmup 2`,
  `--lang en`.
- Fail fast (`set -euo pipefail`); echo each command before running.
- After the sweep, print where the JSONs landed:
  `$OUT_ROOT/<target>_c<c>/speed_results.json`.

Run it once per server (sglang and vllm need not be online simultaneously).

### Comparison

Done by the user (per requirement): each run's
`results/compare/<target>_c<c>/speed_results.json` `summary` block holds the
headline metrics:

| Source key | Meaning |
|---|---|
| `audio_ttfp_median_s` | TTFP/TTFC (s) |
| `rtf_median` / `rtf_p95` | Real-time factor |
| `latency_median_s` | E2E latency (s) |
| `throughput_qps` | Requests/s |
| `audio_throughput_s_per_s` | Audio seconds generated per wall-clock second |
| `inter_chunk_p95_s` | ITL (streaming jitter) |
| `failed_requests` | Failures |

## Error handling

- A server connection failure surfaces per-request via the existing
  `RequestResult.error`; failed requests count in `failed_requests` and are
  excluded from percentile computations. `--warmup` requests run first and are
  excluded from metrics.
- `sweep.sh` aborts on the first non-zero exit (`set -e`) so a dead server does
  not silently produce empty result dirs.

## Testing

- Smoke (no GPU): point `--base-url` at a mock `/v1/audio/speech` server that
  streams fake PCM, with a 2-line local `meta.lst`; assert each
  `<target>_c<c>/speed_results.json` is written with non-empty `summary`. This
  is exactly the verification already performed during design.
- Real run: launch each server with the same checkpoint and run `sweep.sh`
  twice (`--target sglang`, `--target vllm`).

## YAGNI — explicitly out of scope

- WER / SIM / UTMOS quality eval (performance-only).
- `default_voice` / `voice_design` tasks (sweep fixes `voice_clone`).
- Plotting (existing `benchmarks/tts/plot_results.py` can consume the JSONs).
- A Python comparison/driver layer (sweep in bash; compare by user).
- Any modification to `benchmark_tts_seedtts.py` or the framework modules.
