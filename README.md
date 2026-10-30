# Hadoop HA Cluster Automation

**A four-node Apache Hadoop High Availability cluster (HDFS HA, YARN HA, ZooKeeper quorum, Quorum Journal Manager), provisioned on your laptop with Vagrant and Ansible.**

![Apache Hadoop](https://img.shields.io/badge/Apache%20Hadoop-3.3.6-66CCFF?logo=apachehadoop&logoColor=black)
![ZooKeeper](https://img.shields.io/badge/ZooKeeper-3.8.4-D22128?logo=apache&logoColor=white)
![OpenJDK](https://img.shields.io/badge/OpenJDK-8-437291?logo=openjdk&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-automation-EE0000?logo=ansible&logoColor=white)
![Vagrant](https://img.shields.io/badge/Vagrant-VMs-1868F2?logo=vagrant&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-provider-183A61?logo=virtualbox&logoColor=white)

> **Scope:** this is a local lab environment for learning, testing and demonstrating Hadoop High Availability. It is built with production patterns (QJM, ZKFC, ZooKeeper-backed RM state), but it is not hardened for production use. See [Limitations](#limitations).

---

## Table of contents

- [Overview](#overview)
- [Key features](#key-features)
- [Architecture](#architecture)
- [Nodes and resources](#nodes-and-resources)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Verifying the cluster](#verifying-the-cluster)
- [Failover testing](#failover-testing)
- [Web UIs](#web-uis)
- [Day-2 operations](#day-2-operations)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Roadmap](#roadmap)

---

## Overview

Building a Hadoop High Availability cluster by hand takes hours: several nodes, a ZooKeeper ensemble, JournalNodes, NameNode bootstrapping, ZKFC formatting, and a start order that has to be exactly right. One wrong step and both NameNodes stay in standby.

This project automates the whole process in two stages:

1. **Bake a base box** (`hadoop_box/`): an Ubuntu 22.04 Vagrant box with OpenJDK 8, Hadoop 3.3.6 and ZooKeeper 3.8.4 pre-installed. It works like a golden image, so the cluster doesn't download Hadoop four times.
2. **Deploy the HA cluster** (`hadoop_HA_cluster/`): four VMs built from that box. Ansible configures SSH trust, hostnames, HDFS and YARN, forms the ZooKeeper quorum, starts the JournalNodes, formats and bootstraps both NameNodes, starts ZKFC and the DataNodes, and brings up YARN with the JobHistory Server.

The author's target is a working HA cluster **in under 15 minutes**. Actual time depends on your download speed and host hardware.

**Who it's for:** data engineers, students and DevOps engineers who want to see how HDFS and YARN failover really work, or who need a disposable multi-node Hadoop environment for testing.

## Key features

- **Two-stage provisioning:** a reusable base box (image baking) plus a fast cluster deployment on top of it.
- **HDFS High Availability:** two NameNodes (`nn1`, `nn2`) behind the `hdfs://mycluster` nameservice, with shared edits on a 3-node Quorum Journal Manager.
- **Automatic NameNode failover:** a ZKFC on each NameNode host, with leader election through a 3-node ZooKeeper quorum.
- **YARN ResourceManager HA:** two ResourceManagers (`rm1`, `rm2`) with state recovery stored in ZooKeeper (`ZKRMStateStore`).
- **MapReduce on YARN** with log aggregation and a JobHistory Server.
- **Deterministic startup:** the playbook forces `nn1` and `rm1` (both on the `NameNode` VM) to be active after provisioning, so the UIs are always where you expect them.
- **Safe restart playbook:** `start_services.yml` runs on every `vagrant up` and restarts the services in the correct order.
- **Passwordless SSH** between all nodes, generated and distributed automatically, as required by the Hadoop start scripts.

## Architecture

### Cluster topology

```mermaid
flowchart TB
    Host["Host machine: Vagrant, VirtualBox, Ansible"]

    subgraph NN["VM NameNode 192.168.56.10"]
        NN1["NameNode nn1, preferred active"]
        ZKFC1["ZKFC"]
        RM1["ResourceManager rm1, preferred active"]
        JHS["MapReduce JobHistory Server"]
        JN1["JournalNode"]
        ZK1["ZooKeeper myid 1"]
    end

    subgraph SB["VM StandBy 192.168.56.13"]
        NN2["NameNode nn2, standby"]
        ZKFC2["ZKFC"]
        RM2["ResourceManager rm2, standby"]
        JN2["JournalNode"]
        ZK2["ZooKeeper myid 2"]
    end

    subgraph D1["VM DataNode1 192.168.56.11"]
        DN1["DataNode"]
        NM1["NodeManager"]
        JN3["JournalNode"]
        ZK3["ZooKeeper myid 3"]
    end

    subgraph D2["VM DataNode2 192.168.56.12"]
        DN2["DataNode"]
        NM2["NodeManager"]
    end

    Host -->|"vagrant up and ansible-playbook"| NN1
    Host --> NN2
    Host --> DN1
    Host --> DN2
```

All four VMs share the host-only network `192.168.56.0/24`. Hostnames are resolved through `/etc/hosts` entries written by Ansible.

### HA failover path

```mermaid
flowchart LR
    Client["HDFS client, hdfs://mycluster"]

    subgraph ZKQ["ZooKeeper quorum, port 2181"]
        ZKA["ZK on NameNode"]
        ZKB["ZK on StandBy"]
        ZKC["ZK on DataNode1"]
    end

    subgraph HDFSHA["HDFS HA"]
        ZKFC1["ZKFC on NameNode"]
        ZKFC2["ZKFC on StandBy"]
        NN1["nn1 Active NameNode"]
        NN2["nn2 Standby NameNode"]
    end

    subgraph QJM["Quorum Journal Manager, port 8485"]
        JNA["JournalNode on NameNode"]
        JNB["JournalNode on StandBy"]
        JNC["JournalNode on DataNode1"]
    end

    subgraph DNS["DataNodes"]
        DN1["DataNode1"]
        DN2["DataNode2"]
    end

    subgraph YARNHA["YARN HA"]
        RM1["rm1 Active ResourceManager"]
        RM2["rm2 Standby ResourceManager"]
    end

    Client -->|"ConfiguredFailoverProxyProvider"| NN1
    Client -.->|"retry on failover"| NN2

    ZKFC1 -->|"health checks"| NN1
    ZKFC2 -->|"health checks"| NN2
    ZKFC1 -->|"holds active lock"| ZKA
    ZKFC1 --> ZKB
    ZKFC1 --> ZKC
    ZKFC2 -->|"waits for lock"| ZKA
    ZKFC2 --> ZKB
    ZKFC2 --> ZKC

    NN1 -->|"writes edit log"| JNA
    NN1 --> JNB
    NN1 --> JNC
    JNA -->|"tails edit log"| NN2
    JNB --> NN2
    JNC --> NN2

    DN1 -->|"heartbeats and block reports"| NN1
    DN1 --> NN2
    DN2 -->|"heartbeats and block reports"| NN1
    DN2 --> NN2

    RM1 -->|"leader election and ZKRMStateStore"| ZKA
    RM2 -->|"standby, takes over on failure"| ZKA
```

How a NameNode failover plays out:

1. Each ZKFC monitors the health of its local NameNode.
2. The ZKFC that holds the lock in ZooKeeper keeps its NameNode **active**. The active NameNode writes every edit to a majority of the three JournalNodes.
3. The standby NameNode continuously tails the edit log from the JournalNodes, so its namespace stays current. DataNodes report to **both** NameNodes, so block locations are already known.
4. If the active NameNode dies, its ZooKeeper session expires, the other ZKFC wins the election, runs the fencing method and promotes its NameNode to active.
5. Clients use `ConfiguredFailoverProxyProvider` and retry against the new active NameNode transparently.

### Provisioning flow

```mermaid
flowchart LR
    A["hadoop_box: vagrant up"] --> B["Ansible roles java, hadoop, zookeeper"]
    B --> C["vagrant package and box add Bensalah-hadoop"]
    C --> D["hadoop_HA_cluster: vagrant up, 4 VMs"]
    D --> E["playbook.yml: ssh, hosts, hadoop_env, hdfs, yarn"]
    E --> F["ZooKeeper quorum and JournalNodes started"]
    F --> G["Format nn1, bootstrap nn2, formatZK, start ZKFC"]
    G --> H["Start DataNodes, YARN, JobHistory"]
    H --> I["start_services.yml: ordered restart, runs on every vagrant up"]
```

## Nodes and resources

Defined in [`hadoop_HA_cluster/Vagrantfile`](hadoop_HA_cluster/Vagrantfile) and [`hadoop_HA_cluster/ansible/inventory.ini`](hadoop_HA_cluster/ansible/inventory.ini).

| VM | IP | vCPU | RAM | Roles |
|----|----|------|-----|-------|
| `NameNode` | 192.168.56.10 | 2 | 2 GB | NameNode `nn1`, ZKFC, ResourceManager `rm1`, JobHistory Server, JournalNode, ZooKeeper (id 1) |
| `StandBy` | 192.168.56.13 | 2 | 2 GB | NameNode `nn2`, ZKFC, ResourceManager `rm2`, JournalNode, ZooKeeper (id 2) |
| `DataNode1` | 192.168.56.11 | 1 | 1 GB | DataNode, NodeManager, JournalNode, ZooKeeper (id 3) |
| `DataNode2` | 192.168.56.12 | 1 | 1 GB | DataNode, NodeManager |
| **Total** | | **6** | **6 GB** | |

The base-box builder VM (`hadoop_box/Vagrantfile`) uses 1 vCPU and 1 GB RAM and is destroyed after packaging.

## Tech stack

| Component | Version | Source |
|-----------|---------|--------|
| Ubuntu | 22.04 LTS (`ubuntu/jammy64`) | `hadoop_box/Vagrantfile` |
| OpenJDK | 8 (`openjdk-8-jdk`) | `hadoop_box/ansible/roles/java` |
| Apache Hadoop | 3.3.6 (HDFS, YARN, MapReduce) | `hadoop_box/ansible/roles/hadoop` |
| Apache ZooKeeper | 3.8.4 | `hadoop_box/ansible/roles/zookeeper` |
| Vagrant | 2.4.9 (version used by the author) | host |
| Ansible Core | 2.16.3 (version used by the author) | host |
| VirtualBox | any version supported by your Vagrant release | host |

## Getting started

### Prerequisites

**Host resources:** the cluster allocates 6 vCPUs and 6 GB of RAM to the VMs. Plan for at least 8 GB of host RAM (16 GB is more comfortable), plus disk space for the base box and four VM disks.

**Software on the host:**

| Tool | Install |
|------|---------|
| VirtualBox | `sudo apt install virtualbox` or [virtualbox.org](https://www.virtualbox.org/) |
| Vagrant | [developer.hashicorp.com/vagrant/downloads](https://developer.hashicorp.com/vagrant/downloads) |
| Ansible | `sudo apt install ansible`, or `pip install --user ansible-core==2.16.3` |

Ansible runs **on the host** through Vagrant's `ansible` provisioner, so you need a Linux or macOS host (on Windows, use WSL).

> **Note:** the `ssh` role uses the `openssh_keypair` module from the `community.crypto` collection. The full `ansible` package already ships it. If you install only `ansible-core`, also run:
>
> ```bash
> ansible-galaxy collection install community.crypto
> ```

Check your setup:

```bash
vagrant --version
ansible --version
VBoxManage --version
```

### Step 1: build the base box

This bakes Java, Hadoop and ZooKeeper into a reusable box called `Bensalah-hadoop`. You only need to do it once.

```bash
git clone https://github.com/yessineabdelmaksoud/Hadoop-HA.git
cd Hadoop-HA/hadoop_box

vagrant up                      # creates the VM and runs the java, hadoop, zookeeper roles
vagrant ssh -c "java -version && hadoop version && echo \$ZOOKEEPER_HOME"   # optional check

vagrant halt
vagrant package --output Bensalah-hadoop.box
vagrant box add Bensalah-hadoop Bensalah-hadoop.box
rm -f Bensalah-hadoop.box
vagrant destroy -f
```

Confirm the box is registered:

```bash
vagrant box list | grep Bensalah-hadoop
```

More details: [`hadoop_box/README.md`](hadoop_box/README.md).

### Step 2: deploy the HA cluster

Run Vagrant **from the `hadoop_HA_cluster` directory**. The inventory points to SSH keys under `.vagrant/machines/...` with relative paths.

```bash
cd ../hadoop_HA_cluster
vagrant up
```

Vagrant boots all four VMs, then triggers Ansible once from the last VM (`DataNode2`) against the whole inventory:

1. **`playbook.yml`** configures everything and performs the first start:
   - `ssh`: generates a key pair on every node and cross-authorizes all of them (public keys are exchanged through the `/vagrant` synced folder).
   - `hosts`: writes cluster entries to `/etc/hosts` and removes `127.0.1.1`-style loopback entries so daemons bind to the private IPs.
   - `hadoop_env`, `hdfs`, `yarn`: environment variables, data directories, and the `core-site.xml`, `hdfs-site.xml`, `yarn-site.xml`, `mapred-site.xml` and `workers` templates.
   - `zookeeper`: `zoo.cfg` and `myid` on the three quorum members.
   - Starts ZooKeeper and the JournalNodes, then `start-hdfs` formats `nn1`, bootstraps `nn2`, formats the ZKFC znode, starts both ZKFCs and the DataNodes, and makes `nn1` active.
   - `start-yarn`: starts YARN and the JobHistory Server and makes `rm1` active.
2. **`start_services.yml`** (`run: always`) runs the `cluster-boot` role, an ordered restart that also runs on every later `vagrant up`.

## Verifying the cluster

Open a shell on the primary node:

```bash
vagrant ssh NameNode
```

Then check each layer:

```bash
# HDFS HA state: expect nn1 active, nn2 standby
hdfs haadmin -getServiceState nn1
hdfs haadmin -getServiceState nn2

# YARN HA state: expect rm1 active, rm2 standby
yarn rmadmin -getServiceState rm1
yarn rmadmin -getServiceState rm2

# DataNodes: expect 2 live DataNodes
hdfs dfsadmin -report | grep -E "Live datanodes|Name:"

# YARN NodeManagers: expect DataNode1 and DataNode2
yarn node -list

# ZooKeeper role on this host (leader or follower)
/usr/local/zookeeper/bin/zkServer.sh status

# Java daemons running on this VM
jps
```

Expected `jps` processes per VM:

| VM | Processes |
|----|-----------|
| NameNode | `NameNode`, `DFSZKFailoverController`, `JournalNode`, `QuorumPeerMain`, `ResourceManager`, `JobHistoryServer` |
| StandBy | `NameNode`, `DFSZKFailoverController`, `JournalNode`, `QuorumPeerMain`, `ResourceManager` |
| DataNode1 | `DataNode`, `NodeManager`, `JournalNode`, `QuorumPeerMain` |
| DataNode2 | `DataNode`, `NodeManager` |

### Smoke test: HDFS and MapReduce

```bash
hdfs dfs -mkdir -p /tmp/smoke
hdfs dfs -put /etc/hosts /tmp/smoke/
hdfs dfs -ls /tmp/smoke

# Run the bundled Pi estimator on YARN
yarn jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.6.jar pi 2 10
```

The finished job then shows up in the JobHistory UI at http://localhost:19888.

## Failover testing

### HDFS NameNode failover

From `vagrant ssh NameNode`:

```bash
hdfs haadmin -getServiceState nn1          # active

# Simulate a crash of the active NameNode
hdfs --daemon stop namenode

# After a few seconds, ZKFC on StandBy promotes nn2
hdfs haadmin -getServiceState nn2          # active

# Clients keep working through the mycluster nameservice
hdfs dfs -ls /tmp/smoke

# Bring nn1 back: it rejoins as standby
hdfs --daemon start namenode
hdfs haadmin -getServiceState nn1          # standby

# Optional: hand the active role back to nn1
hdfs haadmin -failover nn2 nn1
```

### YARN ResourceManager failover

```bash
yarn rmadmin -getServiceState rm1          # active
yarn --daemon stop resourcemanager         # on the NameNode VM
yarn rmadmin -getServiceState rm2          # becomes active
yarn --daemon start resourcemanager        # rm1 rejoins as standby
```

The ResourceManager uses Hadoop's default embedded ZooKeeper leader elector, and recovers application state from `ZKRMStateStore`.

## Web UIs

Ports are forwarded from the VMs to `localhost` on the host. You can also reach each VM directly on its private IP.

| Service | From the host | Direct |
|---------|---------------|--------|
| NameNode `nn1` | http://localhost:9870 | http://192.168.56.10:9870 |
| NameNode `nn2` | http://localhost:9871 | http://192.168.56.13:9870 |
| ResourceManager `rm1` | http://localhost:8088 | http://192.168.56.10:8088 |
| ResourceManager `rm2` | http://localhost:8089 | http://192.168.56.13:8088 |
| MapReduce JobHistory | http://localhost:19888 | http://192.168.56.10:19888 |

Port reference: NameNode RPC `8020`, JournalNode RPC/HTTP `8485`/`8480`, ZooKeeper client/peer/election `2181`/`2888`/`3888`, RM admin `8033`, JobHistory RPC `10020`.

## Day-2 operations

All commands run from `hadoop_HA_cluster/`.

| Task | Command |
|------|---------|
| Status of all VMs | `vagrant status` |
| Stop the cluster | `vagrant halt` |
| Start again (re-runs the ordered `start_services.yml` restart) | `vagrant up` |
| Restart in one step | `vagrant halt && vagrant up` |
| Re-run both playbooks | `vagrant provision DataNode2` |
| Shell on a node | `vagrant ssh NameNode` (or `StandBy`, `DataNode1`, `DataNode2`) |

### Teardown

```bash
cd hadoop_HA_cluster
vagrant destroy -f
rm -f id_rsa_*.pub                  # public keys exchanged through /vagrant during provisioning

vagrant box remove Bensalah-hadoop  # optional: remove the base box
```

## Configuration

### Inventory variables

Defined under `[all:vars]` in [`hadoop_HA_cluster/ansible/inventory.ini`](hadoop_HA_cluster/ansible/inventory.ini):

| Variable | Default | Purpose |
|----------|---------|---------|
| `cluster_user` | `vagrant` | User that owns and runs all Hadoop and ZooKeeper daemons |
| `ssh_key_dir` | `/home/vagrant/.ssh` | SSH directory for the cluster user |
| `hadoop_home` | `/usr/local/hadoop` | Hadoop installation directory (from the base box) |
| `zk_home` | `/usr/local/zookeeper` | ZooKeeper installation directory (from the base box) |
| `zk_data_dir` | `/var/lib/zookeeper` | ZooKeeper data directory, holds `myid` |
| `zkid` | `1`, `2`, `3` | Per-host ZooKeeper server id (in the `[zookeeper]` group) |
| `ansible_python_interpreter` | `/usr/bin/python3` | Python used on the VMs |

Inventory groups: `namenode` (NameNode, StandBy), `datanodes` (DataNode1, DataNode2), `zookeeper` and `journalnodes` (NameNode, StandBy, DataNode1).

### Key Hadoop settings

Rendered from the Jinja2 templates in `hadoop_HA_cluster/ansible/roles/hdfs/templates/` and `roles/yarn/templates/`:

| Setting | Value |
|---------|-------|
| `fs.defaultFS` | `hdfs://mycluster` |
| `dfs.nameservices` / `dfs.ha.namenodes.mycluster` | `mycluster` / `nn1,nn2` |
| `dfs.namenode.shared.edits.dir` | `qjournal://NameNode:8485;StandBy:8485;DataNode1:8485/mycluster` |
| `dfs.ha.automatic-failover.enabled` | `true` |
| `dfs.ha.fencing.methods` | `shell(/bin/true)` |
| `dfs.replication` | `2` |
| `ha.zookeeper.quorum` | `NameNode:2181,StandBy:2181,DataNode1:2181` |
| `yarn.resourcemanager.ha.enabled` / `rm-ids` | `true` / `rm1,rm2` |
| `yarn.resourcemanager.recovery.enabled` | `true` (state in `ZKRMStateStore`) |
| `yarn.log-aggregation-enable` | `true` |
| `mapreduce.framework.name` | `yarn` |

To change the topology (for example, to add a DataNode), update `Vagrantfile`, `inventory.ini`, the `hosts` role, `workers.j2` and the `ssh` role together.

## Project structure

```
Hadoop-HA/
├── README.md
├── hadoop_box/                      # Stage 1: bake the base box
│   ├── README.md
│   ├── Vagrantfile                  # ubuntu/jammy64, 1 vCPU, 1 GB
│   └── ansible/
│       ├── playbook.yml
│       └── roles/
│           ├── java/                # OpenJDK 8 + JAVA_HOME
│           ├── hadoop/              # Hadoop 3.3.6 in /usr/local/hadoop
│           └── zookeeper/           # ZooKeeper 3.8.4 in /usr/local/zookeeper
└── hadoop_HA_cluster/               # Stage 2: deploy the HA cluster
    ├── README.md
    ├── Vagrantfile                  # 4 VMs, port forwards, Ansible triggers
    └── ansible/
        ├── inventory.ini            # hosts, groups, zkid, shared variables
        ├── playbook.yml             # full configuration + first start
        ├── start_services.yml       # ordered restart, runs on every vagrant up
        └── roles/
            ├── ssh/                 # key generation and cross-authorization
            ├── hosts/               # /etc/hosts
            ├── hadoop_env/          # environment variables
            ├── hdfs/                # core-site, hdfs-site, workers templates
            ├── yarn/                # yarn-site, mapred-site templates
            ├── zookeeper/           # zoo.cfg, myid
            ├── start-hdfs/          # format, bootstrapStandby, ZKFC, DataNodes
            ├── start-yarn/          # YARN, JobHistory, rm1 active
            └── cluster-boot/        # ordered restart sequence
```

## Troubleshooting

| Symptom | Likely cause and fix |
|---------|----------------------|
| `The box 'Bensalah-hadoop' could not be found` | The base box isn't registered. Complete [Step 1](#step-1-build-the-base-box) and check `vagrant box list`. |
| `couldn't resolve module/action 'openssh_keypair'` | Only `ansible-core` is installed. Run `ansible-galaxy collection install community.crypto`. |
| Ansible can't find `.vagrant/machines/.../private_key` | Vagrant wasn't run from `hadoop_HA_cluster/`. `cd` into it and run `vagrant up` or `vagrant provision DataNode2` again. |
| Both NameNodes report `standby` | ZKFC can't reach a ZooKeeper majority. Run `/usr/local/zookeeper/bin/zkServer.sh status` on NameNode, StandBy and DataNode1, and start any stopped member with `zkServer.sh start`. Then check `jps` for `DFSZKFailoverController` on both NameNode hosts. |
| `hdfs dfsadmin -report` shows 0 live DataNodes | Check `jps` on DataNode1 and DataNode2, and the logs in `/usr/local/hadoop/logs/`. Confirm `/etc/hosts` maps every hostname to its `192.168.56.x` address, not `127.0.1.1`. |
| `yarn rmadmin -transitionToActive` fails with "Refusing to manually manage HA state" | Expected when automatic failover is enabled. Use `--forcemanual` (as the `cluster-boot` role does), or let the elector decide. |
| UI on `localhost` unreachable | Another program uses the forwarded port, or the VM is down. Use the direct `192.168.56.x` URL or run `vagrant port NameNode`. |

Daemon logs are in `/usr/local/hadoop/logs/` and `/usr/local/zookeeper/logs/` on each VM.

## Limitations

- **Lab only:** no Kerberos, no TLS, no service-level authorization. All daemons run as the `vagrant` user.
- **No real fencing:** `dfs.ha.fencing.methods` is `shell(/bin/true)`. This is fine for a local lab, but in production use `sshfence` or a STONITH-style fence to prevent split-brain.
- **Co-located quorum:** ZooKeeper and the JournalNodes run on the NameNode hosts and DataNode1. Losing two of those three VMs loses both quorums.
- **Restart scope:** the `cluster-boot` restart role runs on the `NameNode` host only, so its ZooKeeper restart step covers only that host's ZooKeeper. If the quorum doesn't come back after `vagrant halt`, start ZooKeeper on StandBy and DataNode1 manually (see [Troubleshooting](#troubleshooting)).
- **Local base box:** `Bensalah-hadoop` isn't published to Vagrant Cloud. Every user builds it locally.
- **Fixed topology:** hostnames and IPs are hard-coded in several roles and templates rather than derived from the inventory.
- **Small VMs:** 1 GB DataNodes are enough for smoke tests and small MapReduce jobs, not for real workloads.

## Roadmap

Possible next steps (not implemented yet):

- Derive `/etc/hosts`, `workers`, `zoo.cfg` and the quorum strings from inventory groups, to make the cluster size configurable.
- Restart ZooKeeper on every quorum member in `cluster-boot`.
- Replace `shell(/bin/true)` with `sshfence`.
- Build the base box with Packer and pin tool versions.
- Add Hive or Spark on YARN on top of the HA cluster.

---

Built by [Yessine Abdelmaksoud](https://github.com/yessineabdelmaksoud) · [Portfolio](https://yessineabdelmaksoud.github.io)
