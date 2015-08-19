# Weekly Report #12

## Done this week

This week I continued to solve more issues of `dpkt`, there are totally 8 issues I've investigated. Please see the details and comments below.

1. [#211](https://github.com/kbandla/dpkt/issues/211): BGP ASPATH parsing error. I had an initial inspection on this problem, and found that I need to spend more time on researching the BGP, also there are several issues about BGP on our issue list (please see the detailed list on `Plans after GSoC` section of this report). I plan to solve them together during the next week.
1. [#199](https://github.com/kbandla/dpkt/issues/199): ImportError: No module named test. Related PR has been merged.
1. [#146](https://github.com/kbandla/dpkt/issues/146): [patch] dns.unpack_name improvements. Sent PR [#214](https://github.com/kbandla/dpkt/issues/214) on this improvement, now the PR is pending.
1. [#102](https://github.com/kbandla/dpkt/issues/102): Don't try to decode ip packets with offset eg. fragments. Need `pcap` file to reproduce this problem. 
1. [#94](https://github.com/kbandla/dpkt/issues/94): IP6 default constructor doesn't set 'extension_hdrs'. This issue needs further discussion. Please see my comment on this issue.
1. [#91](https://github.com/kbandla/dpkt/issues/91): Fragment offset values for IP packets incorrect. Sent PR [#216](https://github.com/kbandla/dpkt/issues/216) on this issue. Now waiting for review.
1. [#88](https://github.com/kbandla/dpkt/issues/88): netflow bug. This issue needs further discussion. Please see my comment on this issue.
1. [#104](https://github.com/kbandla/dpkt/issues/104): icmp6 type/code slip duplicate. Sent PR [#215](https://github.com/kbandla/dpkt/issues/215). Now PR has been merged and issue closed.

## Plans after GSoC

I spent a really nice summer with my mentor - Kiran and other contributors of `dpkt` project. I like the feeling of exploring the dozens of network protocols and writing Python code. Thus it is my honor that I could stay as a contributor of `dpkt` and continue the hacking story.

I plan to do the following jobs after GSoC.

1. Solve issues related to BGP. There are 10 open issues related to BGP, respectively [#211](https://github.com/kbandla/dpkt/issues/211), [#138](https://github.com/kbandla/dpkt/issues/138), [#118](https://github.com/kbandla/dpkt/issues/118), [#71](https://github.com/kbandla/dpkt/issues/71), [#70](https://github.com/kbandla/dpkt/issues/70), [#69](https://github.com/kbandla/dpkt/issues/69), [#68](https://github.com/kbandla/dpkt/issues/68), [#67](https://github.com/kbandla/dpkt/issues/67), [#66](https://github.com/kbandla/dpkt/issues/66), [#65](https://github.com/kbandla/dpkt/issues/65).
1. Keep an eye on the `migrate_py3` branch, solve potential problems and bugs, make sure all the updates are integrated to `dpkt2.0`.
1. Solve other issues as many as I could.
1. Improve the test coverage.
1. Improve the documentation.
