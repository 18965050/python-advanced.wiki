## Iteration
python中有很多集合, 字符串, 文件内容等等, 是可以使用for语句的. 比如

```python
for x in [1,4,5,10]:
	print(x)

for c in 'abc':
	pring(c)

for line in open("real.txt"):
	print(line)
```

或者是其他可消耗iterable对象的函数等等, 比如:
- reduction函数: sum(s),min(s),max(s)
- constructor函数, list(s), tuple(s), dict(s)
- in 操作符: item in s
 
之所以能这样, 是由于这些对象背后的特殊协议:Iteration Protocol(这点在Fluent Python之中也有说明)
```python
>>> items = [1, 4, 5]
>>> it = iter(items)
>>> it.next()
1
>>> it.next()
4
>>> it.next()
5
>>> it.next()
Traceback (most recent call last):
File "<stdin>", line 1, in <module>
StopIteration
>>>
```

## Iteration Protocol
如果我们看一个for语句:
```python
for x in obj:
	# statements
```

其底层对应的转换为:
```python
_iter = iter(obj) # Get iterator object
while 1:
	try:
		x = _iter.next() # Get next item
	except StopIteration: # No more items
		break
	# statements
	...
```

任何对象支持`iter()`和`next()`函数称之为可迭代对象. 

用户自定义的对象也可以支持迭代. 比如要使如下的代码运行:
```python
for x in countdown(10):
    print(x)
```

我们可以这么定义countdown类:
```python
class countdown:

    def __init__(self,start):
        self.count = start

    def __iter__(self):
        return self

    def __next__(self):		# 注意: python2中, override next()方法
        if self.count <= 0:
            raise StopIteration
        r = self.count
        self.count -= 1
        return r
```

## generator
generator是函数返回的是一系列结果而不是一个单值结果. 比如上面的countdown, 如果使用generator来实现, 应该是:
```python
def countdown2(n):
    while n > 0:
        yield n
        n -= 1
```

和普通函数调用不一样, generator函数调用返回的是generator对象, 并不立即执行函数体

![generator-object](attachment/img/generator/generator-object.png)

只有当调用generator对象的`__next__()`方法时(python2为`next()`), generator函数才会被执行

yield关键词会返回一个执行结果, 并挂起函数,直到下一次`__next__()`方法(python2为`next()`)调用

当generator函数返回时(执行return语句), 迭代结束. 

由此, 对比iterator对象, generator对象不需要编写`__iter__()`,`__next()__`方法实现,但做了相同的工作. 

但需要注意的是, 和iterator对象一样,generator对象操作也是一次性操作. 要想重新迭代, 需要重新生成generator对象. 这点和list, tuple等集合对象不一样. 

generator对象除了可用在函数中, 还可用在表达式中. 比如 list comprehension:
```python
>>> a = [1,2,3,4]
>>> b = (2*x for x in a)     #转换成generator对象
>>> b
<generator object at 0x58760>
>>> for i in b: print (b)
...
2 4 6 8
>>>
```

相比于list comprehension, generator更节省空间.

对于一个generator对象,
```python
(expression for i in s if condition)
``` 

其底层实现为:
```python
for i in s:
	if condition:
		yield expression
```

当genertor对象作为函数参数时, 小括号可以去掉, 比如:
```python
sum(x*x for x in s)
#等价于
sum((x*x for x in s))
```

## 实例说明

- nongenlog.py: 普通方式
- genlog.py: generator对象方式. 作者处理的方式采用了类似pipeline的处理方式. 
- genfind.py: 目录中查找文件名匹配的文件. 模拟unix find命令
- gencat.py: 匹配文件内容展示. 模拟unix cat命令
- gengrep.py: 文件内容正则筛选. 模拟unix grep命令
- bytesgen.py: 字符统计. (python3字符串默认为unicode)
- fieldmap.py: 将dict中key对应的value转换为相应的类型
- linesdir.py: 合并genfind(), genopen(), gencat()函数
- apachelog.py: 输出apache日志
- query404.py: 查询所有404的请求
- largefiles.py: 查询响应大于1000000字节的请求
- largest.py: 查询相应大小最大的请求
- host.py: 打印请求的host
- download.py: 打印下载请求总数
- robots.py: 打印爬虫的地址
- robotsfast.py: 快速打印爬虫的地址
- follow.py: 模拟unix tail -f 命令
- realtime404.py: 实时404打印 
- genreceive.py: 模拟TCP Server接收用户请求
- genmessage.py: 模拟UDP Server接收用户请求
- genpickle.py: generator实现序列化, 反序列化
- sendto.py: 发送时使用genpickle.py序列化
- receivefrom.py: 接收时使用genpickle.py反序列化
- genqueue.py: 使用generator结合Queue实现生产者/消费者模型
- genmultiplex.py: 多线程并行处理
- broadcast.py: 消息广播
- netsend.py: 网络广播
- genfunc.py: 包装一个单参数函数,使之成为generator函数
- gentrace.py: 打印调试generator
- genshutdown.py: 关闭generator, 会抛出GeneratorExit异常
- storelast.py: 保存最后一条记录
