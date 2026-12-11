# Stock Portfolio Optimizer — Implementation Plan

This is the step-by-step plan for building the **Stock Portfolio Optimizer** from scratch.

The MVP is two things:
- a **Modern Portfolio Theory (MPT)** Mean-Variance engine
- an **Efficient Frontier** visualizer

The code is organised as a **Layered Architecture** and uses the **Strategy Pattern**. That way, new optimizers (**Hierarchical Risk Parity**, **Black-Litterman**) can be added later without refactoring the data, analytics or API layers.

The optimizer is **long-only**: every weight is between `0` and `max_weight_per_asset`.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Phase 0 — Repo & Environment Setup](#phase-0--repo--environment-setup)
- [Phase 1 — Data Ingestion & Caching](#phase-1--data-ingestion--caching-data)
- [Phase 2 — Analytics & Preprocessing](#phase-2--analytics--preprocessing-analytics)
- [Phase 3 — Optimization Engine](#phase-3--optimization-engine-optimizers)
- [Phase 4 — Visualization](#phase-4--visualization-visualization)
- [Phase 5 — API Layer](#phase-5--api-layer-api)
- [Phase 6 — Testing & Hardening](#phase-6--testing--hardening-tests)
- [Future Extensions (Post-MVP)](#future-extensions-post-mvp)
- [Review Decisions Log](#review-decisions-log)

---

## Architecture Overview

### Request flow

```text
            ┌──────────────────────────────┐
 Client ──► │  api/        (FastAPI)       │  validate request (Pydantic)
            └──────────────┬───────────────┘
                           ▼
            ┌──────────────────────────────┐
            │  data/       fetch + cache   │  yfinance ⇄ SQLite price_history
            └──────────────┬───────────────┘
                           ▼  prices (DataFrame)
            ┌──────────────────────────────┐
            │  analytics/  returns, μ, Σ   │  daily returns → annualized stats
            └──────────────┬───────────────┘
                           ▼  returns
            ┌──────────────────────────────┐
            │  optimizers/ get_optimizer() │  Strategy: MPT | HRP* | BL*
            └──────────────┬───────────────┘
                           ▼  OptimizationResult
            ┌──────────────────────────────┐
            │  visualization/ frontier     │  frontier curve, MC cloud, plot
            └──────────────┬───────────────┘
                           ▼
                    OptimizeResponse              (* = future extension)
```

`main.py` is a CLI runner. It goes through the same layers without the API, so you can test things quickly on your machine.

### Module responsibilities

| Layer | Module | What it does |
|---|---|---|
| Data | `data/fetcher.py`, `data/cache.py` | Gets Adjusted Close prices. Checks the SQLite cache first and only calls yfinance for missing or stale data. |
| Analytics | `analytics/metrics.py` | Turns prices into daily returns, annualized μ and Σ, and portfolio performance metrics. |
| Optimizers | `optimizers/base.py`, `optimizers/mpt.py` | Defines the strategy interface and the concrete optimizers. |
| Visualization | `visualization/frontier.py` | Builds the Efficient Frontier curve and the Monte Carlo cloud, and draws the plot. |
| API | `api/main.py`, `api/schemas.py` | The REST endpoints, request/response schemas and error handling. |

### Strategy Pattern

- Every optimizer subclasses `BaseOptimizer` and implements:
  ```python
  optimize(returns, risk_level, constraints, risk_free_rate) -> OptimizationResult
  ```
- The factory `get_optimizer(method: str)` turns a method name (`"mpt"`, and later `"hrp"`, `"black_litterman"`) into an optimizer instance.
- To add a new strategy:
  1. Write a new class in `optimizers/`.
  2. Register it in the factory.
  3. Add its name to the API's `method` literal.

  Nothing else needs to change.

### Risk-free rate

The risk-free rate is **never hardcoded**. The caller supplies it in every request as `risk_free_rate`. It is then passed through each layer that needs it: the optimizer (Max Sharpe), the performance metrics (Sharpe ratio) and visualization (colouring the cloud by Sharpe ratio).

---

## Tech Stack

| Concern | Choice |
|---|---|
| Language | Python 3.11+ |
| Data & Math | `yfinance`, `pandas`, `numpy`, `scipy` |
| Database / Cache | `sqlite3` (built-in) or `SQLAlchemy` |
| API | `fastapi`, `uvicorn`, `pydantic` |
| Visualization | `matplotlib` (static PNGs) or `plotly` (interactive JSON for a frontend) |
| Testing | `pytest`, `httpx` |

---

## Phase 0 — Repo & Environment Setup

**Goal:** Set up a working repo and environment, with the project skeleton in place.

### Tasks

- [ ] Set up a Git repo and a Python virtual environment (`venv` or `poetry`).
- [ ] Create `requirements.txt` with pinned versions.
- [ ] Create the directory tree:

```text
portfolio-optimizer/
├── data/
│   ├── __init__.py
│   ├── fetcher.py
│   └── cache.py
├── analytics/
│   ├── __init__.py
│   └── metrics.py
├── optimizers/
│   ├── __init__.py
│   ├── base.py
│   └── mpt.py
├── visualization/
│   ├── __init__.py
│   └── frontier.py
├── api/
│   ├── __init__.py
│   ├── main.py
│   └── schemas.py
├── docs/                # TEMPORARY: output folder for efficient_frontier.png
├── tests/
│   ├── test_data.py
│   ├── test_mpt.py
│   └── test_api.py
├── main.py              # CLI runner for quick local testing
└── PLAN.md
```

### Definition of Done

The tree exists, the virtual environment is active, and `pip install -r requirements.txt` succeeds.

---

## Phase 1 — Data Ingestion & Caching (`data/`)

**Goal:** Fetch 1 year (~252 trading days) of Adjusted Close prices reliably, without hitting external APIs more than needed.

### Tasks

- [ ] **`data/cache.py`**
  - Create the SQLite table:
    ```sql
    CREATE TABLE price_history (
        ticker    TEXT,
        date      TEXT,
        adj_close REAL,
        PRIMARY KEY (ticker, date)
    );
    ```
  - Implement `get_cached_prices(tickers: list[str], start_date: str, end_date: str) -> pd.DataFrame`
  - Implement `save_prices(df: pd.DataFrame) -> None`

- [ ] **`data/fetcher.py`**
  - Implement `fetch_price_data(tickers: list[str], lookback_days: int = 252) -> pd.DataFrame`
  - Check the SQLite cache first. Only call `yfinance.download()` for tickers that are missing or dates that are stale.
  - Handle these edge cases:
    - invalid tickers
    - delisted stocks
    - trading calendars that don't line up (drop or forward-fill NaNs)
    - fewer than 2 valid tickers left: raise a clear error

### Definition of Done

Call `fetch_price_data(["AAPL", "MSFT", "JNJ"])` twice:
- **Run 1** fetches from yfinance.
- **Run 2** returns from SQLite in **< 50 ms**.

---

## Phase 2 — Analytics & Preprocessing (`analytics/`)

**Goal:** Turn raw price series into clean, annualized statistics that any optimizer can use.

### Tasks

- [ ] **`analytics/metrics.py`**
  - `compute_daily_returns(prices: pd.DataFrame) -> pd.DataFrame`, using `prices.pct_change().dropna()`.
  - `compute_annualized_stats(returns: pd.DataFrame) -> tuple[np.ndarray, np.ndarray]`
    - Expected return vector: $\mu = \text{mean}(r) \times 252$
    - Covariance matrix: $\Sigma = \text{cov}(r) \times 252$
  - `portfolio_performance(weights: np.ndarray, mu: np.ndarray, cov: np.ndarray, rf: float) -> dict`
    - `rf` is **required** (no default). It comes from the request's `risk_free_rate`.
    - Returns `expected_return`, `volatility` and `sharpe_ratio`, where $\text{Sharpe} = (w^T\mu - r_f) / \sqrt{w^T \Sigma w}$.

### Definition of Done

Unit tests check:
- **Shapes:** $\mu$ is $n \times 1$, and $\Sigma$ is $n \times n$, symmetric and positive semi-definite.
- **Correctness:** the results match calculations done by hand on a synthetic 2-asset dataset.

---

## Phase 3 — Optimization Engine (`optimizers/`)

**Goal:** Build the Strategy Pattern interface and the MPT Mean-Variance optimizer, with `risk_level` (1–10) support.

### Tasks

- [ ] **`optimizers/base.py`**
  - Define the `OptimizationResult` dataclass:

    | Field | Type |
    |---|---|
    | `weights` | `dict[str, float]` |
    | `expected_return` | `float` |
    | `volatility` | `float` |
    | `sharpe_ratio` | `float` |
    | `metadata` | `dict` |

    `metadata` always includes the two reference portfolios the optimizer solves for while working out the risk range. Each one has `volatility`, `expected_return`, `sharpe_ratio` and `weights`:
    ```python
    metadata = {
        "solver": "slsqp",                 # or "quadratic_utility_fallback"
        "gamma": None,                     # set only on the fallback path
        "min_variance": {"volatility": ..., "expected_return": ..., "sharpe_ratio": ..., "weights": {...}},
        "max_sharpe":   {"volatility": ..., "expected_return": ..., "sharpe_ratio": ..., "weights": {...}},
    }
    ```
    The selected portfolio is the `OptimizationResult` itself (`weights` plus its metrics), so it isn't stored again in `metadata`.

  - Define the abstract class `BaseOptimizer(ABC)`:
    ```python
    @abstractmethod
    def optimize(
        self,
        returns: pd.DataFrame,
        risk_level: int,
        constraints: dict,
        risk_free_rate: float,
    ) -> OptimizationResult: ...
    ```

- [ ] **`optimizers/mpt.py`**: `MPTOptimizer(BaseOptimizer)`, built on `scipy.optimize.minimize(..., method="SLSQP")`
  1. **Helper solvers** for the two ends of the risk range. All of them use the long-only bounds $0 \le w_i \le w_{\max}$:
     - `_solve_min_variance(mu, cov, bounds)` finds the minimum-variance portfolio. Its volatility is $\sigma_{\min}$.
     - `_solve_max_sharpe(mu, cov, bounds, rf)` finds the tangency (Max Sharpe) portfolio.
     - `_solve_max_return(mu, cov, bounds)` finds the portfolio with the highest expected return. **$\sigma_{\max}$ is the volatility of that portfolio**, not the largest volatility any portfolio could have.
  2. **Turn the risk level into a target volatility**, linearly between $\sigma_{\min}$ and $\sigma_{\max}$:

     $$\sigma_{\text{target}} = \sigma_{\min} + \frac{\text{risk\_level} - 1}{9}\,(\sigma_{\max} - \sigma_{\min})$$

  3. **Solve the constrained problem:**

     $$\max_w \; w^T \mu \quad \text{s.t.} \quad \sqrt{w^T \Sigma w} \le \sigma_{\text{target}}, \quad \sum_i w_i = 1, \quad 0 \le w_i \le w_{\max}$$

  4. **Fallback:** if SLSQP doesn't converge, log a warning and switch to the Quadratic Utility formulation (same bounds and budget constraint):

     $$\max_w \; w^T \mu - \frac{\gamma}{2}\, w^T \Sigma w$$

     **γ is calculated from `risk_level`.** A higher risk level means less risk aversion, so a smaller γ. γ is interpolated log-linearly between $\gamma_{\max}$ (at risk level 1) and $\gamma_{\min}$ (at risk level 10):

     $$\gamma(\text{risk\_level}) = \gamma_{\max} \left(\frac{\gamma_{\min}}{\gamma_{\max}}\right)^{\frac{\text{risk\_level} - 1}{9}}$$

     - Starting values: $\gamma_{\max} = 50$, $\gamma_{\min} = 0.5$. Define them as module-level constants in `mpt.py` so they can be tuned.
     - Log-linear spacing is used because changes in γ act multiplicatively. With linear spacing, almost all of the change in risk would happen at the low end of the scale.
     - Record which method was used in `OptimizationResult.metadata`, e.g. `"solver": "quadratic_utility_fallback", "gamma": 5.0`.
  5. **Store the reference portfolios:** put the Min Variance and Max Sharpe portfolios from step 1 into `metadata["min_variance"]` and `metadata["max_sharpe"]`. They're already computed, so this costs nothing extra.

- [ ] **`optimizers/__init__.py`**
  - Write a simple factory, `get_optimizer(method: str) -> BaseOptimizer`, that maps `"mpt"` to `MPTOptimizer()`.

### Definition of Done

For any valid ticker list and any `risk_level` from 1 to 10:
- $\sum w_i = 1.0$ (within `1e-6`).
- Every weight is in `[0, max_weight_per_asset]`.
- As `risk_level` goes from 1 to 10, portfolio volatility and expected return rise or stay the same at every step (monotonic non-decreasing).
- $\gamma(\text{risk\_level})$ falls strictly as `risk_level` goes from 1 to 10.
- `metadata` always contains `min_variance` and `max_sharpe`, on both the SLSQP path and the fallback path.

---

## Phase 4 — Visualization (`visualization/`)

**Goal:** Produce the Return vs. Risk (Efficient Frontier) chart, both as data and as a plot.

### Tasks

- [ ] **`visualization/frontier.py`**
  - `generate_frontier_curve(mu, cov, bounds, points: int = 50) -> dict[str, list[float]]`
    - Step through target returns, from the min-variance return up to the max return. At each step, solve for the minimum volatility.
    - Returns `{"volatility": [...], "expected_return": [...]}`, the same shape `ChartData.frontier` uses.
  - `sample_random_portfolios(mu, cov, rf: float, n_samples: int = 3000) -> dict`
    - Uses vectorized NumPy Dirichlet sampling to build the background risk/return cloud, coloured by Sharpe Ratio. Dirichlet samples are always long-only, which matches the optimizer.
    - Returns `{"volatility": [...], "expected_return": [...], "sharpe_ratio": [...]}`, the same shape `ChartData.random_portfolios` uses.
  - `plot_efficient_frontier(result: OptimizationResult, frontier: dict, cloud: dict) -> str`
    - Takes **Python objects directly**, not the API response. This lets the CLI (`main.py`) draw the chart without going through the API.
    - Draws:

      | Chart element | Source |
      |---|---|
      | Monte Carlo cloud | `cloud`, from `sample_random_portfolios()` |
      | Efficient Frontier line | `frontier`, from `generate_frontier_curve()` |
      | **Min Variance** marker | `result.metadata["min_variance"]` |
      | **Max Sharpe** marker | `result.metadata["max_sharpe"]` |
      | Selected (`risk_level`) marker | `result.volatility`, `result.expected_return` |

    - **Temporary:** saves the plot to `docs/efficient_frontier.png`, creating `docs/` if it doesn't exist. Remove this once a frontend draws charts from `chart_data`.
    - Returns the path of the saved PNG.

### Definition of Done

```bash
python main.py --tickers AAPL MSFT JNJ XOM TLT --risk 6 --rf 0.04
```

This prints the optimal weights and saves a clean, labelled `docs/efficient_frontier.png`. `--rf` is required.

---

## Phase 5 — API Layer (`api/`)

**Goal:** Expose the engine as a validated REST API that a frontend or external client can use.

### Tasks

- [ ] **`api/schemas.py`**

  **`OptimizeRequest`** (Pydantic)

  | Field | Rule / Default |
  |---|---|
  | `tickers` | `list[str]`, min 2, max 30 |
  | `lookback_days` | default `252` |
  | `method` | `Literal["mpt"]` |
  | `risk_level` | `int`, `ge=1`, `le=10` |
  | `risk_free_rate` | `float`, **required, no default**. Annualized decimal (e.g. `0.04`), `ge=0`, `lt=1` |
  | `constraints` | `max_weight_per_asset` (long-only; no shorting option) |
  | `investment_amount_usd` | amount in USD |

  **`OptimizeResponse`**

  | Field | Description |
  |---|---|
  | `method` | Optimizer used |
  | `weights` | Weight for each ticker |
  | `dollar_allocations` | Weights × `investment_amount_usd` |
  | `metrics` | Expected return, volatility, Sharpe ratio |
  | `chart_data` | `ChartData` (see below) |

  <a id="chartdata-schema"></a>
  **`ChartData`**

  `ChartData` holds only the chart data that the rest of `OptimizeResponse` doesn't already have. The selected portfolio is **not** repeated here: clients read it from `weights` and `metrics`.

  ```python
  class ChartData(BaseModel):
      frontier: dict[str, list[float]]           # {"volatility": [...], "expected_return": [...]}
      random_portfolios: dict[str, list[float]]  # {"volatility": [...], "expected_return": [...], "sharpe_ratio": [...]}
      min_variance: dict                         # volatility, expected_return, sharpe_ratio, weights
      max_sharpe: dict                           # volatility, expected_return, sharpe_ratio, weights
  ```

  - `frontier` and `random_portfolios` are the outputs of `generate_frontier_curve()` and `sample_random_portfolios()`, passed through unchanged.
  - `min_variance` and `max_sharpe` are copied from `OptimizationResult.metadata`.
  - Each series is stored as **parallel arrays**. This keeps the JSON small for 3,000 cloud points and maps straight onto plotly `x=`/`y=` inputs.
  - Plain `dict`s are used on purpose while the PNG is the main output: one class instead of six. The trade-off is that FastAPI validates less of what goes out, and Swagger shows less detail about these fields. If a frontend comes to depend on this JSON, bring back typed classes.
  - This schema is for **API clients only**. The matplotlib chart doesn't read it (see Phase 4).

- [ ] **`api/main.py`**

  | Method | Path | Purpose |
  |---|---|---|
  | `GET` | `/health` | Returns the service status |
  | `POST` | `/api/v1/optimize` | Runs the full optimization pipeline |

  How `/api/v1/optimize` runs:

  ```text
  fetch_price_data → compute_daily_returns
                   → get_optimizer(req.method).optimize(..., risk_free_rate=req.risk_free_rate)
                   → generate_frontier_curve(...) + sample_random_portfolios(..., rf=req.risk_free_rate)
                   → OptimizeResponse
                       ├─ weights, metrics, dollar_allocations   ← OptimizationResult
                       └─ chart_data                             ← frontier + cloud + result.metadata
  ```

  Errors return structured HTTP responses:
  - **400:** bad tickers or constraints that can't be satisfied
  - **422:** schema validation failed (e.g. `risk_free_rate` missing or out of range). FastAPI does this by default.
  - **502:** the upstream data provider failed

### Definition of Done

`uvicorn api.main:app --reload` serves the interactive Swagger docs at `/docs`, and every integration test in `tests/test_api.py` passes.

---

## Phase 6 — Testing & Hardening (`tests/`)

**Goal:** Make sure the math, the constraints and the data layer behave correctly, and that the tests run offline with the same result every time.

### Tasks

- [ ] **Math checks** (`test_mpt.py`):
  - weights sum to 1
  - every weight stays within its bounds, and no weight is ever negative
  - identical assets get equal weights
  - `risk_level=1` gives the Min Variance portfolio
- [ ] **Fallback** (`test_mpt.py`): when SLSQP is forced to fail, the quadratic-utility path runs, records `gamma` in `metadata`, and still meets every weight check above.
- [ ] **Constraints that can't be satisfied:** `max_weight_per_asset=0.1` with only 5 tickers should raise a clean validation error, because 5 × 0.1 < 1.0.
- [ ] **Risk-free rate** (`test_api.py`): a request without `risk_free_rate` returns 422. Different `risk_free_rate` values change `sharpe_ratio` and the Max Sharpe marker.
- [ ] **Data resilience** (`test_data.py`): mock the yfinance responses so the tests run offline and give the same result every time.

### Definition of Done

`pytest` passes with no network access.

---

## Future Extensions (Post-MVP)

Once Phases 0–6 are done and tested, add new strategies **without touching the API or data layers**. Every extension stays long-only.

### Hierarchical Risk Parity — `optimizers/hrp.py`
- [ ] Build the correlation distance matrix.
- [ ] Run `scipy.cluster.hierarchy.linkage`.
- [ ] Quasi-diagonalize the matrix.
- [ ] Assign weights by recursive bisection.
- [ ] Support `risk_level` in one of two ways: blend with cash / the risk-free asset, or interpolate between HRP and Max Return.
- [ ] Register `"hrp"` in `get_optimizer()` and add an optional dendrogram output.

### Black-Litterman — `optimizers/black_litterman.py`
- [ ] Add optional `views` to `OptimizeRequest`, for example:
  ```json
  { "asset": "AAPL", "expected_outperformance": 0.03, "confidence": 0.7 }
  ```
- [ ] Compute the equilibrium prior returns and the posterior $\mu_{BL}, \Sigma_{BL}$.
- [ ] Pass the posterior into the existing MPT solver.

### Walk-Forward Backtester — `analytics/backtest.py`
- [ ] Run a rolling-window, out-of-sample simulation that compares **MPT**, **HRP**, **Black-Litterman** and an **Equal-Weight** benchmark.
- [ ] Compare them on:
  - cumulative return
  - Sharpe ratio
  - max drawdown
  - turnover

---

## Review Decisions Log

Decisions made in review on 2026-12-11:

| # | Question | Decision |
|---|---|---|
| 1 | The tree said `PLAN.md`, but the file was `README.md` | Renamed the file to `PLAN.md`. |
| 2 | `docs/` was missing from the tree | Added `docs/` as a **temporary** output folder for the frontier PNG. |
| 3 | Phase numbering was inconsistent | Headings now use phase numbers only: Phase 0 (setup) to Phase 6. The separate section numbers are gone. |
| 4 | `allow_shorting` conflicted with the bounds | Removed shorting. The optimizer is long-only. |
| 5 | Definition of $\sigma_{\max}$ | Clarified: it is the volatility of the max-return portfolio. |
| 6 | Risk-free rate was hardcoded at `0.04` | It is now a required request parameter, `risk_free_rate`, with no default anywhere. |
| 7 | `chart_data` had no schema | Defined `ChartData`, later simplified (see #9). |
| 8 | γ for the fallback was undefined | γ is calculated from `risk_level` by log-linear interpolation from $\gamma_{\max}=50$ to $\gamma_{\min}=0.5$. |
| 9 | `ChartData` had redundant classes | Dropped the `selected` marker, since it's already in `weights` and `metrics`. Min Variance and Max Sharpe now live in `OptimizationResult.metadata`. `plot_efficient_frontier()` takes Python objects, not the API response. `ChartData` is now one class with `dict` fields, for API clients only. |
