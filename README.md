# Qwen4-35B-A3B on a single Intel Arc B580

![Measured results](B580.png)

I measured the native W4 checkpoint with DBlaze V4 on [B-Line v1.5.13](https://github.com/nxtlvlyt/b-line/releases/tag/v1.5.13). Ryzen 5 5600X3D, 48 GB RAM, WSL2, 12 GB GPU, one stream. These results come from my terminal logs. The OpenUncensored checkpoint has not been tested here.

## Short coding prompt

Three 8,192-token completions per profile at temperature zero. Rates include prompt processing. Same repeated prompt, so cache state and learned expert rankings may affect results.

| Configured tokens | Runs in tok/s | Median |
|---|---|---|
|32,768|124.86, 128.11, 129.09|128.11|
|262,144|122.38, 124.47, 124.18|124.18|

## Deep decode on the 256K profile

| Actual input tokens | Cold first token (s) | Cached first token (s) | Decode tok/s |
|---:|---:|---:|---:|
|31,373|47.349|0.803|83.4|
|105,023|172.789|1.160|60.6|
|248,980|447.799|1.163|61.8|

These decode rates exclude initial document processing. The longest prompt took over seven minutes to process cold. Retrieval accuracy and quality scores remain unreported.

## Try the settings

Start with a working qwen4-35b-a3b-small12 preset and DBlaze V4. Back up your environment file. Merge the reconstructed overrides below, retaining your own paths and authentication. WSL estimates GPU memory, so check your own headroom. For the 256K profile change both token counts to 262144 and KV_LEND_KEEP to 32768.

```ini
XEN_CONTEXT=32768
XEN_KV_POOL_TOKENS=32768
XEN_KV_LEND_KEEP=8192
XEN_KV_LEND=on
XEN_SLOTS=1
XEN_DRAFTER=1
XEN_DRAFTER_TREE=7
XEN_COPY_LOOKUP=1
XEN_PLE_RESIDENT=0
XEN_PREFIX_CACHE_GIB=3
XEN_MOE_CPU=auto
XEN_MOE_CPU_THREADS=9
XEN_MOE_CPU_CORES=-1
XEN_MOE_CPU_PCT=100
XEN_MOE_CPU_MIN_COLD=1
XEN_HYBRID_DRAFT_ADAPT=1
XEN_PREFILL_CHUNK=1024
XEN_WSL=1
XEN_WSL_VRAM_MARGIN_GIB=0.75
XEN_VISION=0
```

With local authentication configured via XEN_BENCH_API_KEY, run the upstream depth benchmark:

```bash
xenithium-bench run --url http://127.0.0.1:8000/v1 --model qwen4-35b-a3b --scenario deep-decode --timeout 1800 --power off --name b580-256k-deep
```

The original short prompt and checkpoint hashes are pending, so exact replication is still open. See results.csv for the transcribed timings.

## Help wanted

Can you reproduce the effect of changing XEN_MOE_CPU_MIN_COLD from 2 to 1? I saw 124.76 tok/s versus control medians of 109.08 and 110.53 in a separate screening run. Please share your CPU, GPU, driver, backend version, input/output lengths, cache state and three individual runs. Suggestions for improving cold prompt latency are especially welcome. Remove credentials and personal paths before sharing.
