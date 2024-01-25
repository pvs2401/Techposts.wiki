### CLI o/p from the three JCNR nodes

***

#### JCNR-1

```
root@octo-test-jcnr-1>

root@octo-test-jcnr-1> show interfaces terse | no-more
Interface@link   Oper State     Addresses
__crpd-vrf2      UP
__jcnr_dummy1    UP
bond0            UP             147.28.183.175/31 2604:1380:4641:3500::1/127 fe80::42a6:b7ff:fe6c:86e0/64
Device "bonding_masters" does not exist.
cni0             UP             10.244.0.1/24 fe80::64cd:9aff:fe1c:1181/64
docker0          DOWN           172.17.0.1/16
enp65s0f0        UP
enp65s0f0v0      UNKNOWN        10.70.35.129/31 fe80::7962:7f9:65eb:5361/64 fe80::3c34:9cff:fe56:571e/64
enp65s0f0v1      UP             fe80::f813:11ff:fe7d:9ab6/64 fe80::d921:85da:c674:36f8/64
enp65s0f0v2      UP             fe80::5c34:b2ff:fed1:714c/64 fe80::aaab:6171:6132:14d5/64
enp65s0f0v3      UP             fe80::600d:e8ff:fe6c:6c41/64 fe80::c7f2:380d:b26e:71ee/64
enp65s0f1        UP             fe80::42a6:b7ff:fe6c:86e1/64
enp65s0f1v0      UNKNOWN        192.168.41.11/24 fe80::881d:60ff:fe93:f6cf/64
enp65s0f1v1      UNKNOWN        169.254.40.1/30 fe80::d1cd:3332:70a5:2c96/64 fe80::7c50:eaff:fece:1c2d/64
enp65s0f1v2      UP             fe80::bbf8:3969:bb1e:335/64
enp65s0f1v3      UP             fe80::55c:7bc3:a508:f7a6/64
erspan0@NONE     DOWN
eth0             UNKNOWN        169.254.66.117/32 fe80::48ba:b9ff:fef2:843a/64
flannel.1        UNKNOWN        10.244.0.0/32 fe80::680a:4dff:fe8a:6d5e/64
gre0@NONE        UNKNOWN
gretap0@NONE     DOWN
ip6tnl0@NONE     UNKNOWN        fe80::ac75:10ff:fe44:42ac/64
irb              UNKNOWN        fe80::341f:8dff:fe1d:88c3/64
jvknet1-237446e@if115 UP             192.168.210.11/24 fe80::ac7a:54ff:fe82:f2bd/64
lo               UNKNOWN        127.0.0.1/8 ::1/128
lo0.0            UNKNOWN        fe80::4ca5:bcff:fe92:522/64
lsi              UNKNOWN        fe80::7c95:cbff:fef1:a616/64
sit0@NONE        UNKNOWN        ::169.254.66.117/96 ::10.244.0.1/96 ::10.244.0.0/96 ::172.17.0.1/96 ::10.70.35.129/96 ::147.28.183.175/96 ::127.0.0.1/96
tunl0@NONE       UNKNOWN
veth2183d6eb@if8 UP             fe80::5cf9:8aff:fe03:a199/64
veth2fbf887b@if4 UP             fe80::48a0:feff:fe7c:8552/64
veth3d931921@if4 UP             fe80::5c8c:5bff:fe62:5fb5/64
vethf86a49ff@if8 UP             fe80::1ce6:b5ff:feb8:74d5/64

root@octo-test-jcnr-1>

root@octo-test-jcnr-1>

root@octo-test-jcnr-1> show bgp summary
Threading mode: BGP I/O
Default eBGP mode: advertise - accept, receive - accept
Groups: 2 Peers: 2 Down peers: 0
Table          Tot Paths  Act Paths Suppressed    History Damp State    Pending
bgp.l3vpn.0
                      13         13          0          0          0          0
Peer                     AS      InPkt     OutPkt    OutQ   Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped...
10.67.121.135         65000     469205     474754       0      19 21w1d 22:03:55 Establ
  bgp.l3vpn.0: 9/9/9/0
  vpic-cust1.inet.0: 9/9/9/0
169.254.40.2          65000     205680     205674       0      11 9w1d 12:24:30 Establ
  bgp.l3vpn.0: 4/4/4/0
  vpic-cust1.inet.0: 4/4/4/0

root@octo-test-jcnr-1> show dynamic-tunnels database
*- Signal Tunnels #- PFE-down
Table: inet.3

Destination-network: 10.67.121.135/32

Tunnel to: 10.67.121.135/32
  Reference count: 3
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 10.70.35.129
    Next hop: tunnel-composite, 0x559d0b1124dc, nhid 0
      VPN Label: Push 16, Reference count: 1
      Ingress Route: with [Static] 10.67.121.134/31
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

Destination-network: 169.254.40.2/32

Tunnel to: 169.254.40.2/32
  Reference count: 5
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 169.254.40.1
    Next hop: tunnel-composite, 0x559d0b11445c, nhid 0
      VPN Label: Push 19, Reference count: 3
      Ingress Route: with [Direct] 169.254.40.0/30
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

Tunnel to: 169.254.40.2/32
  Reference count: 5
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 169.254.40.1
    Next hop: tunnel-composite, 0x559d0b117b1c, nhid 0
      VPN Label: Push 17, Reference count: 3
      Ingress Route: with [Direct] 169.254.40.0/30
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

Tunnel to: 169.254.40.2/32
  Reference count: 5
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 169.254.40.1
    Next hop: tunnel-composite, 0x559d0b11121c, nhid 0
      VPN Label: Push 18, Reference count: 3
      Ingress Route: with [Direct] 169.254.40.0/30
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

root@octo-test-jcnr-1>

root@octo-test-jcnr-1> show route table vpic-cust1.inet.0

vpic-cust1.inet.0: 19 destinations, 19 routes (19 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

169.254.12.0/30    *[BGP/170] 21w1d 22:04:33, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
169.254.12.4/30    *[BGP/170] 21w1d 22:04:33, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
172.29.62.0/24     *[BGP/170] 2w3d 08:09:08, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
172.29.63.0/24     *[BGP/170] 2w3d 08:09:08, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
172.29.64.0/24     *[BGP/170] 2w3d 08:09:08, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
172.29.66.0/24     *[BGP/170] 2w3d 08:09:08, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
173.29.0.0/16      *[BGP/170] 4w1d 02:31:06, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
192.168.33.0/24    *[BGP/170] 21w1d 22:04:33, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16
192.168.41.0/24    *[Direct/0] 22w0d 19:54:50
                    >  via enp65s0f1v0
192.168.41.11/32   *[Local/0] 22w0d 19:54:50
                       Local via enp65s0f1v0
192.168.42.0/24    *[BGP/170] 9w1d 12:17:54, localpref 100, from 169.254.40.2
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 169.254.40.1 dest 169.254.40.2), Push 19
192.168.42.21/32   *[BGP/170] 9w1d 12:17:54, localpref 100, from 169.254.40.2
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 169.254.40.1 dest 169.254.40.2), Push 19
192.168.101.0/24   *[Direct/0] 21w1d 21:19:56
                    >  via vhostnet1-e9507e56-32c4-4f55-a5
192.168.101.21/32  *[Local/0] 21w1d 21:19:56
                       Local via vhostnet1-e9507e56-32c4-4f55-a5
192.168.210.0/24   *[Direct/0] 21w1d 19:04:34
                    >  via jvknet1-237446e
192.168.210.21/32  *[Local/0] 21w1d 19:04:34
                       Local via jvknet1-237446e
192.168.220.0/24   *[BGP/170] 9w1d 12:21:26, localpref 100, from 169.254.40.2
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 169.254.40.1 dest 169.254.40.2), Push 17
192.168.221.0/24   *[BGP/170] 9w1d 12:21:26, localpref 100, from 169.254.40.2
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 169.254.40.1 dest 169.254.40.2), Push 18
192.168.230.0/24   *[BGP/170] 21w1d 18:55:43, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.129 dest 10.67.121.135), Push 16

root@octo-test-jcnr-1>

root@octo-test-jcnr-1>
```

#### JCNR-2

```
root@octo-test-jcnr-2> show interfaces terse | no-more
Interface@link   Oper State     Addresses
__crpd-vrf2      UP
__jcnr_dummy1    UP
bond0            UP             147.75.35.221/31 2604:1380:4641:3500::7/127 fe80::faf2:1eff:fea6:a6d0/64
Device "bonding_masters" does not exist.
cni0             UP             10.244.0.1/24 fe80::6874:d2ff:fe8f:b3ed/64
docker0          DOWN           172.17.0.1/16 fe80::42:2eff:fe0d:7d5a/64
enp65s0f0        UP
enp65s0f0v0      UNKNOWN        10.70.35.135/31 fe80::94bd:3ab2:cdbb:5d0f/64 fe80::fc80:f1ff:fed6:fdca/64 fe80::c4a4:e7ff:fe64:dbd1/64
enp65s0f0v1      UP             fe80::d0d5:2bff:fe34:57fd/64 fe80::a2e0:f5ed:a962:bac6/64
enp65s0f0v2      UP             fe80::d861:e5ff:fe19:4f2c/64 fe80::b0e0:dce6:ba61:6bcf/64
enp65s0f0v3      UP             fe80::2483:35ff:fe92:73da/64 fe80::e14c:1860:d0e6:da7d/64
enp65s0f1        UP             fe80::faf2:1eff:fea6:a6d1/64
enp65s0f1v0      UNKNOWN        fe80::125d:93a:3781:e28b/64 fe80::d084:fcff:fe98:1292/64
enp65s0f1v1      UNKNOWN        192.168.42.11/24 fe80::cec:1fff:fee5:b32c/64
enp65s0f1v2      UNKNOWN        169.254.40.2/30 fe80::1ba9:d486:b8bb:f212/64 fe80::bc02:a7ff:fe2b:b828/64
enp65s0f1v3      UP
erspan0@NONE     DOWN
eth0             UNKNOWN        169.254.5.0/32 fe80::53:31ff:fef6:8536/64
flannel.1        UNKNOWN        10.244.0.0/32 fe80::d887:f1ff:fec8:f67d/64
gre0@NONE        UNKNOWN
gretap0@NONE     DOWN
ip6tnl0@NONE     UNKNOWN        fe80::a815:24ff:fe46:d22a/64
irb              UNKNOWN        fe80::8cbf:bbff:fe25:6344/64
jvknet1-d0e10d4@if70 UP             192.168.220.11/24 fe80::b8f1:dcff:fe33:5b2b/64
jvknet2-91c21fd@if90 UP             192.168.221.11/24 fe80::88c5:eff:feb2:744a/64
lo               UNKNOWN        127.0.0.1/8 1.2.3.4/32 ::1/128
lo0.0            UNKNOWN        fe80::e886:a8ff:fe8f:1170/64
lsi              UNKNOWN        fe80::cc4a:bff:fe7d:e31d/64
sit0@NONE        UNKNOWN        ::169.254.40.2/96 ::169.254.5.0/96 ::10.244.0.1/96 ::10.244.0.0/96 ::172.17.0.1/96 ::10.70.35.135/96 ::147.75.35.221/96 ::127.0.0.1/96
tunl0@NONE       UNKNOWN
veth16665c5b@if8 UP             fe80::58ee:97ff:fe5b:7ee1/64
veth220b4f54@if8 UP             fe80::7cc4:ff:fe51:ba65/64
veth260144f2@if4 UP             fe80::2c71:f3ff:fef7:a7c0/64
veth373b9c72@if8 UP             fe80::e488:48ff:feb1:a483/64
veth3af363ed@if8 UP             fe80::1cf7:3fff:fe40:f85e/64
veth64e75716@if4 UP             fe80::24b6:f6ff:feb2:d0da/64
veth7390ff11@if8 UP             fe80::7412:9fff:fe71:eec4/64
vethbafdda89@if8 UP             fe80::8052:bbff:fedb:e840/64
vethc8eb3f45@if8 UP             fe80::506a:d1ff:fe55:1b15/64
vethdbbd198b@if8 UP             fe80::20e4:5eff:fe13:37af/64
virbr0           DOWN           192.168.122.1/24

root@octo-test-jcnr-2> show bgp summary
Threading mode: BGP I/O
Default eBGP mode: advertise - accept, receive - accept
Groups: 2 Peers: 2 Down peers: 0
Table          Tot Paths  Act Paths Suppressed    History Damp State    Pending
bgp.l3vpn.0
                      12         12          0          0          0          0
Peer                     AS      InPkt     OutPkt    OutQ   Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped...
10.67.121.135         65000     203289     205684       0       0 9w1d 12:26:57 Establ
  bgp.l3vpn.0: 9/9/9/0
  vpic-cust1.inet.0: 9/9/9/0
169.254.40.1          65000     205681     205684       0       0 9w1d 12:26:53 Establ
  bgp.l3vpn.0: 3/3/3/0
  vpic-cust1.inet.0: 3/3/3/0

root@octo-test-jcnr-2> show dynamic-tunnels database
*- Signal Tunnels #- PFE-down
Table: inet.3

Destination-network: 10.67.121.135/32

Tunnel to: 10.67.121.135/32
  Reference count: 3
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 10.70.35.135
    Next hop: tunnel-composite, 0x557eb7ae23dc, nhid 0
      VPN Label: Push 16, Reference count: 1
      Ingress Route: with [Static] 10.67.121.134/31
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

Destination-network: 169.254.40.1/32

Tunnel to: 169.254.40.1/32
  Reference count: 3
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 169.254.40.2
    Next hop: tunnel-composite, 0x557eb7ae2d9c, nhid 0
      VPN Label: Push 16, Reference count: 1
      Ingress Route: with [Direct] 169.254.40.0/30
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

root@octo-test-jcnr-2> show route table vpic-cust1.inet.0

vpic-cust1.inet.0: 19 destinations, 19 routes (19 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

169.254.12.0/30    *[BGP/170] 9w1d 12:27:08, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
169.254.12.4/30    *[BGP/170] 9w1d 12:27:08, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
172.29.62.0/24     *[BGP/170] 2w3d 08:11:05, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
172.29.63.0/24     *[BGP/170] 2w3d 08:11:05, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
172.29.64.0/24     *[BGP/170] 2w3d 08:11:05, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
172.29.66.0/24     *[BGP/170] 2w3d 08:11:05, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 65029 65021 ?, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
173.29.0.0/16      *[BGP/170] 4w1d 02:33:03, localpref 100, from 10.67.121.135
                      AS path: 65003 65029 I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
192.168.33.0/24    *[BGP/170] 9w1d 12:27:08, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16
192.168.41.0/24    *[BGP/170] 9w1d 12:27:05, localpref 100, from 169.254.40.1
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 169.254.40.2 dest 169.254.40.1), Push 16
192.168.42.0/24    *[Direct/0] 9w1d 12:28:02
                    >  via enp65s0f1v1
192.168.42.11/32   *[Local/0] 9w1d 12:28:02
                       Local via enp65s0f1v1
192.168.42.21/32   *[Static/5] 9w1d 12:19:51
                    >  to 192.168.42.21 via enp65s0f1v1
192.168.101.0/24   *[BGP/170] 9w1d 12:27:05, localpref 100, from 169.254.40.1
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 169.254.40.2 dest 169.254.40.1), Push 16
192.168.210.0/24   *[BGP/170] 9w1d 12:27:05, localpref 100, from 169.254.40.1
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 169.254.40.2 dest 169.254.40.1), Push 16
192.168.220.0/24   *[Direct/0] 9w1d 12:28:02
                    >  via jvknet1-d0e10d4
192.168.220.21/32  *[Local/0] 9w1d 12:28:02
                       Local via jvknet1-d0e10d4
192.168.221.0/24   *[Direct/0] 9w1d 12:28:02
                    >  via jvknet2-91c21fd
192.168.221.21/32  *[Local/0] 9w1d 12:28:02
                       Local via jvknet2-91c21fd
192.168.230.0/24   *[BGP/170] 9w1d 12:27:08, localpref 100, from 10.67.121.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.70.35.135 dest 10.67.121.135), Push 16

root@octo-test-jcnr-2>
```

#### JCNR-3

```
root@octo-test-jcnr-3> show interfaces terse | no-more
Interface@link   Oper State     Addresses
__crpd-vrf2      UP
__jcnr_dummy1    UP
bond0            UP             139.178.88.65/31 2604:1380:1000:d600::5/127 fe80::42a6:b7ff:fe70:dae0/64
Device "bonding_masters" does not exist.
cni0             UP             10.244.0.1/24 fe80::cc5:e0ff:fe73:5e9/64
docker0          DOWN           172.17.0.1/16
enp65s0f0        UP
enp65s0f0v0      UNKNOWN        10.67.121.135/31 fe80::9034:865b:5119:e7e1/64 fe80::bc58:efff:fed2:c549/64
enp65s0f0v1      UNKNOWN        139.178.88.65/31 fe80::5f16:bda5:e915:6e22/64 fe80::d0f5:25ff:fed2:6f9c/64
enp65s0f0v2      UP             fe80::fc0a:40cc:a3f8:2b8/64
enp65s0f0v3      UP             fe80::58e8:bd44:5758:7da7/64
enp65s0f1        UP             fe80::42a6:b7ff:fe70:dae1/64
enp65s0f1v0      UNKNOWN        fe80::938e:77c9:78cc:9ef9/64 fe80::f023:11ff:fe1b:3057/64
enp65s0f1v1      UNKNOWN        192.168.33.11/24 fe80::2010:5cff:fe28:9f2d/64
enp65s0f1v2      UNKNOWN        169.254.12.1/30 fe80::9830:96ff:fe66:a92e/64
enp65s0f1v3      UNKNOWN        169.254.12.5/30 fe80::6c01:97ff:fed6:5ba3/64
erspan0@NONE     DOWN
eth0             UNKNOWN        169.254.152.42/32 fe80::3cda:1aff:fee5:7d7d/64
flannel.1        UNKNOWN        10.244.0.0/32 fe80::e873:eeff:fe74:fd90/64
gre0@NONE        UNKNOWN
gretap0@NONE     DOWN
ip6tnl0@NONE     UNKNOWN        fe80::2413:94ff:fe21:227e/64
irb              UNKNOWN        fe80::3873:b2ff:fe61:bf03/64
jvknet1-51e5c20@if117 UP             192.168.230.11/24 fe80::49a:98ff:fe93:4fde/64
lo               UNKNOWN        127.0.0.1/8 1.2.3.4/32 ::1/128
lo0.0            UNKNOWN        fe80::38a1:81ff:fee8:87ed/64
lsi              UNKNOWN        fe80::5471:faff:fea8:23ce/64
sit0@NONE        UNKNOWN        ::169.254.152.42/96 ::10.244.0.1/96 ::10.244.0.0/96 ::172.17.0.1/96 ::10.67.121.135/96 ::139.178.88.65/96 ::1.2.3.4/96 ::127.0.0.1/96
tunl0@NONE       UNKNOWN
veth370be25d@if4 UP             fe80::4816:37ff:fee0:e29c/64
vethc9ef06f8@if4 UP             fe80::8086:d7ff:fe94:ed0f/64
vethde65034f@if8 UP             fe80::d475:1fff:fee7:c837/64

root@octo-test-jcnr-3> show bgp summary
Threading mode: BGP I/O
Default eBGP mode: advertise - accept, receive - accept
Groups: 4 Peers: 6 Down peers: 0
Table          Tot Paths  Act Paths Suppressed    History Damp State    Pending
bgp.l3vpn.0
                       7          7          0          0          0          0
inet.0
                       2          1          0          0          0          0
Peer                     AS      InPkt     OutPkt    OutQ   Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped...
10.70.35.129          65000     474765     469213       0       0 21w1d 22:07:59 Establ
  bgp.l3vpn.0: 3/3/3/0
  vpic-cust1.inet.0: 3/3/3/0
10.70.35.135          65000     205688     203291       0       8 9w1d 12:28:38 Establ
  bgp.l3vpn.0: 4/4/4/0
  vpic-cust1.inet.0: 4/4/4/0
169.254.12.2          65029      85682      91724       0       1 4w1d 2:35:19 Establ
  vpic-cust1.inet.0: 5/5/5/0
169.254.12.6          12076     435289     469229       0       0 21w1d 22:07:49 Establ
  vpic-cust1.inet.0: 0/0/0/0
169.254.255.1         65530     503633     469206       0       0 21w1d 22:07:55 Establ
  inet.0: 1/1/1/0
169.254.255.2         65530     503706     469206       0       0 21w1d 22:07:51 Establ
  inet.0: 0/1/1/0

root@octo-test-jcnr-3> show dynamic-tunnels database
*- Signal Tunnels #- PFE-down
Table: inet.3

Destination-network: 10.70.35.129/32

Tunnel to: 10.70.35.129/32
  Reference count: 3
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 10.67.121.135
    Next hop: tunnel-composite, 0x563bc26e3f9c, nhid 0
      VPN Label: Push 16, Reference count: 1
      Ingress Route: with [Static] 10.70.35.128/31
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

Destination-network: 10.70.35.135/32

Tunnel to: 10.70.35.135/32
  Reference count: 5
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 10.67.121.135
    Next hop: tunnel-composite, 0x563bc4d1661c, nhid 0
      VPN Label: Push 19, Reference count: 3
      Ingress Route: with [Static] 10.70.35.134/31
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

Tunnel to: 10.70.35.135/32
  Reference count: 5
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 10.67.121.135
    Next hop: tunnel-composite, 0x563bc4d16cdc, nhid 0
      VPN Label: Push 18, Reference count: 3
      Ingress Route: with [Static] 10.70.35.134/31
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

Tunnel to: 10.70.35.135/32
  Reference count: 5
  Next-hop type: UDP (forwarding-nexthop)
    Source address: 10.67.121.135
    Next hop: tunnel-composite, 0x563bc4d16a9c, nhid 0
      VPN Label: Push 17, Reference count: 3
      Ingress Route: with [Static] 10.70.35.134/31
      Traffic Statistics: Packets 0, Bytes 0
      State: Up
  Aggregate Traffic Statistics:

root@octo-test-jcnr-3>

root@octo-test-jcnr-3> show route table vpic-cust1.inet.0 | no-more

vpic-cust1.inet.0: 20 destinations, 20 routes (20 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

169.254.12.0/30    *[Direct/0] 21w1d 22:08:35
                    >  via enp65s0f1v2
169.254.12.1/32    *[Local/0] 21w1d 22:08:35
                       Local via enp65s0f1v2
169.254.12.4/30    *[Direct/0] 21w1d 22:08:35
                    >  via enp65s0f1v3
169.254.12.5/32    *[Local/0] 21w1d 22:08:35
                       Local via enp65s0f1v3
172.29.62.0/24     *[BGP/170] 2w3d 08:13:00, localpref 100
                      AS path: 65029 65029 65021 ?, validation-state: unverified
                    >  to 169.254.12.2 via enp65s0f1v2
172.29.63.0/24     *[BGP/170] 2w3d 08:13:00, localpref 100
                      AS path: 65029 65029 65021 ?, validation-state: unverified
                    >  to 169.254.12.2 via enp65s0f1v2
172.29.64.0/24     *[BGP/170] 2w3d 08:13:00, localpref 100
                      AS path: 65029 65029 65021 ?, validation-state: unverified
                    >  to 169.254.12.2 via enp65s0f1v2
172.29.66.0/24     *[BGP/170] 2w3d 08:13:00, localpref 100
                      AS path: 65029 65029 65021 ?, validation-state: unverified
                    >  to 169.254.12.2 via enp65s0f1v2
173.29.0.0/16      *[BGP/170] 4w1d 02:34:59, localpref 100
                      AS path: 65029 I, validation-state: unverified
                    >  to 169.254.12.2 via enp65s0f1v2
192.168.33.0/24    *[Direct/0] 21w1d 22:08:35
                    >  via enp65s0f1v1
192.168.33.11/32   *[Local/0] 21w1d 22:08:35
                       Local via enp65s0f1v1
192.168.41.0/24    *[BGP/170] 21w1d 22:08:25, localpref 100, from 10.70.35.129
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.67.121.135 dest 10.70.35.129), Push 16
192.168.42.0/24    *[BGP/170] 9w1d 12:21:46, localpref 100, from 10.70.35.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.67.121.135 dest 10.70.35.135), Push 19
192.168.42.21/32   *[BGP/170] 9w1d 12:21:46, localpref 100, from 10.70.35.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.67.121.135 dest 10.70.35.135), Push 19
192.168.101.0/24   *[BGP/170] 21w1d 21:23:48, localpref 100, from 10.70.35.129
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.67.121.135 dest 10.70.35.129), Push 16
192.168.210.0/24   *[BGP/170] 21w1d 19:08:26, localpref 100, from 10.70.35.129
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.67.121.135 dest 10.70.35.129), Push 16
192.168.220.0/24   *[BGP/170] 9w1d 12:25:18, localpref 100, from 10.70.35.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.67.121.135 dest 10.70.35.135), Push 17
192.168.221.0/24   *[BGP/170] 9w1d 12:25:18, localpref 100, from 10.70.35.135
                      AS path: I, validation-state: unverified
                    >  via Tunnel Composite, UDP (src 10.67.121.135 dest 10.70.35.135), Push 18
192.168.230.0/24   *[Direct/0] 21w1d 18:59:35
                    >  via jvknet1-51e5c20
192.168.230.21/32  *[Local/0] 21w1d 18:59:35
                       Local via jvknet1-51e5c20

root@octo-test-jcnr-3>
```