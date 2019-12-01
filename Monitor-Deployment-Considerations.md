Monitors combine LogStash, ElasticSearch, and Kibana into a single instance, and receive traffic from the agents.

This document provides general guidelines for designing and building appliances to serve as Dynamite Monitors.

### Standalone vs Cluster Deployment

For anything beyond 2500 events per second, a multi-node cluster should be considered, and that LogStash should be run on its own instance/server.


### CPUs

| Events per Second | CPUs/Cores |
|-------------------|------------|
| 250               | 4          |
| 1000              | 8          |
| 2500              | 12         |

### Memory/Disk/Heap

| Events per Second | RAM (GB) | Disk (30-days) | ES JVM Heap | LS JVM Heap |
|-------------------|----------|----------------|-------------|-------------|
| 250               | 24       | 305 GB         | 8 GB        | 4 GB        |
| 1000              | 32       | 1.22 TB        | 12 GB       | 4 GB        |
| 2500              | 64       | 3.05 TB        | 24 GB       | 6 GB        |