When looking at [[Patchwork]], it is no always clear to distinct if the patch is for MPTCP tree ("internal review") for -net or for -net-next or for netdev ML directly.

We are then using different tags:

* `[PATCH mptcp-next]`: for net-next (now or later):
  * If it has a `Fixes:` tag, it will be applied in the "_fixes for net-next_" section
  * If not in "_new feature for net-next_" section
  * except if there are specific instructions in the comments
* `[PATCH mptcp-net]`: for net (ASAP):
  * to be applied in "_fixes for net_" section, at the bottom of the tree
  * except if there are specific instructions in the comments
* `[PATCH net-next]`: sent to netdev ML for net-next and MPTCP ML is in CC
  * [[Patchwork]] status can be `Deferred`.
* `[PATCH net]`: sent to netdev ML for -net and MPTCP ML is in CC
  * [[Patchwork]] status can be `Deferred`.

> [!IMPORTANT]
> With the `mptcp-ne(x)t` prefixes, **DON'T** cc the Netdev mailing list and net maintainers, **ONLY** the MPTCP mailing list.

Please try to think about that ;-)