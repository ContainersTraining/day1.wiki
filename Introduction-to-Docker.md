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

## Virtualization vs. Isolation

![](virtualization-vs-isolation.png)

---

## Virtualization vs. Isolation

![](virtualization-vs-isolation-2.png)

---

## Monolithic/Waterfall deployment vs. Continuous Deployment

---

## Large applications vs. Microservices

---

## What Docker is \& What is not

* Run everywhere
  * Regardless of kernel version (2.6.32+)
  * Regardless of host distro
  * Physical or virtual, cloud or not
  * Container and host architecture must match*


* Run anything
  * If it can run on the host, it can run in the container
  * i.e. if it can run on a Linux kernel, it can run

---

## What Docker is \& What is not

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

<!-- footer: Docker Setup -->

# Docker machine

* Linux

* Windows

* Mac OS X

---

# Docker platform specific constraints

* Linux

* Windows

* Mac OS X

---

## Docker Installation et configuration

## Linux

## Mac OS X

## Windows

---

<!-- footer: Docker Basics -->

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
