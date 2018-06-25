OpenDataTools通过movie接口，支持对电影院线票房数据的获取，要求版本0.4.4以上。

## 导入movie接口
```python
from opendatatools import movie
```

## 详细接口

1. 获取票房排名
```python
df, msg = movie.get_boxoffice_rank()
df[['MovieName', 'ReleaseTime', 'Area', 'AudienceCount', 'Genre_Main', 'BoxOffice']].head(20)
```
![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/movie.get_boxoffice_rank.png)

2. 获取实时票房
```python
df, msg = movie.get_realtime_boxoffice()
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/movie.get_realtime_boxoffice.png)

3. 获取最近7日的票房
```python
# 参数5表示5天前的票房
df, msg = movie.get_recent_boxoffice(5)
df[['MovieName', 'BoxOffice', 'IRank', 'MovieName', 'SumBoxOffice']]
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/movie.get_recent_boxoffice.png)

4. 获取月度票房
```python
df, msg = movie.get_monthly_boxoffice('2018-06-01')
df[['Irank', 'MovieName', 'boxoffice', 'releaseTime']]
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/movie.get_monthly_boxoffice.png)

5. 获取年度票房数据
```python
df, msg = movie.get_yearly_boxoffice(2013)
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/movie.get_yearly_boxoffice.png)
