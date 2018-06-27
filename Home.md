
# OpenDataTools
开源的数据提取工具，专注在各类网站上爬取数据，并通过简单易用的API方式使用

![](https://github.com/PKUJohnson/OpenData/blob/master/image/logo.png)

## 数据接口范围

### 基本金融数据

#### 股票数据（stock）

|接口名称|接口|函数|作用|来源|备注|
|------|------|------|------|------|------|
|股票数据|stock|get_quote|获取实时行情|雪球|无|
|股票数据|stock|get_kline|获取实时K线|雪球|只能获取最近两个交易日|
|股票数据|stock|get_daily|获取日线数据|雪球|无|
|股票数据|stock|get_adj_factor|获取复权因子|新浪|无|
|股票数据|stock|get_trade_detail|获取成交明细数据|新浪|无|
|股票数据|stock|get_index_list|获取交易所指数列表|上交所、深交所、中证指数|无|
|股票数据|stock|get_index_component|获取指数成份股|上交所、深交所、中证指数|无|
|股票数据|stock|get_rzrq_info|获得融资融券市场信息|上交所、深交所|无|
|股票数据|stock|get_dividend|获取分红信息|上交所、深交所|无|
|股票数据|stock|get_pledge_info|获取股权质押数据|上交所、深交所|无|
|股票数据|stock|get_report_data|获取财务报表|巨潮资讯网|无|
|股票数据|stock|get_shareholder_structure|获取股本信息|巨潮资讯网|无|
|股票数据|stock|get_realtime_money_flow|获取实时资金流向|东方财富|无|
|股票数据|stock|get_hist_money_flow|获取历史资金流向|东方财富|无|
|股票数据|stock|get_hist_money_flow_market|获取全市场历史资金流向数据|东方财富|无|
|股票数据|stock|get_realtime_money_flow_market|获取全市场实时资金流向数据|东方财富|无|

+ 期货数据（futures）
+ 汇率数据（fx）
+ 基金数据（fund）
+ 港交所陆港通数据（hkex）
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
