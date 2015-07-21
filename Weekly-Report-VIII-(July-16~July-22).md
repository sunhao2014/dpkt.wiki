l = buf.split(chr(IAC))

    if sys.version_info < (3,):
        l = buf.split(chr(IAC))
    else:
        l = buf.split(struct.pack("B", IAC))

            if sys.version_info < (3,):
                buf += chr(i) + label
            else:
                buf += struct.pack("B",i) + label


import sys

if sys.version_info < (3,):
    def compatible_ord(char):
        return ord(char)
else:
    def compatible_ord(char):
        return char

 o = compatible.compatible_ord(w[0])


    try:
        import StringIO
        fobj = StringIO.StringIO(data)
    except ImportError:
        import io
        fobj = io.BytesIO(data)


        if cnt > 0:
            for _ in range(cnt):
                try:
                    ts, pkt = next(iter(self))



In Python 2 iterators have a .next() method you use to get the next value from the iterator.
>>> i = iter(range(5))
>>> i.next()
0
>>> i.next()
1
This special method has in Python 3 been renamed to .__next__() to be consistent with
the naming of special attributes elswhere in Python. However, you should generally not
call it directly, but instead use the builtin next() function. This function is also available
from Python 2.6, so unless you are supporting Python 2.5 or earlier you can switch.


`ieee80211.py`

``` python
while len(buf) > FCS_LENGTH:
            ie_id = struct.unpack('B', (buf[0]))[0]
```


            if sys.version_info < (3,):
                s = '%s\x00%s\x00' % (self.filename, self.mode)
            else:
                s = self.filename + b'\x00' + self.mode + b'\x00'