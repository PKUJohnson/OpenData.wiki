欢迎使用开源数据工具OpenDataTools.

当前支持的API：

1. 空气质量指数AQI数据

```python
from opendatatools import aqi

# 获取某日全国各大城市的AQI数据
aqi.get_daily_aqi('2018-01-01')

# 获取单个城市的AQI历史数据
aqi.get_daily_aqi_onecity('北京市')

#获取单个城市某日的AQI小时数据
aqi_hour = aqi.get_hour_aqi_onecity('北京市', '2018-05-26')
aqi_hour.set_index('time', inplace=True)
print(aqi_hour)

#获取实时AQI小时数据
aqi_hour = aqi.get_hour_aqi()
print(aqi_hour)
```

2. 数字货币数据接口

```python
from opendatatools import coin

# 获取数字货币的信息
# 从这里可以获取到数字货币的symbol，比如比特币BTC，以太币ETH
data, msg = coin.get_coin_list()

# 获取数字货币行情快照
# 参数：目标币，支付币
snap, df, msg = coin.get_coin_snapshot('BTC', 'USD')

# 获取数字货币的实时行情
# 参数：目标币，支付币，交易所（支付币可以是多个，结果返回多个）
data, msg = coin.get_coin_price('BTC', 'USD,EUR', 'Bitfinex')

# 获取分钟线，小时线，日线
# 参数：目标币，支付币，交易所
df, msg = coin.get_his_min('BTC', 'USD', 'Bitfinex')
df, msg = coin.get_his_hour('BTC', 'USD', 'Bitfinex')
df, msg = coin.get_his_day('BTC', 'USD', 'Bitfinex')
```

3. 沪港通每日北向的持股情况
```python
from opendatatools import hkex

# 获取陆港通 北向 持股 情况
# 参数：市场SH/SZ，日期YYYY-MM-DD
df = hkex.get_lgt_share(market = 'SH', date = '2018-05-28')
```

4. A股交易所数据
from opendatatools import stock

```python
# 获取指数列表，market=SH/SZ/CSI
index_list = stock.get_index_list('CSI')
print(index_list)

# 获取指数成份股数据
stock_list = stock.get_index_component('000050.SH')
print(stock_list)

# 获取指数成份股数据
stock_list = stock.get_index_component('399300.SZ')
print(stock_list)

# 获取指数成份股数据
stock_list = stock.get_index_component('000300.CSI')
print(stock_list)

# 获取融资融券市场信息
df_total, df_detail = stock.get_rzrq_info(market = 'SZ', date = '20180529')
print(df_total)
print(df_detail)
```

5. 人民币汇率数据

```python
from opendatatools import fx

# 人民币汇率中间价历史数据
df,msg = fx.get_hist_cny_cpr()
print(df)

# shibor历史数据
df, msg = fx.get_his_shibor()
print(df)

# shibor实时数据
df = fx.get_realtime_shibor()
print(df)

# 人民币汇率最新数据
df = fx.get_cny_spot_price()
print(df)
```

6. 期货交易排名数据

```python
from opendatatools import futures

# 支持国内四大期货交易所的交易排名数据
markets = ['SHF', 'CZC', 'DCE', 'CFE']
for market in markets:
    df, msg = futures.get_trade_rank(market, date='2018-05-30')
    print(df)

```

7. 宏观经济指标数据

```python
from opendatatools import economy

df, msg = economy.get_gdp_y()
df, msg = economy.get_gdp()
df, msg = economy.get_cpi()
df, msg = economy.get_ppi()
df, msg = economy.get_pmi()

有一大拨统计指标，还可以获取省级别的数据
```

8. 获取链家网站上的二手房销售信息

```python
from opendatatools import realestate

df = realestate.get_rsf_list_lianjia('北京市', max_page_no = 10)
print(df)
df = realestate.get_esf_list_by_distinct_lianjia('北京市', '海淀', max_page_no = 3)
```

