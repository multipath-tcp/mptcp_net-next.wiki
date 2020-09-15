# Linux MPTCP Upstream Project

## Overview

The goal of this community is to develop and improve the MPTCP protocol ([RFC 8684](https://www.rfc-editor.org/rfc/rfc8684.html)) in the upstream Linux kernel.

Our basic guidelines for the upstream implementation are:

* TCP complexity can't increase. It's already a complex, performance-sensitive piece of software that every Linux user depends on. Intrusive changes have a risk of creating bugs or changing operation of the stack in unexpected ways.

* sk_buff structure size can't get bigger. It's already large and, if anything, the maintainers hope to reduce its size. Changes to the data structure size are amplified by the large number of instances in a busy system.

* An additional protocol like MPTCP should be opt-in, so users of regular TCP continue to get the same type of connection and performance unless MPTCP is requested.

The [Linux MultiPath TCP Project](https://multipath-tcp.org) also has a MPTCP-enabled kernel available, however it was developed with different requirements in mind and was not upstreamable as-is.

## Talks and Articles

* Netdev 0x14 (August 2020): https://netdevconf.info/0x14/session.html?talk-using-upstream-MPTCP-in-linux-systems
* Multipath TCP on Red Hat Enterprise Linux 8.3, From 0 to 1 subflows (August 2020): https://developers.redhat.com/blog/2020/08/19/multipath-tcp-on-red-hat-enterprise-linux-8-3-from-0-to-1-subflows/
* Linux Plumbers Conference Networking Track (September 2019): https://linuxplumbersconf.org/event/4/contributions/435/ 
* Netdev 0x12 (July 2018): https://www.netdevconf.org/0x12/session.html?how-hard-can-it-be-adding-multipath-tcp-to-the-upstream-kernel

## ChangeLog

* v5.6:
  * Prerequisites: modifications in TCP and Socket API
  * Single subflow & RFC8684 support
  * Selftests for single subflow
* v5.7:
  * Multiple subflows: one subflow is used at a time
  * Path management: global, controlled via Netlink
  * MIB counters
  * Subflow context exposed via inet_diag
  * Selftests for multiple-subflow operation
  * Selftests for the Netlink path manager interface
  * Bug-fix
* v5.8:
  * Shared receive window across multiple subflows
  * A few optimisations
  * Bug-fix
* v5.9:
  * Token refactoring
  * KUnit tests
  * Receive buffer auto-tuning
  * diag features (list MPTCP connections using `ss`)
  * Full DATA FIN support
  * MPTCP SYN Cookie support
  * A few optimisations
  * Bug-fix
* v5.10:
  * `<TO CONTINUE>`


## Resources

* Mailing list: https://lists.01.org/postorius/lists/mptcp.lists.01.org/
  * Anyone may view the [archives](https://lists.01.org/hyperkitty/list/mptcp@lists.01.org/) and post to mptcp@lists.01.org
* Repositories: https://github.com/multipath-tcp/mptcp_net-next.git, see the different [[Git Branches]]
* Issues are logged on [Github](https://github.com/multipath-tcp/mptcp_net-next/issues)
* IRC: `#MPTCPUpstream` on freenode.net
* [[Design]]
* [[Status]]
* [[Meetings]] (with the Roadmap)

## Upstream vs out-of-tree implementations
