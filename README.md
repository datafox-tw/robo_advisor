# Studies of Robo Advisors | 機器人理財專題研究

This repository contains assignments and projects for the **Studies of Robo Advisors** course at the **National Taiwan University (NTU), Department of Finance**. 
本倉庫包含**國立台灣大學財務金融學系**開設之「**機器人理財專題研究**」課程的作業與專案。

---

## English Version

### 1. Assignments Overview

*   **HW1: Robo-Advisor Trial & Comparison**
    *   **Description:** A qualitative and comparative analysis of existing robo-advisor platforms (e.g., Wealthfront, Betterment, or local services). 
    *   **Goal:** To understand the user interface, risk assessment models, and fee structures of current market leaders.

*   **HW2: Correlation & Efficient Frontier Analysis**
    *   **Description:** Analyzing asset correlations and constructing the Markowitz Efficient Frontier.
    *   **Goal:** Using historical data (CSV) of various assets (Stocks, Bonds, REITs) to visualize risk-return trade-offs.

*   **HW3: Mother-Daughter Fund Strategy**
    *   **Description:** A simulation of the "Mother-Daughter Fund" strategy, where a lump sum (Mother) is used to feed periodic investments into smaller funds (Daughters).
    *   **Goal:** Comparing this strategy against standard lump-sum or dollar-cost averaging methods.

*   **HW4: Portfolio Rebalancing Analysis**
    *   **Description:** Studying the impact of rebalancing frequencies (e.g., quarterly, semi-annually) on portfolio performance.
    *   **Goal:** To verify if periodic rebalancing reduces risk and maintains the target asset allocation over time.

*   **HW5: Mean-Variance Portfolio (MVO) Optimization**
    *   **Description:** Implementing the Mean-Variance optimization theory using Python.
    *   **Goal:** Dynamically fetching stock data via `yfinance` and using `pypfopt` to find weights that maximize the Sharpe Ratio or minimize volatility.

*   **HW6: Black-Litterman Model Analysis**
    *   **Description:** Enhancing standard MVO by incorporating subjective "Views" using the Black-Litterman model.
    *   **Goal:** Refining portfolio weights based on market equilibrium and specific investor outlooks to achieve more stable results.

### 2. Ongoing Project: Dynamic Robo-Portfolio Tool

This project upgrades the logic from **HW5** and **HW6** into a functional tool for personal investment analysis.

*   **Feature:** Users can input their own list of interest tickers (e.g., `AAPL, MSFT, TSLA, AGG`).
*   **Workflow:**
    1.  **Data Ingestion:** Automatically fetch the last 5-20 years of data from Yahoo Finance.
    2.  **Analysis:** Compute correlations, expected returns, and risk models.
    3.  **Optimization:** Perform MVO and Black-Litterman optimization to suggest the best allocation.
    4.  **Simulation:** Backtest the suggested portfolio against a benchmark (e.g., S&P 500).

### 3. Usage

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd robo_advisor
    ```
2.  **Environment Setup:**
    Ensure you have Python installed. Install required packages:
    ```bash
    pip install yfinance pypfopt pandas numpy matplotlib seaborn scipy
    ```
3.  **Run Notebooks:**
    Open the `.ipynb` files in Jupyter Lab or VS Code to view the analysis and run the simulations.

---

## 中文版本

### 1. 作業說明

*   **HW1: 理財機器人試用與比較分析**
    *   **內容:** 對現有的理財機器人平台進行定性與比較分析。
    *   **目標:** 瞭解市面主要平台的用戶體驗、風險評估模型以及手續費架構。

*   **HW2: 投資組合資產相關性與效率前緣分析**
    *   **內容:** 分析資產間的相關性並構建馬可維茲（Markowitz）效率前緣。
    *   **目標:** 利用多種資產（股票、債券、房地產信託）的歷史數據，視覺化呈現風險與報酬的權衡。

*   **HW3: 母子基金投資法與投資組合比較分析**
    *   **內容:** 模擬「母子基金計法」，即將大額資金（母基金）定期定額轉入子基金。
    *   **目標:** 將此策略與傳統的一筆過投資（Lump-sum）或定期定額（DCA）進行績效對比。

*   **HW4: 投資組合再平衡效益分析**
    *   **內容:** 研究再平衡頻率（如季度、半年）對投資組合表現的影響。
    *   **目標:** 驗證定期再平衡是否能有效降低風險，並長期維持目標資產配置。

*   **HW5: Mean-Variance Portfolio (MVO) 程式撰寫與分析**
    *   **內容:** 使用 Python 實作均值-方差模型。
    *   **目標:** 透過 `yfinance` 動態抓取資料，並使用 `pypfopt` 尋找最大化 Sharpe Ratio 或最小化波動率的權重。

*   **HW6: Black-Litterman Model 程式撰寫與分析**
    *   **內容:** 將投資者的主觀觀點（Views）加入 MVO 模型中。
    *   **目標:** 結合市場均衡與特定看法細化權重，減少 MVO 模型過於敏感的缺點。

### 2. Ongoing 專案：自定義資產配置分析工具

本專案將 **HW5** 與 **HW6** 的核心邏輯升級為一個可供用戶直接使用的工具。

*   **功能:** 用戶可輸入感興趣的股票或投資標的代號（例如：`2330.TW, AAPL, SPY`）。
*   **流程:**
    1.  **資料獲取:** 自動從 Yahoo Finance 抓取指定時間範圍的歷史股價。
    2.  **核心運算:** 計算資產報酬率、相關性以及風險模型。
    3.  **模型優化:** 進行 MVO 分配與 Black-Litterman 調整，提供建議比例。
    4.  **績效回測:** 模擬該配置與基準指數（如 S&P 500）的對比。

### 3. 如何使用

1.  **複製本倉庫:**
    ```bash
    git clone <repository-url>
    cd robo_advisor
    ```
2.  **環境設定:**
    請確保已安裝 Python，並安裝必要的套件：
    ```bash
    pip install yfinance pypfopt pandas numpy matplotlib seaborn scipy
    ```
3.  **執行 Notebook:**
    使用 Jupyter Lab 或 VS Code 開啟各資料夾下的 `.ipynb` 檔案即可進行分析與模擬。

---

### 4. 參考資料 (References)

*   **Portfolio Theory:** Markowitz, H. (1952). *Portfolio Selection*. The Journal of Finance.
*   **Black-Litterman:** Black, F., & Litterman, R. (1992). *Global Portfolio Optimization*. Financial Analysts Journal.
*   **Data Source:** [Yahoo Finance](https://finance.yahoo.com/) (via `yfinance` library).
*   **Optimization Library:** [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt).
