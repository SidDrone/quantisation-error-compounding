# serving
What each precision costs and buys when served.

Planned files:
- `bench_vllm.py`: vLLM server per precision (FP16, INT8, AWQ 4-bit); fixed prompt set and batch settings
- `metrics.py`: throughput (tokens/s), p50/p95 latency, GPU memory
- `policy.py`: combine accuracy by chain length with throughput into a precision-by-chain-length rule
