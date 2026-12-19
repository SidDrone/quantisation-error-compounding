# analysis
Separate per-step loss from compounding.

Planned files:
- `geometric_model.py`: end-to-end accuracy predicted from per-step accuracy (p^k), and residuals against the measured value
- `bootstrap.py`: intervals over chains (1,000 resamples per configuration)
- `figures.py`: accuracy against chain length per precision; the gap between precisions at each length
