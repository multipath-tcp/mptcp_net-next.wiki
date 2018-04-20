### Proposed Guidelines

* MPTCP is used when requested by the application, either through an IPPROTO_MPTCP parameter to socket() or by using the new ULP (Upper Layer Protocol) capability.

* Focus on a limited feature set for initial upstreaming:
  - Server use case
  - Baseline functionality
  - Performance optimizations can be deferred
  - Path manager and scheduler customization are deferred

* Avoid adding indirect function calls to fast paths.

* Propose TCP option features in the context of existing code first, and abstraction of TCP options should be figured out later.

* Move away from meta-sockets, treating each subflow more like a regular TCP connection. The overall MPTCP connection is coordinated by an upper layer socket that is distinct from tcp_sock.

* Move functionality to userspace where possible, like tracking ADD_ADDRs received, initiating new subflows, or accepting new subflows.

* Avoid adding locks to coordinate access to data that's shared between subflows. Utilize capabilities like compare-and-swap (cmpxchg), atomics, and RCU to deal with shared data efficiently.
