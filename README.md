# Internet Traffic Analysis

Coursework from an Internet traffic measurement and analysis course (2023–2024). Each lab folder holds the Jupyter notebooks for its tasks and a report (PDF/DOCX). Most labs also include a `scripts.zip`, which is a bundled copy of that lab's notebooks.

The work covers passive and active network measurement, flow analysis, statistical modelling of traffic, sampling, and machine-learning-based traffic classification.

## Contents

| Lab | Topic | Notebooks |
|-----|-------|-----------|
| [Lab 4](lab%204/) | **Passive vs. active measurement.** Parsed flow records (Tstat/`.t2`) and iperf3 JSON results to compare passive and active throughput. Computed RTT and packet loss from ICMP captures and ping logs for several research servers. | `task2_1`, `task2_2` |
| [Lab 5](lab%205/) | **Exploratory traffic analysis.** Flow byte-size distributions (mode, median, mean, linear and log-scale plots), link-load time series with lag and autocorrelation plots, pair plots of byte counts, and DNS query-time trends. | `task2`–`task5` |
| [Lab 6](lab%206/) | **Distribution fitting and multivariate visualisation.** Fitted theoretical distributions to empirical data with `distfit` (best fit chosen by RSS, e.g. Pareto) and drew parallel-coordinate plots of sampled flow data. | `task2`, `task3` |
| [Lab 7](lab%207/) | **Sampling.** Compared population and sample statistics, sampling error, histograms and QQ-plots, and running means of packets/bytes per flow. Stratified random sampling and preprocessing (encoding, scaling) for ML. | `task1`–`task3` |
| [Lab 8](lab%208/) | **ML for traffic data.** Traffic classification with SVM, Naive Bayes, KNN and Decision Tree models; k-fold cross-validation; evaluation with confusion matrix, precision, recall and F1; feature selection (`SelectKBest`); making a time series stationary by differencing; turning a time series into a supervised-learning problem. | `task1`–`task5` |
| [Lab 9](lab%209/) | **Traffic capture analysis.** Flow statistics, bitrate over time, top protocols and host pairs, endpoint countries, and top TCP/UDP ports. Screenshots show the capture setup (packet trace, crontab, config profile). | `task 2`, `task 3.2`, `task 3.5` |

## Tech stack

- Python 3, Jupyter Notebook
- pandas, NumPy, matplotlib, seaborn, plotly
- statsmodels, distfit
- scikit-learn

## Running the notebooks

```bash
pip install jupyter pandas numpy matplotlib seaborn plotly statsmodels distfit scikit-learn tabulate graphviz
jupyter notebook
```

> **Note:** The raw measurement datasets (e.g. `flowdata.txt`, `linkload-*.txt`, `bytes.csv`, `.t2` flow files, iperf JSON logs) are not in this repository. Some notebooks also read from absolute paths on the original university machine. To re-run them, put the data next to each notebook and change the file paths. Each notebook keeps its saved outputs, so you can read the results without re-running anything.
