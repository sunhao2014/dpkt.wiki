


`ieee80211.py`

``` python
while len(buf) > FCS_LENGTH:
            ie_id = struct.unpack('B', (buf[0]))[0]
```