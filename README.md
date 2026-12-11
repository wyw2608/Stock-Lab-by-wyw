# Stock-Lab-by-wyw
An app which allows you to learn knowledge about stock, market and conduct simulated investment.
# 股市练习场 · Stock Market Practice Lab

[中文](#中文) · [English](#english)

## 中文

股市练习场是一款面向新手的离线历史投资模拟器。页面顶部可切换 **A 股、美股和港股**。每个市场默认有 10 万本币虚拟资金，分别以人民币、美元和港元记账。现金、持仓和复盘按市场独立保存。你可以买股票、定投 ETF，也可以持有现金，看看不同选择如何影响账户。

### 快速开始

1. 下载仓库中的 `股市练习场.html`，用 Edge 或 Chrome 打开。行情和课程都在文件里，打开后可以离线使用。
2. 进入「模拟盘」，在顶部选择市场。以 A 股为例，第一次练习可以选中「沪深300ETF」，在数量栏填 `100` 份，点击「提交买入委托」。
3. 点击「推进 1 日」，到「近期委托」查看成交价格、数量或未成交原因。
4. 想换个起点，可以点「新建模拟」，设置初始资金、起始日期和练习时长。也可以选「随机盲测」，等本轮结束后再揭晓日期。

### 四个模块

- **学习**：五节入门课，涵盖股票与指数、ETF、委托成交、投资盈亏、回撤和财报预期。通过互动演示和小测验，你可以亲手算一算，为什么亏损 20% 后需要上涨 25% 才能回本。
- **模拟盘**：在个股、宽基 ETF、行业 ETF 和国债 ETF 中选择投资标的。支持市价单、限价单、撤单和 ETF 月度定投。
- **复盘**：把自己的收益曲线与当前市场的基准 ETF 放在一起看（沪深300ETF、QQQ 或盈富基金），检查最大回撤、交易费用和每笔买卖的理由。可以写复盘笔记，也可以导出 CSV 交易流水。
- **风险实验**：查看同一标的在不同历史持有期里有多少次亏损，也可以假设股市下跌一定幅度，看看手里的组合会损失多少钱。

### 盈亏怎样计算？

| 市场 | 历史区间 | 当地交易日 | 标的 |
| --- | --- | ---: | --- |
| A 股 · CNY | 2020-01-02 至 2026-12-11 | 1,683 | 10 只股票与 ETF |
| 美股 · USD | 2020-01-02 至 2026-12-10 | 1,745 | QQQ、IEF、苹果、微软、英伟达、特斯拉 |
| 港股 · HKD | 2020-01-02 至 2026-12-10 | 1,709 | 盈富基金、腾讯控股、香港交易所、友邦保险、中电控股 |

收盘后下单，在该市场的下一个交易日尝试成交。美股从 1 股或 1 份起，港股按标的每手数量和当时的报价单位下单。美股和港股使用已交收现金，卖出款按历史交收周期释放。滑点、成交量与相应市场的规则会影响实际成交。

美股日收盘价与 Nasdaq、港股与新浪财经逐日交叉核对。少数日期的来源报价略有差异，软件统一采用腾讯不复权日线计算成交和估值。美股拆股调整份额，境外现金分红按税前记录。腾讯两次实物分派按除权参考价值折成港元，在实际派股日入账。[Nasdaq 历史行情](https://www.nasdaq.com/market-activity/stocks/aapl/historical) · [新浪港股行情](https://stock.finance.sina.com.cn/hkstock/quotes/00700.html) · [港交所分派口径](https://www.hkex.com.hk/-/media/HKEX-Market/Services/Circulars-and-Notices/Participant-and-Members-Circulars/SEHK/2023/PMI2023002_e.pdf)

账户会计入分红、份额变动、佣金和适用税费。例如，A 股模拟佣金每笔最低 5 元，买入和卖出各成交一笔，光佣金就至少花 10 元。风险实验中的亏损占比来自所选历史样本。完整的数据来源和计算口径可在「行情与规则」中查看。

练习进度保存在当前浏览器。下次用同一浏览器打开同一份文件，即可继续上次的练习。

## English

Stock Market Practice Lab is an offline simulator for beginners exploring **mainland China, US and Hong Kong markets**. Switch markets at the top of the page. Each account starts with 100,000 in its own currency (CNY, USD or HKD) and keeps its own cash, positions and trading history. You can pick stocks, invest regularly in ETFs, or hold cash and see how each choice affects your account. The app interface is in Simplified Chinese.

### Quick start

1. Download `股市练习场.html` from this repository and open it in Edge or Chrome. The file includes the market data and lessons, so it works offline.
2. Open **模拟盘** (Trading) and select a market. For a first A-share practice order, select **沪深300ETF** (CSI 300 ETF), enter `100` units, and click **提交买入委托** (Submit buy order).
3. Click **推进 1 日** (Advance one day). Under **近期委托** (Recent orders), check the execution price and quantity, or see why the order did not fill.
4. Choose **新建模拟** (New simulation) to change your starting capital, start date, or session length. The random blind mode hides the dates until the session ends.

### Modules

- **学习 · Learn** — Five short lessons cover stocks, indices, ETFs, order execution, returns, drawdowns, and earnings expectations. Interactive exercises let you work through questions such as why a 20% loss takes a 25% gain to recover.
- **模拟盘 · Trade** — Choose among individual stocks, broad-market ETFs, sector ETFs, and a government bond ETF. Place market or limit orders, cancel pending orders, or set up monthly ETF purchases.
- **复盘 · Review** — Compare your portfolio with the local benchmark ETF (CSI 300 ETF, QQQ or the Tracker Fund of Hong Kong). Check your largest peak-to-trough decline, see how much you paid in fees, and revisit the reason you recorded for each trade. You can also keep a journal and export your transaction history as a CSV file.
- **风险实验 · Risk Lab** — Explore how often a holding period ended in a loss across the historical sample. You can also apply a hypothetical market decline to your current holdings and see the estimated loss in the selected account’s currency.

### How returns are calculated

| Market | Historical period | Local trading days | Securities |
| --- | --- | ---: | --- |
| Mainland China · CNY | 2020-01-02 to 2026-12-11 | 1,683 | 10 stocks and ETFs |
| United States · USD | 2020-01-02 to 2026-12-10 | 1,745 | QQQ, IEF, Apple, Microsoft, NVIDIA and Tesla |
| Hong Kong · HKD | 2020-01-02 to 2026-12-10 | 1,709 | Tracker Fund, Tencent, HKEX, AIA and CLP |

Orders are eligible to execute on the next local trading day. US orders use whole shares. Hong Kong orders use each instrument’s board lot and the tick schedule in effect on that date. Sale proceeds in the US and Hong Kong accounts become available after settlement. Orders can fill in part or expire.

US daily closing prices were cross-checked against Nasdaq, and Hong Kong closes against Sina Finance. The simulator uses Tencent’s unadjusted daily bars consistently where vendors differ slightly. US stock splits adjust the number of shares held. US and Hong Kong dividends are shown before investor-specific taxes. For Tencent’s two distributions in kind, the app credits cash equivalents based on the ex-date reference adjustment on the actual share dispatch dates.

Your account reflects dividends, changes in share count, commissions, and applicable taxes and fees. For example, the minimum simulated commission on A-shares is RMB 5 per filled order, so one purchase followed by one sale costs at least RMB 10 in commissions alone. Loss frequencies in the Risk Lab describe the selected historical sample. Open **行情与规则** (Market data and rules) for sources and calculation details.

Progress is saved in your browser. Reopen the same file in the same browser to continue your session.
