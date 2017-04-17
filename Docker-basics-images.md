Manipulation of Docker images and containers
============================================

## Docker basic workflow

![](img/docker-mechanics.png)

---

## Definitions

### Docker Images

A Docker image is the basic template for a Docker container. An image usually contains the OS and applications that readily installed. The Docker image is used to run the container, you can find many images with a variety of operating systems and software that has been installed in the Docker Hub https://hub.docker.com/.

### Docker Container

Docker Container is an image which can be read and written to that runs on top of the Docker image. Docker is using the union-file-system as backend for the container, any changes that are made in the container will be saved in a new layer above the base image. The container is the layer where we install applications in. Each container that runs isolated in the host machine and therefore, provides a secure application platform.

### Docker Registry

Docker registry is a repository for Docker images. It provides public and private repositories. The public Docker registry is called the Docker Hub. Here we can push and pull our own images.

---

## Find the registries used by Docker daemon to search for Docker images

```bash
$ sudo docker info | grep Registr
Registry: https://registry.access.redhat.com/v1/
Insecure Registries:
Registries: registry.access.redhat.com (secure), docker.io (secure)
```

```bash
$ sudo docker search rhel7.3
INDEX        NAME                                                   DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
docker.io    docker.io/audricdhoest/rhel7.3-msssqlserver            Microsoft SQL server 14                         0
docker.io    docker.io/shuiliuwusheng/rhel7.3ssh_userpasswd_admin                                                   0
redhat.com   registry.access.redhat.com/rhel7.3                     This platform image provides a minimal run...   0
redhat.com   rhel7.3-beta/rhel7.3                                   This platform image provides a minimal run...   0
```

---

## Docker Hub

Point your browser to

```
https://hub.docker.com
```

![](img/docker-hub-page.png)

and type search term on the search bar

![](img/docker-hub-httpd.png)

Docker is pushing now for its *Docker Store* hub

![](img/docker-store-httpd.png)

> :exclamation: **NOTE**
>
> Please read the Docker image documentation which often gives usefull hints
> how to run the given container and also explains the configuration options for
> authentication, data and security

Click on the Dockerfile link marked with red and it brings you to the Dockerfile
source used for building this image

```dockerfile
FROM debian:jessie-backports

# add our user and group first to make sure their IDs
# get assigned consistently, regardless of whatever dependencies get added
#RUN groupadd -r www-data && useradd -r --create-home -g www-data www-data

ENV HTTPD_PREFIX /usr/local/apache2
ENV PATH $HTTPD_PREFIX/bin:$PATH
RUN mkdir -p "$HTTPD_PREFIX" \
	&& chown www-data:www-data "$HTTPD_PREFIX"
WORKDIR $HTTPD_PREFIX

# library for mod_http2
ENV NGHTTP2_VERSION 1.18.1-1
ENV OPENSSL_VERSION 1.0.2k-1~bpo8+1
.
.
.
```

in GitHub project [https://github.com/docker-library/httpd](https://github.com/docker-library/httpd)

> :exclamation: **NOTE**
>
> Checking the Docker's image Dockerfile gives deep insight how the image was created
> and what extension and configuration options exist for it
>
> Especially important parts are the ENV, EXPOSE and VOLUME directives

Now you can try to search for the official image of Apache HTTPD server image with docker command

```bash
$ sudo docker search -f "is-official=true" httpd
INDEX     NAME            DESCRIPTION                    STARS OFFICIAL AUTOMATED
docker.io docker.io/httpd The Apache HTTP Server Project 1032  [OK]
```

---

## Pull a Docker image

```bash
$ sudo docker pull docker.io/httpd
Using default tag: latest
Trying to pull repository docker.io/library/httpd ...
latest: Pulling from docker.io/library/httpd
6d827a3ef358: Pull complete
b40da44b9cf6: Pull complete
82a159e7f9b4: Pull complete
2b315b9fb087: Pull complete
26ea4a6a7b74: Pull complete
68fbe3269d3a: Pull complete
23c8a2c49c5d: Pull complete
Digest: sha256:fc9b21c3faf2e1aa4cbe91d60df40a0d30ff151d8a5f5228d77fe5e0a18fa3c2
```

```bash
$ sudo docker images
REPOSITORY         TAG       IMAGE ID            CREATED             SIZE
docker.io/httpd    latest    278cd55ca6c5        3 weeks ago         176.9 MB
```

Now we are ready to run the official Docker image for Apache HTTPD

## Run a Docker image

It is very simple to test of your Docker installation works well

```bash
$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
Trying to pull repository registry.access.redhat.com/hello-world ... 
Trying to pull repository docker.io/library/hello-world ... 
latest: Pulling from docker.io/library/hello-world
78445dd45222: Pull complete 
Digest: sha256:c5515758d4c5e1e838e9cd307f6c6a0d620b5e07e6f927b07d05f6d12a1ac8d7

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://cloud.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/
```

> :exclamation: **NOTE**
>
> We did not pull the `hello-world` Docker image, but Docker was able to run it
> after pulling it automatically.

```bash
$ sudo docker images
REPOSITORY            TAG     IMAGE ID       CREATED             SIZE
docker.io/httpd       latest  278cd55ca6c5   3 weeks ago         176.9 MB
docker.io/hello-world latest  48b5124b2768   3 months ago        1.84 kB
```

## Run the official Docker image for Apache HTTPD 2.4

Without looking at the image options in its official documentation we try running it

```bash
$ sudo docker run -d docker.io/httpd
8eaef3aed126c23f94e57a5518acb73bc16f7bf3d316b0409f36771e3422f42b
```

We have executed Docker image as a new container in background `-d` option detaching
if from terminal

Let's see of the container is running

```bash
$ sudo docker ps
CONTAINER ID IMAGE           COMMAND            CREATED  STATUS PORTS  NAMES
8eaef3aed126 docker.io/httpd "httpd-foreground" 12s ago  Up 10s 80/tcp naughty_mayer
```

Let's see if container logs do not show problems by passing the `CONTAINER ID` to `logs`
Docker command

```bash
$ sudo docker logs 8eaef3aed126
AH00558:
httpd: Could not reliably determine the server's fully qualified domain name,
using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
AH00558:
httpd: Could not reliably determine the server's fully qualified domain name,
using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
[Mon Apr 17 22:32:03.210773 2017] [mpm_event:notice] [pid 1:tid 139691907590016]
AH00489: Apache/2.4.25 (Unix) configured -- resuming normal operations
[Mon Apr 17 22:32:03.211216 2017] [core:notice] [pid 1:tid 139691907590016]
AH00094: Command line: 'httpd -D FOREGROUND'
```

There are issues, but it seem it is operational let's test if the Apache HTTPD is up and running in the container

```bash
$ sudo docker exec 8eaef3aed126 ps -ef | grep httpd
root          1      0  0 22:32 ?        00:00:00 httpd -DFOREGROUND
daemon        8      1  0 22:32 ?        00:00:00 httpd -DFOREGROUND
daemon        9      1  0 22:32 ?        00:00:00 httpd -DFOREGROUND
daemon       10      1  0 22:32 ?        00:00:00 httpd -DFOREGROUND
```

It seem running well, so let's see what is the IP address of the container

```bash
$ sudo docker inspect 8eaef3aed126 | grep '"IPAddress":'
            "IPAddress": "172.17.0.3",
                    "IPAddress": "172.17.0.3",
```

Let's check if the container is reachable

```bash
[user00@user00 ~]$ ping -c 3 172.17.0.3
PING 172.17.0.3 (172.17.0.3) 56(84) bytes of data.
64 bytes from 172.17.0.3: icmp_seq=1 ttl=64 time=0.052 ms
64 bytes from 172.17.0.3: icmp_seq=2 ttl=64 time=0.064 ms
64 bytes from 172.17.0.3: icmp_seq=3 ttl=64 time=0.052 ms

--- 172.17.0.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 1999ms
rtt min/avg/max/mdev = 0.052/0.056/0.064/0.005 ms
```

Let's test if Apache works inside the container

```bash
[user00@user00 ~]$ curl http://172.17.0.3
```
```html
<html><body><h1>It works!</h1></body></html>
```
