## Quick Overview
在Python中, 类也是对象, 是metaclass的实例. 默认的metaclass是`type`. 但不幸的是, 由于向后兼容性的考虑, `type`有些令人迷惑: 它可以被当作函数使用并返回一个类对象. 

```python
>>> class Foobar:
...     pass
...
>>> type(Foobar)
<class 'type'>
>>> foo = Foobar()
>>> type(foo)
<class '__main__.Foobar'>
```

如果你熟悉`isinstance`方法, 那么:
```python
>>> isinstance(foo, Foobar)
True
>>> isinstance(Foobar, type)
True
```

它们之间的关系为:
![object-class-type](attachment/img/metaclass/object-class-type.png)

## 简单使用
我们可以直接使用type来创建类, 而不需要通过class关键词:
```python
>>> MyClass = type('MyClass', (), {})
>>> MyClass
<class '__main__.MyClass'>
```

不过, 实际上class并不仅仅是个语法糖, 它还干了其他的事, 比如设置`__qualname__`, `__doc__`属性和调用`__prepare__`方法. 

我们可以自定义一个metaclass:
```python
>>> class Meta(type):
...     pass
```

并使用之:
```python
>>> class Complex(metaclass=Meta):
...     pass
>>> type(Complex)
<class '__main__.Meta'>
```

## 神奇方法
python的一个特性就是神奇方法: 它允许程序员对一个对象不同的操作和行为通过覆盖神奇方法的方式来改变. 比如, 要覆盖调用操作, 你会这么写:
```python
>>> class Funky:
...     def __call__(self):
...         print("Look at me, I work like a function!")
>>> f = Funky()
>>> f()
Look at me, I work like a function!
```

metaclass也拥有一些神奇方法值得我们去研究下

当你再类中定义神奇方法时, 此方法会最终变成类描述结构的一个指针, 以及在`__dict__`中中一个条目. 这个结构对于每个神奇方法都有一个字段, 这些字段被称为`类型槽(type slot)`

`__slot__`属性还有些其他的特性. 当一个类定义了`__slot__`属性后, 其创建出来的实例对象就不会有`__dict__`属性(使用更少的内存).一个副作用就是实例对象不能拥有不在`__slot__`中定义的属性. 如果你这么做了, 就会收到一个异常. 

对本文而言, `slot`指的是`类型槽`而不是`__slot__`

## 实例对象属性的遍历流程
![obj_attr_lookup](attachment/img/metaclass/obj_attr_lookup.png)

## 类对象属性的遍历流程
![class_attr_lookup](attachment/img/metaclass/class_attr_lookup.png)

## 对象创建过程
![object_creation_flow](attachment/img/metaclass/object_creation_flow.png)

从上图中可以看出, 创建一个对象, 会先调用metaclass的`__call__`方法,因此也就是说任务callable对象都可以作为metaclass. 比如:
```python
>>> class Foo(metaclass=print):  # pointless, but illustrative
...     pass
...
Foo () {'__module__': '__main__', '__qualname__': 'Foo'}
>>> print(Foo)
None
```

## 类创建过程
![class_creation_flow](attachment/img/metaclass/class_creation_flow.png)

## metaclass多几次的使用限制
一个类说拥有的metaclass不允许出现两个叶子节点.比如
```python
>>> class Meta1(type):
...     pass
...
>>> class Meta2(type):
...     pass
...
>>> class Base1(metaclass=Meta1):
...     pass
...
>>> class Base2(metaclass=Meta2):
...     pass
...
>>> class Foobar(Base1, Base2):
...     pass
...
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: metaclass conflict: the metaclass of a derived class must be a (non-strict) subclass of the metaclasses of all its bases
```

但如下的代码是可以运行的(只有一个叶子节点):
```python
>>> class Meta(type):
...     pass
...
>>> class SubMeta(Meta):
...     pass
...
>>> class Base1(metaclass=Meta):
...     pass
...
>>> class Base2(metaclass=SubMeta):
...     pass
...
>>> class Foobar(Base1, Base2):
...     pass
...
>>> type(Foobar)
<class '__main__.SubMeta'>
```


