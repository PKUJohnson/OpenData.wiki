
# OpenDataTools
开源的数据提取工具，专注在各类网站上爬取数据，并通过简单易用的API方式使用

![](https://github.com/PKUJohnson/OpenData/blob/master/image/logo.png)

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/opendatatools.png)

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/alternative.png)


## 基本金融数据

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
|get_quote|获取实时行情|新浪财经|因交易所要求，不支持股指期货和国债期货|
|get_kline|获取K线数据|新浪财经|支持日线和分钟线|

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

### 沪深港通数据（hsgt）

|函数|作用|来源|备注|
|------|------|------|------|
|get_lgt_share|获取陆港通 北向 持股 情况|港交所|无|
|get_realtime_moneyflow|沪港通实时资金流向|东方财富|无|
|get_hist_moneyflow|沪港通历史资金流向|东方财富|无|
|get_his_tradestat|沪港通历史交易和资金统计|东方财富|无|
|get_ah_compare|实时A/H 比价|东方财富|无|

### 宏观经济数据（economy）

|函数|作用|来源|备注|
|------|------|------|------|
|get_gdp_y|年度GDP数据|国家统计局|无|
|get_population_size_y|年度人口数据|国家统计局|无|
|get_population_structure_y|年度人口结构数据|国家统计局|无|
|get_gdp|季度GDP数据|国家统计局|无|
|get_gdp_q2q|季度GDP环比|国家统计局|无|
|get_region_gdp|地区GDP数据|国家统计局|无|
|get_cpi|CPI月度数据（同比）|国家统计局|无|
|get_ppi|月度PPI数据（同比）|国家统计局|无|
|get_manufacturing_pmi|月度PMI数据（制造业）|国家统计局|无|
|get_non_manufacturing_pmi|月度PMI数据（非制造业）|国家统计局|无|
|get_pmi|月度PMI数据（综合PMI）|国家统计局|无|
|get_import_export|月度进出口数据|国家统计局|无|
|get_fdi|月度FDI数据|国家统计局|无|
|get_fiscal_revenue|月度财政收入|国家统计局|无|
|get_fiscal_expend|月度财政支出|国家统计局|无|
|get_M0_M1_M2|货币发行量|国家统计局|无|
|get_fixed_asset_investment|固定资产投资数据|国家统计局|无|
|get_realestate_investment|房地产开发投资|国家统计局|无|
|get_retail_sales|社会零售总额|国家统计局|无|
|get_house_price_index|70个大中城市房价指数|国家统计局|无|

### 美股数据

|函数|作用|来源|备注|
|------|------|------|------|
|get_symbols|获取标的列表|NASDAQ|无|
|get_daily|获取历史日线数据|yahoo finance|无|
|get_dividend|获取分红信息|yahoo finance|无|
|get_split|获取拆股信息|yahoo finance|无|

### 私募基金数据

|函数|作用|来源|备注|
|------|------|------|------|
|login|登录|私募排排网|需要在私募排排网注册|
|load_data|加载数据|私募排排网|需要先调用login|
|get_fund_list|获取基金信息列表|私募排排网|需要先调用login|
|get_fund_nav|获取基金净值|私募排排网|需要先调用login|

### 选股宝主题数据（wscn）


## 另类数据

### 空气质量数据（aqi）

|函数|作用|来源|备注|
|------|------|------|------|
|get_daily_aqi|获取某日全国各大城市的AQI数据|环保部|无|
|get_daily_aqi_onecity|获取单个城市的AQI历史数据|环保部|无|
|get_hour_aqi_onecity|获取单个城市某日的AQI小时数据|环保部|无|
|get_hour_aqi|获取实时AQI小时数据|环保部|无|

### 数字货币数据（coin）

|函数|作用|来源|备注|
|------|------|------|------|
|get_coin_list|获取数字货币的信息|cryptocompare|无|
|get_coin_price|获取数字货币的实时行情|cryptocompare|无|
|get_his_min|获取分钟线|cryptocompare|无|
|get_his_hour|获取小时线|cryptocompare|无|
|get_his_day|获取日线|cryptocompare|无|

### 高考录取分数数据（gaokao）

|函数|作用|来源|备注|
|------|------|------|------|
|get_school_list|模糊查询学校列表|quantOS|无|
|get_school_baseinfo|获取学校基本信息|quantOS|无|
|get_school_major|获取学校专业信息|quantOS|无|
|get_school_score|获取学校录取分数信息|quantOS|无|
|get_batch_score|获取各省录取分数信息|quantOS|无|

### 院线票房数据（movie）

|函数|作用|来源|备注|
|------|------|------|------|
|get_boxoffice_rank|获取票房排名|www.cbooo.cn|无|
|get_realtime_boxoffice|获取实时票房|www.cbooo.cn|无|
|get_recent_boxoffice|获取最近7日的票房|www.cbooo.cn|无|
|get_monthly_boxoffice|获取月度票房|www.cbooo.cn|无|
|get_yearly_boxoffice|获取年度票房数据|www.cbooo.cn|无|

### 二手房数据（realestate）

|函数|作用|来源|备注|
|------|------|------|------|
|get_real_house_price|获取城市最新房价信息|安居客|无|
|get_esf_list_lianjia|获取二手房价格数据（按城市）|链家网|无|
|get_esf_list_by_distinct_lianjia|获取二手房价格数据（按区域）|链家网|无|

### 黑色商品现货数据（spot）

|函数|作用|来源|备注|
|------|------|------|------|
|get_commodity_spot_indicator|获取现货指标|96369.net|无|
|get_commodity_spot_indicator_data|获取现货数据|96369.net|无|

### 世界杯数据（worldcup）

***请从右侧菜单选择您感兴趣的内容***
