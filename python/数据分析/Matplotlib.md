 Matplotlib是一个功能强大的数据可视化开源Python库，是Python中使用最多的图形绘图库，可以创建静态、动态、交互式的图表。

```python
import matplotlib.pyplot as plt

x=[1,2,3,4,5,6,7,8,9,10]
y=[3,6,8,4,5,8,2,9,1,5]

# 折线图
plt.plot(x,y)
plt.show() # 显示图表
```
![[Pasted image 20261122153754.png|352]]

> [!NOTE] 注意
> 折线图，x轴和y轴中的数据数量要一致。

包含的术语：
- 画布（Figure） 如果没有画布，运行时会自动创建一个画布。
- 标题（Title）
- X轴（Xaxis）
- Y轴（Yaxis）
- X轴标签（Xlabel）
- Y轴标签（Ylabel）
- X轴刻度（Xtick）
- X轴刻度标签（Xtick_label）
- Y轴刻度（Ytick）
- Y轴刻度标签（Ytick_label）
- 网格线（Grid）
- 图例（Legend）

```python
import matplotlib.pyplot as plt  
import random  
  
# 展示中文 黑体  
plt.rcParams['font.sans-serif']=['SimHei']  
  
x=[i for i in range(1,25)]  
y_gz=[random.randint(5,25) for i in x]  
y_sy=[random.randint(15,30) for i in x]  
# 设置画布  
plt.figure(figsize=(8,5)) # 设置画布大小，宽，高  
plt.plot(x,y_gz,label='广州',)  
plt.plot(x,y_sy,label='三亚')  
  
  
# 设置折线图的详细信息  
plt.title('气温变化折线图',fontsize=15)  
  
plt.xlabel('日期',fontsize=12) # 设置x轴标签  
plt.ylabel('气温',fontsize=12) # 设置y轴标签  
plt.xticks(x) # 设置x轴刻度标签  
plt.yticks(range(0,30)) # 设置y轴刻度标签  
plt.grid(linestyle='-.',alpha=0.3) # 显示网格线  
plt.legend()  
  
plt.show()
```
![[Pasted image 20261122161429.png|422]]

## 创建子图
为了能同时展示多个图表，便于图表之间数据的直观对比和分析，更高效、更专业地组织和呈现复杂的可视化信息，通常会在一个画布上创建多个子图。
`figure,axex = plt.subplots(nrows=1,ncols=2,figsize=(20,6),dpi=100)`
`nrows`为行数，`ncols`为列数，`figsize`是宽度和高度，`dpi`是每英寸展示的像素点个数。


| 图   | 绘制方法   | 适用范围   |
| --- | ------ | ------ |
| 折线图 | plot() | 展示趋势变化 |
| 柱状图 | bar()  | 展示数量对比 |
| 饼状图 | pie()  | 展示比例构成 |

