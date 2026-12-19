# quantisation-error-compounding

How does quantisation error compound over long reasoning chains, and what does it take to stop it?

Quantised LLMs are usually evaluated on single-step benchmarks. A small per-step accuracy loss can look harmless there and still compound across a multi-step chain. This repo measures that compounding for **Llama-3.1-8B** at FP16, INT8 and NF4. It then looks for where the loss comes from in the network, and what each precision costs and buys when served.

**Status: in progress.** The original study's code is being moved here from its working machine; the extensions below are being built.

## Parts
1. **Compounding study:** per-step and end-to-end accuracy over synthetic reasoning chains of 5 to 50 steps, with prompt, decoding parameters and seed held fixed across precisions. A geometric error-propagation model separates per-step degradation from compounding. Bootstrap intervals throughout.
2. **Layer sensitivity:** quantise one linear layer (or block) at a time on a fixed chain subset and rank layers by the long-chain accuracy they cost. Then keep the top-k at 8-bit (bitsandbytes `llm_int8_skip_modules` / per-module config), quantise the rest to 4-bit, and rerun the 20-step chains.
3. **Serving:** serve FP16, INT8 and AWQ 4-bit with vLLM. Measure throughput, latency and memory at fixed batch settings, and turn the accuracy and cost results into a rule for choosing precision by chain length.

## Layout
```
chains/       chain generation and scoring
quantise/     precision configs: FP16, INT8, NF4, AWQ
analysis/     geometric error-propagation model, bootstrap CIs, figures
sensitivity/  per-layer scan and mixed-precision configs
serving/      vLLM throughput / latency / memory benchmark
docs/         method notes and results
```

## Plan
- [ ] Move the original study's code and configs into `chains/`, `quantise/`, `analysis/`
- [ ] Per-layer sensitivity scan on a fixed 20-step subset
- [ ] Mixed precision: top-k layers at 8-bit; sweep k; rerun 20-step chains
- [ ] vLLM serving benchmark for FP16, INT8, AWQ 4-bit (same GPU, same batch settings)
- [ ] Precision-by-chain-length rule from accuracy and throughput together
- [ ] Write up in `docs/results.md`

## Compute
Free-tier GPUs (Kaggle 2×T4 or Colab). FP16 serving of an 8B model may need tensor parallelism across both T4s.
