# Weekly Report VI

## Done this week
The mainly job done this week is to migrate `dpkt.py`, `decorators.py`, `crc32c.py` and `sctp.py` to Python 3. Please check more details on `migrate_py3` branch, https://github.com/kbandla/dpkt/compare/migrate_py3. Specifically, the migration job contains 4 aspects, which are listed as follows.

1.  Use `2to3` to get an initial result which is compatible for Python 3. `2to3` can automatically solve the following migration issues (however there are still some issues needed to be fixed manually, which will be elaborated in Point 2 ~ 4).

  *  Python 2 has two integer types `int` and `long`. These have been unified in Python 3, so there is now only one type, `int`. Here is an example.
`Python 2.`
``` python
tmp = ~crc & 0xffffffffL
```
`Python 2 & 3.`
``` python
tmp = ~crc & 0xffffffff
```
* The Python 2 print statement is in Python 3 a function.
`Python 2.`
``` python
print '%s : time = %f kstones = %f' % (function.__name__, time, kstones)
```
`Python 2 & 3.`
``` python
print('%s : time = %f kstones = %f' % (function.__name__, time, kstones))
```
* In Python 3 the syntax to catch exceptions have changed.
`Python 2.`
``` python
except struct.error, e:
```
`Python 2 & 3.`
``` python
except struct.error as e:
```

1. `import` and `dict` related syntax.
The `import` and `dict` are both changed in Python 3. Note that the `2to3` automatic update cannot provide compatible code for both Python 2 and 3. Thus we should update the code based on different cases. Here are examples.
`Python 2.`
``` python
from StringIO import StringIO
```
`Python 2 & 3.`
``` python
try:
    from StringIO import StringIO
except ImportError:
    from io import StringIO
```

`Python 2.`
``` python
from StringIO import StringIO
```
`Python 2 & 3.`
``` python
try:
    from StringIO import StringIO
except ImportError:
    from io import StringIO
```

1. Metaclass related issues.
We use metaclass in `dpkt.py` module. Unfortunately the syntax of metaclass in Python 2 and 3 are not the same. 

`Python 2.`
``` python
class Packet(object):
    __metaclass__ = _MetaPacket
```

`Python 3.`
``` python
class Packet(object, metaclass=_MetaPacket):
```

I look up some materials, seeking for a proper solution for this problem, the following links could be a good reference for this issue.
http://python-future.org/compatible_idioms.html#metaclasses
http://www.zopatista.com/python/2014/03/14/cross-python-metaclasses/

Then the easily and maybe the most proper way to solve this problem is to use `six` module. The modified code looks like
`Python 2 & 3.`
``` python
with_metaclass(_MetaPacket, object)
```

_**Thus the problem is can we use `six` as an additional dependency?**_

1. Bytes and strings.
This is the trickiest problem I met this week, and I spent most of time looking for a proper solution for this. There are also some discussions on this problem.
http://python3porting.com/problems.html#bytes-strings-and-unicode
http://stackoverflow.com/questions/5471158/typeerror-str-does-not-support-the-buffer-interface
http://python-future.org/compatible_idioms.html#strings-and-bytes


## Plan for the next week
1. Solve the on deck and in progress issues and fix related bugs.

1. Begin the coding for immigrating the `dpkt` to Python 3.

1. Update readthedocs, for `http.py` and `ip.py` module.