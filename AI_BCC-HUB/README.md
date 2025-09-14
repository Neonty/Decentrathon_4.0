
# Case 1 Pipeline (Personalized Pushes)

## How to use
1. Put files into `input/`:
   - `clients.csv` (exact columns).
   - Any number of per-client files named like:
     - `client_XX_transactions_3m.csv` (must contain columns: `date, category, amount, currency`).
     - `client_XX_transfers_3m.csv` (must contain columns: `date, type, direction, amount, currency`).
   - The loader infers `client_code` from digits in the filename if the column is absent.

2. Run:
```bash
python -m src.pipeline
```
Outputs will appear in `out/recommendations.csv` and `out/top4_debug.csv`.

## Notes
- Benefits are computed per month. Gold turnover > 500 000 ₸ in the last month forces product "Золотые слитки" with a dedicated TOV message.
- Formatting rules (₸, numbers, single CTA, 180–220 chars) are enforced in text templates; length is typically within range but can be tuned.
- Adjust constants in `benefits.py` if you confirm caps/limits.
