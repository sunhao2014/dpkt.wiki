# Weekly Report VI

## Done this week
**_Metaclass migration without `six`_**
``` python
if sys.version_info < (3, 0):
    from dpkt2 import *
else:
    from dpkt3 import *
```

When I implemented this idea, I found that it might cause some maintenance problems. For example, if one contributor wants to update some logic in `dpkt` module, he needs to both update `dpkt2.py` and `dpkt3.py`.


**_Integer division_**
In Python 2, the result of dividing two integers will itself be an integer; in other words 1/2 returns 0. In Python 3 integer division will return an integer only if the result is a whole number. So 1/2 will return 0.5.

For instance, in `dpkt.py`, the original code is.
_Python 2_
``` python
cnt = (n / 2) * 2
a = array.array('H', buf[:cnt])
```
which would cause the following exception.
`
a = array.array('H', buf[:cnt])
TypeError: slice indices must be integers or None or have an __index__ method
`
So the code needs to be changed to
_Python 2 & 3_
``` python
cnt = (n // 2) * 2
a = array.array('H', buf[:cnt])
```

**_except_**

In Python 2 the syntax to catch exceptions have changed from:
``` python
except (Exception1, Exception2), target:
```
to the clearer Python 3 syntax:
``` python
except (Exception1, Exception2) as target:
```


No need to change
`arp.py
pppoe.py
gre.py
hsrp.py
rtp.py
rx.py
sll.py
smb.py
ssl_ciphersuites.py
tpkt.py
yahoo.py`