# Linux MPTCP Upstream Project

<p align="center" style="font-size:7">
  <a href="https://www.mptcp.dev">
    <img src="https://www.mptcp.dev/assets/mptcp_logo.svg" alt="MPTCP logo"/><br />
  </a>
</p>


## Overview

The goal of this community is to develop, maintain, and improve the Multipath TCP (MPTCP) protocol (v1 / [RFC 8684](https://www.rfc-editor.org/rfc/rfc8684.html)) in the upstream Linux kernel.

Programs that were built to use TCP will still use the TCP connections when running on an MPTCP-enabled kernel unless the programmer/user/admin opts-in to using Multipath TCP.

Please visit our [website](https://www.mptcp.dev) for more details about MPTCP, how to use and configure it, and what app developers can do to support it natively.

## How to use MPTCP?

Please visit our [Setup](https://www.mptcp.dev/setup.html) page.


## Talks and Articles

**Mostly linked to the kernel development**

In English:

* [Multipath TCP on RHEL 8: From one to many subflows](https://developers.redhat.com/articles/2021/10/20/multipath-tcp-rhel-8-one-many-subflows) (blog)
* [Netdev 0x19: MPTCP: present, future, and its development workflow (March 2025)](https://netdevconf.info/0x19/sessions/bof/mptcp-present-future-and-its-development-workflow-ci.html) (video)
* [LSF/MM/BPF: NVMe over MPTCP (May 2026)](https://lore.kernel.org/linux-nvme/6042b928aa8116d531c5e360ba19fa077af87bcc.camel@kernel.org/2-lsfmmbpf2026-nvme-over-mptcp.pdf) (slides)
* [FOSDEM 2023: MPTCP in the upstream kernel (February 2023)](https://fosdem.org/2023/schedule/event/mptcp_upstream/) (video)
* [Linux Plumbers Conference (LPC) Networking Track: MPTCP: Extending kernel functionality with eBPF and Netlink (September 2022)](https://lpc.events/event/16/contributions/1354/) (video)
* [Netdev 0x14: Using Upstream MPTCP in Linux Systems (August 2020)](https://netdevconf.info/0x14/session.html?talk-using-upstream-MPTCP-in-linux-systems) (video)
* [Multipath TCP on Red Hat Enterprise Linux 8.3, From 0 to 1 subflows (August 2020)](https://developers.redhat.com/blog/2020/08/19/multipath-tcp-on-red-hat-enterprise-linux-8-3-from-0-to-1-subflows/) (blog)
* [Linux Plumbers Conference (LPC) Networking Track: Multipath TCP Upstreaming (September 2019)](https://linuxplumbersconf.org/event/4/contributions/435/) (video)
* [Netdev 0x12: How hard can it be? Adding Multipath TCP to the upstream kernel (July 2018)](https://www.netdevconf.org/0x12/session.html?how-hard-can-it-be-adding-multipath-tcp-to-the-upstream-kernel) (video)

In Chinese (中文):

* [Introduction to MPTCP at OpenEuler Summit 2021](https://live.issmart.com.cn/Live/issmart_live/#/pc?eventId=5482&liveId=0a15532b&lang=cn&utm_source=live)

## ChangeLog

* **v5.6**: _Create MPTCPv1 sockets with a single subflow_
  * Prerequisites: modifications in TCP and Socket API
  * Single subflow & RFC8684 support
  * Selftests for single subflow
* **v5.7**: _Create multiple subflows but use them one at a time and get stats_
  * Multiple subflows: one subflow is used at a time
  * Path management: global, controlled via Netlink
  * MIB counters
  * Subflow context exposed via inet_diag
  * Selftests for multiple-subflow operation
  * Selftests for the Netlink path manager interface
  * Bug-fix
* **v5.8**: _Stabilisation and support more MPTCPv1 spec_
  * Shared receive window across multiple subflows
  * A few optimisations
  * Bug-fix
* **v5.9**: _Stabilisation and support more MPTCPv1 spec_
  * Token refactoring
  * KUnit tests
  * Receive buffer auto-tuning
  * diag features (list MPTCP connections using `ss`)
  * Full DATA FIN support
  * MPTCP SYN Cookie support
  * A few optimisations
  * Bug-fix
* **v5.10** (LTS): _Send over multiple subflows at the same time and support more MPTCPv1 spec_
  * Multiple xmit: possibility to send data over multiple subflows
  * ADD_ADDR support with echo-bit
  * REMOVE_ADDR support
  * A few optimisations
  * Bug-fix
* **v5.11**: _Performances and support more MPTCPv1 spec_
  * Refines receive buffer autotuning
  * Improves GRO and RX coalescing with MPTCP skbs
  * Improve multiple xmit streams support
  * MP_ADD_ADDR v6 support
  * Sending MP_ADD_ADDR port support
  * Incoming MP_FAST_CLOSE support
  * A few optimisations
  * Bug-fix
* **v5.12**: _Good performances, PM events and support more MPTCPv1 spec_
  * Accepting MP_JOIN to another port (after having sent an ADD_ADDR with this port) support
  * MP_PRIO support
  * Per connection netlink PM events
  * "Delegated actions" framework to improve communications between MPTCP socket and subflows
  * Support IPv4-mapped in IPv6 for additional subflows
  * Performances improvement
  * A few optimisations
  * Bug-fix
* **v5.13**: _Supporting more options and items from the protocol_
  * Outgoing MP_FAST_CLOSE support
  * MP_TCPRST support
  * RM_ADDR: addresses' list support
  * Switch to next available address when a subflow creation fails
  * Support removing subflows with ID 0
  * New MIB counters: active MPC, token creation fallback
  * socket options:
    * only admit explicitly supported ones
    * support new ones: SO_KEEPALIVE, SO_PRIORITY, SO_RCV/SNDBUFF, SO_BINDTODEVICE/IFINDEX, SO_LINGER, SO_MARK, SO_INCOMING_CPU, SO_DEBUG, TCP_CONGESTION and TCP_INFO (`TCP_KEEPIDLE`, `TCP_KEEPINTVL`, `TCP_KEEPCNT` have been added in backports)
  * debug: new tracepoints support
  * Retransmit DATA_FIN support
  * MSG_TRUNC and MSG_PEEK support
  * A few optimisations/cleanup
  * Bug-fix
* **v5.14**: _Supporting more options and items from the protocol_
  * Checksum support
  * MP_CAPABLE C flag support
  * Receive path cmsg support (e.g. timestamp)
  * MIB counters for invalid mapping
  * A few optimisations/cleanup (that might affect perfs)
  * Bug-fix
* **v5.15** (LTS): _Supporting more options and usability improvements_
  * MP_FAIL support (without TCP fallback / infinite mapping)
  * Packet scheduler improvements (especially with backup subflows)
  * Full mesh path management support
  * Refactoring of ADD_ADDR and ECHO handling
  * Memory and execution optimisation of option header transmit and receive
  * Bug-fix and small optimisations
* **v5.16**: _Supporting more socket options_
  * Support for `MPTCP_INFO` socket option (similar to `TCP_INFO`) on the `SOL_MPTCP` (`284`) level + `MPTCP_TCPINFO` and `MPTCP_SUBFLOW_ADDRS` to get info per subflow
  * Default max additional subflows for the in-kernel PM is now set to 2
  * Batch SNMP operations
  * Bug-fix and optimisations
* **v5.17**: _Even more socket options_
  * Support for new `ioctls`: `SIOCINQ`, `OUTQ`, and `OUTQNSD`
  * Support for new socket options: `IP_TOS`, `IP_FREEBIND`, `IPV6_FREEBIND`, `IP_TRANSPARENT`, `IPV6_TRANSPARENT`, `TCP_CORK` and `TCP_NODELAY`
  * Support for `cmsgs`: `TCP_INQ`
  * PM: Support changing the "backup" bit via Netlink (`ip mptcp`)
  * PM: Do not block subflows creation on errors
  * Packet scheduler improvement with better HoL-blocking estimation improving the stability
  * Support sending `MP_FASTCLOSE` option (quick shutdown of the full MPTCP connection, similar to TCP RST in regular TCP)
  * Bug-fix and optimisations
* **v5.18**: _Stabilisation_
  * Support dynamic change of the Fullmesh PM flag
  * Support for new socket options: `SNDTIMEO`
  * Code cleanup:
    * Clarify when MPTCP options can be used together
    * _Constify_ a bunch of helpers
    * Make some OPS structure Read-Only
  * Add MIBs for `MP_FASTCLOSE` and `MP_RST`
  * Add tracepoint in `mptcp_sendmsg_frag()`
  * Restricts RM_ADDR generation to previously explicitly announced ones
  * Send ADD_ADDR echo before creating subflows
* **v5.19**: _Userspace control and fallbacks_
  * Support for MPTCP path manager in user space
  * Add MPTCP support for fallback to regular TCP for connections that have never connected additional subflows or transmitted out-of-sequence data (partial support for RFC8684 fallback)
  * Fallback or reset MPTCP connections in case of checksum issues (`MP_FAIL` and `infinite mapping` support)
  * Avoid races in MPTCP-level window tracking, stabilize and improve throughput
  * Make 'ss -Ml' show MPTCP listen sockets
  * BPF: Add BPF access to `mptcp_sock` structures and their metadata
* **v6.0**: _Initial subflow as Backup and memory optimisations_
  * Support changes to initial subflow priority (set the initial subflow as `backup`)
  * Refactor the forward memory allocation to better cope with memory pressure with many open sockets, moving from a per socket cache to a per-CPU one
* **v6.1** (LTS): _User namespace and TFO sender support, send MP_FASTCLOSE like TCP RST_
  * Allow privileged Netlink operations from user namespaces
  * `TCP_FASTOPEN_CONNECT` support for a client to initiate MPTCP + TFO connections (data in the SYN). Note that the server support is still being developed
  * `MP_FASTCLOSE` are being sent in case of errors (equivalent to TCP RESET) and in more edge scenarios to mimic TCP behaviour
* **v6.2**: _TFO receiver support_
  * TFO receiver support
  * `MSG_FASTOPEN`'s `sendmsg()` flag support
  * Support of more socket options: `TCP_FASTOPEN`, `TCP_FASTOPEN_KEY`, `TCP_FASTOPEN_NO_COOKIE`
  * Cleaner messages in case of error when creating endpoint
  * Add Path Manager "listener" Netlink events for the userspace path manager
* **v6.3**: _ProcFS info and mix v4/v6 subflows_
  * Add statistics for MPTCP sockets in use in `/proc/net/protocols`
  * Path-Manager: in-kernel: allow using mixed IPv4 and IPv6 addresses
  * Some clean-up and small improvements (MPTCP and selftests)
* **v6.4**: _Improvement around the reception of connection requests_
  * Refactoring around the reception of MPC/MPJ connection requests
  * `getsockopt(SOL_MPTCP, MPTCP_INFO)` and Netlink (`ss -M`): do not fill info not used by the PM in used
  * Move first subflow allocation at MPC access time
* **v6.5**: _More exposed info_
  * LSM/SELinux: correctly inherit labels on MPTCP subflows
  * New ADD_ADDR (+ echo) transmission MIB counters
  * New aggregated data counters exposed via Netlink and `getsockopt(SOL_MPTCP, MPTCP_INFO)`
  * New `getsockopt(SOL_MPTCP, MPTCP_FULL_INFO)` aggregating MPTCP and subflows info (with ID)
  * Some clean-up and small improvements (MPTCP and selftests + support of old kernels)
* **v6.6**: _Forcing using MPTCP with BPF_
  * Allow forcing using MPTCP with BPF ([example](https://git.kernel.org/bpf/bpf-next/c/ddba122428a7))
  * Refactoring to get rid of `msk->subflow`
  * Preparation for future extension of the packet scheduler
  * Some improvements in the selftests: TAP for subtests, uniformity, colours
* **v6.7**: _MPTCP YNL and packet scheduler improvements_
  * Convert Netlink code to use YAML spec for better API validation and documentation, see [YNL](https://docs.kernel.org/userspace-api/netlink/intro-specs.html)
  * New sysctl for make after break timeout: `net.mptcp.close_timeout`
  * Support `SO_RCVLOWAT` socket option (instead of ignoring it)
  * Ignore `net.ipv4.tcp_notsent_lowat` at subflow level not to foul the packet scheduler
  * Reduce overhead on transmit part
  * Refactor sndbuf auto-tuning to improve the situation when being limited by the sent buffer
  * Some clean-up in MPTCP code and selftests
* **v6.8**: _New counters_
  * New `MPTCP_INFO` and Netlink (`ss -M`) counter: `subflows_total`, taking into account the initial subflow (compared to `subflows` which only looks at additional subflows)
  * New _Current Established_ (`CurrEstab`) MPTCP MIB counter, showing the current number of established MPTCP connections, visible with `nstat` for example.
  * Support `IP_LOCAL_PORT_RANGE` and `IP_BIND_ADDRESS_NO_PORT` socket options.
  * Some code refactoring and sharing resources in selftests scripts.
* **v6.9**: _`TCP_NOTSENT_LOWAT`, new Netlink commands, selftests_
  * Support `TCP_NOTSENT_LOWAT` socket option.
  * Userspace Path-Manager: support new `dump addrs` and `get addr` Netlink commands
  * Some improvements in the selftests: colours, less duplicated code, shellcheck compliant, uniformity
  * Debug: check the protocol in `(mp)tcp_sk()` with `DEBUG_NET`, annotate lockless accesses, clean-ups
  * Improved CI support: BPF, KVM support, ShellCheck, notifications.
* **v6.10**: _New info, sockopt, tracing_
  * "Last time" info in `getsockopt(SOL_MPTCP, MPTCP_INFO)` and Netlink Diag (`ss -M`)
  * `getsockopt(SOL_TCP, TCP_IS_MPTCP)` to check for MPTCP fallback to TCP
  * Optimisation if `getsockopt(SOL_MPTCP, MPTCP_INFO)` is used with no buffer (`optlen == 0`)
  * `net.mptcp.available_schedulers` new sysctl knob
  * Possibility to trace reset reasons
  * Some improvements in the selftests: less duplicated code, options to use IPRoute2 for all tests
  * Improved CI support: Virtme NG, [Tracking regressions](https://ci-results.mptcp.dev/flakes.html)
  * Dev tools: CLang and VSCode support in [MPTCP Upstream Virtme Docker](https://github.com/multipath-tcp/mptcp-upstream-virtme-docker).
* **v6.11**: _Fixes_
  * Mainly some fixes that have been / are being backported to stable versions.
  * Some small improvements to reduce duplicated code
* **v6.12**: _Cache Fallback_
  * Fallback to TCP in case of MPTCP blackhole
  * Cache the info about the blackholes, to directly fallback to TCP for 1h+, see [`blackhole_timeout` sysctl](https://docs.kernel.org/next/networking/mptcp-sysctl.html)
  * New MIB counters for sent `MP_JOIN`
  * CI: [Code coverage](https://ci-results.mptcp.dev/lcov/)
* **v6.13**: _Notif on non-stale subflows, more lockless operations_
  * Send ACK notifications (addresses and priority) on non-stale subflows
  * In case of missing DSS, tell the other peer there was a "middlebox interference" in the RST
  * Switch to a lockless way to list packet schedulers and to dump MPTCP endpoints
  * BPF selftests ([1](https://github.com/multipath-tcp/mptcp_net-next/commit/83752e12896a) [2](https://github.com/multipath-tcp/mptcp_net-next/commit/cd19b885106e)) to show how to set socket options per subflow
* **v6.14**: _Control SYN + MPC retransmissions_
  * New [`syn_retrans_before_tcp_fallback` sysctl](https://docs.kernel.org/next/networking/mptcp-sysctl.html) to control the number of SYN + `MP_CAPABLE` retransmissions before falling back to TCP.
  * Selftests: more stats info in case of errors.
  * PM: preparation work to make it more modular
* **v6.15**: _Single subflow optimisation + prepare PM extension_
  * Optimise MPTCP performance in single subflow mode by ~29%.
  * Expose TCP ULP diagnostic info (MPTCP subflows) to non-admin users.
  * PM: a lot of cleanups and preparation work (e.g. new `pm_kernel.c` file) to allow future extensions
  * PM: `net.mptcp.path_manager` (and `net.mptcp.available_path_managers`) Sysctl knob deprecates `net.mptcp.pm_type`
  * Misc small optimisations and code coverage
* **v6.16**: _Prep work and code coverage_
  * New `MPJoinRejected` MIB counters
  * Preparation work for future PM and Sched written in BPF
  * Improved [code coverage](https://ci-results.mptcp.dev/lcov/export/index.html)
* **v6.17**: `TCP_MAXSEG`
  * Support `TCP_MAXSEG` socket option.
  * More TCP fallbacks MIB counters
* **v6.18**: _perf, PM, `ADD_ADDR` retransmissions, `laminar`_
  * perf: record subflows in RPS table for effective aRFS
  * perf: receive buffer auto-tuning improvement
  * PM: adaptive `ADD_ADDR` retransmission timeout: depending on the connection's RTT, instead of 2 min by default
  * PM: in-kernel: add `laminar` endpoints to use them in reaction to `ADD_ADDR`, but only once.
  * PM: only add `server-side` attribute when it is the case in the Netlink notifications in case of new (fully-established) connections
  * tests: validating more `FALLBACK` cases
  * CI: accelerate builds by splitting `mptcp_join` tests
  * internal: use HMAC-SHA256 library instead of open-coded HMAC
  * internal: many confusing in-kernel PM specific variables have been renamed
  * (usable client side with C-flag for the in-kernel PM, and announce when this flag is set in the Netlink notifications: backported to stable versions)
* **v6.19**: _backlog for RX packet processing_
  * Make MPTCP use Rx backlog processing. This lowers the lock pressure, improving the Rx performance.
  * `memcg` accounting for passive sockets
  * Netlink counters: new fullmesh endpoints counter per connection
  * selftests: cache counters & better stats in case of issues
* **v7.0**: _`splice()` improvements_
  * `splice()` perf improvements
  * New `mptcp_rcvbuf_grow` tracepoint
  * Prepare future receive buffer improvements 
  * support `.read_sock` interface, for future in-kernel extensions
* **v7.1**: _improve recvbuf sizing + `MSG_EOR`_
  * Improve dynamic recveive buffer sizing in MPTCP, especially in low latency networks, to limit burstiness and avoid buffer size drifting up
  * Support `send(..., MSG_EOR)` in MPTCP to flush a segment as quickly as possible
* **v7.2**: _PM: increase limits + send `ADD_ADDRv6` + port_
  * PM: in-kernel: increase all limits to 64 and endpoints to 255 to be able to create more than 8 subflows per connection
  * PM: allow sending `ADD_ADDR` with an IPv6 address and a port by disabling TCP Timestamps on this packet, if used
  * PM: various cleanups to improve the code
* **v7.3**: _OoO queue pruning_
  * Out-of-Order queue pruning: in case of extreme memory pressure
  * Honour `tcp_rto_min_us` and `tcp_rto_max_ms` sysctl knobs for MPTCP level retransmissions
  * More MIB counters for MPTCP RST cases
  * [`mptcpify`](https://github.com/multipath-tcp/mptcp_net-next/blob/export/tools/testing/selftests/bpf/progs/mptcpify.c): support socket type flags.
* **v7.4**: _TODO_
  * [WIP](https://github.com/orgs/multipath-tcp/projects/22)


## Resources

* Mailing list: [mptcp@lists.linux.dev](mailto:mptcp@lists.linux.dev) (**plain text only**):
  * Anyone may view the [archives](https://lore.kernel.org/mptcp)
  * Subscribe by sending an empty email **in plain text** to [mptcp+subscribe@lists.linux.dev](mailto:mptcp+subscribe@lists.linux.dev)
* Repositories: https://github.com/multipath-tcp/mptcp_net-next.git, see the different [[Git Branches]]
* Issues are logged on [Github](https://github.com/multipath-tcp/mptcp_net-next/issues)
* IRC: `#mptcp` on irc.libera.chat. For more details about sub-channels: [[IRC]]
* [[Patchwork]]
* [[Status]] (with the Roadmap)
* [[Testing]]
* [[Meetings]]
* [[CI]]
* [[Patch prefixes]]


Please visit our [website](https://www.mptcp.dev) for more details about MPTCP, a FAQ, and more.