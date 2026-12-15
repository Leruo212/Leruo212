<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ridge-dark.png">
  <img src="assets/ridge.png" width="100%" alt="M1r4th0R · 机器学习与 AI 应用">
</picture>

**中文** · [English](README.en.md) · [联系我](mailto:m4rh0zen@foxmail.com)

我是 **M1r4th0R**，做机器学习和 AI 应用，曾在京东方 B8 参与缺陷检测和良率分析。平时用 Python 和 PyTorch 做实验，也用 JavaScript 写些自己用得上的工具。

## 我做的工具

**[EV Range](https://github.com/Leruo212/ev-range-agent) · 上山要多用几度电？**

从重庆渝北开电车去仙女山，全程近 200 公里，大部分爬升都在最后 30 公里。我把沿途海拔画成曲线，用它估算出这趟路爬坡要多用 **10.6 度电**，下坡能回收 **1.4 度**。

[换条路线试试](https://leruo212.github.io/ev-range-agent/) · [看海拔曲线](https://github.com/Leruo212/ev-range-agent/blob/main/docs/screenshot-elevation.png)

**[Excel Merge Audit](https://github.com/Leruo212/excel-merge-audit) · 合表后少了 13 行？**

十份模拟订单表共 125 行，合并后只有 112 行计入汇总。剩下的 13 行里，3 行重复，10 行待复核。点开核对报告，能查到每一行的来源文件、工作表和行号。

[看核对报告](https://github.com/Leruo212/excel-merge-audit/blob/main/assets/report-desktop.png) · [下载示例工作簿](https://github.com/Leruo212/excel-merge-audit/raw/main/demo/output/summary.xlsx)

**[ScreenShare](https://github.com/Leruo212/screenshare-p2p) · 用链接共享屏幕**

朋友问我某一步怎么操作，我发个房间链接就能在浏览器里演示。两端通过 WebRTC 优先直连，连不上时尝试中继。

[打开共享工具](https://leruo212.github.io/screenshare-p2p/screenshare.html)

## 实验笔记

**[DNA 序列分类](https://github.com/Leruo212/dna-ssl-project)** · 四分类准确率一直在 25% 附近徘徊。用同一批特征跑逻辑回归却能达到 43.89%，于是我回头检查分类头的训练过程。调整后，模型在模拟序列上的单次验证准确率为 **68.25%**。

**[A 股涨跌预测](https://github.com/Leruo212/stock-quant-agent)** · 模型在样本外猜对了 **49.74%**，和每天都猜涨一样。我把这个结果和策略回测放在一起，看看光是持有股票能解释多少收益。[查看回测](https://leruo212.github.io/stock-quant-agent/)

还有两个小项目：[中文亲戚称呼计算器](https://github.com/Leruo212/chinese-relative-title-calculator) 和 [工作记录对话原型](https://github.com/Leruo212/boe-growth-agent)。
