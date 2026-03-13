# MPTCP Linux Testing

The MPTCP Linux community uses three main tools for test purposes: kselftest, syzkaller, and packetdrill.

For kernel development, we recommend using the [MPTCP Virtme Docker image](https://github.com/multipath-tcp/mptcp-upstream-virtme-docker)

## kselftest

A set of test scripts and associated programs are included in the kernel source tree: [tools/testing/selftests/net/mptcp](https://github.com/multipath-tcp/mptcp_net-next/tree/export/tools/testing/selftests/net/mptcp)

Make sure the kernel you build for use with these tests is built with the config options listed in [tools/testing/selftests/net/mptcp/config](https://github.com/multipath-tcp/mptcp_net-next/tree/export/tools/testing/selftests/net/mptcp/config).

To build and run the tests:

```bash
$ cd $KERNELGITREPO
$ cd tools/testing/selftests/net/mptcp/
$ make
$ sudo ./mptcp_connect.sh
$ sudo ./mptcp_join.sh
$ sudo ... # and so on for each .sh file in that directory
```

Note that a docker image can be used to prepare a dev environment ready to run tests and more. For more details, see [here](https://github.com/multipath-tcp/mptcp-upstream-virtme-docker).

## syzkaller

[syzkaller](https://github.com/google/syzkaller/) is a kernel fuzzing tool for Linux and other kernels. Refer to the [syzkaller Linux setup instructions](https://github.com/google/syzkaller/blob/master/docs/linux/setup.md).

The syzkaller project has a [list of kernel config options](https://github.com/google/syzkaller/blob/master/docs/linux/setup.md) that allow syzkaller to work best. Some options may slow down the test kernel quite a bit, if performance is an issue you might experiment with removing some of the debugging options in the "the more the better" section.

Here's a bash script that will generate an MPTCP / syzkaller kernel config with all relevant options enabled:

```bash
#!/bin/bash

make defconfig
make kvm_guest.config

scripts/config --enable CONFIG_MPTCP

scripts/config --enable CONFIG_IPV6
scripts/config --enable CONFIG_MPTCP_IPV6
scripts/config --enable CONFIG_INET_DIAG
scripts/config --enable CONFIG_INET_MPTCP_DIAG
scripts/config --enable CONFIG_VETH
scripts/config --enable CONFIG_NET_SCH_NETEM
scripts/config --enable CONFIG_NETFILTER
scripts/config --enable CONFIG_NETFILTER_ADVANCED
scripts/config --enable CONFIG_NETFILTER_NETLINK
scripts/config --enable CONFIG_NF_TABLES
scripts/config --enable CONFIG_NFT_COUNTER
scripts/config --enable CONFIG_NFT_COMPAT
scripts/config --enable CONFIG_NETFILTER_XTABLES
scripts/config --enable CONFIG_NETFILTER_XT_MATCH_BPF
scripts/config --enable CONFIG_NF_TABLES_IPV4
scripts/config --enable CONFIG_NF_TABLES_IPV6

scripts/config --enable CONFIG_NETLINK_DIAG
scripts/config --enable CONFIG_FUSE_FS
scripts/config --enable CONFIG_DYNAMIC_DEBUG
scripts/config --enable CONFIG_BTF
scripts/config --enable CONFIG_NET_NS_REFCNT_TRACKER

#from syzkaller kernel_configs.md
scripts/config --enable CONFIG_KCOV
scripts/config --enable CONFIG_KCOV_INSTRUMENT_ALL
scripts/config --enable CONFIG_KCOV_ENABLE_COMPARISONS
scripts/config --enable CONFIG_DEBUG_FS

scripts/config --enable CONFIG_DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT

scripts/config --enable CONFIG_KALLSYMS
scripts/config --enable CONFIG_KALLSYMS_ALL

scripts/config --enable CONFIG_NAMESPACES
scripts/config --enable CONFIG_UTS_NS
scripts/config --enable CONFIG_IPC_NS
scripts/config --enable CONFIG_PID_NS
scripts/config --enable CONFIG_NET_NS
scripts/config --enable CONFIG_CGROUP_PIDS
scripts/config --enable CONFIG_MEMCG

scripts/config --enable CONFIG_USER_NS

scripts/config --disable CONFIG_RANDOMIZE_BASE

scripts/config --enable CONFIG_CMDLINE_BOOL
scripts/config --set-str CONFIG_CMDLINE "net.ifnames=0"

scripts/config --enable CONFIG_CONFIGFS_FS
scripts/config --enable CONFIG_SECURITYFS

scripts/config --set-val CONFIG_DEFAULT_HUNG_TASK_TIMEOUT 140
scripts/config --set-val CONFIG_RCU_CPU_STALL_TIMEOUT 100
scripts/config --enable CONFIG_SOFTLOCKUP_DETECTOR
scripts/config --enable CONFIG_HARDLOCKUP_DETECTOR
scripts/config --enable CONFIG_BOOTPARAM_HARDLOCKUP_PANIC
scripts/config --enable CONFIG_BOOTPARAM_SOFTLOCKUP_PANIC
scripts/config --enable CONFIG_DETECT_HUNG_TASK
scripts/config --enable CONFIG_WQ_WATCHDOG

scripts/config --enable CONFIG_TUN
scripts/config --enable CONFIG_TAP

make olddefconfig
```

More details in [syzkaller doc](https://github.com/google/syzkaller/blob/master/docs/linux/kernel_configs.md).

The best is to use the above config for a bit of time, to build up the corpus.

Then you can add `KASAN`:

```
scripts/config --enable CONFIG_KASAN
scripts/config --enable CONFIG_KASAN_INLINE

make olddefconfig
```

Then when the KASAN-kernel stops finding interesting things, progressively add one of these, then a mix:

```
scripts/config --enable CONFIG_DEBUG_KMEMLEAK

make olddefconfig
```

```
scripts/config --enable CONFIG_FAULT_INJECTION
scripts/config --enable CONFIG_FAULT_INJECTION_DEBUG_FS
scripts/config --enable CONFIG_FAULT_INJECTION_USERCOPY
scripts/config --enable CONFIG_FAILSLAB
scripts/config --enable CONFIG_FAIL_PAGE_ALLOC
scripts/config --enable CONFIG_FAIL_MAKE_REQUEST
scripts/config --enable CONFIG_FAIL_IO_TIMEOUT
scripts/config --enable CONFIG_FAIL_FUTEX

make olddefconfig
```

```
scripts/config --enable CONFIG_LOCKDEP
scripts/config --enable CONFIG_PROVE_LOCKING
scripts/config --enable CONFIG_DEBUG_ATOMIC_SLEEP
scripts/config --enable CONFIG_PROVE_RCU
scripts/config --enable CONFIG_DEBUG_VM
scripts/config --enable CONFIG_FORTIFY_SOURCE
scripts/config --enable CONFIG_HARDENED_USERCOPY
scripts/config --enable CONFIG_LOCKUP_DETECTOR

make olddefconfig
```

```
./scripts/config -d CONFIG_KASAN
./scripts/config -e CONFIG_KCSAN

make olddefconfig
```

```
./scripts/config -d CONFIG_KASAN
./scripts/config -e CONFIG_KMSAN

LLVM=1 LLVM_IAS=1 CC=clang ARCH="$(uname -m)" make olddefconfig
```

```
scripts/config --enable CONFIG_PREEMPT

make olddefconfig
```

Before running syzkaller you will need to create a config file. Here is a `config.cfg` template, with some exclusions for system calls that can consume significant test time but are not relevant for MPTCP. Be sure to substitute the directory names as needed for your system anywhere you see `$ENVIRONMENT_VARIABLE-style` names (except the `enable_syscalls` list). You can also increase the vm count variable depending on your available CPU cores and memory.

```json
{
        "target": "linux/amd64",
        "http": "127.0.0.1:56741",
        "workdir": "/home/$USER/gopath/src/github.com/google/syzkaller/$YOUR_WORK_DIR",
        "kernel_obj": "$YOUR_BUILD_DIR",
        "kernel_src": "$YOUR_SRC_DIR",
        "image": "$YOUR_SYZ_IMAGE_DIR/trixie.img",
        "sshkey": "$YOUR_SYZ_IMAGE_DIR/trixie.id_rsa",
        "syzkaller": "/home/$USER/gopath/src/github.com/google/syzkaller",
	# "enable_syscalls": ["sendfile", "socket", "socketpair", "accept", "accept4", "bind", "connect", "sendto", "recvfrom", "getsockname", "getpeername", "listen", "setsockopt", "getsockopt","syz_emit_ethernet", "syz_extract_tcp_res", "ioctl", "sendmsg", "sendmmsg", "recvmsg", "recvmmsg", "shutdown", "splice", "pipe", "close", "clone", "fcntl", "writev", "poll", "select", "epoll_ctl", "epoll_wait", "epoll_create", "epoll_create1", "epoll_pwait", "syz_genetlink_get_family_id", "syz_init_net_socket", "openat", "syz_open_dev"],
	"enable_syscalls": [
		"accept", "accept4", "bind", "close", "connect", "epoll_create",
		"epoll_create1", "epoll_ctl", "epoll_pwait", "epoll_wait",
		"getpeername", "getsockname", "getsockopt", "ioctl", "listen",
		"mmap", "poll", "ppoll", "pread64", "preadv", "pselect6",
		"pwrite64", "pwritev", "read", "readv", "recvfrom", "recvmmsg",
		"recvmsg", "select", "sendfile", "sendmmsg", "sendmsg", "sendto",
		"setsockopt", "shutdown", "socket", "socketpair", "splice",
		"vmsplice", "write", "writev", "tee", "bpf", "getpid",
		"getgid", "getuid", "gettid", "unshare", "pipe",
		"syz_emit_ethernet", "syz_extract_tcp_res",
		"syz_genetlink_get_family_id", "syz_init_net_socket",
		"mkdirat$cgroup*", "openat$cgroup*", "write$cgroup*",
		"clock_gettime", "bpf", "syz_open_procfs$namespace",
		"nanosleep", "openat$tcp*"
		# "openat$tun", "openat$ppp", "openat$nci", "openat$6lowpan*",
		# "openat$pidfd", "openat$rfkill",
		# "ioctl$IOCTL_GET_NCIDEV_IDX", "syz_80211_*"
	],
	"experimental": {
		"focus_areas": [ {"filter": {"files": ["^net/mptcp"]}, "weight": 10.0} ]
	},
	"procs": 8,
        "type": "qemu",
        "vm": {
                "count": 12,
                "kernel": "$YOUR_BUILD_DIR/arch/x86/boot/bzImage",
                "cpu": 2,
                "mem": 3072
        }
}
```

(feel free to change the number of `procs`, vm `count`, `cpu` and `mem`)

In addition to the syzkaller configuration, your system will need to have QEMU installed. Before running syzkaller the first time, you will need to create a vm image with the `create-image.sh` tool that's part of syzkaller and is mentioned in the [VM setup](https://github.com/google/syzkaller/blob/master/docs/linux/setup.md#vm-setup) section of the syzkaller docs. That script depends on the `debootstrap` tool, which is available on many Linux distros (Debian-based or not).

Once you have golang, syzkaller, your config, the VM image, and your kernel build all in place, you run syzkaller with:

```bash
$ cd $SYZPATH
$ bin/syz-manager -config config.cfg
```

syzkaller can generate reproducer programs. Sometimes these reproducers are included in MPTCP bug reports. See the [syzkaller "reproducing crashes" docs](https://github.com/google/syzkaller/blob/master/docs/reproducing_crashes.md) for information about running these.

When multiple machines can run syzkaller in parallel (using different KConfig), it is interesting to use [`syz-hub`](https://github.com/google/syzkaller/blob/master/docs/hub.md) to share info.

## packetdrill

The MPTCP project has a [MPTCP fork of packetdrill](https://github.com/multipath-tcp/packetdrill). That github project page has instructions for building packetdrill. To run the MPTCP tests, use:

```bash
$ cd $PACKETDRILL_WORKING_DIR/gtests/net
$ sudo ./packetdrill/run_all.py -vslS mptcp/
```

Note that a docker image can be used to prepare a dev environment ready to run tests and more. For more details, see [here](https://github.com/multipath-tcp/mptcp-upstream-virtme-docker).

## Decoding a stacktrace

In some cases, the kernel will print a stacktrace -- you should see `Call Trace:` in the middle in the kernel logs. Running the [`decode_stacktrace.sh`](https://github.com/multipath-tcp/mptcp_net-next/blob/export/scripts/decode_stacktrace.sh) script will resolve addresses, and improve the output:

```shell
./scripts/decode_stacktrace.sh /PATH/TO/vmlinux /PATH/TO/kernel-source-dir
```

This [script](https://github.com/multipath-tcp/mptcp_net-next/blob/export/scripts/decode_stacktrace.sh) is not specific to MPTCP, you can find more examples on how to use it elsewhere on the Internet.

The `vmlinux` image had to be built with debugging info. If the kernel was installed via a package manager -- e.g. default installation on most GNU/Linux distribution like Debian, Ubuntu, RHEL, Fedora, CentOS, etc. -- you probably need to install an extra package like `linux-image-$(uname -r)-dbgsym`, `kernel-(...)-debug` or `kernel-(...)-dbg`. Refer to you distribution's documentation to find out what to do in your case.

If you compiled your kernel yourself, you can get more details [there](https://stackoverflow.com/a/72732926) for example.

If you use the [docker image](https://github.com/multipath-tcp/mptcp-upstream-virtme-docker), the stacktrace is automatically decoded in "auto" mode. In manual mode, you can use:

```shell
cd <kernel source dir>
cat stacktrace.txt | ./scripts/decode_stacktrace.sh .virtme/build/vmlinux $PWD .virtme/build/.virtme_mods
```

## Launch a syzrepro

Get syzkaller ready: (more details [here](https://github.com/google/syzkaller/blob/master/docs/linux/setup.md))

```
cd <Workspace>
git clone git@github.com:google/syzkaller.git
cd syzkaller
make
```

Launch `syz-execprog` (adapt the links, the timeout, the number of CPUs, and the path to syzkaller on your host):

```shell
cd <kernel source code>
mkdir -p patches
curl -o patches/MY_ISSUE.config <CONFIG_LINK>
curl -o patches/MY_ISSUE.syz <SYZ REPRO LINK>
echo "cd /opt/syzkaller/bin/linux_amd64/ &&
      timeout 30m ./syz-execprog -repeat=0 -procs=\$((\$(nproc) * 4)) \
      $PWD/patches/MY_ISSUE.syz" > .virtme-exec-run

docker run -v "${PWD}:${PWD}:rw" -w "${PWD}" \
      -e INPUT_CPUS=14 \
      -v "/PATH/TO/SYZKALLER:/opt/syzkaller:rw" \
      -v "${PWD}/.home:/root:rw" --rm \
      -it --privileged --pull always \
      mptcp/mptcp-upstream-virtme-docker:latest \
      auto-debug patches/MY_ISSUE.config
```