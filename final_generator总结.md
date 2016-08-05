## generator和coroutine

一个generator的简单定义如下:
```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

if __name__=='__main__':
    for x in countdown(10):
        print('T-minus', x)

    c = countdown(3)
    next(c)		# 等价于c.__next__()
    next(c)
    next(c)
    next(c)		# 抛出StopIteration异常
```

generator的作用就是可以像unix管道一样, 非常方便"即插即用"

![generator_as_pipeline](attachment/img/finalgenerator/generator_as_pipeline.png)

一个协程的简单定义为:
```python
def receiver():
    while True:
        item = yield
        print('Got', item)


if __name__ == '__main__':
    recv = receiver()
    next(recv)  # Advance to first yield
    recv.send('Hello')
    recv.send('World')

```

协程是一种数据流形式的处理方式:
![coroutine-data-flow](attachment/img/finalgenerator/coroutine-data-flow.png)

### 当调用generator.send():
![generator_send](attachment/img/finalgenerator/generator_send.png)

### 当调用generator.close():
![enerator_close](attachment/img/finalgenerator/generator_close.png)

### 当调用generator.throw():
![enerator_throw](attachment/img/finalgenerator/generator_throw.png)

### 要获取generator的返回值:
![generator_get_returnvalue](attachment/img/finalgenerator/generator_get_returnvalue.png)

### generator代理(yield from)的使用:
![generator_delegation](attachment/img/finalgenerator/generator_delegation.png)

对于yield from, 我有如下的总结(不知是否正确):
1. yield/yield from只能放在函数/方法内
2. yield from 可直接作用在iterator对象上
3. generator对象创建后,可直接通过generator.send(None)触发
4. 否则, 必须要先调用next(generator)方法
5. yield from 作为generator代理者,会将send传入的值传送给内层generator
6. yield from 的返回值为内层generator的返回值
7. 协程的返回值是作为StopIteration的value返回的. 因此外层的generator代理(yield from)最好放在一个无限循环中, 屏蔽对StopIteration的默认处理



### generator 总结
![generator_reference](attachment/img/finalgenerator/generator_reference.png)

## generator例子

### generator和contextmanager结合
```python
import time
from contextlib import contextmanager
@contextmanager
def timethis():
    start = time.time()
    try:
        yield
    finally:
        end = time.time()
        print(end-start)

with timethis():
    n = 1000000
    while n > 0:
        n -= 1
```

ContextManager的本质是需要实现`__enter()__`和`__exit()__`方法:
```python
class Manager(object):
	def __enter__(self):
		return value

	def __exit__(self, exc_type, val, tb):
		if exc_type is None:
			return
		else:
			# Handle an exception (if you want)
			return True if handled else False

with Manager() as value:
	statements
	statements
```

这可以通过@contextmanager改写为:
```python
import tempfile, shutil
from contextlib import contextmanager

@contextmanager
def tempdir():
	dirname = tempfile.mkdtemp()
	try:
		yield dirname
	finally:
		shutil.rmtree(dirname)
```

其内部的实现逻辑为:
![contextmanger_inner](attachment/img/finalgenerator/contextmanger_inner.png)

