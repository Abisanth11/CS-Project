# HypoKompass CH – Fixed-rate mortgage or SARON?

Group project for *Fundamentals and Methods of Computer Science* (HSG, autumn semester 2026).

HypoKompass CH helps first-time buyers in Switzerland compare mortgage strategies (all fixed, staggered fixed, SARON, or a mix) based on official SNB data. It checks whether the home is affordable, calculates what each strategy would cost across many possible interest-rate paths, and recommends the strategy that best fits the user's risk tolerance and plans.

**Not financial advice.** The app is a model calculation for educational comparison.

## What the app does

1. **Inputs** (step 1): purchase price, equity, gross household income, and optionally pension-fund money, year of birth, current rent and the bank's SARON margin. The user also chooses a risk tolerance (conservative / balanced / flexible), how long they plan to keep the home (3–15 years) and an expected income change over the next 5 years (−30 % to +30 %). Optionally, they can add their own mortgage split to the comparison.
2. **Results** (step 3):
   - affordability as a traffic light (green / yellow / red)
   - the recommended strategy and the reasoning behind it
   - key figures: average interest costs and the "bad case" (the average of the worst 10 % of scenarios)
   - what could change: how the costs of each strategy spread across the scenarios
   - an optional buy-or-rent comparison, if the user entered their current rent
   - the interest-rate data and model assumptions used

The interface follows the device's light or dark setting. The icon in the top-right corner switches between system, dark and light mode.

## Getting started

Requirements: Python 3.14 (see `.python-version`). The dependencies are listed in `pyproject.toml` (`numpy`, `scikit-learn`, `streamlit`). `requests`, which the data update needs, is installed together with Streamlit.

With [uv](https://docs.astral.sh/uv/):

```
uv sync
uv run streamlit run app.py
```

Or with pip:

```
pip install numpy scikit-learn streamlit
streamlit run app.py
```

To refresh the interest-rate data from the SNB (run from the project folder, not from `data/`):

```
python -m data.update_data
```

The repository already contains a database (`data/hypokompass.sqlite`). The update only adds new data and is optional.

A console version of the original model is still available: `python main.py`.

**Without data in the database,** the app falls back to placeholder rates (as of Aug./Oct. 2026: 3-year fixed 1.61 %, 10-year fixed 2.03 %, 15-year fixed 2.34 %, SARON −0.04 %). Without the historical rate series, the recommendation from the decision tree is not available. In that case, the app falls back to the simple rule in `evaluation.py`, which compares three straight-line scenarios (−0.25 / 0 / +0.25 percentage points per year).

## Project structure

| File | Content |
|---|---|
| `app.py` | The Streamlit app: layout, theme, input page and results page |
| `input_data.py` | Shared constants (products, standard strategies, ranges), loading of market data, console questions |
| `calculation.py` | Part A: affordability (traffic light). Part B: interest costs of each strategy in the three straight-line scenarios |
| `scenarios.py` | Interest-rate paths: historical and simulated paths built from SNB data, plus the interest cost on each path |
| `ml_decision_tree.py` | Synthetic users, best strategy per user, decision tree and its readable rules |
| `evaluation.py` | Rule-based recommendation (fallback), buy-or-rent comparison, console report |
| `main.py` | Console version: input → calculation → output |
| `input_page.py` | Earlier standalone Streamlit input page (`streamlit run input_page.py`); not used by `app.py` |
| `data/snb_client.py` | Download and parsing of the SNB cubes |
| `data/database.py` | SQLite schema, saving and querying |
| `data/update_data.py` | Incremental loading of new SNB data |
| `assets/` | Logos |

Code comments and function names in `data/` are still in German.

## How the recommendation works

We do **not** forecast interest rates. Instead, every strategy is calculated on many possible rate paths, and the best one for the user's profile is chosen.

**1. Rate paths** (`scenarios.py`). Only the *changes* in historical annual average rates are used, and every path starts at today's rates. There are two kinds of path:
- *historical*: "what if the next 15 years repeat the rate changes of a past period?", one path per start year with a full window
- *simulated*: 1,000 paths from a block bootstrap of the historical annual changes (blocks of 3 years, so that multi-year rate cycles stay together; fixed random seed)

Before 2008, the SNB's variable mortgage rate serves as a stand-in for the general rate level. From 2008 on, the real series per product are used (3-, 10- and 15-year fixed, SARON). No path falls below the lowest annual average ever observed for its product.

**2. Costs and score** (`ml_decision_tree.py`). For each strategy, the costs are the interest over the user's horizon, plus an early repayment penalty if the user sells while a fixed-rate tranche is still running. The score is:

> score = (1 − w) × average costs + w × average of the worst 10 % of scenarios (CVaR 90 %)

The weight *w* depends on the risk tolerance: 0.8 (conservative), 0.5 (balanced), 0.1 (flexible).

**3. Budget stress.** Stress means the actual housing costs (interest + amortisation + maintenance) exceed one third of income in at least one year of a scenario. The share of scenarios with stress must stay below a limit that depends on the risk tolerance: 2 %, 5 % and 10 % respectively. Strategies above the limit are not eligible. The recommendation is the eligible strategy with the lowest score.

**4. Decision tree.** To make the simulation explainable, a small decision tree (maximum depth 4, at least 30 users per rule) is trained on 3,000 synthetic users. It turns the simulation into readable rules (for example, "short horizon and high risk tolerance → All SARON") and shows which inputs matter most. The strategy shown to the user is always the one calculated directly for their profile; if the tree's rule predicts a different one, the results page says so.

## Data sources

SNB data portal (data.snb.ch), free to use with attribution:
- `snbgwdzid`: policy rate and SARON
- `zikrepro`: mortgage rates
- `plkopr`: Swiss consumer price index
- `plimoincha`: property prices and rents, annual (the project uses the Wüest Partner series: transaction prices of owner-occupied apartments and asking rents). This data feeds the market context in the console report.

## Assumptions of the calculation

**Affordability** (Swiss bank practice):
- Imputed interest rate of 5 %, maintenance of 1 % of the purchase price per year, and housing costs of at most one third of gross income (up to 38 % counts as borderline / yellow; team decision).
- Equity of at least 20 % of the purchase price, of which at least 10 % must be "hard" equity (not from the pension fund). The mortgage is at most 80 % of the price, and the first mortgage covers up to two thirds.
- Purchase costs are estimated at a flat 3 % of the purchase price (lower or higher depending on the canton; Zürich, for example, charges no real estate transfer tax). They come on top of the 20 %.
- Purchase costs must be paid from hard equity: pension-fund money is transferred directly to the bank or seller and cannot be used for, say, notary fees (source: information sheet on early withdrawal for home ownership, Bernische Pensionskasse).
- Pledging the pension fund is treated like an early withdrawal, for simplicity.
- The second mortgage (the part above two thirds of the price) is amortised directly within 15 years, and at the latest by age 65. For this reason, the app only calculates for people aged 18 to 60.

**Cost comparison:**
- The SARON mortgage rate is never calculated below 0 %. The market SARON itself may be negative.
- A fixed-rate mortgage is renewed at the rate valid at that time, but never below 1 %.
- The comparison covers at most 15 years (the longest fixed term). Within it, costs are calculated over the user's chosen horizon.
- Only interest costs are compared. Amortisation is not included, because it only reduces the debt.
- The buy-or-rent comparison is simplified: it compares rent with average interest plus maintenance, and ignores returns forgone on the equity and changes in property value.

(Assumptions reviewed and refined by Noel, 9 October 2026.)

## Use of AI

Parts of the code were created with Claude (Anthropic); the affected files are marked in their header comments. This README was updated and translated into English with Claude (Anthropic).
