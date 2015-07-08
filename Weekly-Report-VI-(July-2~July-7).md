# Weekly Report VI

## Done this week
The mainly job done this week is to migrate `dpkt.py`, `decorators.py`, `crc32c.py` and `sctp.py` to Python 3. Please check more details on `migrate_py3` branch, https://github.com/kbandla/dpkt/compare/migrate_py3. Specifically, the migration job contains 4 aspects, which are listed as follows.

**_`2to3` initial conversion_**

Use `2to3` to get an initial result which is compatible for Python 3. `2to3` can automatically solve the following migration issues (however there are still some issues needed to be fixed manually, which will be elaborated in Point 2 ~ 4).

* Python 2 has two integer types `int` and `long`. These have been unified in Python 3, so there is now only one type, `int`. Here is an example.

 _Python 2_
 ``` python
 tmp = ~crc & 0xffffffffL
 ```
_Python 2 & 3_
 ``` python
tmp = ~crc & 0xffffffff
 ```

* The Python 2 `print` statement is in Python 3 a function.

 _Python 2_
 ``` python
 print '%s : time = %f kstones = %f' % (function.__name__, time, kstones)
 ```

 _Python 2 & 3_
 ``` python
 print('%s : time = %f kstones = %f' % (function.__name__, time, kstones))
 ```

* In Python 3 the syntax to catch exceptions have changed.

 _Python 2_
 ``` python
 except struct.error, e:
 ```

 _Python 2 & 3_
 ``` python
 except struct.error as e:
 ```

**_`import` and `dict` related syntax._**

The `import` and `dict` are both changed in Python 3. Note that the `2to3` automatic update cannot provide compatible code for both Python 2 and 3. Thus we should update the code based on different cases. Here are examples.

_Python 2_
``` python
from StringIO import StringIO
```

_Python 2 & 3_
``` python
try:
    from StringIO import StringIO
except ImportError:
    from io import StringIO
```

_**Metaclass related issues**_

We use metaclass in `dpkt.py` module. Unfortunately the syntax of metaclass in Python 2 and 3 are not the same. 

_Python 2_
``` python
class Packet(object):
    __metaclass__ = _MetaPacket
```

_Python 3_
``` python
class Packet(object, metaclass=_MetaPacket):
```

I look up some materials, seeking for a proper solution for this problem, the following links could be a good reference for this issue.

http://python-future.org/compatible_idioms.html#metaclasses

http://www.zopatista.com/python/2014/03/14/cross-python-metaclasses/

Then the easily and maybe the most proper way to solve this problem is to use `six` module. The modified code looks like

_Python 2 & 3_
``` python
with_metaclass(_MetaPacket, object)
```

_Thus the problem is can we use `six` as an additional dependency?_

_**Bytes and strings**_

This is the trickiest problem I met this week, and I spent most of time looking for a proper solution for this. There are also some discussions on this problem.

http://python3porting.com/problems.html#bytes-strings-and-unicode

http://stackoverflow.com/questions/5471158/typeerror-str-does-not-support-the-buffer-interface

http://python-future.org/compatible_idioms.html#strings-and-bytes

In Python 2, we use `str` objects to hold binary data and ASCII text. While In Python 3, instead of `str` and `unicode` objects, we use `bytes` objects for binary data and `str` objects for all kinds of text data, Unicode or not.

To solve the problem, we need to manually update all methods that deal with binary data from `str` to `bytes`, such as `pack()` and `unpack()`. Please see the detailed implementation in the current commit, https://github.com/kbandla/dpkt/compare/migrate_py3.

## General Plan
![](https://cloud.githubusercontent.com/assets/5916357/8568806/dcc61808-25a3-11e5-97e0-407108940d71.png)