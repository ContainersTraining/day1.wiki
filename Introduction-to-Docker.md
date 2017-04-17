<!-- $theme: default -->

<!-- $size: A4 -->

# DGSI ![](docker-stamp-25pct.png) Training DAY 1 [Get PDF](docker-training-introduction.pdf)

* 9:00 - 10:20 *[Presentation]*
  * **Introduction: why, what, where, how, platforms, setup**
* 10:20 - 10:40 <span style="color:green">COFFEE BREAK</span>
* 10:20 - 12:00 *[Hands-on]*
  * **Basic commands + images + registry**
* 12:00 - 14:00 <span style="color:green">LUNCH BREAK</span>
* 14:00 - 15:30 *[Hands-on]*
  * **Docker run-time: networking, persistent data**
* 15:30 - 15:45 <span style="color:green">COFFEE BREAK</span>
* 15:45 - 17:00 *[Hands-on]*
  * **Docker run-time: resources, security**

---

<!-- footer: Docker Introduction -->
<!-- page_number: true -->

## History

##### 1979: Unix V7 *chroot*

##### 2000: FreeBSD *Jails* system partitions with IP

##### 2001: Linux VServer *Jails* resource partitions on patched Linux kernel

##### 2004: Oracle (SUN) Solaris *Containers* system zones, cloning from ZFS

##### 2006: Google Process *Containers* renamed to *cgroups*

##### 2008: *Linux Containers* (LXC) using cgroups and namespaces

##### 2013: Google's *Let Me Contain That For You* (LMCTFY)->*libcontainer*

##### 2013: Docker, Docker CLI, Docker Hub = full ecosystem

##### 2014 CoreOS Rkt *(Rocket)*

---
## Matrix from hell

![](matrix-from-hell-gone.png)

---

## Shipping containers

![](shipping-containers.png)

---

## Separation of Concerns

![](separation-of-concerns.png)

---

## Virtualization vs. Isolation

![](virtualization-vs-isolation.png)

---

## VMs vs. Docker containers

![](virtualization-vs-isolation-2.png)

---

## Why Docker

* Run everywhere
  * Regardless of kernel version (2.6.32+)
  * Regardless of host distro
  * Physical or virtual, cloud or not
  * Container and host architecture must match*


* Run anything
  * If it can run on the host, it can run in the container
  * i.e. if it can run on a Linux kernel, it can run

---

## What is Docker

* High Level—It’s a lightweight VM
  * Own process space
  * Own network interface
  * Can run stuff as root
  * Can have its own /sbin/init (different from host)
  * \<\<machine container\>\>

* Low Level—It’s  chroot on steroids
  * Can also not have its own /sbin/init
  * Container=isolated processes
  * Share kernel with host
  * No device emulation (neither HVM nor PV) from host)
  * \<\<application container\>\>

---

<!-- footer: Docker Architecture -->

## Docker on Linux

![](docker-on-linux.png)

---

## Docker on Windows

![](docker-on-windows.png)

---

# Comparison Linux vs. Windows

![](docker-linux-vs-windows.png)

---

## Docker on Mac OS X

![90%](docker-for-mac-and-toolbox.png)

---

<!-- footer: Docker Installation et configuration -->

## Linux [(URL)](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_atomic_host/7/html-single/getting_started_with_containers/)

```bash
$ subscription-manager register
$ subscription-manager repos \
                       --enable=rhel-7-server-rpms \
                       --enable=rhel-7-server-extras-rpms \
                       --enable=rhel-7-server-optional-rpms
$ yum install docker \
              device-mapper-libs device-mapper-event-libs
$ systemctl start docker.service
$ systemctl enable docker.service
$ systemctl status docker.service
    docker.service - Docker Application Container Engine
       Loaded: loaded (/usr...stem/docker.service; enabled;...
      Drop-in: /usr/lib/systemd/system/docker.service.d
               |-flannel.conf
       Active: active (running) since ...
         Docs: http://docs.docker.com
     Main PID: 13495 (sh)
       CGroup: /system.slice/docker.service
               └─13495 /bin/sh -c /usr/bin/docker-current ...
    ...

```

---

## Mac OS X [(URL)](https://docs.docker.com/docker-for-mac/install/)

![40%](docker-installation-mac.png)

---

## Windows [(URL)](https://docs.microsoft.com/en-us/virtualization/windowscontainers/manage-docker/configure-docker-daemon)

```powershell
$version = (Invoke-WebRequest -UseBasicParsing
https://raw.githubusercontent.com/docker/docker/master/VERSION).
Content.Trim()

Invoke-WebRequest
"https://master.dockerproject.org/windows/amd64/docker-$($version).zip"
-OutFile "$env:TEMP\docker.zip" -UseBasicParsing

Expand-Archive -Path "$env:TEMP\docker.zip"
               -DestinationPath $env:ProgramFiles

$env:path += ";$env:ProgramFiles\Docker"

$existingMachinePath = [Environment]::GetEnvironmentVariable(
"Path",[System.EnvironmentVariableTarget]::Machine)

[Environment]::SetEnvironmentVariable(
"Path", $existingMachinePath + ";$env:ProgramFiles\Docker",
[EnvironmentVariableTarget]::Machine)

dockerd --register-service

Start-Service Docker
```

---

<!-- footer: Hands-On: Docker Basics -->

# Docker basics

![](docker-mechanics.png)

---

# Gestion du réseau avec Docker (IP du container , IP extérieur, mapping des ports, connectivité)

---

# Gestion de la sécurité dans Docker (container et sécurité applicative) et DockerBench

---

# Gestion des ressources machines, limitations des ressources dans Docker ou Pod

---

# Exigences envers les développeurs, paramétrisation pour exécution de containers, déploiement .d'application, et processus de "dockerisation"

---

# Persistance ou non des données, comment gérer ces données

---

## Monolithic/Waterfall deployment vs. Continuous Deployment

---

## Large applications vs. Microservices

---
