#### JCNR-1

***

```
[root@octo-test-jcnr-1 ~]# cat /etc/os-release
NAME="Rocky Linux"
VERSION="8.8 (Green Obsidian)"
ID="rocky"
ID_LIKE="rhel centos fedora"
VERSION_ID="8.8"
PLATFORM_ID="platform:el8"
PRETTY_NAME="Rocky Linux 8.8 (Green Obsidian)"
ANSI_COLOR="0;32"
LOGO="fedora-logo-icon"
CPE_NAME="cpe:/o:rocky:rocky:8:GA"
HOME_URL="https://rockylinux.org/"
BUG_REPORT_URL="https://bugs.rockylinux.org/"
SUPPORT_END="2029-05-31"
ROCKY_SUPPORT_PRODUCT="Rocky-Linux-8"
ROCKY_SUPPORT_PRODUCT_VERSION="8.8"
REDHAT_SUPPORT_PRODUCT="Rocky Linux"
REDHAT_SUPPORT_PRODUCT_VERSION="8.8"
[root@octo-test-jcnr-1 ~]#
[root@octo-test-jcnr-1 ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp65s0f0: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master bond0 state UP group default qlen 1000
    link/ether 40:a6:b7:6c:86:e0 brd ff:ff:ff:ff:ff:ff
4: tunl0@NONE: <NOARP,UP,LOWER_UP> mtu 1480 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ipip 0.0.0.0 brd 0.0.0.0
5: ip6tnl0@NONE: <NOARP,UP,LOWER_UP> mtu 1452 qdisc noqueue state UNKNOWN group default qlen 1000
    link/tunnel6 :: brd :: permaddr ae75:1044:42ac::
    inet6 fe80::ac75:10ff:fe44:42ac/64 scope link
       valid_lft forever preferred_lft forever
6: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 40:a6:b7:6c:86:e0 brd ff:ff:ff:ff:ff:ff
    inet 147.28.183.175/31 scope global noprefixroute bond0
       valid_lft forever preferred_lft forever
    inet6 2604:1380:4641:3500::1/127 scope global noprefixroute
       valid_lft forever preferred_lft forever
    inet6 fe80::42a6:b7ff:fe6c:86e0/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
7: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 02:42:3d:93:dc:b3 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
12: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN group default
    link/ether 6a:0a:4d:8a:6d:5e brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.0/32 scope global flannel.1
       valid_lft forever preferred_lft forever
    inet6 fe80::680a:4dff:fe8a:6d5e/64 scope link
       valid_lft forever preferred_lft forever
13: cni0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP group default qlen 1000
    link/ether 66:cd:9a:1c:11:81 brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.1/24 brd 10.244.0.255 scope global cni0
       valid_lft forever preferred_lft forever
    inet6 fe80::64cd:9aff:fe1c:1181/64 scope link
       valid_lft forever preferred_lft forever
14: veth3d931921@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 5e:8c:5b:62:5f:b5 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::5c8c:5bff:fe62:5fb5/64 scope link
       valid_lft forever preferred_lft forever
15: veth2fbf887b@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 4a:a0:fe:7c:85:52 brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::48a0:feff:fe7c:8552/64 scope link
       valid_lft forever preferred_lft forever
16: eth0: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 4a:ba:b9:f2:84:3a brd ff:ff:ff:ff:ff:ff
    inet 169.254.66.117/32 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::48ba:b9ff:fef2:843a/64 scope link
       valid_lft forever preferred_lft forever
17: __jcnr_dummy1: <NOARP,MASTER,UP,LOWER_UP> mtu 65575 qdisc noqueue state UP group default qlen 1000
    link/ether 22:4b:b3:5e:c0:5a brd ff:ff:ff:ff:ff:ff
18: gre0@NONE: <NOARP,UP,LOWER_UP> mtu 1476 qdisc noqueue state UNKNOWN group default qlen 1000
    link/gre 0.0.0.0 brd 0.0.0.0
19: gretap0@NONE: <BROADCAST,MULTICAST> mtu 1462 qdisc noop state DOWN group default qlen 1000
    link/ether 00:00:00:00:00:00 brd ff:ff:ff:ff:ff:ff
20: erspan0@NONE: <BROADCAST,MULTICAST> mtu 1450 qdisc noop state DOWN group default qlen 1000
    link/ether 00:00:00:00:00:00 brd ff:ff:ff:ff:ff:ff
21: sit0@NONE: <NOARP,UP,LOWER_UP> mtu 1480 qdisc noqueue state UNKNOWN group default qlen 1000
    link/sit 0.0.0.0 brd 0.0.0.0
    inet6 ::169.254.66.117/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.244.0.1/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.244.0.0/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::172.17.0.1/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.70.35.129/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::147.28.183.175/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::127.0.0.1/96 scope host
       valid_lft forever preferred_lft forever
39: enp65s0f1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 40:a6:b7:6c:86:e1 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42a6:b7ff:fe6c:86e1/64 scope link
       valid_lft forever preferred_lft forever
41: enp65s0f1v3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether c2:17:fa:88:43:7b brd ff:ff:ff:ff:ff:ff
42: enp65s0f1v2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether f6:be:ac:78:0f:01 brd ff:ff:ff:ff:ff:ff
51: enp65s0f0v3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 62:0d:e8:6c:6c:41 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::600d:e8ff:fe6c:6c41/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::c7f2:380d:b26e:71ee/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
52: enp65s0f0v1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether fa:13:11:7d:9a:b6 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::f813:11ff:fe7d:9ab6/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::d921:85da:c674:36f8/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
53: enp65s0f0v2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 5e:34:b2:d1:71:4c brd ff:ff:ff:ff:ff:ff
    inet6 fe80::5c34:b2ff:fed1:714c/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::aaab:6171:6132:14d5/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
94: lo0.0: <BROADCAST,UP,LOWER_UP> mtu 65535 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 4e:a5:bc:92:05:22 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::4ca5:bcff:fe92:522/64 scope link
       valid_lft forever preferred_lft forever
98: lsi: <BROADCAST,UP,LOWER_UP> mtu 65535 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 7e:95:cb:f1:a6:16 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::7c95:cbff:fef1:a616/64 scope link
       valid_lft forever preferred_lft forever
99: irb: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 36:1f:8d:1d:88:c3 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::341f:8dff:fe1d:88c3/64 scope link
       valid_lft forever preferred_lft forever
100: enp65s0f0v0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether aa:85:b6:2c:82:e8 brd ff:ff:ff:ff:ff:ff
    inet 10.70.35.129/31 scope global enp65s0f0v0
       valid_lft forever preferred_lft forever
    inet6 fe80::7962:7f9:65eb:5361/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::3c34:9cff:fe56:571e/64 scope link
       valid_lft forever preferred_lft forever
101: enp65s0f1v0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master __crpd-vrf2 state UNKNOWN group default qlen 1000
    link/ether 8a:1d:60:93:f6:cf brd ff:ff:ff:ff:ff:ff
    inet 192.168.41.11/24 scope global enp65s0f1v0
       valid_lft forever preferred_lft forever
    inet6 fe80::881d:60ff:fe93:f6cf/64 scope link
       valid_lft forever preferred_lft forever
102: enp65s0f1v1: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 9e:6b:69:71:86:b5 brd ff:ff:ff:ff:ff:ff
    inet 169.254.40.1/30 scope global enp65s0f1v1
       valid_lft forever preferred_lft forever
    inet6 fe80::d1cd:3332:70a5:2c96/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::7c50:eaff:fece:1c2d/64 scope link
       valid_lft forever preferred_lft forever
103: __crpd-vrf2: <MASTER,UP,LOWER_UP> mtu 65575 qdisc noqueue state UP group default qlen 1000
    link/ether c6:87:ab:0b:ae:0d brd ff:ff:ff:ff:ff:ff
110: veth2183d6eb@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 5e:f9:8a:03:a1:99 brd ff:ff:ff:ff:ff:ff link-netns e9507e56-32c4-4f55-a55c-7753c8669483
    inet6 fe80::5cf9:8aff:fe03:a199/64 scope link
       valid_lft forever preferred_lft forever
114: vethf86a49ff@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 1e:e6:b5:b8:74:d5 brd ff:ff:ff:ff:ff:ff link-netns 237446e0-ed51-4f47-a3bd-1c0d2013c7d6
    inet6 fe80::1ce6:b5ff:feb8:74d5/64 scope link
       valid_lft forever preferred_lft forever
116: jvknet1-237446e@if115: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 00:00:5e:00:01:00 brd ff:ff:ff:ff:ff:ff link-netns 237446e0-ed51-4f47-a3bd-1c0d2013c7d6
    inet 192.168.210.11/24 brd 192.168.210.255 scope global jvknet1-237446e
       valid_lft forever preferred_lft forever
    inet6 fe80::ac7a:54ff:fe82:f2bd/64 scope link
       valid_lft forever preferred_lft forever
[root@octo-test-jcnr-1 ~]# lspci | grep "Ethernet"
41:00.0 Ethernet controller: Intel Corporation Ethernet Controller XXV710 for 25GbE SFP28 (rev 02)
41:00.1 Ethernet controller: Intel Corporation Ethernet Controller XXV710 for 25GbE SFP28 (rev 02)
41:02.0 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.1 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.2 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.3 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.0 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.1 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.2 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.3 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
[root@octo-test-jcnr-1 ~]#
[root@octo-test-jcnr-1 ~]# kubectl version
WARNING: This version information is deprecated and will be replaced with the output from kubectl version --short.  Use --output=yaml|json to get the full version.
Client Version: version.Info{Major:"1", Minor:"27", GitVersion:"v1.27.4", GitCommit:"fa3d7990104d7c1f16943a67f11b154b71f6a132", GitTreeState:"clean", BuildDate:"2023-07-19T12:20:54Z", GoVersion:"go1.20.6", Compiler:"gc", Platform:"linux/amd64"}
Kustomize Version: v5.0.1
Server Version: version.Info{Major:"1", Minor:"26", GitVersion:"v1.26.1", GitCommit:"8f94681cd294aa8cfd3407b8191f6c70214973a4", GitTreeState:"clean", BuildDate:"2023-01-18T15:51:25Z", GoVersion:"go1.19.5", Compiler:"gc", Platform:"linux/amd64"}
[root@octo-test-jcnr-1 ~]#
[root@octo-test-jcnr-1 ~]# kubectl get pod -A
NAMESPACE         NAME                                       READY   STATUS    RESTARTS   AGE
contrail-deploy   contrail-k8s-deployer-849b7f94b9-4t9ck     1/1     Running   0          154d
contrail          contrail-vrouter-masters-48n27             3/3     Running   0          154d
jcnr              kube-crpd-worker-sts-0                     1/1     Running   0          154d
jcnr              odu-pktgen-1                               1/1     Running   0          148d
jcnr              syslog-ng-b5pzj                            1/1     Running   0          154d
kube-flannel      kube-flannel-ds-t9kqw                      1/1     Running   0          167d
kube-system       coredns-7b6dc7894d-q6cwx                   1/1     Running   0          167d
kube-system       coredns-7b6dc7894d-wvql2                   1/1     Running   0          167d
kube-system       etcd-octo-test-jcnr-1                      1/1     Running   0          167d
kube-system       kube-apiserver-octo-test-jcnr-1            1/1     Running   0          167d
kube-system       kube-controller-manager-octo-test-jcnr-1   1/1     Running   0          167d
kube-system       kube-multus-ds-k7m5t                       1/1     Running   0          167d
kube-system       kube-proxy-np7dt                           1/1     Running   0          167d
kube-system       kube-scheduler-octo-test-jcnr-1            1/1     Running   0          167d
vpic-cust1        vpic-kernel-pod-1                          1/1     Running   0          148d
[root@octo-test-jcnr-1 ~]#
```

#### JCNR-2

***

```
[root@octo-test-jcnr-2 ~]# cat /etc/os-release
NAME="Rocky Linux"
VERSION="8.8 (Green Obsidian)"
ID="rocky"
ID_LIKE="rhel centos fedora"
VERSION_ID="8.8"
PLATFORM_ID="platform:el8"
PRETTY_NAME="Rocky Linux 8.8 (Green Obsidian)"
ANSI_COLOR="0;32"
LOGO="fedora-logo-icon"
CPE_NAME="cpe:/o:rocky:rocky:8:GA"
HOME_URL="https://rockylinux.org/"
BUG_REPORT_URL="https://bugs.rockylinux.org/"
SUPPORT_END="2029-05-31"
ROCKY_SUPPORT_PRODUCT="Rocky-Linux-8"
ROCKY_SUPPORT_PRODUCT_VERSION="8.8"
REDHAT_SUPPORT_PRODUCT="Rocky Linux"
REDHAT_SUPPORT_PRODUCT_VERSION="8.8"
[root@octo-test-jcnr-2 ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 1.2.3.4/32 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp65s0f0: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master bond0 state UP group default qlen 1000
    link/ether f8:f2:1e:a6:a6:d0 brd ff:ff:ff:ff:ff:ff
3: enp65s0f1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether f8:f2:1e:a6:a6:d1 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::faf2:1eff:fea6:a6d1/64 scope link
       valid_lft forever preferred_lft forever
4: tunl0@NONE: <NOARP,UP,LOWER_UP> mtu 1480 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ipip 0.0.0.0 brd 0.0.0.0
5: ip6tnl0@NONE: <NOARP,UP,LOWER_UP> mtu 1452 qdisc noqueue state UNKNOWN group default qlen 1000
    link/tunnel6 :: brd :: permaddr aa15:2446:d22a::
    inet6 fe80::a815:24ff:fe46:d22a/64 scope link
       valid_lft forever preferred_lft forever
6: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether f8:f2:1e:a6:a6:d0 brd ff:ff:ff:ff:ff:ff
    inet 147.75.35.221/31 scope global noprefixroute bond0
       valid_lft forever preferred_lft forever
    inet6 2604:1380:4641:3500::7/127 scope global noprefixroute
       valid_lft forever preferred_lft forever
    inet6 fe80::faf2:1eff:fea6:a6d0/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
7: enp65s0f1v3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 2a:c0:bd:83:aa:00 brd ff:ff:ff:ff:ff:ff
8: enp65s0f0v1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether d2:d5:2b:34:57:fd brd ff:ff:ff:ff:ff:ff
    inet6 fe80::d0d5:2bff:fe34:57fd/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::a2e0:f5ed:a962:bac6/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
13: enp65s0f0v3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 26:83:35:92:73:da brd ff:ff:ff:ff:ff:ff
    inet6 fe80::2483:35ff:fe92:73da/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::e14c:1860:d0e6:da7d/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
14: enp65s0f0v2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether da:61:e5:19:4f:2c brd ff:ff:ff:ff:ff:ff
    inet6 fe80::d861:e5ff:fe19:4f2c/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::b0e0:dce6:ba61:6bcf/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
15: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 02:42:2e:0d:7d:5a brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:2eff:fe0d:7d5a/64 scope link
       valid_lft forever preferred_lft forever
16: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN group default
    link/ether da:87:f1:c8:f6:7d brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.0/32 scope global flannel.1
       valid_lft forever preferred_lft forever
    inet6 fe80::d887:f1ff:fec8:f67d/64 scope link
       valid_lft forever preferred_lft forever
17: cni0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP group default qlen 1000
    link/ether 6a:74:d2:8f:b3:ed brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.1/24 brd 10.244.0.255 scope global cni0
       valid_lft forever preferred_lft forever
    inet6 fe80::6874:d2ff:fe8f:b3ed/64 scope link
       valid_lft forever preferred_lft forever
18: veth64e75716@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 26:b6:f6:b2:d0:da brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::24b6:f6ff:feb2:d0da/64 scope link
       valid_lft forever preferred_lft forever
19: veth260144f2@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 2e:71:f3:f7:a7:c0 brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::2c71:f3ff:fef7:a7c0/64 scope link
       valid_lft forever preferred_lft forever
20: eth0: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 02:53:31:f6:85:36 brd ff:ff:ff:ff:ff:ff
    inet 169.254.5.0/32 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::53:31ff:fef6:8536/64 scope link
       valid_lft forever preferred_lft forever
21: __jcnr_dummy1: <NOARP,MASTER,UP,LOWER_UP> mtu 65575 qdisc noqueue state UP group default qlen 1000
    link/ether 7a:71:42:55:c3:64 brd ff:ff:ff:ff:ff:ff
22: gre0@NONE: <NOARP,UP,LOWER_UP> mtu 1476 qdisc noqueue state UNKNOWN group default qlen 1000
    link/gre 0.0.0.0 brd 0.0.0.0
23: gretap0@NONE: <BROADCAST,MULTICAST> mtu 1462 qdisc noop state DOWN group default qlen 1000
    link/ether 00:00:00:00:00:00 brd ff:ff:ff:ff:ff:ff
24: erspan0@NONE: <BROADCAST,MULTICAST> mtu 1450 qdisc noop state DOWN group default qlen 1000
    link/ether 00:00:00:00:00:00 brd ff:ff:ff:ff:ff:ff
25: sit0@NONE: <NOARP,UP,LOWER_UP> mtu 1480 qdisc noqueue state UNKNOWN group default qlen 1000
    link/sit 0.0.0.0 brd 0.0.0.0
    inet6 ::169.254.40.2/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::169.254.5.0/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.244.0.1/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.244.0.0/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::172.17.0.1/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.70.35.135/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::147.75.35.221/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::127.0.0.1/96 scope host
       valid_lft forever preferred_lft forever
57: lo0.0: <BROADCAST,UP,LOWER_UP> mtu 65535 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether ea:86:a8:8f:11:70 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::e886:a8ff:fe8f:1170/64 scope link
       valid_lft forever preferred_lft forever
62: lsi: <BROADCAST,UP,LOWER_UP> mtu 65535 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether ce:4a:0b:7d:e3:1d brd ff:ff:ff:ff:ff:ff
    inet6 fe80::cc4a:bff:fe7d:e31d/64 scope link
       valid_lft forever preferred_lft forever
63: irb: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 8e:bf:bb:25:63:44 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::8cbf:bbff:fe25:6344/64 scope link
       valid_lft forever preferred_lft forever
69: veth373b9c72@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether e6:88:48:b1:a4:83 brd ff:ff:ff:ff:ff:ff link-netns d0e10d40-93a2-4f0e-ad31-43dca14903b6
    inet6 fe80::e488:48ff:feb1:a483/64 scope link
       valid_lft forever preferred_lft forever
71: jvknet1-d0e10d4@if70: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 00:00:5e:00:01:00 brd ff:ff:ff:ff:ff:ff link-netns d0e10d40-93a2-4f0e-ad31-43dca14903b6
    inet 192.168.220.11/24 brd 192.168.220.255 scope global jvknet1-d0e10d4
       valid_lft forever preferred_lft forever
    inet6 fe80::b8f1:dcff:fe33:5b2b/64 scope link
       valid_lft forever preferred_lft forever
72: virbr0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default qlen 1000
    link/ether 52:54:00:30:bc:33 brd ff:ff:ff:ff:ff:ff
    inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
       valid_lft forever preferred_lft forever
73: veth7390ff11@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 76:12:9f:71:ee:c4 brd ff:ff:ff:ff:ff:ff link-netnsid 3
    inet6 fe80::7412:9fff:fe71:eec4/64 scope link
       valid_lft forever preferred_lft forever
74: veth3af363ed@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 1e:f7:3f:40:f8:5e brd ff:ff:ff:ff:ff:ff link-netnsid 4
    inet6 fe80::1cf7:3fff:fe40:f85e/64 scope link
       valid_lft forever preferred_lft forever
76: veth220b4f54@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 7e:c4:00:51:ba:65 brd ff:ff:ff:ff:ff:ff link-netnsid 5
    inet6 fe80::7cc4:ff:fe51:ba65/64 scope link
       valid_lft forever preferred_lft forever
77: vethbafdda89@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 82:52:bb:db:e8:40 brd ff:ff:ff:ff:ff:ff link-netnsid 6
    inet6 fe80::8052:bbff:fedb:e840/64 scope link
       valid_lft forever preferred_lft forever
78: veth16665c5b@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 5a:ee:97:5b:7e:e1 brd ff:ff:ff:ff:ff:ff link-netnsid 7
    inet6 fe80::58ee:97ff:fe5b:7ee1/64 scope link
       valid_lft forever preferred_lft forever
79: vethc8eb3f45@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 52:6a:d1:55:1b:15 brd ff:ff:ff:ff:ff:ff link-netnsid 8
    inet6 fe80::506a:d1ff:fe55:1b15/64 scope link
       valid_lft forever preferred_lft forever
89: vethdbbd198b@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 22:e4:5e:13:37:af brd ff:ff:ff:ff:ff:ff link-netns 91c21fdc-3c47-453c-a454-81113a229c38
    inet6 fe80::20e4:5eff:fe13:37af/64 scope link
       valid_lft forever preferred_lft forever
91: jvknet2-91c21fd@if90: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 00:00:5e:00:01:00 brd ff:ff:ff:ff:ff:ff link-netns 91c21fdc-3c47-453c-a454-81113a229c38
    inet 192.168.221.11/24 brd 192.168.221.255 scope global jvknet2-91c21fd
       valid_lft forever preferred_lft forever
    inet6 fe80::88c5:eff:feb2:744a/64 scope link
       valid_lft forever preferred_lft forever
92: enp65s0f0v0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether fe:80:f1:d6:fd:ca brd ff:ff:ff:ff:ff:ff
    inet 10.70.35.135/31 scope global enp65s0f0v0
       valid_lft forever preferred_lft forever
    inet6 fe80::94bd:3ab2:cdbb:5d0f/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::fc80:f1ff:fed6:fdca/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::c4a4:e7ff:fe64:dbd1/64 scope link
       valid_lft forever preferred_lft forever
93: enp65s0f1v0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 9e:76:8d:a4:4c:0d brd ff:ff:ff:ff:ff:ff
    inet6 fe80::125d:93a:3781:e28b/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::d084:fcff:fe98:1292/64 scope link
       valid_lft forever preferred_lft forever
94: enp65s0f1v1: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master __crpd-vrf2 state UNKNOWN group default qlen 1000
    link/ether 0e:ec:1f:e5:b3:2c brd ff:ff:ff:ff:ff:ff
    inet 192.168.42.11/24 scope global enp65s0f1v1
       valid_lft forever preferred_lft forever
    inet6 fe80::cec:1fff:fee5:b32c/64 scope link
       valid_lft forever preferred_lft forever
95: enp65s0f1v2: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether e2:42:b9:68:51:10 brd ff:ff:ff:ff:ff:ff
    inet 169.254.40.2/30 scope global enp65s0f1v2
       valid_lft forever preferred_lft forever
    inet6 fe80::1ba9:d486:b8bb:f212/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::bc02:a7ff:fe2b:b828/64 scope link
       valid_lft forever preferred_lft forever
97: __crpd-vrf2: <MASTER,UP,LOWER_UP> mtu 65575 qdisc noqueue state UP group default qlen 1000
    link/ether 1e:65:02:0b:32:d3 brd ff:ff:ff:ff:ff:ff
[root@octo-test-jcnr-2 ~]# lspci | grep "Ethernet"
41:00.0 Ethernet controller: Intel Corporation Ethernet Controller X710 for 10GbE SFP+ (rev 02)
41:00.1 Ethernet controller: Intel Corporation Ethernet Controller X710 for 10GbE SFP+ (rev 02)
41:02.0 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.1 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.2 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.3 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.0 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.1 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.2 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.3 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
[root@octo-test-jcnr-2 ~]# kubectl get pod -A
NAMESPACE         NAME                                       READY   STATUS    RESTARTS       AGE
contrail-deploy   contrail-k8s-deployer-584f55bdc-nntl8      1/1     Running   0              148d
contrail          contrail-vrouter-masters-m7cd6             3/3     Running   0              64d
jcnr              kube-crpd-worker-sts-0                     1/1     Running   0              64d
jcnr              syslog-ng-rg75l                            1/1     Running   0              148d
kube-flannel      kube-flannel-ds-66tmw                      1/1     Running   0              155d
kube-system       coredns-5d78c9869d-nd55b                   1/1     Running   0              155d
kube-system       coredns-5d78c9869d-tswxk                   1/1     Running   0              155d
kube-system       etcd-octo-test-jcnr-2                      1/1     Running   1 (155d ago)   155d
kube-system       kube-apiserver-octo-test-jcnr-2            1/1     Running   1 (155d ago)   155d
kube-system       kube-controller-manager-octo-test-jcnr-2   1/1     Running   1 (155d ago)   155d
kube-system       kube-multus-ds-zhv4x                       1/1     Running   0              155d
kube-system       kube-proxy-kch4h                           1/1     Running   1 (155d ago)   155d
kube-system       kube-scheduler-octo-test-jcnr-2            1/1     Running   1 (155d ago)   155d
kubevirt          virt-api-66859f4c8d-9zcpx                  1/1     Running   0              126d
kubevirt          virt-controller-8545966675-5xzn8           1/1     Running   0              126d
kubevirt          virt-controller-8545966675-rx7t8           1/1     Running   0              126d
kubevirt          virt-handler-8s4sw                         1/1     Running   0              126d
kubevirt          virt-operator-6c649b9567-fzb5f             1/1     Running   0              126d
kubevirt          virt-operator-6c649b9567-h575w             1/1     Running   0              126d
vpic-cust1        vpic-kernel-pod-2                          1/1     Running   0              148d
vpic-cust1        vpic-vm-pod                                1/1     Running   0              120d
[root@octo-test-jcnr-2 ~]#
```

#### JCNR-3

***

```
[root@octo-test-jcnr-3 ~]# cat /etc/os-release
NAME="Rocky Linux"
VERSION="8.8 (Green Obsidian)"
ID="rocky"
ID_LIKE="rhel centos fedora"
VERSION_ID="8.8"
PLATFORM_ID="platform:el8"
PRETTY_NAME="Rocky Linux 8.8 (Green Obsidian)"
ANSI_COLOR="0;32"
LOGO="fedora-logo-icon"
CPE_NAME="cpe:/o:rocky:rocky:8:GA"
HOME_URL="https://rockylinux.org/"
BUG_REPORT_URL="https://bugs.rockylinux.org/"
SUPPORT_END="2029-05-31"
ROCKY_SUPPORT_PRODUCT="Rocky-Linux-8"
ROCKY_SUPPORT_PRODUCT_VERSION="8.8"
REDHAT_SUPPORT_PRODUCT="Rocky Linux"
REDHAT_SUPPORT_PRODUCT_VERSION="8.8"
[root@octo-test-jcnr-3 ~]#
[root@octo-test-jcnr-3 ~]# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 1.2.3.4/32 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp65s0f0: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master bond0 state UP group default qlen 1000
    link/ether 40:a6:b7:70:da:e0 brd ff:ff:ff:ff:ff:ff
3: enp65s0f1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 40:a6:b7:70:da:e1 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::42a6:b7ff:fe70:dae1/64 scope link
       valid_lft forever preferred_lft forever
4: tunl0@NONE: <NOARP,UP,LOWER_UP> mtu 1480 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ipip 0.0.0.0 brd 0.0.0.0
5: ip6tnl0@NONE: <NOARP,UP,LOWER_UP> mtu 1452 qdisc noqueue state UNKNOWN group default qlen 1000
    link/tunnel6 :: brd :: permaddr 2613:9421:227e::
    inet6 fe80::2413:94ff:fe21:227e/64 scope link
       valid_lft forever preferred_lft forever
6: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 40:a6:b7:70:da:e0 brd ff:ff:ff:ff:ff:ff
    inet 139.178.88.65/31 scope global bond0
       valid_lft forever preferred_lft forever
    inet6 2604:1380:1000:d600::5/127 scope global noprefixroute
       valid_lft forever preferred_lft forever
    inet6 fe80::42a6:b7ff:fe70:dae0/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
13: enp65s0f0v3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 26:c7:a4:f7:39:95 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::58e8:bd44:5758:7da7/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
14: enp65s0f0v2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether aa:79:75:dc:b9:80 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::fc0a:40cc:a3f8:2b8/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
15: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 02:42:20:bf:1c:7e brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
16: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN group default
    link/ether ea:73:ee:74:fd:90 brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.0/32 scope global flannel.1
       valid_lft forever preferred_lft forever
    inet6 fe80::e873:eeff:fe74:fd90/64 scope link
       valid_lft forever preferred_lft forever
17: cni0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP group default qlen 1000
    link/ether 0e:c5:e0:73:05:e9 brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.1/24 brd 10.244.0.255 scope global cni0
       valid_lft forever preferred_lft forever
    inet6 fe80::cc5:e0ff:fe73:5e9/64 scope link
       valid_lft forever preferred_lft forever
18: vethc9ef06f8@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 82:86:d7:94:ed:0f brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::8086:d7ff:fe94:ed0f/64 scope link
       valid_lft forever preferred_lft forever
19: veth370be25d@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether 4a:16:37:e0:e2:9c brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::4816:37ff:fee0:e29c/64 scope link
       valid_lft forever preferred_lft forever
20: eth0: <BROADCAST,NOARP,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 3e:da:1a:e5:7d:7d brd ff:ff:ff:ff:ff:ff
    inet 169.254.152.42/32 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::3cda:1aff:fee5:7d7d/64 scope link
       valid_lft forever preferred_lft forever
21: __jcnr_dummy1: <NOARP,MASTER,UP,LOWER_UP> mtu 65575 qdisc noqueue state UP group default qlen 1000
    link/ether 92:e2:06:76:cf:20 brd ff:ff:ff:ff:ff:ff
22: gre0@NONE: <NOARP,UP,LOWER_UP> mtu 1476 qdisc noqueue state UNKNOWN group default qlen 1000
    link/gre 0.0.0.0 brd 0.0.0.0
23: gretap0@NONE: <BROADCAST,MULTICAST> mtu 1462 qdisc noop state DOWN group default qlen 1000
    link/ether 00:00:00:00:00:00 brd ff:ff:ff:ff:ff:ff
24: erspan0@NONE: <BROADCAST,MULTICAST> mtu 1450 qdisc noop state DOWN group default qlen 1000
    link/ether 00:00:00:00:00:00 brd ff:ff:ff:ff:ff:ff
25: sit0@NONE: <NOARP,UP,LOWER_UP> mtu 1480 qdisc noqueue state UNKNOWN group default qlen 1000
    link/sit 0.0.0.0 brd 0.0.0.0
    inet6 ::169.254.152.42/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.244.0.1/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.244.0.0/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::172.17.0.1/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::10.67.121.135/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::139.178.88.65/96 scope global
       valid_lft forever preferred_lft forever
    inet6 ::1.2.3.4/96 scope host
       valid_lft forever preferred_lft forever
    inet6 ::127.0.0.1/96 scope host
       valid_lft forever preferred_lft forever
100: lo0.0: <BROADCAST,UP,LOWER_UP> mtu 65535 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 3a:a1:81:e8:87:ed brd ff:ff:ff:ff:ff:ff
    inet6 fe80::38a1:81ff:fee8:87ed/64 scope link
       valid_lft forever preferred_lft forever
107: lsi: <BROADCAST,UP,LOWER_UP> mtu 65535 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 56:71:fa:a8:23:ce brd ff:ff:ff:ff:ff:ff
    inet6 fe80::5471:faff:fea8:23ce/64 scope link
       valid_lft forever preferred_lft forever
108: irb: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    link/ether 3a:73:b2:61:bf:03 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::3873:b2ff:fe61:bf03/64 scope link
       valid_lft forever preferred_lft forever
109: enp65s0f0v0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether be:2c:66:21:50:4e brd ff:ff:ff:ff:ff:ff
    inet 10.67.121.135/31 scope global enp65s0f0v0
       valid_lft forever preferred_lft forever
    inet6 fe80::9034:865b:5119:e7e1/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::bc58:efff:fed2:c549/64 scope link
       valid_lft forever preferred_lft forever
110: enp65s0f0v1: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether f6:5d:f6:14:f9:e4 brd ff:ff:ff:ff:ff:ff
    inet 139.178.88.65/31 scope global enp65s0f0v1
       valid_lft forever preferred_lft forever
    inet6 fe80::5f16:bda5:e915:6e22/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::d0f5:25ff:fed2:6f9c/64 scope link
       valid_lft forever preferred_lft forever
111: enp65s0f1v0: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether ca:d3:fa:eb:3a:2c brd ff:ff:ff:ff:ff:ff
    inet6 fe80::938e:77c9:78cc:9ef9/64 scope link
       valid_lft forever preferred_lft forever
    inet6 fe80::f023:11ff:fe1b:3057/64 scope link
       valid_lft forever preferred_lft forever
112: enp65s0f1v1: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master __crpd-vrf2 state UNKNOWN group default qlen 1000
    link/ether 22:10:5c:28:9f:2d brd ff:ff:ff:ff:ff:ff
    inet 192.168.33.11/24 scope global enp65s0f1v1
       valid_lft forever preferred_lft forever
    inet6 fe80::2010:5cff:fe28:9f2d/64 scope link
       valid_lft forever preferred_lft forever
113: enp65s0f1v2: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master __crpd-vrf2 state UNKNOWN group default qlen 1000
    link/ether 9a:30:96:66:a9:2e brd ff:ff:ff:ff:ff:ff
    inet 169.254.12.1/30 scope global enp65s0f1v2
       valid_lft forever preferred_lft forever
    inet6 fe80::9830:96ff:fe66:a92e/64 scope link
       valid_lft forever preferred_lft forever
114: enp65s0f1v3: <BROADCAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master __crpd-vrf2 state UNKNOWN group default qlen 1000
    link/ether 6e:01:97:d6:5b:a3 brd ff:ff:ff:ff:ff:ff
    inet 169.254.12.5/30 scope global enp65s0f1v3
       valid_lft forever preferred_lft forever
    inet6 fe80::6c01:97ff:fed6:5ba3/64 scope link
       valid_lft forever preferred_lft forever
115: __crpd-vrf2: <MASTER,UP,LOWER_UP> mtu 65575 qdisc noqueue state UP group default qlen 1000
    link/ether 9a:17:85:de:34:15 brd ff:ff:ff:ff:ff:ff
116: vethde65034f@if8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default
    link/ether d6:75:1f:e7:c8:37 brd ff:ff:ff:ff:ff:ff link-netns 51e5c20a-e114-4aff-8c8e-036489e7ee85
    inet6 fe80::d475:1fff:fee7:c837/64 scope link
       valid_lft forever preferred_lft forever
118: jvknet1-51e5c20@if117: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 00:00:5e:00:01:00 brd ff:ff:ff:ff:ff:ff link-netns 51e5c20a-e114-4aff-8c8e-036489e7ee85
    inet 192.168.230.11/24 brd 192.168.230.255 scope global jvknet1-51e5c20
       valid_lft forever preferred_lft forever
    inet6 fe80::49a:98ff:fe93:4fde/64 scope link
       valid_lft forever preferred_lft forever
[root@octo-test-jcnr-3 ~]# lspci | grep "Ethernet"
41:00.0 Ethernet controller: Intel Corporation Ethernet Controller XXV710 for 25GbE SFP28 (rev 02)
41:00.1 Ethernet controller: Intel Corporation Ethernet Controller XXV710 for 25GbE SFP28 (rev 02)
41:02.0 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.1 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.2 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:02.3 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.0 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.1 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.2 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
41:0a.3 Ethernet controller: Intel Corporation Ethernet Virtual Function 700 Series (rev 02)
[root@octo-test-jcnr-3 ~]#
[root@octo-test-jcnr-3 ~]# kubectl version
Client Version: v1.28.1
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
Server Version: v1.27.1
[root@octo-test-jcnr-3 ~]# kubectl get pod -A
NAMESPACE         NAME                                       READY   STATUS    RESTARTS       AGE
contrail-deploy   contrail-k8s-deployer-584f55bdc-fcvb4      1/1     Running   0              148d
contrail          contrail-vrouter-masters-dc6n6             3/3     Running   0              148d
jcnr              kube-crpd-worker-sts-0                     1/1     Running   0              148d
jcnr              syslog-ng-f55rn                            1/1     Running   0              148d
kube-flannel      kube-flannel-ds-bfk75                      1/1     Running   1 (149d ago)   149d
kube-system       coredns-5d78c9869d-lxdnq                   1/1     Running   1 (149d ago)   149d
kube-system       coredns-5d78c9869d-p4hh6                   1/1     Running   1 (149d ago)   149d
kube-system       etcd-octo-test-jcnr-3                      1/1     Running   1 (149d ago)   149d
kube-system       kube-apiserver-octo-test-jcnr-3            1/1     Running   1 (149d ago)   149d
kube-system       kube-controller-manager-octo-test-jcnr-3   1/1     Running   1 (149d ago)   149d
kube-system       kube-multus-ds-f9s9w                       1/1     Running   3 (149d ago)   149d
kube-system       kube-proxy-627fq                           1/1     Running   1 (149d ago)   149d
kube-system       kube-scheduler-octo-test-jcnr-3            1/1     Running   1 (149d ago)   149d
vpic-cust1        vpic-kernel-pod-3                          1/1     Running   0              148d
[root@octo-test-jcnr-3 ~]#
```
