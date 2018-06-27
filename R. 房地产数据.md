OpenDataTools通过realestate接口，支持对链家网二手房数据的获取，要求版本0.3.5以上。

数据来源：链家网，北京和上海站

## 导入realestate接口
```python
from opendatatools import realestate
```

## 基本数据规范

1. 获取城市列表
```python
city_list = realestate.get_city_list()
print(city_list)
```

dict_keys(['北京市', '上海市'])

2. 获取区域列表
```python
district_list = realestate.get_district_list()
print(district_list)
```

dict_keys(['东城', '西城', '朝阳', '海淀', '丰台', '石景山', '通州', '昌平', '大兴', '亦庄', '顺义', '房山', '门头沟', '平谷', '怀柔', '密云', '延庆', '浦东', '闵行', '宝山', '徐汇', '普陀', '杨浦', '长宁', '松江', '嘉定', '黄浦', '静安', '闸北', '虹口', '青浦', '奉贤', '金山', '崇明'])

## 详细接口

1. 获取二手房信息
```python
df = realestate.get_esf_list_lianjia('北京市', max_page_no = 100)
df.head(10)
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/realestate.get_esf_list_lianjia.png)

2. 获取某个区域的二手房信息
```python
df = realestate.get_esf_list_by_distinct_lianjia('北京市', '海淀', max_page_no = 3)
df.head(10)
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/realestate.get_esf_list_by_distinct_lianjia.png)

3. 例子看看浦东最贵的房子在哪里
```python
df = realestate.get_esf_list_by_distinct_lianjia('上海市', '浦东', max_page_no = 100)
df['unit_price'] = df['unit_price'].apply(lambda x : float(x.replace('单价', '').replace('元/平米', '')))
df.sort_values('unit_price', ascending=False, inplace=True)
df = df[df['unit_price'] >= 100000]
df.head(10)
```

![](https://raw.githubusercontent.com/wiki/PKUJohnson/OpenData/images/realestate.example1.png)

