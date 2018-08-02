OpenDataTools通过sns接口，支持社交网络数据的获取，要求版本0.5.8以上。

数据来源：微博指数

## 导入sns模块

```python
from opendatatools import sns
```

## 详细接口

1. 获取微博指数

```python
# 可以是 1hour, 1day, 1month, 3month
df, msg = sns.get_weibo_index('贸易战', '1month')   
df
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/sns.get_weibo_index.png)

2. 样例：画某个热词的趋势图

```python
from pylab import mpl
mpl.rcParams['font.sans-serif'] = ['FangSong'] # 指定默认字体
mpl.rcParams['axes.unicode_minus'] = False # 解决保存图像是负号'-'显示为方块的问题

import matplotlib.pyplot as plt
import datetime
def plot_trend(keywords):
    
    plt.figure(figsize=(14, 8))

    for keyword in keywords:
        df, msg = sns.get_weibo_index(keyword, '3month')    

        time   = [datetime.datetime.strptime(x, "%Y%m%d") for x in df.index]
        values = [float(x) for x in df[df.columns[0]]] 
        plt.plot(time, values, label=keyword)
    
    plt.xlabel("日期")
    plt.ylabel("热度")
    plt.title('微博指数')
    plt.legend()
    plt.show()

plot_trend(['世界杯'])
	
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/sns.example.plot_trend.png)

