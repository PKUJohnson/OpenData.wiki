
# OpenDataTools
开源的数据提取工具，专注在各类网站上爬取数据，并通过简单易用的API方式使用

![](https://github.com/PKUJohnson/OpenData/blob/master/image/logo.png)

## 数据接口范围

### 基本金融数据

### 股票数据（stock）

|函数|作用|来源|备注|
|------|------|------|------|
|get_quote|获取实时行情|雪球|无|
|get_kline|获取实时K线|雪球|只能获取最近两个交易日|
|get_daily|获取日线数据|雪球|无|
|get_adj_factor|获取复权因子|新浪|无|
|get_trade_detail|获取成交明细数据|新浪|无|
|get_index_list|获取交易所指数列表|上交所、深交所、中证指数|无|
|get_index_component|获取指数成份股|上交所、深交所、中证指数|无|
|get_rzrq_info|获得融资融券市场信息|上交所、深交所|无|
|get_dividend|获取分红信息|上交所、深交所|无|
|get_pledge_info|获取股权质押数据|上交所、深交所|无|
|get_report_data|获取财务报表|巨潮资讯网|无|
|get_shareholder_structure|获取股本信息|巨潮资讯网|无|
|get_realtime_money_flow|获取实时资金流向|东方财富|无|
|get_hist_money_flow|获取历史资金流向|东方财富|无|
|get_hist_money_flow_market|获取全市场历史资金流向数据|东方财富|无|
|get_realtime_money_flow_market|获取全市场实时资金流向数据|东方财富|无|

### 期货数据（futures）

|函数|作用|来源|备注|
|------|------|------|------|
|get_trade_rank|四大期货交易所的交易排名数据|中金所、上期所、大商所、郑商所|无|

### 汇率数据（fx）

|函数|作用|来源|备注|
|------|------|------|------|
|get_hist_cny_cpr|人民币汇率中间价历史数据|外汇交易中心|无|
|get_his_shibor|shibor历史数据|外汇交易中心|无|
|get_realtime_shibor|shibor实时数据|外汇交易中心|无|
|get_cny_spot_price|人民币汇率最新数据|外汇交易中心|无|

### 基金数据（fund）

|函数|作用|来源|备注|
|------|------|------|------|
|get_fund_company|获取基金公司列表|东方财富|无|
|get_fundlist_by_company|根据基金公司获取基金列表|东方财富|无|
|get_fund_type|获取基金类型列表|东方财富|无|
|get_fundlist_by_type|根据类型获取基金信息|东方财富|无|
|get_fund_nav|根据基金代码获取基金历史净值|东方财富|无|
|get_fund_list|获取全部的基金列表|东方财富|无|

+ 沪深港通数据（hsgt）
+ 宏观经济数据（economy）
+ 美股数据

### 另类数据
+ 空气质量数据（aqi）
+ 数字货币数据（coin）
+ 院线票房数据（movie）
+ 链家网二手房数据（realestate）
+ 黑色商品现货数据（spot）
+ 世界杯数据（worldcup）

***请从右侧菜单选择您感兴趣的内容***
