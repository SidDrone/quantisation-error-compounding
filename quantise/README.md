# quantise
Load the same model at each precision.

Planned files:
- `load.py`: Llama-3.1-8B at FP16, INT8 (bitsandbytes LLM.int8) and NF4 (bitsandbytes 4-bit); AWQ 4-bit for serving
- `configs/`: one config per precision, plus the mixed-precision configs from `sensitivity/`
