# A股五只股票与沪深300数据分析（2016–2019）
此次数据分析主要针对5只股票和沪深300指数进行20160101-20191231区间的研究，
对股票进行对数累计收益率、价格均线、
回撤、波动率、相关性，并探究BOLL曲线

## 主要发现

- 东方明珠波动率不高，却四年持续阴跌，说明波动率只衡量幅度、不衡量方向
- 长江电力和招商银行波动小、回撤浅，表现出防御性；华友钴业受钴价周期影响，波动和回撤都最大
- 五只股票之间没有负相关，长江电力与其他股票相关性最低
- 数据起点落在 2016 年熔断期间，起点选择会明显影响收益率和回撤的结果

## 局限性

样本只有五只股票、停牌期用插值填补、只分析历史数据、没有回测。

## 文件说明和运行方法

数据分析位于'Stock analysis.ipynb'，运行需要的库有numpy、pandas、matplotlib、seaborn和akshare

## English summary
This data analysis focuses on five stocks from different industries and the CSI 300 index.
The data covers the period from January 2016 to December 2019. The main method is to combine data
processing with charts to analyze the data. I used log return, MA, drawdown, volatility, correlation
and BOLL. I reached some conclusions: Volatility helps describe the risk of price movements, but it
does not show their direction, and the choice of start date can influence the log return. But my sample
is small, so there may not be enough evidence to support these conclusions.
