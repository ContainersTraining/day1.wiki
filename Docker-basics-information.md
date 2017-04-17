Docker
Inspect information about the system, images and containers
====================================================================

## Docker engine information

### Installation and setup

#### 1.1 Is Docker installed?

```bash
$ sudo yum info installed | grep Name | grep -i docker
Name        : docker
Name        : docker-client
Name        : docker-common
Name        : docker-rhel-push-plugin
```

---

#### 1.2 Is Docker running?

```bash
$ sudo systemctl is-active docker
active
```

---

```bash
$ sudo systemctl status docker.service
```
```sh
● docker.service - Docker Application Container Engine
   Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; vendor preset: disabled)
   Active: active (running) since Fri 2017-04-14 01:06:31 UTC; 3 days ago
     Docs: http://docs.docker.com
 Main PID: 1818 (dockerd-current)
   Memory: 21.6M
   CGroup: /system.slice/docker.service
           ├─  1818 /usr/bin/dockerd-current --add-runtime docker-runc=/usr/libexec/docker/docker-runc-current --default-runtime=docker-runc --authorization-plugin=rhel-push-plugin --exec-opt native.cgroupdriver=systemd --userland-proxy-path=/usr/libexec/docker/docker-proxy-current --selinux-enabled --log-driver=journald --signature-verification=false --add-registry registry.access.redhat.com
           ├─  1926 /usr/bin/docker-containerd-current -l unix:///var/run/docker/libcontainerd/docker-containerd.sock --shim docker-containerd-shim --metrics-interval=0 --start-timeout 2m --state-dir /var/run/docker/libcontainerd/containerd --runtime docker-runc --runtime-args --systemd-cgroup=true
           ├─115395 /usr/libexec/docker/docker-proxy-current -proto tcp -host-ip 0.0.0.0 -host-port 5000 -container-ip 172.17.0.2 -container-port 5000
           ├─115401 /usr/bin/docker-containerd-shim-current 322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162 /var/run/docker/libcontainerd/322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162 /usr/libexec/docker/docker-runc-current
           └─116107 /usr/bin/docker-containerd-shim-current 322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162 /var/run/docker/libcontainerd/322e89808cbcf7568a62e0268b98e3129fed61a37c92e828cd600b80f035a162 /usr/libexec/docker/docker-runc-current
```

---

#### 1.3 Is Docker running OK?

```bash
$ ls -laFZ /var/run/ | grep docker
drwxr-xr-x. root root           system_u:object_r:container_var_run_t:s0 docker/
-rw-r--r--. root root           system_u:object_r:container_var_run_t:s0 docker.pid
srw-rw----. root root           system_u:object_r:container_var_run_t:s0 docker.sock=
```

---

```bash
$ sudo journalctl _SYSTEMD_UNIT=docker.service | egrep -i 'error|fail|warn|fatal'
```
```sh
.
.
.
Apr 16 20:16:44 user00 dockerd-current[1818]: time="2017-04-16T20:16:44Z" level=warning msg="No HTTP secret provided - generated random secret. This may cause problems with uploads if multiple registries are behind a load-balancer. To provide a shared secret, fill in http.secret in the configuration file or set the REGISTRY_HTTP_SECRET environment variable." go.version=go1.7.3 instance.id=7e2c4642-041d-493d-97dc-ae32742a58f8 version=v2.6.1
Apr 16 20:16:44 user00 dockerd-current[1818]: time="2017-04-16T20:16:44Z" level=fatal msg="open /certs/fullchain.pem: no such file or directory"
Apr 16 20:17:04 user00 dockerd-current[1818]: time="2017-04-16T20:17:04.264374789Z" level=error msg="Error setting up exec command in container 6f555c79c7c8: Container 6f555c79c7c80f61be4340c94452d107dafe58578b67006a6165a2a35273e029 is restarting, wait until the container is running"
.
.
.
```

---

#### 1.4 Is Docker config OK?

```bash
$ cat /etc/systemd/system/multi-user.target.wants/docker.service
```
```ini
[Unit]
Description=Docker Application Container Engine
Documentation=http://docs.docker.com
After=network.target
Wants=docker-storage-setup.service
Requires=rhel-push-plugin.socket
Requires=docker-cleanup.timer

[Service]
Type=notify
NotifyAccess=all
EnvironmentFile=-/etc/sysconfig/docker
EnvironmentFile=-/etc/sysconfig/docker-storage
EnvironmentFile=-/etc/sysconfig/docker-network
Environment=GOTRACEBACK=crash
Environment=DOCKER_HTTP_HOST_COMPAT=1
Environment=PATH=/usr/libexec/docker:/usr/bin:/usr/sbin
ExecStart=/usr/bin/dockerd-current \
          --add-runtime docker-runc=/usr/libexec/docker/docker-runc-current \
          --default-runtime=docker-runc \
          --authorization-plugin=rhel-push-plugin \
          --exec-opt native.cgroupdriver=systemd \
          --userland-proxy-path=/usr/libexec/docker/docker-proxy-current \
          $OPTIONS \
          $DOCKER_STORAGE_OPTIONS \
          $DOCKER_NETWORK_OPTIONS \
          $ADD_REGISTRY \
          $BLOCK_REGISTRY \
          $INSECURE_REGISTRY
ExecReload=/bin/kill -s HUP $MAINPID
LimitNOFILE=1048576
LimitNPROC=1048576
LimitCORE=infinity
TimeoutStartSec=0
Restart=on-abnormal
MountFlags=slave

[Install]
WantedBy=multi-user.targe
```

---

> **NOTE**:
> If you modify docker.service systemd launcher script you have to reload systemd
> and restart docker.service
>
>     $ sudo systemctl daemon-reload
>     $ sudo systemctk restart docker.service
>

---

The configuration of the docker service can be customized via

```bash
$ cat /etc/sysconfig/docker
```
```bash
# /etc/sysconfig/docker

# Modify these options if you want to change the way the docker daemon runs
OPTIONS='--selinux-enabled --log-driver=journald --signature-verification=false'
if [ -z "${DOCKER_CERT_PATH}" ]; then
    DOCKER_CERT_PATH=/etc/docker
fi

# If you want to add your own registry to be used for docker search and docker
# pull use the ADD_REGISTRY option to list a set of registries, each prepended
# with --add-registry flag. The first registry added will be the first registry
# searched.
ADD_REGISTRY='--add-registry registry.access.redhat.com'

# If you want to block registries from being used, uncomment the BLOCK_REGISTRY
# option and give it a set of registries, each prepended with --block-registry
# flag. For example adding docker.io will stop users from downloading images
# from docker.io
# BLOCK_REGISTRY='--block-registry'

# If you have a registry secured with https but do not have proper certs
# distributed, you can tell docker to not look for full authorization by
# adding the registry to the INSECURE_REGISTRY line and uncommenting it.
# INSECURE_REGISTRY='--insecure-registry'

# On an SELinux system, if you remove the --selinux-enabled option, you
# also need to turn on the docker_transition_unconfined boolean.
# setsebool -P docker_transition_unconfined 1

# Location used for temporary files, such as those created by
# docker load and build operations. Default is /var/lib/docker/tmp
# Can be overriden by setting the following environment variable.
# DOCKER_TMPDIR=/var/tmp

# Controls the /etc/cron.daily/docker-logrotate cron job status.
# To disable, uncomment the line below.
# LOGROTATE=false
#

# docker-latest daemon can be used by starting the docker-latest unitfile.
# To use docker-latest client, uncomment below lines
#DOCKERBINARY=/usr/bin/docker-latest
#DOCKERDBINARY=/usr/bin/dockerd-latest
#DOCKER_CONTAINERD_BINARY=/usr/bin/docker-containerd-latest
#DOCKER_CONTAINERD_SHIM_BINARY=/usr/bin/docker-containerd-shim-latest
```

---

> **NOTE**:
> If you modify docker configuration script you have to restart docker.service
>
>     $ sudo systemctl restart docker.service
>

---

#### 1.5 Is Docker running?
#### 1.6 Is Docker running?
#### 1.7 Is Docker running?
#### 1.8 Is Docker running?
#### 1.9 Is Docker running?
