## JCNR JUNOS configurations from the three JCNR nodes.

### JCNR-1

***

```
root@octo-test-jcnr-1> show version
Hostname: octo-test-jcnr-1
Model: cRPD
Junos: 23.2R1.14
cRPD package version : 23.2R1.14 built by builder on 2023-06-22 13:51:13 UTC

root@octo-test-jcnr-1>

root@octo-test-jcnr-1> show configuration | display inheritance no-comments | except #
apply-flags omit;
version 20230622.092901_builder.r1346868;
apply-macro ht {
    jcnr;
}
system {
    root-authentication {
    }
    commit {
        xpath;
        constraints {
            direct-access;
        }
        notification {
            configuration-diff-format xml;
        }
    }
    scripts {
        action {
            max-datasize 256m;
        }
        language python3;
    }
    services {
        ssh {
            root-login allow;
            port 24;
        }
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        address 127.0.0.1;
                        port 50051;
                    }
                    skip-authentication;
                }
            }
        }
        netconf {
            ssh;
        }
    }
    license {
        keys {
            key "JUNOS892191212 aeaqie alakap hs6c2a eqaaad 5adsqo zm7quo 3hqrmy hg74fs lzcbra wvagfc zxvq7a nwwdy2 63hajk u26llp mbk4wv sidbdz";
        }
    }
}
interfaces {
    enp65s0f0v0 {
        unit 0 {
            family inet {
                address 10.70.35.129/31;
            }
        }
    }
    enp65s0f1v0 {
        unit 0 {
            family inet {
                address 192.168.41.11/24;
            }
        }
    }
    enp65s0f1v1 {
        unit 0 {
            family inet {
                address 169.254.40.1/30;
            }
        }
    }
}
event-options {
    policy save_config {
        events UI_COMMIT_COMPLETED;
        then {
            execute-commands {
                commands {
                    "start shell sh command /config/scripts/save-config.sh";
                }
                output-format text;
            }
        }
    }
}
policy-options {
    policy-statement send-direct {
        term 2 {
            from protocol direct;
            then accept;
        }
    }
    policy-statement udp-export {
        then {
            community add udp;
        }
    }
    community udp members encapsulation:0L:13;
}
routing-instances {
    vpic-cust1 {
        instance-type vrf;
        routing-options {
            static {
                route 192.168.210.21/32 {
                    qualified-next-hop 192.168.210.21 {
                        interface jvknet1-237446e;
                    }
                }
                route 192.168.101.21/32 {
                    qualified-next-hop 192.168.101.21 {
                        interface vhostnet1-e9507e56-32c4-4f55-a5;
                    }
                }
            }
        }
        interface enp65s0f1v0;
        interface jvknet1-237446e;
        interface vhostnet1-e9507e56-32c4-4f55-a5;
        route-distinguisher 100:1;
        vrf-target target:100:1;
        vrf-table-label;
    }
}
routing-options {
    route-distinguisher-id 100.0.0.0;
    resolution {
        rib :gribi.inet6.0 {
            inet6-resolution-ribs :gribi.inet6.0;
        }
    }
    autonomous-system 65000;
    static {
        route 10.67.121.134/31 next-hop 10.70.35.128;
    }
    dynamic-tunnels {
        forwarding-rib {
            inet.0;
        }
        to-jcnr-2 {
            source-address 169.254.40.1;
            udp;
            destination-networks {
                169.254.40.2/32;
            }
        }
        to-jcnr-3 {
            source-address 10.70.35.129;
            udp;
            destination-networks {
                10.67.121.135/32;
            }
        }
    }
    forwarding-table {
        channel vrouter {
            protocol {
                protocol-type gRPC;
                destination 127.0.0.1:50052;
            }
        }
    }
}
protocols {
    bgp {
        group vpic-inter-metro {
            type internal;
            local-address 10.70.35.129;
            family inet-vpn {
                unicast;
            }
            export udp-export;
            neighbor 10.67.121.135;
            vpn-apply-export;
        }
        group vpic-intra-metro {
            type internal;
            local-address 169.254.40.1;
            family inet-vpn {
                unicast;
            }
            export udp-export;
            neighbor 169.254.40.2;
        }
    }
    mpls {
        interface enp65s0f1v1;
        interface enp65s0f0v0;
    }
}
```

### JCNR-2

***

```
root@octo-test-jcnr-2> show version
Hostname: octo-test-jcnr-2
Model: cRPD
Junos: 23.2R1.14
cRPD package version : 23.2R1.14 built by builder on 2023-06-22 13:51:13 UTC

root@octo-test-jcnr-2> show configuration | display inheritance no-comments | except #
apply-flags omit;
version 20230622.092901_builder.r1346868;
apply-macro ht {
    jcnr;
}
system {
    root-authentication {
    }
    commit {
        xpath;
        constraints {
            direct-access;
        }
        notification {
            configuration-diff-format xml;
        }
    }
    scripts {
        action {
            max-datasize 256m;
        }
        language python3;
    }
    services {
        ssh {
            root-login allow;
            port 24;
        }
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        address 127.0.0.1;
                        port 50051;
                    }
                    skip-authentication;
                }
            }
        }
        netconf {
            ssh;
        }
    }
    license {
        keys {
            key "JUNOS892191212 aeaqie alakap hs6c2a eqaaad 5adsqo zm7quo 3hqrmy hg74fs lzcbra wvagfc zxvq7a nwwdy2 63hajk u26llp mbk4wv sidbdz";
        }
    }
}
interfaces {
    enp65s0f0v0 {
        unit 0 {
            family inet {
                address 10.70.35.135/31;
            }
        }
    }
    enp65s0f1v1 {
        unit 0 {
            family inet {
                address 192.168.42.11/24;
            }
        }
    }
    enp65s0f1v2 {
        unit 0 {
            family inet {
                address 169.254.40.2/30;
            }
        }
    }
}
event-options {
    policy save_config {
        events UI_COMMIT_COMPLETED;
        then {
            execute-commands {
                commands {
                    "start shell sh command /config/scripts/save-config.sh";
                }
                output-format text;
            }
        }
    }
}
policy-options {
    policy-statement send-direct {
        term 2 {
            from protocol direct;
            then accept;
        }
    }
    policy-statement udp-export {
        then {
            community add udp;
        }
    }
    community udp members encapsulation:0L:13;
}
routing-instances {
    vpic-cust1 {
        instance-type vrf;
        routing-options {
            static {
                route 192.168.42.21/32 next-hop 192.168.42.21;
                route 192.168.220.21/32 {
                    qualified-next-hop 192.168.220.21 {
                        interface jvknet1-d0e10d4;
                    }
                }
                route 192.168.221.21/32 {
                    qualified-next-hop 192.168.221.21 {
                        interface jvknet2-91c21fd;
                    }
                }
            }
        }
        interface enp65s0f1v1;
        interface jvknet1-d0e10d4;
        interface jvknet2-91c21fd;
        route-distinguisher 100:1;
        vrf-target target:100:1;
    }
}
routing-options {
    route-distinguisher-id 100.0.0.0;
    resolution {
        rib :gribi.inet6.0 {
            inet6-resolution-ribs :gribi.inet6.0;
        }
    }
    autonomous-system 65000;
    static {
        route 10.67.121.134/31 next-hop 10.70.35.134;
    }
    dynamic-tunnels {
        forwarding-rib {
            inet.0;
        }
        dyn-tunnels {
            source-address 10.70.35.135;
            udp;
            destination-networks {
                10.67.121.135/32;
            }
        }
        to-jcnr-1 {
            source-address 169.254.40.2;
            udp;
            destination-networks {
                169.254.40.1/32;
            }
        }
    }
    forwarding-table {
        channel vrouter {
            protocol {
                protocol-type gRPC;
                destination 127.0.0.1:50052;
            }
        }
    }
}
protocols {
    bgp {
        group vpic-inter-metro {
            type internal;
            local-address 10.70.35.135;
            family inet-vpn {
                unicast;
            }
            export udp-export;
            bgp-identifier 10.70.35.135;
            neighbor 10.67.121.135;
            vpn-apply-export;
        }
        group vpic-intra-metro {
            type internal;
            local-address 169.254.40.2;
            family inet-vpn {
                unicast;
            }
            export [ send-direct udp-export ];
            neighbor 169.254.40.1;
        }
    }
    mpls {
        interface enp65s0f0v0;
        interface enp65s0f1v2;
    }
}

root@octo-test-jcnr-2>
```
### JCNR-3

***

```
root@octo-test-jcnr-3> show version
Hostname: octo-test-jcnr-3
Model: cRPD
Junos: 23.2R1.14
cRPD package version : 23.2R1.14 built by builder on 2023-06-22 13:51:13 UTC

root@octo-test-jcnr-3> show configuration | display inheritance no-comments | except #
apply-flags omit;
version 20230622.092901_builder.r1346868;
apply-macro ht {
    jcnr;
}
system {
    root-authentication {
    }
    commit {
        xpath;
        constraints {
            direct-access;
        }
        notification {
            configuration-diff-format xml;
        }
    }
    scripts {
        action {
            max-datasize 256m;
        }
        language python3;
    }
    services {
        ssh {
            root-login allow;
            port 24;
        }
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        address 127.0.0.1;
                        port 50051;
                    }
                    skip-authentication;
                }
            }
        }
        netconf {
            ssh;
        }
    }
    license {
        keys {
            key "JUNOS892191212 aeaqie alakap hs6c2a eqaaad 5adsqo zm7quo 3hqrmy hg74fs lzcbra wvagfc zxvq7a nwwdy2 63hajk u26llp mbk4wv sidbdz";
        }
    }
}
interfaces {
    enp65s0f0v0 {
        unit 0 {
            family inet {
                address 10.67.121.135/31;
            }
        }
    }
    enp65s0f1v1 {
        unit 0 {
            family inet {
                address 192.168.33.11/24;
            }
        }
    }
    enp65s0f1v2 {
        unit 0 {
            family inet {
                address 169.254.12.1/30;
            }
        }
    }
    enp65s0f1v3 {
        unit 0 {
            family inet {
                address 169.254.12.5/30;
            }
        }
    }
}
event-options {
    policy save_config {
        events UI_COMMIT_COMPLETED;
        then {
            execute-commands {
                commands {
                    "start shell sh command /config/scripts/save-config.sh";
                }
                output-format text;
            }
        }
    }
}
policy-options {
    policy-statement send-direct {
        term 2 {
            from protocol direct;
            then accept;
        }
    }
    policy-statement udp-export {
        then {
            community add udp;
        }
    }
    community udp members encapsulation:0L:13;
}
routing-instances {
    vpic-cust1 {
        instance-type vrf;
        routing-options {
            static {
                route 192.168.230.21/32 {
                    qualified-next-hop 192.168.230.21 {
                        interface jvknet1-51e5c20;
                    }
                }
            }
        }
        protocols {
            bgp {
                group vpic-aws {
                    type external;
                    family inet {
                        unicast;
                    }
                    export send-direct;
                    peer-as 65029;
                    neighbor 169.254.12.2 {
                        local-as 65003;
                    }
                }
                group vpic-azr {
                    type external;
                    family inet {
                        unicast;
                    }
                    export send-direct;
                    peer-as 12076;
                    neighbor 169.254.12.6 {
                        local-as 65003;
                    }
                }
                export send-direct;
            }
        }
        interface enp65s0f1v1;
        interface enp65s0f1v2;
        interface enp65s0f1v3;
        interface jvknet1-51e5c20;
        route-distinguisher 100:1;
        vrf-target target:100:1;
        vrf-table-label;
    }
}
routing-options {
    route-distinguisher-id 100.0.0.0;
    resolution {
        rib :gribi.inet6.0 {
            inet6-resolution-ribs :gribi.inet6.0;
        }
    }
    autonomous-system 65000;
    static {
        route 10.70.35.128/31 next-hop 10.67.121.134;
        route 10.70.35.134/31 next-hop 10.67.121.134;
        route 169.254.255.1/32 next-hop 10.67.121.134;
        route 169.254.255.2/32 next-hop 10.67.121.134;
    }
    dynamic-tunnels {
        forwarding-rib {
            inet.0;
        }
        dyn-tunnels {
            source-address 10.67.121.135;
            udp;
            destination-networks {
                10.70.35.135/32;
            }
        }
        to-jcnr-1 {
            source-address 10.67.121.135;
            udp;
            destination-networks {
                10.70.35.129/32;
            }
        }
    }
    forwarding-table {
        channel vrouter {
            protocol {
                protocol-type gRPC;
                destination 127.0.0.1:50052;
            }
        }
    }
}
protocols {
    bgp {
        group vpic-inter-metro {
            type internal;
            local-address 10.67.121.135;
            family inet-vpn {
                unicast;
            }
            export udp-export;
            bgp-identifier 10.67.121.135;
            neighbor 10.70.35.135;
            neighbor 10.70.35.129;
            vpn-apply-export;
        }
        group vpic-mtl {
            type external;
            family inet {
                unicast;
            }
            peer-as 65530;
            neighbor 169.254.255.1 {
                multihop {
                    ttl 255;
                }
            }
            neighbor 169.254.255.2 {
                multihop {
                    ttl 255;
                }
            }
        }
    }
    mpls {
        interface enp65s0f0v0;
    }
}

root@octo-test-jcnr-3>
```

