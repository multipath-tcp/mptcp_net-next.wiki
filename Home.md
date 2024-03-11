# Linux MPTCP Upstream Project

<p align="center">
  <img src="https://user-images.githubusercontent.com/768677/219029765-c7ae363d-034f-4755-a7b0-543a4ea4debf.svg" alt="Tux MPTCP logo"/>
</p>

## Overview

The goal of this community is to develop, maintain, and improve the Multipath TCP (MPTCP) protocol (v1 / [RFC 8684](https://www.rfc-editor.org/rfc/rfc8684.html)) in the upstream Linux kernel.

Programs that were built to use TCP will still use the TCP connections when running on an MPTCP-enabled kernel unless the programmer/user/admin opts-in to using Multipath TCP. Check the "[How to use MPTCP?](#how-to-use-mptcp)" section below for details on how pre-compiled or modified programs can use `IPPROTO_MPTCP` sockets.

The [Linux MultiPath TCP Project](https://multipath-tcp.org) also has a MPTCP (v0 / [RFC 6824](https://www.rfc-editor.org/rfc/rfc6824.html)) enabled Linux kernel available, however it was developed "out of tree" with different requirements in mind. Additional details are in the [Upstream vs out-of-tree implementations](upstream-vs-out-of-tree-implementations) section.

## How to use MPTCP?

Here is a checklist:

- [ ] Use a "recent" kernel with MPTCP support (`grep MPTCP /boot/config-<version>`), see the [[ChangeLog|Home#ChangeLog]] section below. `CONFIG_MPTCP`, `CONFIG_MPTCP_IPV6`, and `CONFIG_INET_MPTCP_DIAG` are enabled in many current Linux distributions.
- [ ] Confirm that MPTCP is enabled: `sysctl net.mptcp.enabled`
- [ ] Your app should create sockets with `IPPROTO_MPTCP` as the proto: (`socket(AF_INET, SOCK_STREAM, IPPROTO_MPTCP);`). Legacy apps can be forced to create and use MPTCP sockets instead of TCP ones via the `mptcpize` command bundled with the [mptcpd](https://intel.github.io/mptcpd/) daemon. There are also additional older workarounds available([1](https://github.com/pabeni/mptcp-tools/tree/master/use_mptcp) - [2](https://developers.redhat.com/blog/2020/08/19/multipath-tcp-on-red-hat-enterprise-linux-8-3-from-0-to-1-subflows/))
- [ ] Configure the routing rules to use multiple subflows from multiple interfaces: [Configure Routing](https://multipath-tcp.org/pmwiki.php/Users/ConfigureRouting)
- [ ] Configure the path manager using `ip mptcp` or [mptcpd](https://intel.github.io/mptcpd/) on both the client and server, e.g.
```
ip mptcp limits set subflow 2 add_addr_accepted 2
ip mptcp endpoint add <ip> dev <iface> <subflow|signal>
```
  - Kernels v5.16 and later have default limits that will establish multiple subflows if additional network interfaces are available locally or advertised by a peer. Older kernels will default to use single subflow connections.

A small example/tutorial is available [here](https://www.tessares.net/mptcp-proxy-setup-at-home-easier-now/)

Please also *DO NOT* use multipath-tcp.org nor amiusingmptcp.de to check that you have MPTCP working: these services only support the v0 of the protocol while the upstream version only supports the v1, and the two are not compatible.
Please use tools like `tcpdump` and `wireshark`, or check counters with `nstat` or directly in `/proc/net/netstat`.


## Talks and Articles

In English:

* [Multipath TCP on RHEL 8: From one to many subflows](https://developers.redhat.com/articles/2021/10/20/multipath-tcp-rhel-8-one-many-subflows) (blog)
* [FOSDEM 2023 (February 2023)](https://fosdem.org/2023/schedule/event/mptcp_upstream/) (video)
* [Linux Plumbers Conference (LPC) Networking Track (September 2022)](https://lpc.events/event/16/contributions/1354/) (video)
* [Netdev 0x14 (August 2020)](https://netdevconf.info/0x14/session.html?talk-using-upstream-MPTCP-in-linux-systems) (video)
* [Multipath TCP on Red Hat Enterprise Linux 8.3, From 0 to 1 subflows (August 2020)](https://developers.redhat.com/blog/2020/08/19/multipath-tcp-on-red-hat-enterprise-linux-8-3-from-0-to-1-subflows/) (blog)
* [Linux Plumbers Conference (LPC) Networking Track (September 2019)](https://linuxplumbersconf.org/event/4/contributions/435/) (video)
* [Netdev 0x12 (July 2018)](https://www.netdevconf.org/0x12/session.html?how-hard-can-it-be-adding-multipath-tcp-to-the-upstream-kernel) (video)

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
    * support new ones: SO_KEEPALIVE, SO_PRIORITY, SO_RCV/SNDBUFF, SO_BINDTODEVICE/IFINDEX, SO_LINGER, SO_MARK, SO_INCOMING_CPU, SO_DEBUG, TCP_CONGESTION and TCP_INFO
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
  * Memory and execution optimization of option header transmit and receive
  * Bug-fix and small optimisations
* **v5.16**: _Supporting more socket options_
  * Support for `MPTCP_INFO` socket option (similar to `TCP_INFO`)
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
    * _Constify_ a bunch of of helpers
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
  * BPF: Add BPF access to `mptcp_sock` structures and their meta data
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
  * Path-Manager: in-kernel: allow to use mixed IPv4 and IPv6 addresses
  * Some clean-up and small improvements (MPTCP and selftests)
* **v6.4**: _Improvement around the reception of connection requests_
  * Refactoring around the reception of MPC/MPJ connection requests
  * `MPTCP_INFO` and Netlink (`ss -M`): do not fill info not used by the PM in used
  * Move first subflow allocation at MPC access time
* **v6.5**: _More exposed info_
  * LSM/SELinux: correctly inherit labels on MPTCP subflows
  * New ADD_ADDR (+ echo) transmission MIB counters
  * New aggregated data counters exposed via Netlink and `getsockopt(MPTCP_INFO)`
  * New `getsockopt(MPTCP_FULL_INFO)` aggregating MPTCP and subflows info (with ID)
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
  * Refactor sndbuf auto-tuning to improve the situation when being limited by the send buffer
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
* **v6.10**: _TODO_
  * [WIP](https://github.com/orgs/multipath-tcp/projects/8)


## Resources

* Mailing list: mptcp@lists.linux.dev
  * Anyone may view the [archives](https://lore.kernel.org/mptcp)
* Repositories: https://github.com/multipath-tcp/mptcp_net-next.git, see the different [[Git Branches]]
* Issues are logged on [Github](https://github.com/multipath-tcp/mptcp_net-next/issues)
* IRC: `#mptcp` on irc.libera.chat. For more details about sub-channels: [[IRC]]
* [[Patchwork]]
* [[Status]] (with the Roadmap)
* [[Testing]]
* [[Meetings]]
* [[CI]]
* [[Patch prefixes]]


## Upstream vs out-of-tree implementations

There are two different but active Linux kernel projects related MPTCP:
* out-of-tree:
  * URL: https://github.com/multipath-tcp/mptcp
  * It cannot be "upstreamed" to the official Linux kernel as it: there are too many modifications in the TCP stack.
  * It is designed to have very good performance with MPTCP but it has an impact on normal TCP and the maintenance is more complex.
  * This version is used for the server behind http://multipath-tcp.org/
  * MPTCPv0 spec is supported
  * MPTCPv1 spec support is available from the v0.96 version
  * Releases that are synced with older LTS kernels (v5.4 and earlier).
* upstream: (here)
  * URL: https://github.com/multipath-tcp/mptcp_net-next
  * Available since v5.6 in the official Linux kernel (if enabled in the kernel config)
  * It is a new implementation designed to fit with upstream standards.
  * The work is ongoing, please see the [[ChangeLog|Home#ChangeLog]] section above to see what is supported
  * Only MPTCPv1 is supported
  * Note: RHEL8 and later have MPTCP support based on this upstream implementation.

## MPTCPv0 vs MPTCPv1

For the moment, there are also different versions of the protocol: RFC 6824 (MPTCPv0) and RFC 8684 (MPTCPv1).

* MPTCPv0:
  * URL: https://www.rfc-editor.org/rfc/rfc6824.html
  * Supported by the out-of-tree implementation but not the upstream one.
* MPTCPv1:
  * URL: https://www.rfc-editor.org/rfc/rfc8684.html
  * Supported by the upstream version. Supported from the v0.96 version on the out-of-tree kernel.

MPTCPv1 has significant changes that make it incompatible with v0. By design, the upstream version is not compatible with MPTCPv0. That is why `curl http://multipath-tcp.org/` will always say you don't support MPTCP(v0).

Please note that MPTCPv0 and MPTCPv1 are not used to defined the different Linux kernel implementations (out-of-tree vs upstream), it is just the version of the protocol. Please use 'out-of-tree' and 'upstream' if you want to talk about the Linux kernel implementation.

## `curl http://multipath-tcp.org` is reporting I don't have MPTCP supported

```bash
$ curl http://multipath-tcp.org
Nay, Nay, Nay, your have an old computer that does not speak MPTCP. Shame on you!
```

Please see the above sections for more details but the server behind http://multipath-tcp.org is using the out-of-tree the implementation with MPTCPv0 only. It is then not compatible with MPTCPv1 and reporting the error.

It is planned to have a public MPTCP server with the upstream kernel but it is not ready yet.

## Kernel Development environment

The Docker image used by the public CIs can be used to create a basic kernel dev environment.

Download the kernel source code and then run these two commands to download the latest Docker image and run it:

```bash
$ docker pull mptcp/mptcp-upstream-virtme-docker:latest
$ docker run -v "${PWD}:${PWD}:rw" -w "${PWD}" --privileged --rm -it mptcp/mptcp-upstream-virtme-docker:latest <manual-normal | manual-debug | auto-normal | auto-debug | auto-all>
```

For more details: https://github.com/multipath-tcp/mptcp-upstream-virtme-docker

## Under heavy load, high number of retransmissions / dropped packets at the NIX RX queue level

Even if with MPTCP, the subflow processing is done by the TCP stack, the main difference with plain TCP is that this processing does not use the socket backlog and always happens in BH. When the host is under heavy load, BH processing happens in `ksoftirqd` context, and there is some latency between the `ksoftirqd` scheduling and the moment `ksoftirqd` actually runs that. This depends on the process scheduler decisions (and settings).

A way to reduce these retransmissions and avoid the dropped packets at the NIC level is to increase the NIC RX queue. See issue [#253](https://github.com/multipath-tcp/mptcp_net-next/issues/253) for more details.