# Docker Bridge Networking Lab

> A hands-on lab demonstrating Docker bridge networking using Ubuntu 22.04 containers.

## Overview

This lab demonstrates how Docker containers communicate through the default bridge network. You will:

* Pull an Ubuntu image from Docker Hub
* Create multiple Ubuntu containers
* Explore Docker's default bridge network
* Install networking utilities inside containers
* Inspect Docker networking configurations
* Verify container-to-container communication

---

## Lab Topology

```text
                 Internet
                     |
                Home Router
                10.130.68.1
                     |
              Host NIC (eth0)
                10.130.68.4
                     |
        +--------------------------------+
        |         Docker Engine          |
        |                                |
        | Docker Bridge: 172.17.0.1      |
        |                                |
        | ubuntu_node1  172.17.0.2       |
        | ubuntu_node2  172.17.0.3       |
        | ubuntu_node3  172.17.0.4       |
        +--------------------------------+
```
![alt text](docs/docker-bridge-network.png)
---

## Prerequisites

* Ubuntu Linux host
* Docker Engine installed
* Internet connectivity
* Sudo privileges

Verify Docker installation:

```bash
docker --version
docker info
```

---

## Step 1: Pull Ubuntu Image

Download Ubuntu 22.04 from Docker Hub:

```bash
docker pull ubuntu:22.04
```

Verify the image:

```bash
docker images
```

Expected output:

```text
REPOSITORY   TAG     IMAGE ID       SIZE
ubuntu       22.04   <IMAGE_ID>     119MB
```

---

## Step 2: Create Ubuntu Containers

Create three Ubuntu containers:

```bash
docker run -itd --name ubuntu_node1 ubuntu:22.04

docker run -itd --name ubuntu_node2 ubuntu:22.04

docker run -itd --name ubuntu_node3 ubuntu:22.04
```

Verify:

```bash
docker ps
```

Expected output:

```text
CONTAINER ID   IMAGE         STATUS      NAMES
xxxxxxxxxxxx   ubuntu:22.04  Up x mins   ubuntu_node1
xxxxxxxxxxxx   ubuntu:22.04  Up x mins   ubuntu_node2
xxxxxxxxxxxx   ubuntu:22.04  Up x mins   ubuntu_node3
```

---

## Step 3: Access Containers

Login to each container:

### ubuntu_node1

```bash
docker exec -it ubuntu_node1 sh
```

### ubuntu_node2

```bash
docker exec -it ubuntu_node2 sh
```

### ubuntu_node3

```bash
docker exec -it ubuntu_node3 sh
```

---

## Step 4: Install Networking Tools

Inside each container:

```bash
apt update
apt upgrade -y
apt install iputils-ping -y
apt install net-tools -y
```

Installed utilities include:

* ping
* ifconfig
* netstat

---

## Step 5: Explore Docker Networks

List available Docker networks:

```bash
docker network ls
```

Example output:

```text
NETWORK ID     NAME      DRIVER    SCOPE
xxxxxxxxxxxx   bridge    bridge    local
xxxxxxxxxxxx   host      host      local
xxxxxxxxxxxx   none      null      local
```

---

## Step 6: Inspect the Bridge Network

Inspect the default bridge network:

```bash
docker network inspect bridge
```

Important information:

```json
{
  "Name": "bridge",
  "Driver": "bridge",
  "IPAM": {
    "Config": [
      {
        "Subnet": "172.17.0.0/16",
        "Gateway": "172.17.0.1"
      }
    ]
  }
}
```

---

## Step 7: Verify Container IP Addresses

Display bridge network details:

```bash
docker network inspect bridge
```

Expected container assignments:

| Container      | IP Address |
| -------------- | ---------- |
| ubuntu_node1   | 172.17.0.2 |
| ubuntu_node2   | 172.17.0.3 |
| ubuntu_node3   | 172.17.0.4 |
| Bridge Gateway | 172.17.0.1 |

---

## Step 8: Test Container Connectivity

From **ubuntu_node1**:

```bash
ping 172.17.0.3
ping 172.17.0.4
```

From **ubuntu_node2**:

```bash
ping 172.17.0.2
ping 172.17.0.4
```

From **ubuntu_node3**:

```bash
ping 172.17.0.2
ping 172.17.0.3
```

Successful replies confirm that all containers can communicate through the Docker bridge network.

---

## Verify Network Configuration

Inside any container:

```bash
ifconfig
```

or

```bash
ip addr
```

Expected interface:

```text
eth0
172.17.0.x
```

---

## Key Concepts

### Docker Bridge Network

The default bridge network:

* Provides Layer 2 connectivity between containers
* Assigns IP addresses automatically
* Uses NAT for outbound Internet access
* Is isolated from the host network

### Docker Gateway

```text
172.17.0.1
```

The bridge gateway routes traffic between containers and external networks.

### Container Communication

Containers connected to the same bridge network can:

* Ping each other
* Exchange TCP/UDP traffic
* Access external resources through the host

---

## Learning Outcomes

After completing this lab, you will understand:

* Docker image management
* Container lifecycle operations
* Docker bridge networking
* Container IP address allocation
* Network inspection and troubleshooting
* Container-to-container communication

---

## Cleanup

Stop containers:

```bash
docker stop ubuntu_node1 ubuntu_node2 ubuntu_node3
```

Remove containers:

```bash
docker rm ubuntu_node1 ubuntu_node2 ubuntu_node3
```

Remove image (optional):

```bash
docker rmi ubuntu:22.04
```

---

## Repository Structure

```text
docker-bridge-network-lab/
│
├── README.md
├── docs/
│   └── docker-bridge-network.png
│
└── screenshots/
    ├── docker-images.png
    ├── docker-ps.png
    └── docker-network-inspect.png
```

---

## Author

**Docker Bridge Networking Lab**

A practical Docker networking exercise for understanding container communication using the default bridge network.
