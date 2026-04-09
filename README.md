# KCL-Computational-Finance-Projects-Risk-Statistic


## 📌 Project Overview | 项目概览
A rigorous statistical investigation into the log-returns of financial assets (e.g., TSLA). This project tests the normality assumptions critical to modern portfolio theory.

本项目对金融资产（如 TSLA）的对数收益率进行了严谨的统计学实证研究。通过假设检验评估了现代投资组合理论中的“正态性假设”。

## 🚀 Core Methodology & Findings | 核心方法与结论

### 1. Distributional Profiling | 资产分布测度
* Utilized Histograms and **Normal Q-Q Plots** to visually and statistically prove the existence of "Fat-Tails" (excess kurtosis) in daily equity returns.
* 运用直方图与 **Q-Q Plot** 等可视化手段，直观验证并量化了真实金融资产日收益率中显著存在的“肥尾 (Fat-Tails)”与尖峰特征。

### 2. Bootstrapped Hypothesis Testing | 统计显著性校准
* Identified the limitations of standard SciPy Jarque-Bera tests on limited datasets. Implemented **Bootstrapping** algorithms (2,000+ iterations) to recalibrate the test statistic, ensuring robust p-value conclusions.
* 深刻洞察传统 Jarque-Bera 检验在小样本环境下的统计偏差，自主引入 **Bootstrapping (自举法)** 迭代 2000 余次重新校准检验统计量，确保了统计推断的极度严谨性。

### 3. Risk Management Implications | 业务风险洞察
* Demonstrated that relying on standard normal distributions dangerously underestimates extreme market events (Black Swans), justifying the need for empirical VaR (Value at Risk) or GARCH models.
* 论证了传统正态假设会导致对极端尾部风险（黑天鹅事件）的严重低估，为后续业务中引入 VaR (风险价值) 及非线性波动率模型提供了坚实的量化依据。

## 🛠 Tech Stack | 技术栈
* **Language:** Python
* **Libraries:** SciPy, Statsmodels, Pandas, Seaborn
