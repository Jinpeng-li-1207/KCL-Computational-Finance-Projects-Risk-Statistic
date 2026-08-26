# KCL-Computational-Finance-Projects-Risk-Statistic

Statistical profiling of equity return distributions, and a Single Index Model
built on the S&P 100.

标普 100 成分股收益率分布的统计检验，以及基于单指数模型的协方差结构对比。

King's College London — MSc Computational Finance, *Scientific Computing for Finance* coursework.

---

## 1. Distributional testing across frequencies | 跨频率的分布检验

* Jarque-Bera normality tests applied to **101 S&P 100 constituents** over **1,788
  trading days** (2016-06-06 to 2023-07-13), at **daily, monthly and annual**
  frequencies, plus the `^OEX` index over two separate windows.
* The pattern is consistent across the whole cross-section: normality is decisively
  rejected at the daily frequency and cannot be rejected once returns are aggregated.
  Tesla is representative — daily JB = 1412.30 (p = 2.11e-307), monthly JB = 2.165
  (p = 0.339), annual JB = 0.176 (p = 0.916).
* This is the **aggregational Gaussianity** stylised fact (Cont, 2001): daily equity
  returns are fat-tailed, and the Gaussian approximation only becomes tenable at
  longer horizons.

对标普 100 全部 101 只成分股、1,788 个交易日的收益率序列，在日 / 月 / 年三种频率上执行
Jarque-Bera 正态性检验，并对 `^OEX` 指数在两个独立窗口上重复该检验。结果在整个横截面上
一致：日频下正态性被强烈拒绝，聚合到月频与年频后则无法拒绝，验证了 Cont (2001) 提出的
**聚合高斯性**特征。

## 2. Single Index Model | 单指数模型

* Estimated alpha and beta for each of the 101 stocks by OLS regression of monthly
  excess returns on the `^OEX` market factor.
* Reconstructed the covariance matrix under the single-index assumption
  (sigma_ij = beta_i * beta_j * sigma_m^2) and compared it against the sample
  covariance matrix across all **5,050 stock pairs**.

以 `^OEX` 为市场因子，通过 OLS 回归估计 101 只个股的 alpha 与 beta，并将单指数模型隐含的
协方差矩阵与样本协方差矩阵在全部 5,050 个股票对上作对比。

## 3. Risk management implication | 风险管理含义

Relying on a Gaussian assumption at the daily frequency materially understates tail
risk. That is the motivation for empirical or fat-tailed VaR and for conditional
volatility models such as GARCH — **neither of which is implemented here**; this
project establishes the case for them rather than carrying them out.

日频下的正态假设会显著低估尾部风险，这为经验分布 VaR 与 GARCH 类条件波动率模型提供了依据。
**本项目并未实现 VaR 或 GARCH**，只论证了引入它们的必要性。

## Scope | 范围说明

Stated explicitly so the code and this description match:

* Statistical tests implemented: **Jarque-Bera only**. No Anderson-Darling,
  Shapiro-Wilk, ADF/KPSS stationarity, Ljung-Box or ARCH-effect tests.
* Plots: histograms with a fitted Gaussian overlay, box plots, scatter plots and
  line charts. **No Q-Q plots.**
* **No bootstrapping or resampling-based recalibration of the test statistic.**
* No VaR, Expected Shortfall, GARCH or Student-t fitting.
* Only `scipy.stats.jarque_bera`, `scipy.stats.linregress` and `scipy.stats.norm`
  are used.

## Data | 数据

`sap100.csv` holds the S&P 100 constituent price history. Index data (`^OEX`) is
pulled live via `yfinance` at run time.

## Tech Stack | 技术栈

Python · pandas · NumPy · SciPy · matplotlib · yfinance
