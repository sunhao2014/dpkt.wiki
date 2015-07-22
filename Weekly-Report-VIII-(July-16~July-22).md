# Weekly Report VII

## Done this week

The major progress I've made this week is to continue migrating `dpkt` to Python 3. Now there is a initial version which could run on Python 3. Except a few specific module(which needs some more time to investigate), most module can work properly and pass the all tests on both Python 2 and 3. The following is a checklist for the migration job.


Specifically, there are some key points and modifications during the migration.

**_`chr` and `ord` built-in function_**

For `ord(c)`, given a string of length one, it'll return an integer representing the Unicode code point of the character when the argument is a unicode object, or the value of the byte when the argument is an 8-bit string. While for `chr(i)`, it'll return a string of one character whose ASCII code is the integer i.

In Python 2, both of the two function's usage is straight forward. For example, we have the following code snippet.

``` python
l = buf.split(chr(IAC))
```

However, in Python 3, please note that most time in `dpkt` we'll deal with data with the type of `bytes`. Thus it is improper if the `buf` is of the type of `bytes` while the `chr()` function returns `str`. In order to solve this problem, we update the code as follows to provide support for both Python 2 and 3.

``` python
if sys.version_info < (3,):
    l = buf.split(chr(IAC))
else:
    l = buf.split(struct.pack("B", IAC))
```

Similarly, for `ord` function, we could have the snippet as follows,

``` python
o = ord(w[0])
```

where `w` is a string and `o` is an integer. Yet in Python 3, every element of `bytes` array is an integer, thus it is no need for the calling of `ord` any more. 

Due to the expandability consideration, we add a `compatible` module in the project, and it'll provide some functions that are both compatible for Python 2 and 3. Currently there is only one function, namely, `ord`. Please see the implementation below.

``` python
if sys.version_info < (3,):
    def compatible_ord(char):
        return ord(char)
else:
    def compatible_ord(char):
        return char
```

Using the `compatible` module, the contributor only need to modify the client code as follows.

``` python
o = compatible.compatible_ord(w[0])
```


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