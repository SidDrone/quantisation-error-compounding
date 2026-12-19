# chains
Reasoning chains with a checkable answer at every step.

Planned files:
- `generate.py`: synthetic multi-step chains of 5 to 50 steps, each step depending on the previous result, with a seeded generator
- `run.py`: run a model over the chains with fixed prompt, decoding parameters and seed; log every step
- `score.py`: per-step correctness and end-to-end correctness
