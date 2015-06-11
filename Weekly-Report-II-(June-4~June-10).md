# Weekly Report II

## Done this week
1. Follow up [Issue #161 (Contents of the pkt is cut)](https://github.com/kbandla/dpkt/issues/161). The conclusion is this is not a bug of dpkt, and the user could get the whole packet after IP reassembly. Now the issue has been closed.
1. Investigate [Issue #137 (Cannot install via `pip`)](https://github.com/kbandla/dpkt/issues/137). However the problem isn't been reproduced. The `pip` installer works well on both Windows and Ubuntu. Issue closed.
![](https://cloud.githubusercontent.com/assets/5916357/8052588/56d9f254-0ebb-11e5-9f42-390d17e7c2aa.png)
![](https://cloud.githubusercontent.com/assets/5916357/8052594/6df500d2-0ebb-11e5-922c-7aa7fad76fe3.png)
1. Review the [PR #26 add missing conversions to `str` in `__str__()`](https://github.com/kbandla/dpkt/pull/26). Just left a comment for this issue. Waiting for further discussion.
1. Future investigate @jonoberheide's example #1 - #3.
1. Scan the whole project to get a big picture of the project. Get familiar with the general architect of `dpkt`.

## Plan for the next week
1. Solve more issues and fix related bugs.
   * [Issue #152 cannot install](https://github.com/kbandla/dpkt/issues/152).
1. Dive into the details of `dpkt` modules and related implementation.