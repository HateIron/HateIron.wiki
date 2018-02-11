#<center>python</center>

[TOC]

## 一、python 发邮件

## 二、python jenkins 模块

```
一个人的 blog
	https://www.cnblogs.com/znicy/p/5498609.html
python jenkins 官网：
	https://pypi.pytho.org/pypi/python-jenkins/ 无法打开
```

## 三、python 多进程

## 四、python 日志模块

## 五、python serial 串口 模块

## 六、python re 正则表达式模块

```python
$ python
iPython 2.7.14 (default, Oct 31 2017, 21:12:13)
[GCC 6.4.0] on cygwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import re
>>> line = "there were 27 failures of 100"
>>> print line
there were 27 failures of 100
>>> print re.match(r"there were ([0-9]+) failures of ([0-9]+)", line, re.M|re.I).group(1)
27
>>> print re.match(r"there were ([0-9]+) failures of ([0-9]+)", line, re.M|re.I).group(2)
100
>>> print re.match(r"there were ([0-9]+) failures of ([0-9]+)", line, re.M|re.I).group(0)
there were 27 failures of 100
>>>
```

## 七、python shutil 模块

```
http://www.cnblogs.com/BigFishFly/p/6337058.html
```



