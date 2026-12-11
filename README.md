# Stock-Lab-by-wyw
An app which allows you to learn knowledge about stock, market and conduct simulated investment.
# 股市练习场 · A-Share Practice Lab

[中文](#中文) · [English](#english)

## 中文

股市练习场是一款面向新手的离线 A 股投资模拟器。你从 **10 万元虚拟资金**开始，在一段真实的历史行情中做决定。你可以买股票、定投 ETF，也可以持有现金，看看不同选择如何影响账户。

### 快速开始

1. 下载仓库中的 `股市练习场.html`，用 Edge 或 Chrome 打开。行情和课程都在文件里，打开后可以离线使用。
2. 进入「模拟盘」。第一次练习可以选中「沪深300ETF」，在数量栏填 `100` 份，点击「提交买入委托」。
3. 点击「推进 1 日」，到「近期委托」查看成交价格、数量或未成交原因。
4. 想换个起点，可以点「新建模拟」，设置初始资金、起始日期和练习时长。也可以选「随机盲测」，等本轮结束后再揭晓日期。

### 四个模块

- **学习**：五节入门课，涵盖股票与指数、ETF、委托成交、投资盈亏、回撤和财报预期。通过互动演示和小测验，你可以亲手算一算，为什么亏损 20% 后需要上涨 25% 才能回本。
- **模拟盘**：在个股、宽基 ETF、行业 ETF 和国债 ETF 中选择投资标的。支持市价单、限价单、撤单和 ETF 月度定投。
- **复盘**：把自己的收益曲线与沪深300ETF 放在一起看，检查最大回撤、交易费用和每笔买卖的理由。可以写复盘笔记，也可以导出 CSV 交易流水。
- **风险实验**：查看同一标的在不同历史持有期里有多少次亏损，也可以假设股市下跌一定幅度，看看手里的组合会损失多少钱。

### 盈亏怎样计算？

内置行情覆盖 **2020-01-02 至 2026-12-11**，共 **1,683 个交易日、10 只标的**。收盘后提交的委托会在下一个交易日尝试成交。模拟会考虑滑点、涨跌停、停牌和成交量，因此即使提交了卖单，也可能到期仍未卖出。

账户会计入分红、份额变动、佣金和适用税费。例如，模拟佣金每笔最低 5 元，买入和卖出各成交一笔，光佣金就至少花 10 元。风险实验中的亏损占比来自所选历史样本。完整的数据来源和计算口径可在「行情与规则」中查看。

练习进度保存在当前浏览器。下次用同一浏览器打开同一份文件，即可继续上次的练习。

## English

A-Share Practice Lab is an offline simulator for beginners exploring mainland China’s stock market. You start with **RMB 100,000 in virtual cash** and make decisions one historical trading day at a time. You can pick stocks, invest regularly in ETFs, or hold cash and see how each choice affects your account. The app interface is in Simplified Chinese.

### Quick start

1. Download `股市练习场.html` from this repository and open it in Edge or Chrome. The file includes the market data and lessons, so it works offline.
2. Open **模拟盘** (Trading). For a first practice order, select **沪深300ETF** (CSI 300 ETF), enter `100` units, and click **提交买入委托** (Submit buy order).
3. Click **推进 1 日** (Advance one day). Under **近期委托** (Recent orders), check the execution price and quantity, or see why the order did not fill.
4. Choose **新建模拟** (New simulation) to change your starting capital, start date, or session length. The random blind mode hides the dates until the session ends.

### Modules

- **学习 · Learn** — Five short lessons cover stocks, indices, ETFs, order execution, returns, drawdowns, and earnings expectations. Interactive exercises let you work through questions such as why a 20% loss takes a 25% gain to recover.
- **模拟盘 · Trade** — Choose among individual stocks, broad-market ETFs, sector ETFs, and a government bond ETF. Place market or limit orders, cancel pending orders, or set up monthly ETF purchases.
- **复盘 · Review** — Compare your portfolio with the CSI 300 ETF. Check your largest peak-to-trough decline, see how much you paid in fees, and revisit the reason you recorded for each trade. You can also keep a journal and export your transaction history as a CSV file.
- **风险实验 · Risk Lab** — Explore how often a holding period ended in a loss across the historical sample. You can also apply a hypothetical market decline to your current holdings and see the estimated loss in yuan.

### How returns are calculated

The bundled dataset covers **10 securities and 1,683 trading days**, from **January 2, 2020 to December 11, 2026**. Orders placed after the close are eligible to execute on the next trading day. The simulator accounts for estimated slippage, daily price limits, trading suspensions, and available volume. A sell order can expire before you manage to exit a position.

Your account reflects dividends, changes in share count, commissions, and applicable taxes and fees. For example, the minimum simulated commission is RMB 5 per filled order, so one purchase followed by one sale costs at least RMB 10 in commissions alone. Loss frequencies in the Risk Lab describe the selected historical sample. Open **行情与规则** (Market data and rules) for sources and calculation details.

Progress is saved in your browser. Reopen the same file in the same browser to continue your session.
