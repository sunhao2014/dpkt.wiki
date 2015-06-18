# Weekly Report III

## Done this week
My main job for this week is to follow up the issues and make deeper code inspections during that process. The detailed issue status assigned to me is as follows.

### Closed
1. [Issue #117: dpkt http wrong parse_headers logic](https://github.com/kbandla/dpkt/issues/117). Sent out PR #181, #183 and #191. Now the bug has been fixed and related unit tests were added. All of the changes have been merged to `master` branch.
1. [Issue #164: Made http.py return ordered headers](https://github.com/kbandla/dpkt/issues/164). Sent out PR #188. However, according to our discussion, this feature might not be a supposed feature of dpkt. The related PR has been closed.

### In Progress
1. [Issue #156: IP total length header field not stored correctly](https://github.com/kbandla/dpkt/issues/156). At first, I plan to add some setters with `@property` decreator, however this implementation would affect the existing client code. I think this is an issue need to be discussed.
1. [Issue #81: dpkt producing a bad TCP checksum](https://github.com/kbandla/dpkt/issues/81). In my test, the checksum of TCP packet is correct. It seems that the problem has been fixed. I think this issue is ready to be closed.

### On deck
1. [Issue #148: FCS field on dpkt.ethernet.Ethernet](https://github.com/kbandla/dpkt/issues/148).
1. [Issue #146: dns.unpack_name improvements](https://github.com/kbandla/dpkt/issues/146).

In summary, the issue status for my side is as follows.
![](https://cloud.githubusercontent.com/assets/5916357/8207496/6548ee56-1534-11e5-811c-5faad9f3ae5a.png)

## Plan for the next week
1. Solve more issues and fix related bugs.
1. Dive into the details of `dpkt` modules and related implementation.
1. Get started on is the documentation for readthedocs.