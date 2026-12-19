# Method

**Question.** Single-step benchmarks report a small accuracy loss for 4-bit models. Does that loss stay small over a long chain of dependent steps?

**Chains.** Synthetic tasks where each step's answer is checkable and feeds the next step, so both per-step and end-to-end correctness are measured.

**Controls.** Same prompts, decoding parameters and seeds at every precision; only the weights change.

**Error model.** If steps fail independently with per-step accuracy p, end-to-end accuracy after k steps is p^k. Comparing measured accuracy with p^k shows whether the long-chain gap is compounding of the per-step loss or something extra.

**Sensitivity.** Layer-by-layer quantisation on a fixed subset ranks layers by their contribution to the long-chain loss. Mixed precision tests whether keeping a few of them at 8-bit recovers most of the gap.

**Serving.** vLLM benchmarks at fixed batch settings give the throughput and memory side of the trade-off.
