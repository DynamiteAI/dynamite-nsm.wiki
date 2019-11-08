# Agent Deployment

The Dynamite is responsible for monitoring traffic on a network interface(s), performing some initial analysis, and forwarding them on to a Logstash collector.

## Agent specifications

### Network Interfaces
1. At least one monitoring interface, this interface a non-routable SPAN/TAP interface that receives traffic from the segment you wish to monitor.
2. Management interface, this interface is used to send logs back to a Logstash collector. In a production environment, this management interface would most likely be connected to a dedicated management network.

### CPUs

There is no perfect way to benchmark the number of CPUs needed for a given installation. Much of this is dependent on what Zeek scripts and Suricata signatures are enabled. However, a good rule of thumb is:

> Two Workers for every 200Mbps, one Zeek worker and one Suricata worker. The CPU count is therefore calculated by the number of workers + 1, where the remaining CPU is used for KERNEL and Userland operations.

| Throughput | CPUs | Suricata/Zeek Worker Threads |
|------------|------|------------------------------|
| 200 Mbps   | 3    | 2                            |
| 400 Mbps   | 5    | 4                            |
| 600 Mbps   | 7    | 6                            |
| 800 Mbps   | 9    | 8                            |
| 1Gbps      | 11   | 10                           |

### RAM

Like CPUs, there is no set formula for determining the amount of RAM needed and depends largely on the scripts you have enabled.

| Throughput | RAM (Spike Traffic) | RAM (Consistent Traffic) |
|------------|---------------------|--------------------------|
| 200 Mbps   | 8GB                 | 24GB                     |
| 400 Mbps   | 16GB                | 48GB                     |
| 600 Mbps   | 24GB                | 72GB                     |
| 800 Mbps   | 32GB                | 96GB                     |
| 1Gbps      | 40GB                | 120GB                    |

```
Disable any Swap space!!!
```

### Disk
Disk IO operations are a huge consideration as Zeek/Suricata logs are first written to disk before being processed. This results in quite a few R/W operations taking place before they are sent to the upstream forwarder. A solid-state drive is recommended.

| Throughput | Hard Drive R+W |
|------------|----------------|
| 200 Mbps   | 50 MB/s        |
| 400 Mbps   | 100 MB/s       |
| 600 Mbps   | 150 MB/s       |
| 800 Mbps   | 200 MB/s       |
| 1Gbps      | 250 MB/s       |

### Operating System

The agent has been tested on all the operating systems below, however, we recommend RedHat 7.6 server or Ubuntu 18.04 server for the best experience.

| Operating System | Version       |
|------------------|---------------|
| ![amazon-logo](https://github.com/vlabsio/dynamite-nsm/raw/master/img/amazon_linux.png) Amazon Linux | 2018.01 - 2018.03 |
| ![centos-logo](https://github.com/vlabsio/dynamite-nsm/raw/master/img/centos.png) CentOS             | 7.2 - 7.5         |
| ![rhel-logo](https://github.com/vlabsio/dynamite-nsm/raw/master/img/rhel.png)     RHEL               | 7.3 - 7.6         |
| ![ubuntu-logo](https://github.com/vlabsio/dynamite-nsm/raw/master/img/ubuntu.png) Ubuntu             | 17.04 - 18.10     |

# Standalone Monitor Deployment

The standalone monitor or just "monitor" for the sake of simplicity, runs an ElasticSearch stack and is responsible for receiving, enriching, and storing network events.

The minimum requirements for the monitor are:

- 8 CPUs
- 16 GB RAM
- 500 GB Harddrive 

```
Disable any Swap space!!!
```