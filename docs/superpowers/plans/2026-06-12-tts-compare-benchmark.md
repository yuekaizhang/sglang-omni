# Qwen3-TTS Cross-Server Benchmark Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a bash concurrency-sweep wrapper plus a README so the existing `benchmark_tts_seedtts.py` can benchmark the same Qwen3-TTS checkpoint on both sglang-omni and vllm-omni over `/v1/audio/speech`, with results comparable per concurrency level.

**Architecture:** No Python changes. `benchmark_tts_seedtts.py` already reaches any server via `--use-existing-server --generate-only --base-url`. A new `benchmarks/tts_compare/sweep.sh` loops over a concurrency list, invokes that script once per level (each to its own `--output-dir`), and picks the server-native ref-audio form from a `--target` flag. A README documents both server launch commands, the sweep, the same-host requirement, and how to read the result JSONs.

**Tech Stack:** Bash (the repo's existing `set -euo pipefail` + arg-parse-loop idiom, see `playground/s2pro/start.sh`), the existing Python benchmark CLI, SeedTTS dataset.

---

## File Structure

- Create: `benchmarks/tts_compare/sweep.sh` — one-server concurrency-sweep wrapper.
- Create: `benchmarks/tts_compare/README.md` — launch commands, usage, gotchas, comparison guide.

No other files are created or modified. The wrapper shells out to
`python -m benchmarks.eval.benchmark_tts_seedtts` (unchanged).

---

## Background facts the implementer must not re-derive

- Correct client-only invocation (verified): `--use-existing-server --generate-only --base-url http://HOST:PORT`. This path never launches a local server.
- Common streaming protocol both servers accept: `--stream --stream-format audio --response-format pcm` (vllm-omni only supports `stream_format=audio`; PCM defaults 24 kHz/mono/16 bit match both).
- ref-audio form per server: sglang → `--ref-format references`; vllm → `--ref-format flat`.
- Sample-count flag is `--max-samples` (NOT `--num-prompts`).
- Each run writes `<output-dir>/speed_results.json` (filename is hardcoded), so distinct `--output-dir` per `(target, concurrency)` prevents clobbering.
- Default dataset `--meta zhaochenyang20/seed-tts-eval-arrow` is an HF Arrow repo; audio is staged to a local temp dir on the benchmark host, so the local-path requirement is satisfied automatically when benchmark and server share the host (they do — both servers run on this box).
- Repo bash convention: `#!/usr/bin/env bash`, `set -euo pipefail`, `PYTHON_BIN="${PYTHON_BIN:-python}"`, a `while [[ $# -gt 0 ]]; do case "$1" in ... esac done` arg loop, unknown-arg → `echo ...; exit 1`.

---

## Task 1: Create the sweep wrapper

**Files:**
- Create: `benchmarks/tts_compare/sweep.sh`

- [ ] **Step 1: Write the script**

Create `benchmarks/tts_compare/sweep.sh` with exactly this content:

```bash
#!/usr/bin/env bash
set -euo pipefail

# ---------------------------------------------------------------------------
# Concurrency-sweep TTS benchmark for ONE running server (sglang-omni or
# vllm-omni), over the OpenAI-compatible /v1/audio/speech endpoint.
#
# Run it once per server (the two servers need not be online at the same
# time). Each (target, concurrency) run writes its own result directory so
# nothing is clobbered. Compare the per-run speed_results.json afterwards.
#
# The benchmark host must be the same host as the server (or share its
# filesystem): reference audio is passed to the server as a local path.
#
# Usage:
#   benchmarks/tts_compare/sweep.sh \
#     --target sglang \
#     --base-url http://127.0.0.1:8000 \
#     --model Qwen/Qwen3-TTS-12Hz-1.7B-Base \
#     --meta zhaochenyang20/seed-tts-eval-arrow \
#     --lang en --max-samples 50 \
#     --concurrency "1 2 4 8 16 32" \
#     --out-root results/compare
#
#   # vllm-omni server on port 8001:
#   benchmarks/tts_compare/sweep.sh --target vllm \
#     --base-url http://127.0.0.1:8001 --out-root results/compare
# ---------------------------------------------------------------------------

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_DIR="$(cd "${SCRIPT_DIR}/../.." && pwd)"
PYTHON_BIN="${PYTHON_BIN:-python}"

TARGET=""
BASE_URL="http://127.0.0.1:8000"
MODEL="Qwen/Qwen3-TTS-12Hz-1.7B-Base"
META="zhaochenyang20/seed-tts-eval-arrow"
LANG="en"
MAX_SAMPLES="50"
WARMUP="2"
CONCURRENCY="1 2 4 8 16 32"
OUT_ROOT="results/compare"

while [[ $# -gt 0 ]]; do
  case "$1" in
    --target)      TARGET="$2"; shift 2 ;;
    --base-url)    BASE_URL="$2"; shift 2 ;;
    --model)       MODEL="$2"; shift 2 ;;
    --meta)        META="$2"; shift 2 ;;
    --lang)        LANG="$2"; shift 2 ;;
    --max-samples) MAX_SAMPLES="$2"; shift 2 ;;
    --warmup)      WARMUP="$2"; shift 2 ;;
    --concurrency) CONCURRENCY="$2"; shift 2 ;;
    --out-root)    OUT_ROOT="$2"; shift 2 ;;
    -h|--help)     grep '^#' "${BASH_SOURCE[0]}" | sed 's/^# \{0,1\}//'; exit 0 ;;
    *)             echo "Unknown arg: $1"; exit 1 ;;
  esac
done

case "${TARGET}" in
  sglang) REF_FORMAT="references" ;;
  vllm)   REF_FORMAT="flat" ;;
  "")     echo "ERROR: --target is required (sglang|vllm)"; exit 1 ;;
  *)      echo "ERROR: unknown --target '${TARGET}' (expected sglang|vllm)"; exit 1 ;;
esac

cd "${REPO_DIR}"

echo "============================================================"
echo "  TTS sweep: target=${TARGET} ref_format=${REF_FORMAT}"
echo "  base_url=${BASE_URL} model=${MODEL}"
echo "  meta=${META} lang=${LANG} max_samples=${MAX_SAMPLES}"
echo "  concurrency=[${CONCURRENCY}] out_root=${OUT_ROOT}"
echo "============================================================"

for C in ${CONCURRENCY}; do
  OUT_DIR="${OUT_ROOT}/${TARGET}_c${C}"
  echo ""
  echo ">>> concurrency=${C} -> ${OUT_DIR}/speed_results.json"
  set -x
  "${PYTHON_BIN}" -m benchmarks.eval.benchmark_tts_seedtts \
    --use-existing-server --generate-only \
    --base-url "${BASE_URL}" \
    --model "${MODEL}" \
    --meta "${META}" \
    --lang "${LANG}" \
    --max-samples "${MAX_SAMPLES}" \
    --concurrency "${C}" \
    --warmup "${WARMUP}" \
    --stream --stream-format audio --response-format pcm \
    --ref-format "${REF_FORMAT}" \
    --output-dir "${OUT_DIR}" \
    --disable-tqdm
  set +x
done

echo ""
echo "Done. Results:"
for C in ${CONCURRENCY}; do
  echo "  ${OUT_ROOT}/${TARGET}_c${C}/speed_results.json"
done
```

- [ ] **Step 2: Make it executable**

Run: `chmod +x benchmarks/tts_compare/sweep.sh`
Expected: no output, exit 0.

- [ ] **Step 3: Lint the script with bash syntax check**

Run: `bash -n benchmarks/tts_compare/sweep.sh`
Expected: no output, exit 0 (syntax OK).

- [ ] **Step 4: Verify `--help` works without side effects**

Run: `benchmarks/tts_compare/sweep.sh --help`
Expected: prints the usage header comment block, exit 0. No python invoked.

- [ ] **Step 5: Verify bad `--target` is rejected**

Run: `benchmarks/tts_compare/sweep.sh --target bogus` ; `echo "exit=$?"`
Expected: prints `ERROR: unknown --target 'bogus' (expected sglang|vllm)` and `exit=1`.

- [ ] **Step 6: Commit**

```bash
git add benchmarks/tts_compare/sweep.sh
git commit -m "feat(bench): add cross-server Qwen3-TTS concurrency sweep wrapper"
```

---

## Task 2: End-to-end smoke test against a mock server (no GPU)

This reproduces the design-time verification to prove the wrapper drives the
benchmark correctly. It uses a throwaway mock `/v1/audio/speech` server and a
2-line local `meta.lst`; nothing here is committed.

**Files:**
- Temporary (not committed): `/tmp/mock_speech_server.py`, `/tmp/mockds/`

- [ ] **Step 1: Write the mock server**

Create `/tmp/mock_speech_server.py`:

```python
"""Mock /v1/audio/speech server: captures request bodies, streams fake PCM."""
import json
from aiohttp import web

CAPTURE = "/tmp/captured_payloads.jsonl"


async def health(request):
    return web.Response(text="OK")


async def speech(request):
    body = await request.json()
    with open(CAPTURE, "a") as f:
        f.write(json.dumps(body) + "\n")
    pcm = b"\x00\x00" * 12000  # ~0.5s @ 24kHz mono 16-bit
    resp = web.StreamResponse(status=200, headers={
        "Content-Type": "audio/pcm",
        "x-sample-rate": "24000", "x-channels": "1", "x-bit-depth": "16",
    })
    await resp.prepare(request)
    for i in range(0, len(pcm), 4000):
        await resp.write(pcm[i:i + 4000])
    await resp.write_eof()
    return resp


app = web.Application()
app.router.add_get("/health", health)
app.router.add_post("/v1/audio/speech", speech)

if __name__ == "__main__":
    web.run_app(app, host="127.0.0.1", port=8123)
```

- [ ] **Step 2: Build a tiny local dataset**

Run (uses the repo venv which has wave/struct in stdlib):

```bash
.venv/bin/python -c "
import wave, struct, os
os.makedirs('/tmp/mockds/wavs', exist_ok=True)
for n in ['a','b']:
    w=wave.open(f'/tmp/mockds/wavs/{n}.wav','wb'); w.setnchannels(1); w.setsampwidth(2); w.setframerate(24000)
    w.writeframes(struct.pack('<'+'h'*24000, *([0]*24000))); w.close()
print('ok')
"
printf 'a|Reference text A.|wavs/a.wav|Target sentence A.\nb|Reference text B.|wavs/b.wav|Target sentence B.\n' > /tmp/mockds/meta.lst
```

Expected: prints `ok`; `/tmp/mockds/meta.lst` has 2 lines.

- [ ] **Step 3: Start the mock server**

Run:
```bash
rm -f /tmp/captured_payloads.jsonl
.venv/bin/python /tmp/mock_speech_server.py > /tmp/mock_server.log 2>&1 &
sleep 3 && curl -s http://127.0.0.1:8123/health
```
Expected: prints `OK`.

- [ ] **Step 4: Run the sweep against the mock as `--target vllm` (flat refs)**

Run:
```bash
PYTHON_BIN=.venv/bin/python benchmarks/tts_compare/sweep.sh \
  --target vllm \
  --base-url http://127.0.0.1:8123 \
  --meta /tmp/mockds/meta.lst \
  --lang en --max-samples 2 --warmup 0 \
  --concurrency "1 2" \
  --out-root /tmp/sweep_out
```
Expected: two runs complete, each prints `Completed requests: 2` / `Failed requests: 0`.

- [ ] **Step 5: Verify result files and payload shape**

Run:
```bash
ls /tmp/sweep_out/vllm_c1/speed_results.json /tmp/sweep_out/vllm_c2/speed_results.json
.venv/bin/python -c "
import json
s=json.load(open('/tmp/sweep_out/vllm_c1/speed_results.json'))['summary']
assert s['completed_requests']==2 and s['failed_requests']==0, s
assert s.get('rtf_median') is not None and s.get('audio_ttfp_median_s') is not None, s
p=json.loads(open('/tmp/captured_payloads.jsonl').readline())
assert p['response_format']=='pcm' and p['stream'] is True and p['stream_format']=='audio', p
assert 'ref_audio' in p and 'ref_text' in p and 'references' not in p, p
print('FLAT OK', {k:s[k] for k in ['rtf_median','audio_ttfp_median_s','throughput_qps']})
"
```
Expected: prints `FLAT OK {...}` with non-null metrics. (Asserts the vllm-native flat ref form and the common PCM streaming protocol.)

- [ ] **Step 6: Run the sweep as `--target sglang` (references refs) and verify payload**

Run:
```bash
rm -f /tmp/captured_payloads.jsonl
PYTHON_BIN=.venv/bin/python benchmarks/tts_compare/sweep.sh \
  --target sglang \
  --base-url http://127.0.0.1:8123 \
  --meta /tmp/mockds/meta.lst \
  --lang en --max-samples 2 --warmup 0 \
  --concurrency "1" \
  --out-root /tmp/sweep_out
.venv/bin/python -c "
import json
p=json.loads(open('/tmp/captured_payloads.jsonl').readline())
assert 'references' in p and p['references'][0]['audio_path'] and 'ref_audio' not in p, p
print('REFERENCES OK', p['references'][0])
"
```
Expected: prints `REFERENCES OK {...}` (asserts the sglang-native references form).

- [ ] **Step 7: Stop the mock server**

Run: `pkill -f mock_speech_server`
Expected: server process gone (exit 0 or 1 if already gone — either is fine).

No commit (test artifacts are all under `/tmp`).

---

## Task 3: Write the README

**Files:**
- Create: `benchmarks/tts_compare/README.md`

- [ ] **Step 1: Write the README**

Create `benchmarks/tts_compare/README.md` with this content:

````markdown
# Cross-Server Qwen3-TTS Benchmark

Benchmark the **same Qwen3-TTS checkpoint** on **sglang-omni** and **vllm-omni**
over the same OpenAI-compatible `/v1/audio/speech` endpoint, sweeping request
concurrency. Performance only (TTFP, RTF, E2E latency, QPS, audio throughput,
ITL) — no WER/SIM/UTMOS.

This is a thin bash wrapper around the existing
`benchmarks/eval/benchmark_tts_seedtts.py`; no Python changes are involved. The
wrapper drives that script in its client-only mode
(`--use-existing-server --generate-only`), so it benchmarks a server that is
already running.

## Requirement: same host

Reference audio is sent to the server as a **local filesystem path**, so run the
benchmark on the **same host as the server** (or one that shares the dataset
path). With the default `--meta zhaochenyang20/seed-tts-eval-arrow`, audio is
staged to a local temp dir on the benchmark host — fine as long as that host is
also where the server runs.

## 1. Prepare the dataset (once)

```bash
python -m benchmarks.dataset.prepare --dataset seedtts-50   # small subset
# or the full set:
python -m benchmarks.dataset.prepare --dataset seedtts
```

The default `--meta zhaochenyang20/seed-tts-eval-arrow` is fetched from
HuggingFace automatically; you can also pass a local `meta.lst`.

## 2. Launch the server (one at a time)

Both servers serve the **same checkpoint** and expose `/v1/audio/speech`.

### sglang-omni (port 8000)

```bash
sgl-omni serve \
  --model-path Qwen/Qwen3-TTS-12Hz-1.7B-Base \
  --config examples/configs/qwen3_tts_1_7b.yaml \
  --port 8000
```

### vllm-omni (port 8001)

```bash
vllm serve Qwen/Qwen3-TTS-12Hz-1.7B-Base --omni --port 8001
```

The two servers need not be online simultaneously — sweep one, stop it, sweep
the other.

## 3. Run the sweep (once per server)

```bash
# sglang-omni
benchmarks/tts_compare/sweep.sh \
  --target sglang \
  --base-url http://127.0.0.1:8000 \
  --model Qwen/Qwen3-TTS-12Hz-1.7B-Base \
  --lang en --max-samples 50 \
  --concurrency "1 2 4 8 16 32" \
  --out-root results/compare

# vllm-omni
benchmarks/tts_compare/sweep.sh \
  --target vllm \
  --base-url http://127.0.0.1:8001 \
  --model Qwen/Qwen3-TTS-12Hz-1.7B-Base \
  --lang en --max-samples 50 \
  --concurrency "1 2 4 8 16 32" \
  --out-root results/compare
```

`--target` picks the server-native reference-audio field form automatically:
`sglang` → `references:[{audio_path,text}]`, `vllm` → `ref_audio`/`ref_text`.
Both servers accept the common streaming protocol the wrapper always uses:
`--stream --stream-format audio --response-format pcm`.

Defaults: `--meta zhaochenyang20/seed-tts-eval-arrow`, `--lang en`,
`--max-samples 50`, `--warmup 2`, `--concurrency "1 2 4 8 16 32"`,
`--out-root results/compare`. Override `PYTHON_BIN` to pick a specific
interpreter (e.g. `PYTHON_BIN=.venv/bin/python`).

## 4. Read the results

Each `(target, concurrency)` run writes:

```
results/compare/<target>_c<concurrency>/speed_results.json
```

The `summary` block holds the headline metrics. To compare sglang vs vllm at a
given concurrency, read the matching files:

```bash
python -c "
import json, glob, os
rows=[]
for f in sorted(glob.glob('results/compare/*/speed_results.json')):
    s=json.load(open(f))['summary']
    name=os.path.basename(os.path.dirname(f))   # e.g. sglang_c8
    rows.append((name,
        round((s.get('audio_ttfp_median_s') or 0)*1000),   # TTFP ms
        s.get('rtf_median'), s.get('rtf_p95'),
        s.get('latency_median_s'), s.get('throughput_qps'),
        s.get('audio_throughput_s_per_s'),
        round((s.get('inter_chunk_p95_s') or 0)*1000),      # ITL p95 ms
        s.get('failed_requests')))
hdr=('run','TTFP_ms','RTF_med','RTF_p95','E2E_med','QPS','AudioThru','ITL_p95_ms','Fail')
print('{:<14}{:>9}{:>9}{:>9}{:>9}{:>7}{:>11}{:>12}{:>6}'.format(*hdr))
for r in rows:
    print('{:<14}{:>9}{:>9}{:>9}{:>9}{:>7}{:>11}{:>12}{:>6}'.format(*[('' if v is None else v) for v in r]))
"
```

Metric meanings (computed by `benchmarks/metrics/performance.py`):

| Column | Source key | Meaning |
|---|---|---|
| TTFP_ms | `audio_ttfp_median_s` | time to first audio packet (ms) |
| RTF_med / RTF_p95 | `rtf_median` / `rtf_p95` | real-time factor (lower = faster than realtime) |
| E2E_med | `latency_median_s` | end-to-end request latency (s) |
| QPS | `throughput_qps` | completed requests / wall-clock second |
| AudioThru | `audio_throughput_s_per_s` | audio seconds produced / wall-clock second |
| ITL_p95_ms | `inter_chunk_p95_s` | inter-chunk latency p95 (streaming jitter, ms) |
| Fail | `failed_requests` | failed requests in the run |

## Notes

- Sample-count flag is `--max-samples` (not `--num-prompts`).
- Plotting: the per-run JSONs can also be fed to
  `benchmarks/tts/plot_results.py` if you want curves.
- Quality eval (WER/SIM/UTMOS) is out of scope here; use
  `benchmark_tts_seedtts.py` directly (drop `--generate-only`) for that.
````

- [ ] **Step 2: Verify the README's compare snippet runs against Task 2 output**

(Only if Task 2 artifacts still exist; otherwise skip.) Run the compare
one-liner from the README but pointed at `/tmp/sweep_out`:

```bash
python -c "
import json, glob, os
for f in sorted(glob.glob('/tmp/sweep_out/*/speed_results.json')):
    s=json.load(open(f))['summary']
    print(os.path.basename(os.path.dirname(f)), s.get('rtf_median'), s.get('throughput_qps'))
"
```
Expected: prints one line per run dir with non-null numbers (proves the JSON
keys the README references actually exist).

- [ ] **Step 3: Commit**

```bash
git add benchmarks/tts_compare/README.md
git commit -m "docs(bench): add cross-server Qwen3-TTS benchmark README"
```

---

## Self-Review Notes

- **Spec coverage:** sweep.sh (Task 1) covers the bash sweep, `--target`→ref-format mapping, distinct `--output-dir`, common PCM protocol, `--max-samples`. README (Task 3) covers both launch commands, same-host requirement, gotchas, and the comparison method. Mock smoke (Task 2) reproduces the spec's stated verification. No spec requirement is left without a task.
- **No placeholders:** every file's full content is inline.
- **Consistency:** `--target` values (`sglang`/`vllm`) and ref-format mapping (`references`/`flat`) are identical across sweep.sh, README, and the smoke asserts. Result path `results/compare/<target>_c<c>/speed_results.json` is identical in all three.
