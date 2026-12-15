<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ridge-dark.png">
  <img src="assets/ridge.png" width="100%" alt="M1r4th0R · Machine learning and AI apps">
</picture>

[中文](README.md) · **English** · [Email me](mailto:m4rh0zen@foxmail.com)

I'm **M1r4th0R**. I work on machine learning and AI applications. At BOE's B8 plant, I worked on defect detection and yield analysis. I use Python and PyTorch for experiments and JavaScript to build tools for everyday problems.

## Tools I've built

**[EV Range](https://github.com/Leruo212/ev-range-agent) · How much energy does a climb take?**

The drive from Yubei in Chongqing to Fairy Mountain is almost 200 km, but most of the climb is in the last 30 km. I plotted the route’s elevation profile and used it to estimate how much extra energy an EV would use uphill (**10.6 kWh**) and recover downhill (**1.4 kWh**).

[Try a route](https://leruo212.github.io/ev-range-agent/) · [See the elevation profile](https://github.com/Leruo212/ev-range-agent/blob/main/docs/screenshot-elevation.png)

**[Excel Merge Audit](https://github.com/Leruo212/excel-merge-audit) · Where did 13 rows go?**

I merged ten spreadsheets with 125 sample order lines. Only 112 counted toward the totals. The report shows why the other 13 were set aside (3 duplicates and 10 flagged for review) and lists the original file, sheet and row number for every entry.

[View the report](https://github.com/Leruo212/excel-merge-audit/blob/main/assets/report-desktop.png) · [Download the sample workbook](https://github.com/Leruo212/excel-merge-audit/raw/main/demo/output/summary.xlsx)

**[ScreenShare](https://github.com/Leruo212/screenshare-p2p) · Share a screen by link**

When a friend asks how to do something on their computer, I can send a room link and walk them through it in the browser. WebRTC tries a direct connection first, then a relay.

[Open ScreenShare](https://leruo212.github.io/screenshare-p2p/screenshare.html)

## Experiment notes

**[DNA sequence classification](https://github.com/Leruo212/dna-ssl-project)** · Accuracy hovered around 25% on a four-class task, but logistic regression on the same features reached 43.89%. That led me back to how I was training the classifier. After the changes, one run on simulated sequences reached **68.25%** validation accuracy.

**[Predicting Chinese A-share price moves](https://github.com/Leruo212/stock-quant-agent)** · The model got the direction right **49.74%** of the time out of sample. So did predicting “up” every day. I kept that result alongside the backtests to see how much of the return came from simply holding stocks. [View the backtests](https://leruo212.github.io/stock-quant-agent/)

Two smaller projects: a [Chinese kinship calculator](https://github.com/Leruo212/chinese-relative-title-calculator) and a [work journal chat prototype](https://github.com/Leruo212/boe-growth-agent).
