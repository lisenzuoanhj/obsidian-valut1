Comma-Separated Values，逗号分隔值，是一种简单的、通用的文本文件格式，用于存储表格数据，可以直接用excel打开。
#### 读写
1.
```python
with open("resources/01.csv","w",encoding="utf-8") as c:
	c.write("姓名,年龄,性别,爱好\n")  
	c.write("王林,29,男,'python'\n")  
	c.write("红蝶,18,女,java\n") 
```

2.
```python
import csv

with open("resources/01.csv","w",encoding="utf-8",newline="") as c:
	writer = csv.Dictwriter(c,fieldnames=["姓名,年龄,性别,爱好"])  
	writer.weiteheader()
	writer.writerow({"姓名":"王林","年龄":29,"性别":"男","爱好":"python"})  
	write.writerow({"姓名":"红蝶","年龄":18,"性别":"女","爱好":"java"}) 
```