# Weekly Report VII

## Done this week

During the last week, I continued the work of migrating the `dept` to Python 3, sending 13 commits. Please check the following snapshot for more details. 

![](https://cloud.githubusercontent.com/assets/5916357/8672426/e5d05c1c-2a60-11e5-840b-7392d8768023.png)

Also there are some modules which do not need update. Please check the following list.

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

Now the initial migration job is about 50% completed. More specific aspects of the migration job are listed as follows. There are 5 key points.

**_Metaclass migration without `six`_**

As Kiran's suggestion, we add `dpkt2.py` and `dpkt3.py` to the project, respectively represents the Python 2 and 3 implementation. Also the `dpkt.py` was changed as follows:

``` python
if sys.version_info < (3, 0):
    from dpkt2 import *
else:
    from dpkt3 import *
```

Now we choose to load correct version at runtime.

_Notes: When I implemented this idea, I found that it might cause some maintenance problems. For example, if one contributor wants to update some logic in `dpkt` module, he needs to both update `dpkt2.py` and `dpkt3.py`._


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

**_Create migration notes_**

Following Kiran's suggestion, I created an initial version of the migration notes, and will keep updating that file while migration continues. Please check https://github.com/kbandla/dpkt/blob/migrate_py3/MigrationNotes.md for a quick look.

**_Strings and bytes_**

This still is an important issue need to handle during migration. Different modules may have different solutions. I plan to write an article to elaborate on this issue next week.


Also this week I spent a short time on investigate [PR #203](https://github.com/kbandla/dpkt/pull/203) and left a comment.

## General Plan
![](https://cloud.githubusercontent.com/assets/5916357/8568806/dcc61808-25a3-11e5-97e0-407108940d71.png)