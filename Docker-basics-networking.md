Container run-time networking
=============================

Let's start the Apache HTTPD with a name so we can refer to it by a name instead of the hash

```bash
# sudo docker run -d --name web00  docker.io/httpd
dd4f4a1ffc4d6b39de2e29d680dab410c0bf944e0284910f2b0c71aac2054209
$ sudo docker ps
CONTAINER ID IMAGE           COMMAND            CREATED STATUS  PORTS   NAMES
dd4f4a1ffc4d docker.io/httpd "httpd-foreground" 3s ago  Up 2s   80/tcp  web00
```
We can use the name now to work with the container, e.g. `web00`

Let's connect and see how the network looks inside the container `web00`

```bash
$ sudo docker exec -it web00 bash

root@dd4f4a1ffc4d:/usr/local/apache2# cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.17.0.3	dd4f4a1ffc4d

root@dd4f4a1ffc4d:/usr/local/apache2# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
76: eth0@if77: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:ac:11:00:03 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.3/16 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:acff:fe11:3/64 scope link
       valid_lft forever preferred_lft forever

root@dd4f4a1ffc4d:/usr/local/apache2# exit
exit
```

Let's add some network related information to the container

```bash
$ sudo docker run -d --name web00 --add-host web00:172.17.0.3 docker.io/httpd
/usr/bin/docker-current: Error response from daemon: Conflict. The name "/web00" is already in use by container dd4f4a1ffc4d6b39de2e29d680dab410c0bf944e0284910f2b0c71aac2054209.
You have to remove (or rename) that container to be able to reuse that name..
See '/usr/bin/docker-current run --help'.
```

```bash
$ sudo docker rm web00
web00
```

```bash
$ sudo docker run -d --name web00 --add-host web00:172.17.0.3 docker.io/httpd
c3a118637ba7bf7b5b2cf40370762361bb99713e6cd01d78fa4340c2a5239f60
[root@user00 ~]# docker ps
CONTAINER ID IMAGE            COMMAND           CREATED       STATUS PORTS   NAMES
c3a118637ba7 docker.io/httpd "httpd-foreground" 3 seconds ago Up 2s  80/tcp  web00

$ docker exec -it web00 bash

root@c3a118637ba7:/usr/local/apache2# cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.17.0.3	web00
172.17.0.3	c3a118637ba7

root@c3a118637ba7:/usr/local/apache2# ping web00
PING web00 (172.17.0.3): 56 data bytes
64 bytes from 172.17.0.3: icmp_seq=0 ttl=64 time=0.055 ms
64 bytes from 172.17.0.3: icmp_seq=1 ttl=64 time=0.092 ms
64 bytes from 172.17.0.3: icmp_seq=2 ttl=64 time=0.070 ms
^C--- web00 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max/stddev = 0.055/0.072/0.092/0.000 ms

root@c3a118637ba7:/usr/local/apache2# exit
exit
```

Let's add more hosts into the container, i.e. we can add as many as needed in case we want to refer to other hosts or containers we talk to on the network

```bash
$ sudo docker stop web00
web00

$ docker rm web00
web00

$ sudo sudo docker run -d --name web00 --add-host web00:172.17.0.3 --add-host googledns:8.8.8.8 docker.io/httpd
8311bb13ec343543e603583913f96721c0a824128cf1992fcfd7b64ed3bdac4a

[root@user00 ~]# docker ps
CONTAINER ID IMAGE           COMMAND            CREATED       STATUS       PORTS  NAMES
8311bb13ec34 docker.io/httpd "httpd-foreground" 5 seconds ago Up 4 seconds 80/tcp web00

[root@user00 ~]# docker exec -it web00 bash

root@8311bb13ec34:/usr/local/apache2# cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.17.0.3	web00
8.8.8.8	googledns
172.17.0.3	8311bb13ec34

root@8311bb13ec34:/usr/local/apache2# ping -c 3 googledns
PING googledns (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: icmp_seq=0 ttl=54 time=8.787 ms
64 bytes from 8.8.8.8: icmp_seq=1 ttl=54 time=9.341 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=54 time=8.624 ms
--- googledns ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max/stddev = 8.624/8.917/9.341/0.307 ms

root@8311bb13ec34:/usr/local/apache2# exit
exit
```

Let's test web server

```bash
$ curl 172.17.0.3
```

```html
<html><body><h1>It works!</h1></body></html>
```

```bash
$ curl web00
```

```html
curl: (6) Could not resolve host: web00; Name or service not known
```

Ooops the container hostname is not known to Docker host!
Inside the Docker network it is resolved!

Let's restart the container and give it another option for netowrk ports

```bash
$ sudo  docker stop web00; sudo docker rm web00
web00
web00

$ sudo docker run -d --name web00 \
                     --add-host web00:172.17.0.3 --add-host googledns:8.8.8.8 \
                     -p 8800:80 \
                     docker.io/httpd
72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56

$ sudo netstat -natlp | grep LISTEN
tcp        0      0 0.0.0.0:111             0.0.0.0:*               LISTEN      1/systemd
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      106535/nginx: maste
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      1819/sshd
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN      106535/nginx: maste
tcp6       0      0 :::111                  :::*                    LISTEN      1/systemd
tcp6       0      0 :::22                   :::*                    LISTEN      1819/sshd
tcp6       0      0 :::8800                 :::*                    LISTEN      80076/docker-proxy-
tcp6       0      0 :::5000                 :::*                    LISTEN      115395/docker-proxy
```

What happened is that Docker mapped the TCP port 80 of the container to Docker host TCP port 8800.

We can test now

```bash
$ curl 172.17.0.3
```

```html
<html><body><h1>It works!</h1></body></html>
```

```bash
$ curl localhost:8800
```

```html
<html><body><h1>It works!</h1></body></html>
```

```bash
$ sudo docker inspect web00
```

```json
[
    {
        "Id": "72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56",
        "Created": "2017-04-18T10:30:30.01092914Z",
        "Path": "httpd-foreground",
        "Args": [],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 80098,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2017-04-18T10:30:30.95374417Z",
            "FinishedAt": "0001-01-01T00:00:00Z"
        },
        "Image": "sha256:278cd55ca6c5d11e48af59b69f52a194098c179047e481624edc54f5407d7e38",
        "ResolvConfPath": "/var/lib/docker/containers/72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56/hostname",
        "HostsPath": "/var/lib/docker/containers/72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56/hosts",
        "LogPath": "",
        "Name": "/web00",
        "RestartCount": 0,
        "Driver": "devicemapper",
        "MountLabel": "system_u:object_r:svirt_sandbox_file_t:s0:c180,c432",
        "ProcessLabel": "system_u:system_r:svirt_lxc_net_t:s0:c180,c432",
        "AppArmorProfile": "",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "journald",
                "Config": {}
            },
            "NetworkMode": "default",
            "PortBindings": {
                "80/tcp": [
                    {
                        "HostIp": "",
                        "HostPort": "8800"
                    }
                ]
            },
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "CapAdd": null,
            "CapDrop": null,
            "Dns": [],
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": [
                "web00:172.17.0.3",
                "googledns:8.8.8.8"
            ],
            "GroupAdd": null,
            "IpcMode": "",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "docker-runc",
            "ConsoleSize": [
                0,
                0
            ],
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": null,
            "BlkioDeviceReadBps": null,
            "BlkioDeviceWriteBps": null,
            "BlkioDeviceReadIOps": null,
            "BlkioDeviceWriteIOps": null,
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DiskQuota": 0,
            "KernelMemory": 0,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": -1,
            "OomKillDisable": false,
            "PidsLimit": 0,
            "Ulimits": null,
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0
        },
        "GraphDriver": {
            "Name": "devicemapper",
            "Data": {
                "DeviceId": "132",
                "DeviceName": "docker-8:2-33621697-ff881fdefef7b96d50a07c2028746f31e949283f0095a9d444e849a6f9327699",
                "DeviceSize": "10737418240"
            }
        },
        "Mounts": [],
        "Config": {
            "Hostname": "72f289464ef0",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "80/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/apache2/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "HTTPD_PREFIX=/usr/local/apache2",
                "NGHTTP2_VERSION=1.18.1-1",
                "OPENSSL_VERSION=1.0.2k-1~bpo8+1",
                "HTTPD_VERSION=2.4.25",
                "HTTPD_SHA1=bd6d138c31c109297da2346c6e7b93b9283993d2",
                "HTTPD_BZ2_URL=https://www.apache.org/dyn/closer.cgi?action=download\u0026filename=httpd/httpd-2.4.25.tar.bz2",
                "HTTPD_ASC_URL=https://www.apache.org/dist/httpd/httpd-2.4.25.tar.bz2.asc"
            ],
            "Cmd": [
                "httpd-foreground"
            ],
            "Image": "docker.io/httpd",
            "Volumes": null,
            "WorkingDir": "/usr/local/apache2",
            "Entrypoint": null,
            "OnBuild": null,
            "Labels": {}
        },
        "NetworkSettings": {
            "Bridge": "",
            "SandboxID": "69e43a5bc52ce36f4ab47f8b58d66dd980059d249c3cc354ac3ff2f523b31b22",
            "HairpinMode": false,
            "LinkLocalIPv6Address": "",
            "LinkLocalIPv6PrefixLen": 0,
            "Ports": {
                "80/tcp": [
                    {
                        "HostIp": "0.0.0.0",
                        "HostPort": "8800"
                    }
                ]
            },
            "SandboxKey": "/var/run/docker/netns/69e43a5bc52c",
            "SecondaryIPAddresses": null,
            "SecondaryIPv6Addresses": null,
            "EndpointID": "d9ac953da1f4488a50edeb13d894e12f35c60e4e8bba06b8e0ef0b96e7e8f3f0",
            "Gateway": "172.17.0.1",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "172.17.0.3",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "MacAddress": "02:42:ac:11:00:03",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "48f81e6715b04bbfa853e1641d5a8c2fe2f8de6a6ba54f372888db04b20f81a6",
                    "EndpointID": "d9ac953da1f4488a50edeb13d894e12f35c60e4e8bba06b8e0ef0b96e7e8f3f0",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:03"
                }
            }
        }
    }
]
```

```bash
$ sudo docker network inspect bridge
```

```json
[
    {
        "Name": "bridge",
        "Id": "48f81e6715b04bbfa853e1641d5a8c2fe2f8de6a6ba54f372888db04b20f81a6",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.17.0.0/16",
                    "Gateway": "172.17.0.1"
                }
            ]
        },
        "Internal": false,
        "Containers": {
            "322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162": {
                "Name": "registry",
                "EndpointID": "280a8c07b6c52b9d542569ab49af21c30416d3180bb49ec9d7fc1cf58ec0b3ed",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            },
            "72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56": {
                "Name": "web00",
                "EndpointID": "d9ac953da1f4488a50edeb13d894e12f35c60e4e8bba06b8e0ef0b96e7e8f3f0",
                "MacAddress": "02:42:ac:11:00:03",
                "IPv4Address": "172.17.0.3/16",
                "IPv6Address": ""
            }
        },
        "Options": {
            "com.docker.network.bridge.default_bridge": "true",
            "com.docker.network.bridge.enable_icc": "true",
            "com.docker.network.bridge.enable_ip_masquerade": "true",
            "com.docker.network.bridge.host_binding_ipv4": "0.0.0.0",
            "com.docker.network.bridge.name": "docker0",
            "com.docker.network.driver.mtu": "1500"
        },
        "Labels": {}
    }
]
[root@user00 ~]#
```

```bash
[root@user00 ~]# docker ps
CONTAINER ID IMAGE           COMMAND            CREATED       STATUS       PORTS                NAMES
72f289464ef0 docker.io/httpd "httpd-foreground" 7 minutes ago Up 7 minutes 0.0.0.0:8800->80/tcp web00
```

Let's recap the Docker networks

```bash
$ sudo docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
48f81e6715b0        bridge              bridge              local
24b35c830b20        host                host                local
addc0c70bb98        none                null                local
```

Let's create a new Docker bridge network

```bash
[root@user00 ~]# docker network create -d bridge net00
c9e840b38dceb271f46b076f2e40e517f3e6ad4c2ccbe1ff184db46bd9dc9c2d

[root@user00 ~]# docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
48f81e6715b0        bridge              bridge              local
24b35c830b20        host                host                local
c9e840b38dce        net00               bridge              local
addc0c70bb98        none                null                local
```

```bash
$ sudo docker network inspect net00
```

```json
[
    {
        "Name": "net00",
        "Id": "c9e840b38dceb271f46b076f2e40e517f3e6ad4c2ccbe1ff184db46bd9dc9c2d",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1/16"
                }
            ]
        },
        "Internal": false,
        "Containers": {},
        "Options": {},
        "Labels": {}
    }
]
```

We can see no container on the network

Let's compare `default bridge` network with `net00`

```bash
$ sudo docker network inspect --format="{{json .Containers}}" bridge | json_reformat
```

```json
{
    "322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162": {
        "Name": "registry",
        "EndpointID": "280a8c07b6c52b9d542569ab49af21c30416d3180bb49ec9d7fc1cf58ec0b3ed",
        "MacAddress": "02:42:ac:11:00:02",
        "IPv4Address": "172.17.0.2/16",
        "IPv6Address": ""
    },
    "72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56": {
        "Name": "web00",
        "EndpointID": "d9ac953da1f4488a50edeb13d894e12f35c60e4e8bba06b8e0ef0b96e7e8f3f0",
        "MacAddress": "02:42:ac:11:00:03",
        "IPv4Address": "172.17.0.3/16",
        "IPv6Address": ""
    }
}
```

```bash
$ sudo docker network inspect --format="{{json .Containers}}" net00 | json_reformat
```

```json
{

}
```

We can connect the container to a specific network when starting the container and giving it the
network ID or name

```bash
$ sudo docker run -d -h webnet00 --net=net00 --name webnet00 \
                     --add-host webnet00:172.18.0.0 --add-host web00:172.17.0.3 \
                     -p 8818:80 docker.io/httpd
9b67278a0943505c11b57576aa805e57a362d950369ec81dd9c53780cd635378

$ sudo docker ps
CONTAINER ID IMAGE            COMMAND           CREATED        STATUS        PORTS                NAMES
9b67278a0943 docker.io/httpd "httpd-foreground" 3 seconds ago  Up 2 seconds  0.0.0.0:8818->80/tcp webnet00
72f289464ef0 docker.io/httpd "httpd-foreground" 29 minutes ago Up 29 minutes 0.0.0.0:8800->80/tcp web00
```

Let's compare the Docker bridge networks again

```bash
$ sudo docker network inspect --format="{{json .Containers}}" bridge | json_reformat
```

```json
{
    "322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162": {
        "Name": "registry",
        "EndpointID": "280a8c07b6c52b9d542569ab49af21c30416d3180bb49ec9d7fc1cf58ec0b3ed",
        "MacAddress": "02:42:ac:11:00:02",
        "IPv4Address": "172.17.0.2/16",
        "IPv6Address": ""
    },
    "72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56": {
        "Name": "web00",
        "EndpointID": "d9ac953da1f4488a50edeb13d894e12f35c60e4e8bba06b8e0ef0b96e7e8f3f0",
        "MacAddress": "02:42:ac:11:00:03",
        "IPv4Address": "172.17.0.3/16",
        "IPv6Address": ""
    }
}
```

```bash
$ sudo docker network inspect --format="{{json .Containers}}" net00 | json_reformat
```

```json
{
    "9b67278a0943505c11b57576aa805e57a362d950369ec81dd9c53780cd635378": {
        "Name": "webnet00",
        "EndpointID": "81dbbaa9422229a02bd1ab16cbdbdf247092673f70d8a096eb4b2ad04aacc14d",
        "MacAddress": "02:42:ac:12:00:02",
        "IPv4Address": "172.18.0.2/16",
        "IPv6Address": ""
    }
}
```

Let's see now how we can talk on the two bridge networks

Let's get bash session on the new container

```bash
$ sudo docker exec -ti webnet00 bash

root@webnet00:/usr/local/apache2# cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.18.0.0	webnet00
172.17.0.3	web00
172.18.0.2	webnet00
```

We can that network name is added as well

Let's check our network setup

```bash
root@webnet00:/usr/local/apache2# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
87: eth0@if88: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:ac:12:00:02 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.2/16 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:acff:fe12:2/64 scope link
       valid_lft forever preferred_lft forever
```

Let's try to reach the first container

```bash
root@webnet00:/usr/local/apache2# ping -c 3 web00
PING web00 (172.17.0.3): 56 data bytes
--- web00 ping statistics ---
3 packets transmitted, 0 packets received, 100% packet loss

root@webnet00:/usr/local/apache2# exit
exit
```

Now let's verify the first container

```bash
$ sudo docker exec -ti web00 bash

root@72f289464ef0:/usr/local/apache2# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
84: eth0@if85: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:ac:11:00:03 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.3/16 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:acff:fe11:3/64 scope link
       valid_lft forever preferred_lft forever

root@72f289464ef0:/usr/local/apache2# cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.17.0.3	web00
8.8.8.8	googledns
172.17.0.3	72f289464ef0

root@72f289464ef0:/usr/local/apache2# ping -c 3 172.18.0.2
PING 172.18.0.2 (172.18.0.2): 56 data bytes
--- 172.18.0.2 ping statistics ---
3 packets transmitted, 0 packets received, 100% packet loss

root@72f289464ef0:/usr/local/apache2# exit
```

We can connect the runnign container to the new network

```bash
$ sudo docker network connect net00 web00
```

Let's inspect the Docker networks now

```bash
$ sudo docker network inspect --format="{{json .Containers}}" bridge | json_reformat
```

```json
{
    "322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162": {
        "Name": "registry",
        "EndpointID": "280a8c07b6c52b9d542569ab49af21c30416d3180bb49ec9d7fc1cf58ec0b3ed",
        "MacAddress": "02:42:ac:11:00:02",
        "IPv4Address": "172.17.0.2/16",
        "IPv6Address": ""
    },
    "72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56": {
        "Name": "web00",
        "EndpointID": "d9ac953da1f4488a50edeb13d894e12f35c60e4e8bba06b8e0ef0b96e7e8f3f0",
        "MacAddress": "02:42:ac:11:00:03",
        "IPv4Address": "172.17.0.3/16",
        "IPv6Address": ""
    }
}
```

```bash
$ sudo docker network inspect --format="{{json .Containers}}" net00 | json_reformat
```

```json
{
    "72f289464ef0d123ce37313e40ccec3368a05a8cc8e3a907fd10e3e970a96a56": {
        "Name": "web00",
        "EndpointID": "6f2a46ec9953caacf7817ea64192a35442cce2f68fc2c82316c8979d022856be",
        "MacAddress": "02:42:ac:12:00:03",
        "IPv4Address": "172.18.0.3/16",
        "IPv6Address": ""
    },
    "9b67278a0943505c11b57576aa805e57a362d950369ec81dd9c53780cd635378": {
        "Name": "webnet00",
        "EndpointID": "81dbbaa9422229a02bd1ab16cbdbdf247092673f70d8a096eb4b2ad04aacc14d",
        "MacAddress": "02:42:ac:12:00:02",
        "IPv4Address": "172.18.0.2/16",
        "IPv6Address": ""
    }
}
```

Voila! Let's test again

We connect to the first container `web00`

```bash
$ sudo docker exec -ti web00 bash

root@72f289464ef0:/usr/local/apache2# cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.17.0.3	web00
8.8.8.8	googledns
172.17.0.3	72f289464ef0
172.18.0.3	72f289464ef0
```

Let's ping the webnet00 IP which `172.18.0.2`

```bash
root@72f289464ef0:/usr/local/apache2# ping 172.18.0.2
PING 172.18.0.2 (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: icmp_seq=0 ttl=64 time=0.128 ms
64 bytes from 172.18.0.2: icmp_seq=1 ttl=64 time=0.097 ms
64 bytes from 172.18.0.2: icmp_seq=2 ttl=64 time=0.093 ms
^C--- 172.18.0.2 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max/stddev = 0.093/0.106/0.128/0.000 ms

root@72f289464ef0:/usr/local/apache2# exit
exit
```

Now let's verify the new container `webnet00`

```bash
$ sudo docker exec -ti webnet00 bash

root@webnet00:/usr/local/apache2# cat /etc/hosts
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
fe00::0	ip6-localnet
ff00::0	ip6-mcastprefix
ff02::1	ip6-allnodes
ff02::2	ip6-allrouters
172.18.0.0	webnet00
172.17.0.3	web00
172.18.0.2	webnet00

root@webnet00:/usr/local/apache2# ping -c 3 web00
PING web00 (172.17.0.3): 56 data bytes
--- web00 ping statistics ---
3 packets transmitted, 0 packets received, 100% packet loss


root@webnet00:/usr/local/apache2# ping -c 3 172.18.0.3
PING 172.18.0.3 (172.18.0.3): 56 data bytes
64 bytes from 172.18.0.3: icmp_seq=0 ttl=64 time=0.095 ms
64 bytes from 172.18.0.3: icmp_seq=1 ttl=64 time=0.134 ms
64 bytes from 172.18.0.3: icmp_seq=2 ttl=64 time=0.073 ms
--- 172.18.0.3 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max/stddev = 0.073/0.101/0.134/0.025 ms

root@webnet00:/usr/local/apache2# exit
exit
```

