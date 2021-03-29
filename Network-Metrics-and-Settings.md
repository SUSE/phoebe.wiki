This note is a **work in progress**. It attempt to document the metrics and setting relevant to the *TCP stack* on the *latest* Linux Kernel, ignoring all other protocols for now (given how much TCP is used I'd say it's the most time-worthy investment at the moment).

This may also interest the Service Reliability or DevOps community.


## Definitions

### Metrics

Metrics refers to numbers (usually counter) that changes when certain event happens.

These reflect current status of the current system and other systems it is interacting with.

### Settings

Settings refers to values (usually some integer) that can be changed to alter run-time behavior.

Most of the time they are the input to functions/methods that operating system calls when responding to an event.

### Performance

There is a variety of meaning when it comes to performance, it may refer to *throughput*, *latency* and various form of them (*time-to-first-byte* and *first meaningful paint* are both latency). It really depends on the business requirement to determine what is best performance metric.

Unfortunately, for Phoebe we need to be as general as we can, and relying only of metric the operation system provide, this means result of tuning may not match the user's expectation.

### Application

Application refers to one of more processes that serves the same goal, for example, PostgreSQL may need to run multiple process

```
$ ps auxww | grep ^postgres
postgres  15551  0.0  0.1  57536  7132 pts/0    S    18:02   0:00 postgres -i
postgres  15554  0.0  0.0  57536  1184 ?        Ss   18:02   0:00 postgres: background writer
postgres  15555  0.0  0.0  57536   916 ?        Ss   18:02   0:00 postgres: checkpointer
postgres  15556  0.0  0.0  57536   916 ?        Ss   18:02   0:00 postgres: walwriter
postgres  15557  0.0  0.0  58504  2244 ?        Ss   18:02   0:00 postgres: autovacuum launcher
postgres  15558  0.0  0.0  17512  1068 ?        Ss   18:02   0:00 postgres: stats collector
postgres  15582  0.0  0.0  58772  3080 ?        Ss   18:04   0:00 postgres: joe runbug 127.0.0.1 idle
postgres  15606  0.0  0.0  58772  3052 ?        Ss   18:07   0:00 postgres: tgl regression [local] SELECT waiting
postgres  15610  0.0  0.0  58772  3056 ?        Ss   18:07   0:00 postgres: tgl regression [local] idle in transaction
```

All these process is said to belong to the PostgreSQL application.

It is probably easier to identify them through PGID or even better, CGroup.

## Metrics

### System Level

```
$ cat /proc/net/sockstat
sockets: used 307
TCP: inuse 5 orphan 0 tw 0 alloc 7 mem 2
UDP: inuse 1 mem 0
UDPLITE: inuse 0
RAW: inuse 0
FRAG: inuse 0 memory 0
```

```
$ cat /proc/net/sockstat6
TCP6: inuse 2
UDP6: inuse 2
UDPLITE6: inuse 0
RAW6: inuse 0
FRAG6: inuse 0 memory 0
```

```
$ cat /proc/net/netstat
TcpExt: SyncookiesSent SyncookiesRecv SyncookiesFailed EmbryonicRsts PruneCalled RcvPruned OfoPruned OutOfWindowIcmps LockDroppedIcmps ArpFilter TW TWRecycled TWKilled PAWSActive PAWSEstab DelayedACKs DelayedACKLocked DelayedACKLost ListenOverflows ListenDrops TCPHPHits TCPPureAcks TCPHPAcks TCPRenoRecovery TCPSackRecovery TCPSACKReneging TCPSACKReorder TCPRenoReorder TCPTSReorder TCPFullUndo TCPPartialUndo TCPDSACKUndo TCPLossUndo TCPLostRetransmit TCPRenoFailures TCPSackFailures TCPLossFailures TCPFastRetrans TCPSlowStartRetrans TCPTimeouts TCPLossProbes TCPLossProbeRecovery TCPRenoRecoveryFail TCPSackRecoveryFail TCPRcvCollapsed TCPBacklogCoalesce TCPDSACKOldSent TCPDSACKOfoSent TCPDSACKRecv TCPDSACKOfoRecv TCPAbortOnData TCPAbortOnClose TCPAbortOnMemory TCPAbortOnTimeout TCPAbortOnLinger TCPAbortFailed TCPMemoryPressures TCPMemoryPressuresChrono TCPSACKDiscard TCPDSACKIgnoredOld TCPDSACKIgnoredNoUndo TCPSpuriousRTOs TCPMD5NotFound TCPMD5Unexpected TCPMD5Failure TCPSackShifted TCPSackMerged TCPSackShiftFallback TCPBacklogDrop PFMemallocDrop TCPMinTTLDrop TCPDeferAcceptDrop IPReversePathFilter TCPTimeWaitOverflow TCPReqQFullDoCookies TCPReqQFullDrop TCPRetransFail TCPRcvCoalesce TCPOFOQueue TCPOFODrop TCPOFOMerge TCPChallengeACK TCPSYNChallenge TCPFastOpenActive TCPFastOpenActiveFail TCPFastOpenPassive TCPFastOpenPassiveFail TCPFastOpenListenOverflow TCPFastOpenCookieReqd TCPFastOpenBlackhole TCPSpuriousRtxHostQueues BusyPollRxPackets TCPAutoCorking TCPFromZeroWindowAdv TCPToZeroWindowAdv TCPWantZeroWindowAdv TCPSynRetrans TCPOrigDataSent TCPHystartTrainDetect TCPHystartTrainCwnd TCPHystartDelayDetect TCPHystartDelayCwnd TCPACKSkippedSynRecv TCPACKSkippedPAWS TCPACKSkippedSeq TCPACKSkippedFinWait2 TCPACKSkippedTimeWait TCPACKSkippedChallenge TCPWinProbe TCPKeepAlive TCPMTUPFail TCPMTUPSuccess TCPDelivered TCPDeliveredCE TCPAckCompressed TCPZeroWindowDrop TCPRcvQDrop TCPWqueueTooBig TCPFastOpenPassiveAltKey TcpTimeoutRehash TcpDuplicateDataRehash TCPDSACKRecvSegs TCPDSACKIgnoredDubious
TcpExt: 0 0 0 0 0 0 0 0 0 0 39 0 0 0 0 141 0 8 0 0 51219 684 8252 0 8 0 0 0 0 0 0 1 0 70074 0 0 0 8 0 98429 18 0 0 0 0 61 8 0 11 0 37 5 0 13912 0 0 0 0 0 0 6 0 0 0 0 0 0 17 0 0 0 0 0 0 0 0 0 10208 3647 0 0 1 1 0 0 0 0 0 0 0 0 0 1647 0 0 0 84504 9818 0 0 1 17 0 0 0 0 0 0 0 54 0 0 9903 0 1425 0 0 0 0 14450 0 11 0
IpExt: InNoRoutes InTruncatedPkts InMcastPkts OutMcastPkts InBcastPkts OutBcastPkts InOctets OutOctets InMcastOctets OutMcastOctets InBcastOctets OutBcastOctets InCsumErrors InNoECTPkts InECT1Pkts InECT0Pkts InCEPkts ReasmOverlaps
IpExt: 0 0 0 0 37191 0 162738942 21708726 0 0 14541681 0 0 295809 0 41 0 0
MPTcpExt: MPCapableSYNRX MPCapableACKRX MPCapableFallbackACK MPCapableFallbackSYNACK MPTCPRetrans MPJoinNoTokenFound MPJoinSynRx MPJoinSynAckRx MPJoinSynAckHMacFailure MPJoinAckRx MPJoinAckHMacFailure DSSNotMatching InfiniteMapRx
MPTcpExt: 0 0 0 0 0 0 0 0 0 0 0 0 0
```

```
$ cat /proc/net/snmp
Ip: Forwarding DefaultTTL InReceives InHdrErrors InAddrErrors ForwDatagrams InUnknownProtos InDiscards InDelivers OutRequests OutDiscards OutNoRoutes ReasmTimeout ReasmReqds ReasmOKs ReasmFails FragOKs FragFails FragCreates
Ip: 1 64 3297325 0 0 883789 0 0 2400470 3656800 16059 60318 0 0 0 0 0 0 0
Icmp: InMsgs InErrors InCsumErrors InDestUnreachs InTimeExcds InParmProbs InSrcQuenchs InRedirects InEchos InEchoReps InTimestamps InTimestampReps InAddrMasks InAddrMaskReps OutMsgs OutErrors OutDestUnreachs OutTimeExcds OutParmProbs OutSrcQuenchs OutRedirects OutEchos OutEchoReps OutTimestamps OutTimestampReps OutAddrMasks OutAddrMaskReps
Icmp: 33311 159 0 33310 0 0 0 0 0 1 0 0 0 0 33995 0 33990 0 0 0 0 5 0 0 0 0 0
IcmpMsg: InType0 InType3 OutType3 OutType8
IcmpMsg: 1 33310 33990 5
Tcp: RtoAlgorithm RtoMin RtoMax MaxConn ActiveOpens PassiveOpens AttemptFails EstabResets CurrEstab InSegs OutSegs RetransSegs InErrs OutRsts InCsumErrors
Tcp: 1 200 120000 -1 19147 24 577 428 30 1243217 1138232 2586 68 17445 0
Udp: InDatagrams NoPorts InErrors OutDatagrams RcvbufErrors SndbufErrors InCsumErrors IgnoredMulti
Udp: 1079313 44499 0 1608415 0 0 0 32
UdpLite: InDatagrams NoPorts InErrors OutDatagrams RcvbufErrors SndbufErrors InCsumErrors IgnoredMulti
UdpLite: 0 0 0 0 0 0 0 0

```

```
$ cat /proc/net/snmp6
Ip6InReceives                   	14957
Ip6InHdrErrors                  	0
Ip6InTooBigErrors               	0
Ip6InNoRoutes                   	1
Ip6InAddrErrors                 	0
Ip6InUnknownProtos              	0
Ip6InTruncatedPkts              	0
Ip6InDiscards                   	631
Ip6InDelivers                   	2056
...
```

```
$ cat /proc/net/nf_conntrack
...
ipv4     2 tcp      6 344157 ESTABLISHED src=10.84.225.14 dst=10.156.44.4 sport=59736 dport=22 src=10.156.44.4 dst=10.84.225.14 sport=22 dport=59736 [ASSURED] mark=0 zone=0 use=2

```

### Device/Interface Level

I'm not sure what's the difference between the metric exposed through `ip` and `ethtool`. It seems that the metrics provided by `ethtool` is driver-specific, where as metrics provided by `ip` is a well-defined operating system interface for NIC.

`ip` from the *iproute2* package is the recommended tool to retrieve interface-level statistics.

```
$ sudo ip -s -s -s -d link show dev $INTERFACE
4: $INTERFACE: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DORMANT group default qlen 1000
    link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff promiscuity 0 minmtu 256 maxmtu 2304 addrgenmode none numtxqueues 1 numrxqueues 1 gso_max_size 65536 gso_max_segs 65535
    RX: bytes  packets  errors  dropped missed  mcast
    282496012  295450   0       0       0       0
    RX errors: length   crc     frame   fifo    overrun
               0        0       0       0       0
    TX: bytes  packets  errors  dropped carrier collsns
    27382311   179232   0       0       0       0
    TX errors: aborted  fifo   window heartbeat transns
               0        0       0       0       4
```

`netstat` and `ifconfig` can also retrieve similar metrics, but since both of them are considered to be deprecated on Linux, I do not include them here.

Additional, carrier metric (usually `carrier_changes` is enough) may be quite useful to detect flaky network or other problem.

```
$ grep -e '.*' /sys/class/net/*/carrier*
/sys/class/net/ixgbe0/carrier:0
/sys/class/net/ixgbe0/carrier_changes:1
/sys/class/net/ixgbe0/carrier_down_count:1
/sys/class/net/ixgbe0/carrier_up_count:0
...
```

### Device-Queue Level


`ethtool` from the *ethtool* package can also retrieve device-queue-level metrics (as well as device-level metrics), however these are not standardized.

```
$ sudo ethtool -S $DEVICE
NIC statistics:
     ...
     tx_queue_0_packets: 0
     tx_queue_0_bytes: 0
     tx_queue_1_packets: 0
     tx_queue_1_bytes: 0
     ...
     tx_pb_0_pxon: 0
     tx_pb_0_pxoff: 0
     tx_pb_1_pxon: 0
     tx_pb_1_pxoff: 0
     ...
```

```
$ sudo tc -s qdisc show
qdisc mq 0: dev ixgbe0 root
 Sent 0 bytes 0 pkt (dropped 0, overlimits 0 requeues 0)
 backlog 0b 0p requeues 0
qdisc pfifo_fast 0: dev ixgbe0 parent :8 bands 3 priomap 1 2 2 2 1 2 0 0 1 1 1 1 1 1 1 1
 Sent 0 bytes 0 pkt (dropped 0, overlimits 0 requeues 0)
 backlog 0b 0p requeues 0
qdisc pfifo_fast 0: dev ixgbe0 parent :7 bands 3 priomap 1 2 2 2 1 2 0 0 1 1 1 1 1 1 1 1
 Sent 0 bytes 0 pkt (dropped 0, overlimits 0 requeues 0)
...
```

### Application/Container Level

### Process Level

### Connection Level

`ss` from *iproute2* package can show per-connection details

```
$ sudo ss -item
State         Recv-Q      Send-Q           Local Address:Port               Peer Address:Port      Process
SYN-SENT      0           1                  10.156.44.3:43646           111.240.168.170:33663      timer:(on,29sec,6) uid:1003 ino:4412309 sk:1 cgroup:/user.slice/user-1003.slice/user@1003.service/reverse-ssh.service <->
	 skmem:(r0,rb131072,t0,tb16384,f2816,w1280,o0,bl0,d0) cubic rto:64000 backoff:6 mss:524 pmtu:1500 rcvmss:88 advmss:1460 cwnd:1 ssthresh:7 segs_out:7 lastsnd:2044291200 lastrcv:2044291200 lastack:2044291200 unacked:1 retrans:1/6 lost:1 rcv_ssthresh:64240
ESTAB         0           108                10.156.44.3:ssh                10.84.232.86:46778      timer:(on,1.344ms,0) ino:4412057 sk:2 cgroup:/system.slice/sshd.service <->
	 skmem:(r0,rb131072,t0,tb78336,f148,w3948,o0,bl0,d0) ts sack cubic wscale:7,7 rto:1804 rtt:810.367/206.451 ato:40 mss:1343 pmtu:1500 rcvmss:1343 advmss:1448 cwnd:10 ssthresh:17 bytes_sent:53113 bytes_retrans:36 bytes_acked:52969 bytes_received:17481 segs_out:493 segs_in:725 data_segs_out:400 data_segs_in:375 send 133kbps lastsnd:36 lastrcv:36 lastack:36 pacing_rate 159kbps delivery_rate 135kbps delivered:398 app_limited busy:126656ms unacked:3 retrans:0/1 dsack_dups:1 rcv_space:14600 rcv_ssthresh:64076 minrtt:568.65
```

`rto`: re-transmission timeout
`cwnd`: congestion window

```
$ cat /proc/net/tcp
  sl  local_address rem_address   st tx_queue rx_queue tr tm->when retrnsmt   uid  timeout inode                                                     
   0: 017AA8C0:0035 00000000:0000 0A 00000000:00000000 00:00000000 00000000     0        0 31621 1 0000000000000000 100 0 0 10 5                     
   1: 0164A8C0:0035 00000000:0000 0A 00000000:00000000 00:00000000 00000000     0        0 32362 1 0000000000000000 100 0 0 10 5                     
   2: 0100007F:0277 00000000:0000 0A 00000000:00000000 00:00000000 00000000     0        0 213559 1 0000000000000000 100 0 0 10 0                    
...
```

```
$ cat /proc/net/tcp6
  sl  local_address                         remote_address                        st tx_queue rx_queue tr tm->when retrnsmt   uid  timeout inode
   0: 00000000000000000000000001000000:0277 00000000000000000000000000000000:0000 0A 00000000:00000000 00:00000000 00000000     0        0 213558 1 0000000000000000 100 0 0 10 0
   1: 00000000000000000000000001000000:0019 00000000000000000000000000000000:0000 0A 00000000:00000000 00:00000000 00000000     0        0 27225 1 0000000000000000 100 0 0 10 0
...
```

### CPU Affinity

Using `getsockopt()` with `SO_INCOMING_CPU` allows us to find out which CPU last received data from certain socket.

## Settings

### System Level

### Device/Interface Level

`ethtool` from the *ethtool* package can retrieve and set various device-level settings.

```
# Pause frames
$ sudo ethtool -a $DEVICE
Pause parameters for $DEVICE:
Autonegotiate:	off
RX:		on
TX:		on
```

```
# Offloads ("fixed" setting cannot be changed)
$ sudo ethtool -k $DEVICE
Features for $DEVICE:
rx-checksumming: on
tx-checksumming: on
	tx-checksum-ipv4: off [fixed]
	tx-checksum-ip-generic: on
	tx-checksum-ipv6: off [fixed]
	tx-checksum-fcoe-crc: on [fixed]
	tx-checksum-sctp: on
...
...
```

```
# Coalesce
$ sudo ethtool -c $DEVICE
Coalesce parameters for $DEVICE:
...
rx-usecs: 1
rx-frames: n/a
rx-usecs-irq: n/a
rx-frames-irq: n/a
...
```

```
# Channel/Multi-queue
$ sudo ethtool --show-channels $DEVICE
Channel parameters for $DEVICE:
...
Current hardware settings:
RX:		n/a
TX:		n/a
Other:		1
Combined:	8
```

```
# Ring Buffer
$ sudo ethtool -g $DEVICE
Ring parameters for $DEVICE:
Pre-set maximums:
RX:		4096
RX Mini:	n/a
RX Jumbo:	n/a
TX:		4096
Current hardware settings:
RX:		512
RX Mini:	n/a
RX Jumbo:	n/a
TX:		512
```

### Device-Queue Level

### Application/Container Level

### Process Level

### Connection Level

### CPU Affinity

```
# RSS Indirection Table (number in the table is the RX queue number)
$ sudo ethtool -x $DEVICE
RX flow hash indirection table for ixgbe1 with 8 RX ring(s):
    0:      0     1     2     3     4     5     6     7
    8:      0     1     2     3     4     5     6     7
   16:      0     1     2     3     4     5     6     7
   ...
  120:      0     1     2     3     4     5     6     7
RSS hash key:
cc:6d:9c:fb:19:d1:ea:96:53:3f:e1:6f:2c:b7:ed:2a:34:ef:05:ce:59:41:7b:05:d3:d8:d7:5b:f0:0c:34:4a:ef:a0:c5:07:b4:2b:49:23
RSS hash function:
    toeplitz: on
    xor: off
    crc32: off
```

```
$ i=0; for irq in $(grep -e "${DEVICE}-TxRx" /proc/interrupts | cut -d: -f1 | tr -d "[:blank:]"); do printf "RX#$i(IRQ$irq): CPU#"; cat /proc/irq/"$irq"/smp_affinity_list; i=$(($i+1)); done
RX#0(IRQ44): CPU#7
RX#1(IRQ45): CPU#7
RX#2(IRQ46): CPU#0
RX#3(IRQ47): CPU#1
RX#4(IRQ50): CPU#3
RX#5(IRQ51): CPU#5
RX#6(IRQ52): CPU#5
RX#7(IRQ53): CPU#6
```

```
$ cat /proc/softirq
                    CPU0       CPU1       CPU2       CPU3       CPU4       CPU5       CPU6       CPU7
...
      NET_TX:        750        649         16      77521         28         15         37         17
      NET_RX:         36        633         33     347850         21         26         19         39
...
```

## Feature Engineering

## Reference

- Kernel documentation
    - [Interace Statistics](https://www.kernel.org/doc/html/latest/networking/statistics.html)
    - [Network-related sysctl options](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt)
    - [Timestamp-related options](https://www.kernel.org/doc/Documentation/networking/timestamping.txt)
    - [/proc/sys/net](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/net.html#documentation-for-proc-sys-net)
- Manual page
    - [ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html)
    - [tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html)
    - [sock_diag(7)](https://man7.org/linux/man-pages/man7/sock_diag.7.html)
- [Building Blocks of TCP - High Performance Browser Networking](https://hpbn.co/building-blocks-of-tcp/)
- [IPv4 variable reference](https://www.frozentux.net/ipsysctl-tutorial/chunkyhtml/tcpvariables.html)
- [Linux Network Performance Parameters](https://github.com/leandromoreira/linux-network-performance-parameters/blob/master/README.md)
- [TCP optimization for network performance in Google Cloud and hybrid scenarios](https://cloud.google.com/solutions/tcp-optimization-for-network-performance-in-gcp-and-hybrid)
- [Measuring TCP Congestion Windows](https://linuxgazette.net/136/pfeiffer.html)
- [Perfect locality and three epic SystemTap scripts](https://blog.cloudflare.com/perfect-locality-and-three-epic-systemtap-scripts/)
    - Improving locality didn't have measurable improvement in throughput (while receiving 7% more packets)
    - Also see commits [net: introduce SO_INCOMING_CPU](https://github.com/torvalds/linux/commit/2c8c56e15df3d4c2af3d656e44feb18789f75837) and [net: SO_INCOMING_CPU setsockopt() support ](https://github.com/torvalds/linux/commit/70da268b569d32a9fddeea85dc18043de9d89f89)
- [Jason Cook on TCP Tuning for the Web at Linux Conference Australia 2014](https://www.youtube.com/watch?v=gfYYggNkM20)
- [AWS re:Invent 2017: Network Performance: Making Every Packet Count (NET401)](https://www.youtube.com/watch?v=LjeXZItav34)
    - Has a lot of test cases we can borrow
    - Excerpt can be found at [TCP Network Performance Tuning 筆記 (Traditional Chinese)](https://kkc.github.io/2017/12/18/Network-Performance-Tuning/)

### Metric Collectors

- Prometheus
    - [node exporter (official)](https://github.com/prometheus/node_exporter) Golang-based collects various system metrics, not limited to network
        - An example with all metrics can be seen [here](https://github.com/prometheus/node_exporter/blob/master/collector/fixtures/e2e-output.txt)
        - Some examples include [tcpstat](https://github.com/prometheus/node_exporter/blob/master/collector/tcpstat_linux.go), [sockstat](https://github.com/prometheus/node_exporter/blob/master/collector/sockstat_linux.go), [conntrack](https://github.com/prometheus/node_exporter/blob/master/collector/conntrack_linux.go) and etc. It relies on other Golang libraries such as [procfs](https://github.com/prometheus/procfs) and [qdisc](https://github.com/ema/qdisc) for the heavy-lifting.
    - [ethtool exporter](https://github.com/Showmax/prometheus-ethtool-exporter) Python-based collector that focus on statistics obtainable form *ethtool*, with an accompanying [blog post](https://tech.showmax.com/2018/11/scraping-ethtool-data-into-prometheus/)
- Telegraph
- [Datadog agent's](https://docs.datadoghq.com/agent/) has a [network check](https://github.com/DataDog/datadog-agent/blob/master/pkg/collector/corechecks/net/network.go)
- [collectd](https://collectd.org/)
- [munin-node](http://guide.munin-monitoring.org/en/latest/reference/munin-node.html)
- Some tools such as [Cacti](https://www.cacti.net/index.php) and [LibreNMS](https://www.librenms.org/) relies on [snmpd](http://www.net-snmp.org/docs/man/snmpd.html) to do the actual collection

### Other Tools

- [osquery](https://osquery.io/): an tool that allows reading metrics and settings through SQL query
    - [Discover process sockets on Linux through proc, not netlink #1094](https://github.com/osquery/osquery/issues/1094) has some implementation details on how they find open sockets
- [ethq](https://github.com/isc-projects/ethq): read statistic for multi-queue device, more details in the [accompanying blog post](https://www.isc.org/blogs/ethq-linux-nic-monitoring-tool/)

### Trivial

Details about Linux's kernel. Worth a read, but probably not really helpful in terms of coming up with an AI model.

- [When TCP sockets refuse to die](https://blog.cloudflare.com/when-tcp-sockets-refuse-to-die/)
    - Details on TCP keepalive and TCP_USER_TIMEOUT, great article on how timeout is determined in Linux's TCP stack
- [SYN packet handling in the wild](https://blog.cloudflare.com/syn-packet-handling-in-the-wild/)
    - Details on Linux's implementation of syn queue and accept queue
- [The curious case of slow downloads](https://blog.cloudflare.com/the-curious-case-of-slow-downloads/)
    - How socket event polling works on Linux
- [tcp: TCP_NOTSENT_LOWAT socket option](https://lwn.net/Articles/560082/)
- [Why does one NGINX worker take all the load?](https://blog.cloudflare.com/the-sad-state-of-linux-socket-balancing/)
    - How socket-load-spreading works in Linux, and how epoll() and SO_REUSED_PORT differs
- [Epoll is fundamentally broken 1/2](https://idea.popcount.org/2017-02-20-epoll-is-fundamentally-broken-12/)
    - epoll() does not work efficiently in multi-threaded environment without EPOLLEXCLUSIVE
- [Queuing Theory Tutorial](https://people.revoledu.com/kardi/tutorial/Queuing)

### Research Paper

Research papers that also tries to optimize the network stack with machine learning.

- [KernTune](https://core.ac.uk/download/pdf/58913245.pdf)
    - Shorter version [available](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.329.9059&rep=rep1&type=pdf)
- [Autonomous Configuration of Network Parameters in Operating Systems using Evolutionary Algorithms](https://arxiv.org/pdf/1808.10733.pdf)
- [A Practical Auto-Tuning Framework for Storage Systems](https://www.fsl.cs.sunysb.edu/docs/evos/zhen-thesis.pdf)
    - Reference quite a lot of previous works
- [Deep Learning for Intelligent Wireless Networks: A Comprehensive Survey](http://feihu.eng.ua.edu/IEEE2019_3.pdf)
- TCP Congestion Control
    - [A Deep Reinforcement Learning Perspective on Internet Congestion Control](https://arxiv.org/pdf/1810.03259.pdf)
        - Slides [available](https://icml.cc/media/Slides/icml/2019/hallb(12-14-00)-12-14-35-4613-a_deep_reinforc.pdf)
    - [Dynamic TCP Initial Windows and Congestion Control Schemes Through Reinforcement Learning](https://1989chenguo.github.io/Publications/TCP-RL-JSAC19.pdf)
    - [Remy](https://web.mit.edu/remy/)
    - [Make TCP Great (again?!) in Cellular Networks: A Deep Reinforcement Learning Approach](https://arxiv.org/pdf/1912.11735v1.pdf)
    - [A Machine Learning Approach to End-to-End RTTEstimation and its Application to TCP](https://users.soe.ucsc.edu/~slukin/rtt_paper.pdf)
