# sensitivity
Find where the 4-bit loss comes from, and keep only those layers at higher precision.

Planned files:
- `scan.py`: quantise one linear layer (or block) at a time to 4-bit, the rest at FP16, on a fixed 20-step subset; record the accuracy cost of each
- `rank.py`: rank layers by cost; check the ranking holds on a second subset
- `mixed.py`: keep the top-k layers at 8-bit and the rest at 4-bit; sweep k; rerun the 20-step chains; report memory alongside accuracy
