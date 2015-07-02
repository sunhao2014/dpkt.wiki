# Weekly Report V

## Done this week

1. Fix [Issue #156: IP total length header field not stored correctly.](https://github.com/kbandla/dpkt/issues/156). Sent out PR #200 on that issue.
Currently there's no update to the property `opts` and `data`, we update the `len` field when str() is called to solve this problem.

1. Fix [Issue #77: HTTP responses with no body cause other responses to be consumed](https://github.com/kbandla/dpkt/issues/77). Sent out PR #201 on that issue. The reason why we have this problem is according to RFC Sec 4.3.
> All 1xx (informational), 204 (no content), and 304 (not modified) responses MUST NOT include a message-body.

      But in our original implementation, we didn't add this rule. I added some version checks while unpacking the packet to solve this problem.

1. Initial investigation on migrating the `dpkt` to Python 3.
   There are four steps to complete this task.
   * Use `2to3` to get an initial result.
   * Fix the issues manually to make `dpkt` compatible to py3.
   * Set up environments to test code on py3.
   * If there are other problems on py 2.x, fix them manually.

1. Get started on the documentation for readthedocs.
   We mainly focus on two aspects of the documentation.
   * Provide the user some demos to quickly get started with `dpkt`.
   * Add doc strings to provide more details about the classes and methods to power users. Mainly focus on key modules mentioned in Milestone 1.9.

## Plan for the next week
1. Solve the on deck and in progress issues and fix related bugs.

1. Begin the coding for immigrating the `dpkt` to Python 3.

1. Update readthedocs, for `http.py` and `ip.py` module.