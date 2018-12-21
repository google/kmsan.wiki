## Trophies

1.  [`tmp.b_page` uninitialized in
    `generic_block_bmap()`](https://lkml.org/lkml/2016/12/22/158)
    *   Writeup:
        https://github.com/google/kmsan/blob/master/kmsan-first-bug-writeup.txt
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/2a527d6858c246db8afc3d576dbcbff0902f933b)
1.  [`strlen()` called on non-terminated string in `bind()` for
    `AF_PACKET`](https://lkml.org/lkml/2017/2/28/270)
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/540e2894f7905538740aaf122bd8e0548e1c34a4)
1.  [too short socket address passed to
    `selinux_socket_bind()`](https://lkml.org/lkml/2017/3/3/524)
    *   Status: reported upstream
1.  [uninitialized `msg.msg_flags` in `recvfrom`
    syscall](https://lkml.org/lkml/2017/3/7/361)
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/9f138fa609c47403374a862a08a41394be53d461)
1.  incorrect input length validation in `nl_fib_input()`
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/c64c0b3cac4c5b8cb093727d2c19743ea3965c0b)
        by Eric Dumazet
1.  [uninitialized `sockc.tsflags` in
    `udpv6_sendmsg()`](https://lkml.org/lkml/2017/3/21/505)
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/d515684d78148884d5fc425ba904c50f03844020)
1.  [incorrect input length validation in
    `packet_getsockopt()`](https://lkml.org/lkml/2017/4/25/628)
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/fd2c83b35752f0a8236b976978ad4658df14a59f)
1.  [incorrect input length validation in `raw_send_hdrinc()`
    and `rawv6_send_hdrinc()`](https://lkml.org/lkml/2017/5/3/351)
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/86f4c90a1c5c1493f07f2d12c1079f5bf01936f2)
1.  [missing check of `nlmsg_parse()` return value in
    `rtnl_fdb_dump()`](https://lkml.org/lkml/2017/5/23/346)
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/0ff50e83b5122e836ca492fefb11656b225ac29c)
1.  [Linux kernel 2.6.0 to 4.12-rc4 infoleak due to a data race in ALSA timer](http://openwall.com/lists/oss-security/2017/06/12/2) ([CVE-2017-1000380](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-1000380))
    *   Status: fixed upstream ([1](https://github.com/torvalds/linux/commit/ba3021b2c79b2fa9114f92790a99deb27a65b728), [2](https://github.com/torvalds/linux/commit/d11662f4f798b50d8c8743f433842c3e40fe3378))
1.  [`strlen()` incorrectly called on user-supplied memory in `dev_set_alias()`](https://lkml.org/lkml/2017/5/31/394)
    *   Status: [fixed
        upstream](https://github.com/torvalds/linux/commit/c28294b941232931fbd714099798eb7aa7e865d7)

1.  [`waitid()` copies uninitialized data to userspace (CVE-2017-14954)](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-14954)
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/6c85501f2fabcfc4fc6ed976543d252c4eaf4be9) by Al Viro
1.  [local infoleak via an `SG_GET_REQUEST_TABLE` ioctl call for `/dev/sg0`](http://www.openwall.com/lists/oss-security/2017/10/09/6) ([CVE-2017-14991](https://cve.mitre.org/cgi-bin/cvename.cgi?name=2017-14991))
    *   Status: [fixed upstream](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=3e0097499839e0fe3af380410eababe5a47c4cf9)
1.  Uninitialized TCP request hash used in `cookie_v[46]_check()`
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/18bcf2907df935981266532e1e0d052aff2e6fae)
1.  `_sctp_walk_params() and _sctp_walk_errors() dereference uninitialized pointers`
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/b1f5bfc27a19f214006b9b4db7b9126df2dfdf5a)
1.  `sctp_v6_to_addr()` compared addresses to uninit data
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/15339e441ec46fbc3bf3486bb1ae4845b0f1bb8d#diff-525010da1ffa389226076f14b694d47d)
1.  `tun_get_user()` accesses uninitialized data if `skb->len` is `0`
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/2580c4c17aee3ad58e9751012bad278dd074ccae)
1.  `sctp_inet6_skb_msgname()` leaks 4 bytes to the userspace
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/7c8a61d9ee1df0fb4747879fa67a99614eb62fec) by Eric W. Biederman
1.  Use of uninitialized memory in `inet_ehash_insert()`
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/d7efc6c11b277d9d80b99b1334a78bfe7d7edf10) by Eric Dumazet
1.  Buffer overflow in `verify_address_len()`
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/06b335cb51af018d5feeff5dd4fd53847ddb675a) by Eric Biggers
1.  Insufficient validation of user provided tunnel names in `vti6_tnl_create()`
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/537b361fbcbcc3cd6fe2bb47069fd292b9256d16) by Eric Dumazet
1.  Information disclosure in `vhost/vhost.c:vhost_new_msg()` (CVE-2018-1118)
    *   Status: [patch in flight](https://lkml.org/lkml/2018/4/27/833)
### Confirmed bug reports by others:
1.  [`deprecated_sysctl_warning()` reads uninit memory](https://lkml.org/lkml/2017/5/24/498)
1.  [`struct sockaddr` length not checked in `llcp_sock_connect()`](https://github.com/torvalds/linux/commit/608c4adfcabab220142ee335a2a003ccd1c0b25b)
1.  [uninitialized default host->id in `nvmf_host_default()`](https://github.com/torvalds/linux/commit/6b018235b4daabae96d855219fae59c3fb8be417)
1. [`KMSAN: uninit-value in pppoe_connect`](https://github.com/torvalds/linux/commit/
1. 