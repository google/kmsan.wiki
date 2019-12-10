## Trophies

### Bugs reported manually:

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
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/e2f586bd83177d22072b275edd4b8b872daba924)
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
1.  Insufficient validation of user provided tunnel names in `vti6_tnl_create()` ([syzbot](https://syzkaller.appspot.com/bug?id=30dffac9601663950bb6b107ad73fad40952d73b))
    *   Status: [fixed upstream](https://github.com/torvalds/linux/commit/537b361fbcbcc3cd6fe2bb47069fd292b9256d16) by Eric Dumazet
1.  Information disclosure in `vhost/vhost.c:vhost_new_msg()` (CVE-2018-1118)
    *   Status: [patch in flight](https://lkml.org/lkml/2018/4/27/833)
### Confirmed bug reports by others:
1.  [`deprecated_sysctl_warning()` reads uninit memory](https://lkml.org/lkml/2017/5/24/498)
1.  [`struct sockaddr` length not checked in `llcp_sock_connect()`](https://github.com/torvalds/linux/commit/608c4adfcabab220142ee335a2a003ccd1c0b25b)
1.  [uninitialized default host->id in `nvmf_host_default()`](https://github.com/torvalds/linux/commit/6b018235b4daabae96d855219fae59c3fb8be417)

### Bugs reported by syzbot (see also https://syzkaller.appspot.com/upstream/fixed?manager=ci-upstream-kmsan-gce)
1. [`KMSAN: uninit-value in inet_csk_bind_conflict`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=3099a52918937ab86ec47038ad80d377ba16c531) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in packet_set_ring`](https://github.com/torvalds/linux/commit/5171b37d959641bbc619781caf62e61f7b940871) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in neigh_dump_info`](https://github.com/torvalds/linux/commit/7dd07c143a4b54d050e748bee4b4b9e94a7b1744) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in iptable_mangle_hook`](https://github.com/torvalds/linux/commit/b855ff827476adbdc2259e9895681d82b7b26065) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in pppoe_connect`](https://github.com/torvalds/linux/commit/a49e2f5d5fb141884452ddb428f551b123d436b5) (fix by Guillaume Nault)
1. [`KMSAN: uninit-value in __skb_try_recv_from_queue`](https://github.com/torvalds/linux/commit/b13dda9f9aa7caceeee61c080c2e544d5f5d85e5) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in memcmp`](https://github.com/torvalds/linux/commit/77d36398d99f2565c0a8d43a86fd520a82e64bb8) (fix by Eric Dumazet) ([duplicate](https://syzkaller.appspot.com/bug?id=088efeac32fdde781038a777a63e436c0d4d7036))
1. [`KMSAN: uninit-value in fib_create_info`](https://github.com/torvalds/linux/commit/b1993a2de12c9e75c35729e2ffbc3a92d50c0d31) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in netlink_sendmsg`](https://github.com/torvalds/linux/commit/6091f09c2f79730d895149bcfe3d66140288cd0e) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in inet6_rtm_delroute`](https://github.com/torvalds/linux/commit/b1993a2de12c9e75c35729e2ffbc3a92d50c0d31) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in fib6_new_table`](https://github.com/torvalds/linux/commit/aa8f8778493c85fff480cdf8b349b1e1dcb5f243) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in ip_route_output_key_hash_rcu`](https://github.com/torvalds/linux/commit/d0ea2b12500543535be3f54e17920fffc9bb45f6) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in sctp_sendmsg`](https://github.com/torvalds/linux/commit/81e98370293afcb58340ce8bd71af7b97f925c26) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in tcp_parse_options`](https://github.com/torvalds/linux/commit/7212303268918b9a203aebeacfdbd83b5e87b20d) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in tipc_node_get_mtu`](https://github.com/torvalds/linux/commit/335b929b28aeb5bfc0698adb21deaf685b2982d1) (fix by Jon Maloy)
1. [`KMSAN: uninit-value in netif_skb_features`](https://github.com/torvalds/linux/commit/7ce2367254e84753bceb07327aaf5c953cfce117) (fix by Toshiaki Makita)
1. [`KMSAN: uninit-value in move_addr_to_user`](https://github.com/torvalds/linux/commit/6780db244d6b1537d139dea0ec8aad10cf9e4adb) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in sctp_do_bind`](https://github.com/torvalds/linux/commit/81e98370293afcb58340ce8bd71af7b97f925c26) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in ip6table_mangle_hook`](https://github.com/torvalds/linux/commit/b855ff827476adbdc2259e9895681d82b7b26065) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in pppol2tp_connect`](https://github.com/torvalds/linux/commit/eb1c28c05894a4b1f6b56c5bf072205e64cfa280) (fix by Guillaume Nault)
1. [`KMSAN: uninit-value in alg_bind`](https://github.com/torvalds/linux/commit/a466856e0b7ab269cdf9461886d007e88ff575b0) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in inet_getpeer`](https://github.com/torvalds/linux/commit/b6a37e5e25414df4b8e9140a5c6f5ee0ec6f3b90) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in put_cmsg`](https://github.com/torvalds/linux/commit/eb80ca476ec11f67a62691a93604b405ffc7d80c) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in rt6_multipath_hash`](https://github.com/torvalds/linux/commit/cea67a2dd6b2419dcc13a39309b9a79a1f773193) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in __sctp_v6_cmp_addr`](https://github.com/torvalds/linux/commit/d625329b06e46bd20baf9ee40847d11982569204) (fix by Xin Long)
1. [`KMSAN: uninit-value in move_addr_to_user`](https://github.com/torvalds/linux/commit/09c8b9718a7af674036643fa2e0dbb2f09aba75e) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in strcmp`](https://github.com/torvalds/linux/commit/94f6a80c0c11828cb7b3d79294459dd8d761ca89) (fix by Ying Xue)
1. [`KMSAN: uninit-value in ebt_stp_mt_check`](https://github.com/torvalds/linux/commit/a4995684a949cc1d28fbf09900c47c34b9427ecf) (fix by Stephen Hemminger)
1. [`KMSAN: uninit-value in ip_vs_lblc_check_expire`](https://github.com/torvalds/linux/commit/8b2ebb6cf064247d60cccbf1750610ac9bb2e672) (fix by Cong Wang)
1. [`KMSAN: uninit-value in rtnetlink_put_metrics`](https://github.com/torvalds/linux/commit/5b5e7a0de2bbf2a1afcd9f49e940010e9fb80d53) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in eth_mac_addr`](https://github.com/torvalds/linux/commit/644c7eebbfd59e72982d11ec6cc7d39af12450ae) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in ebt_stp_mt_check`](https://github.com/torvalds/linux/commit/c568503ef02030f169c9e19204def610a3510918) (fix by Florian Westphal)
1. [`KMSAN: uninit-value in nfqnl_recv_config`](https://github.com/torvalds/linux/commit/ba062ebb2cd561d404e0fba8ee4b3f5ebce7cbfc) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in ip_vs_lblcr_check_expire`](https://github.com/torvalds/linux/commit/3aa1409a7b160f9444945c0df1cb079df82be84e) (fix by Cong Wang)
1. [`KMSAN: uninit-value in _copy_to_iter`](https://github.com/torvalds/linux/commit/670ae9caaca467ea1bfd325cb2a5c98ba87f94ad) CVE-2018-1118 (fix by Kevin Easton)
1. [`KMSAN: kernel-infoleak in vcs_read`](https://github.com/torvalds/linux/commit/21eff69aaaa0e766ca0ce445b477698dc6a9f55a) (fix by Alexander Potapenko)
1. [`KMSAN: uninit-value in br_nf_forward_arp`](https://github.com/torvalds/linux/commit/b84bbaf7a6c8cca24f8acf25a2c8e46913a947ba) (fix by Willem de Bruijn)
1. [`KMSAN: uninit-value in ip_tunnel_xmit`](https://github.com/torvalds/linux/commit/b84bbaf7a6c8cca24f8acf25a2c8e46913a947ba) (fix by Willem de Bruijn)
1. [`KMSAN: uninit-value in af_alg_free_areq_sgls`](https://github.com/torvalds/linux/commit/2546da99212f22034aecf279da9c47cbfac6c981) (fix by Stephan Mueller)
1. [`KMSAN: kernel-infoleak in _copy_to_iter`](https://github.com/torvalds/linux/commit/45c180bc29babbedd6b8c01b975780ef44d9d09c) (fix by Eric Dumazet) ([duplicate](https://syzkaller.appspot.com/bug?id=d91d2d6a23bf5f081051dd48f232688fdb083af7))
1. [`KMSAN: uninit-value in gc_worker`](https://github.com/torvalds/linux/commit/6613b6173dee098997229caf1f3b961c49da75e6) (fix by Florian Westphal)
1. [`KMSAN: kernel-infoleak in put_cmsg`](https://github.com/torvalds/linux/commit/2efd4fca703a6707cad16ab486eaab8fc7f0fd49) (fix by Willem de Bruijn)
1. [`KMSAN: uninit-value in __nf_conntrack_find_get`](https://github.com/torvalds/linux/commit/6613b6173dee098997229caf1f3b961c49da75e6) (fix by Florian Westphal)
1. [`KMSAN: uninit-value in do_msgrcv`](https://github.com/torvalds/linux/commit/39cfffd774a2e8818250360a3e028b5eac9d5392) (fix by Manfred Spraul)
1. [`KMSAN: uninit-value in snd_midi_event_encode_byte`](https://github.com/torvalds/linux/commit/5a7b44a8df822e0667fc76ed7130252523993bda) (fix by Takashi Iwai)
1. [`KMSAN: uninit-value in pppoe_rcv`](https://github.com/torvalds/linux/commit/8540827ebac6b654ab2f69c8fbce9e4fbd6304a0) (fix by Guillaume Nault)
1. [`KMSAN: uninit-value in ip6_tnl_start_xmit`](https://github.com/torvalds/linux/commit/76c0ddd8c3a683f6e2c6e60e11dc1a1558caf4bc) (fix by Paolo Abeni)
1. [`KMSAN: kernel-infoleak in _copy_to_iter`](https://github.com/torvalds/linux/commit/b06f9d9f1a907dd03f203e2ce9e27e318c22ba01) (fix by Jon Maloy)
1. [`KMSAN: uninit-value in vcs_read`](https://github.com/torvalds/linux/commit/21eff69aaaa0e766ca0ce445b477698dc6a9f55a) (fix by Alexander Potapenko)
1. [`KMSAN: uninit-value in ip_tunnel_lookup`](https://github.com/torvalds/linux/commit/b0350d51f001e6edc13ee4f253b98b50b05dd401) (fix by Jiri Benc)
1. [`KMSAN: uninit-value in dev_uc_add_excl`](https://github.com/torvalds/linux/commit/da71577545a52be3e0e9225a946e5fd79cfab015) (fix by Ido Schimmel)
1. [`KMSAN: uninit-value in dev_mc_add_excl`](https://github.com/torvalds/linux/commit/da71577545a52be3e0e9225a946e5fd79cfab015) (fix by Ido Schimmel)
1. [`KMSAN: uninit-value in synaptics_detect`](https://github.com/torvalds/linux/commit/f39f8688888ae74fa8deae2d01289b69b4727394) (fix by Dmitry Torokhov)
1. [`KMSAN: kernel-infoleak in kvm_arch_vcpu_ioctl`](https://github.com/torvalds/linux/commit/7f9ad1dfa3c768d1116c2dbacd7a09f9a871534e) (fix by Liran Alon)
1. [`KMSAN: kernel-infoleak in kvm_write_guest_page`](https://github.com/torvalds/linux/commit/bcbfbd8ec21096027f1ee13ce6c185e8175166f6) (fix by Liran Alon)
1. [`KMSAN: uninit-value in linear_transfer`](https://github.com/torvalds/linux/commit/65766ee0bf7fe8b3be80e2e1c3ef54ad59b29476) (fix by Takashi Iwai)
1. [`KMSAN: kernel-infoleak in _copy_to_iter`](https://github.com/torvalds/linux/commit/688838934c231bb08f46db687e57f6d8bf82709c) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in packet_sendmsg`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=99137b7888f4058087895d035d81c6b2d31015c5) (fix by Willem de Bruijn)
1. [`KMSAN: uninit-value in __inet6_bind`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fb24274546310872eeeaf3d1d53799d8414aa0f2) (fix by Cong Wang)
1. [`KMSAN: kernel-infoleak in sctp_getsockopt`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4a2eb0c37b4759416996fbb4c45b932500cf06d3) (fix by Xin Long)
1. [`KMSAN: kernel-infoleak in capi_unlocked_ioctl`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d63967e475ae10f286dbd35e189cb241e0b1f284) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in check_6rd`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cb9f1b783850b14cbd7f87d061d784a666dfba1f) (fix by Willem de Bruijn)
1. [`KMSAN: uninit-value in vti6_tnl_xmit`](https://github.com/torvalds/linux/commit/cb9f1b783850b14cbd7f87d061d784a666dfba1f) (fix by Willem de Bruijn)
1. [`KMSAN: uninit-value in gue6_err`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=26fc181e6cacacd4837da7ffe0c871134a421600) (fix by Eric Dumazet)
1. [`KMSAN: kernel-infoleak in sctp_getsockopt (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=400b8b9a2a17918f8ce00786f596f530e7f30d50) (fix by Xin Long)
1. [`KMSAN: uninit-value in tipc_conn_rcv_sub`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a88289f4ddee4165d5f796bd99e09eec3133c16b) (fix by Ying Xue)
1. [`KMSAN: uninit-value in gue_err`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=26fc181e6cacacd4837da7ffe0c871134a421600) (fix by Eric Dumazet)

1. [`KMSAN: uninit-value in tipc_nl_compat_dumpit`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2753ca5d9009c180dbfd4c802c80983b4b6108d1) (fix by Ying Xue)
1. [`KMSAN: kernel-infoleak in vmx_get_nested_state`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=3a33d030daaa7c507e1c12d5adcf828248429593) (fix by Tom Roeder)
1. [`KMSAN: uninit-value in kvm_clear_dirty_log_protect`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=98938aa8edd66dc95024d7c936a4bc315f6615ff) (fix by Tomas Bortoli)
1. [`KMSAN: uninit-value in tipc_nl_compat_link_reset_stats`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=8b66fee7f8ee18f9c51260e7a43ab37db5177a05) (fix by Ying Xue)
1. [`KMSAN: kernel-infoleak in move_addr_to_user`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7d033c9f6a7fd3821af75620a0257db87c2b552a) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in tipc_nl_compat_bearer_enable`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0762216c0ad2a2fccd63890648eca491f2c83d9a) (fix by Ying Xue)
1. [`KMSAN: uninit-value in tipc_nl_compat_link_set (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=edf5ff04a45750ac8ce2435974f001dc9cfbf055) (fix by Ying Xue)
1. [`KMSAN: uninit-value in tipc_nl_compat_name_table_dump`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=974cb0e3e7c963ced06c4e32c5b2884173fa5e01) (fix by Ying Xue)
1. [`KMSAN: uninit-value in tipc_nl_compat_doit`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2753ca5d9009c180dbfd4c802c80983b4b6108d1) (fix by Ying Xue)
1. [`KMSAN: kernel-infoleak in kvm_vcpu_write_guest_page`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=3a33d030daaa7c507e1c12d5adcf828248429593) (fix by Tom Roeder)
1. [`KMSAN: uninit-value in tipc_subscrb_rcv_cb`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a88289f4ddee4165d5f796bd99e09eec3133c16b) (fix by Ying Xue)
1. [`KMSAN: uninit-value in batadv_interface_tx`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4ffcbfac60642f63ae3d80891f573ba7e94a265c) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in mpol_rebind_mm`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2e25644e8da4ed3a27e7b8315aaae74660be72dc) (fix by Vlastimil Babka)
1. [`KMSAN: kernel-infoleak in move_addr_to_user (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=163d1c3d6f17556ed3c340d3789ea93be95d6c28) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in gue_err (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5355ed6388e23b69a00d48398a68d022135e6486) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in gue6_err (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5355ed6388e23b69a00d48398a68d022135e6486) (fix by Eric Dumazet)
1. [`KMSAN: kernel-infoleak in video_usercopy`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f45f3f753b0a3d739acda8e311b4f744d82dc52a) (fix by Hans Verkuil)
1. [`KMSAN: uninit-value in mpol_rebind_mm`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2e25644e8da4ed3a27e7b8315aaae74660be72dc) (fix by Vlastimil Babka)
1. [`KMSAN: uninit-value in tipc_nl_compat_bearer_enable (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6f07e5f06c8712acc423485f657799fc8e11e56c) (fix by Xin Long)
1. [`KMSAN: uninit-value in tipc_nl_compat_link_set (3)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=8c63bf9ab4be8b83bd8c34aacfd2f1d2c8901c8a) (fix by Xin Long)
1. [`KMSAN: kernel-infoleak in sctp_getsockopt (3)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=09279e615c81ce55e04835970601ae286e3facbe) (fix by Xin Long)
1. [`KMSAN: uninit-value in tipc_nl_compat_name_table_dump (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2ac695d1d602ce00b12170242f58c3d3a8e36d04) (fix by Xin Long)
1. [`KMSAN: uninit-value in ip6_compressed_string`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7c2bd9a39845bfb6d72ddb55ce737650271f6f96) (fix by Tetsuo Handa)
1. [`KMSAN: uninit-value in tomoyo_check_unix_address`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e6193f78bb689f3f424559bb45f4a091c8b314df) (fix by Tetsuo Handa)
1. [`KMSAN: uninit-value in rtnl_stats_get`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=69f23a09daf9790acb801aaef4bc7aea6f69eec1) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in rds_bind`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=dd3ac9a684358b8c1d5c432ca8322aaf5e4f28ee) (fix by Tetsuo Handa)
1. [`KMSAN: uninit-value in tomoyo_check_inet_address`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e6193f78bb689f3f424559bb45f4a091c8b314df) (fix by Tetsuo Handa)
1. [`KMSAN: uninit-value in rtnl_stats_dump`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=69f23a09daf9790acb801aaef4bc7aea6f69eec1) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in rds_connect`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=dd3ac9a684358b8c1d5c432ca8322aaf5e4f28ee) (fix by Tetsuo Handa)
1. [`KMSAN: uninit-value in br_mdb_ip_get`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1515a63fc413f160d20574ab0894e7f1020c7be2) (fix by Nikolay Aleksandrov)
1. [`KMSAN: uninit-value in aa_fqlookupn_profile`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=250f2da49cb8e582215a65c03f50e8ddf5cd119c) (fix by Zubin Mithra)
1. [`KMSAN: kernel-infoleak in copy_siginfo_to_user (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f6e2aa91a46d2bc79fce9b93a988dbe7655c90c0) (fix by Eric W. Biederman)
1. [`KMSAN: uninit-value in tcp_create_openreq_child`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=85f9aa7565bd79b039325f2c01af7ffa717924df) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in tipc_nl_compat_bearer_disable`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4f07b80c973348a99b5d2a32476a2e7877e94a05) (fix by Xin Long)
1. [`KMSAN: uninit-value in bond_start_xmit (2)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=9d1bc24b52fb8c5d859f9a47084bf1179470e04c) (fix by Cong Wang)
1. [`KMSAN: uninit-value in ax88772_bind`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=78226f6eaac80bf30256a33a4926c194ceefdf36) (fix by Phong Tran)
1. [`KMSAN: uninit-value in read_eprom_word`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=224c04973db1125fcebefffd86115f99f50f8277) (fix by Denis Kirjanov)
1. [`KMSAN: kernel-usb-infoleak in pcan_usb_pro_init`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ead16e53c2f0ed946d82d4037c630e2f60f4ab69) (fix by Tomas Bortoli)
1. [`KMSAN: kernel-usb-infoleak in pcan_usb_pro_send_req`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=30a8beeb3042f49d0537b7050fd21b490166a3d9) (fix by Tomas Bortoli)
1. [`KMSAN: uninit-value in rtm_dump_nexthop`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d00ee64e1dcf09b3afefd1340f3e9eb637272714) (fix by David Ahern)
1. [`KMSAN: uninit-value in batadv_netlink_dump_hardif`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=3ee1bb7aae97324ec9078da1f00cb2176919563f) (fix by Eric Dumazet)
1. [`KMSAN: uninit-value in rtm_new_nexthop`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d00ee64e1dcf09b3afefd1340f3e9eb637272714) (fix by David Ahern)
1. [`KMSAN: uninit-value in batadv_iv_send_outstanding_bat_ogm_packet`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a15d56a60760aa9dbe26343b9a0ac5228f35d445) (fix by Sven Eckelmann)
1. [`KMSAN: uninit-value in capi_write`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fe163e534e5eecdfd7b5920b0dfd24c458ee85d6) (fix by Eric Biggers)
1. [`KMSAN: uninit-value in sd_init`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4843a543fad3bf8221cf14e5d5f32d15cee89e84) (fix by Hans Verkuil)
1. [`KMSAN: uninit-value in __request_module`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=62794fc4fbf52f2209dc094ea255eaef760e7d01) (fix by Cong Wang)
1. [`KMSAN: uninit-value in i2c_w`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4843a543fad3bf8221cf14e5d5f32d15cee89e84) (fix by Hans Verkuil)
1. [`KMSAN: uninit-value in inet_ehash_insert`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6af1799aaf3f1bc8defedddfa00df3192445bbf3) (fix by Eric Dumazet)
1. [`KMSAN: kernel-usb-infoleak in ttusb_dec_send_command`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a10feaf8c464c3f9cfdd3a8a7ce17e1c0d498da1) (fix by Tomas Bortoli)
1. [`KMSAN: uninit-value in read_sensor_register`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4843a543fad3bf8221cf14e5d5f32d15cee89e84) (fix by Hans Verkuil)
1. [`KMSAN: uninit-value in iowarrior_disconnect`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=edc4746f253d907d048de680a621e121517f484b) (fix by Johan Hovold)
1. [`KMSAN: uninit-value in mts_usb_probe`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=177238c3d47d54b2ed8f0da7a4290db492f4a057) (fix by Johan Hovold)
1. [`KMSAN: uninit-value in sr9800_bind`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=77b6d09f4ae66d42cd63b121af67780ae3d1a5e9) (fix by Valentin Vidic)
1. [`KMSAN: uninit-value in lg4ff_set_autocenter_default`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d9d4b1e46d9543a82c23f6df03f4ad697dab361b) (fix by Alan Stern)
1. [`KMSAN: use-after-free in rxrpc_put_peer`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=91fcfbe8852edb929ff8702534525031a15d0aa6) (fix by David Howells)
1. [`KMSAN: use-after-free in hidraw_ioctl`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=416dacb819f59180e4d86a5550052033ebb6d72c) (fix by Alan Stern)
1. [`KMSAN: use-after-free in __pm_runtime_resume`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5f9242775bb61f390f0885f23fc16397262c7538)
1. [`KMSAN: use-after-free in usb_autopm_put_interface`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7a759197974894213621aa65f0571b51904733d6) (fix by Johan Hovold)
1. [`KMSAN: use-after-free in iowarrior_disconnect`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=edc4746f253d907d048de680a621e121517f484b) (fix by Johan Hovold)
1. [`KMSAN: use-after-free in mutex_spin_on_owner`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=edc4746f253d907d048de680a621e121517f484b) (fix by Johan Hovold)
1. [`KMSAN: use-after-free in adu_disconnect`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=44efc269db7929f6275a1fa927ef082e533ecde0) (fix by Johan Hovold)
1. [`KMSAN: kernel-usb-infoleak in pcan_usb_wait_rsp`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f7a1337f0d29b98733c8824e165fca3371d7d4fd) (fix by Johan Hovold)
1. [`KMSAN: uninit-value in cdc_ncm_set_dgram_size`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=332f989a3b0041b810836c5c3747e59aad7e9d0b) (fix by Oliver Neukum)
1. [`KMSAN: uninit-value in get_min_max_with_quirks`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=167beb1756791e0806365a3f86a0da10d7a327ee) (fix by Takashi Iwai)
1. [`KMSAN: use-after-free in build_audio_procunit`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=976a68f06b2ea49e2ab67a5f84919a8b105db8be) (fix by Takashi Iwai)
1. [`KMSAN: uninit-value in aesti_encrypt`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=683916f6a84023407761d843048f1aea486b2612) (fix by Jakub Kicinski)
1. [`KMSAN: uninit-value in gf128mul_4k_lle (3)`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=683916f6a84023407761d843048f1aea486b2612) (fix by Jakub Kicinski)
1. [`KMSAN: uninit-value in ax88172a_bind`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a9a51bd727d141a67b589f375fe69d0e54c4fe22) (fix by Oliver Neukum)

Last update: 10.12.2019