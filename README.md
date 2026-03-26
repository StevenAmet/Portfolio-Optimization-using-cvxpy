# Portfolio Optimization using cvxpy

## Project Summary
This repository demonstrates portfolio optimization techniques using Python and the cvxpy library. The primary focus is on constructing an optimal portfolio allocation for a sample investment scenario, using techniques such as covariance calculations, risk modeling, and linear constraints. Analysis includes both ETFs and individual stocks, and references practical financial products and real market data.

## Features / Usage
- Download and preprocess market data (using yfinance)
- Calculate and visualize returns, covariance, and performance for securities
- Apply portfolio selection and optimization with cvxpy
- Implement quadratic programming to minimize risk and maximize returns
- Incorporate practical asset allocation (e.g., bonds, ETFs, stocks) in a simulated portfolio
- Example of analyzing historical variance, volatility, Sharpe ratio, and reference to real-world strategies

## How to Install / Run the Code

1. **Clone the repository:**
    ```bash
    git clone https://github.com/StevenAmet/Portfolio-Optimization-using-cvxpy.git
    cd Portfolio-Optimization-using-cvxpy
    ```

2. **(Optional) Create a virtual environment and activate it:**
    ```bash
    python -m venv venv
    # On Windows:
    venv\Scripts\activate
    # On macOS/Linux:
    source venv/bin/activate
    ```

3. **Install dependencies:**
    ```bash
    pip install cvxpy yfinance yahoofinancials pandas numpy matplotlib seaborn scipy
    ```

4. **Run the notebook:**
    ```bash
    jupyter notebook
    ```
   Then open `Analysis-3.ipynb`.

## Example Usage

```python
import yfinance as yf
import cvxpy as cvx
import numpy as np
import pandas as pd

tickers = ['SPY', 'ESGD', 'VNQ']
price_df = yf.download(tickers, period='5y', progress=False)
adj_close = price_df['Adj Close'].dropna()
returns = np.log(adj_close / adj_close.shift(1)).dropna()

# Example: Calculate covariance matrix
returns_cov = returns.cov() * 252
print(returns_cov)

# Portfolio optimization via cvxpy
x = cvx.Variable(len(tickers))
objective = cvx.Minimize(cvx.quad_form(x, returns_cov.values))
constraints = [cvx.sum(x) == 1, x >= 0]
problem = cvx.Problem(objective, constraints)
problem.solve()
print("Optimal weights:", x.value)
```

## Dependencies

- cvxpy
- yfinance
- yahoofinancials
- pandas
- numpy
- matplotlib
- seaborn
- scipy

**Install all dependencies at once:**
```bash
pip install cvxpy yfinance yahoofinancials pandas numpy matplotlib seaborn scipy
```

## Author / License

**Author:** Steven Amet  


---

