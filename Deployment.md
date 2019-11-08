# Agent Deployment

The Dynamite is responsible for monitoring traffic on a network interface(s), performing some initial analysis, and forwarding them on to a Logstash collector.

## Agent specifications

### Network Interfaces
1. At least one monitoring interface, this interface a non-routable SPAN/TAP interface that receives traffic from the segment you wish to monitor.
2. Management interface, this interface is used to send logs back to a Logstash collector.

### CPU considerations

There is no perfect way to benchmark the number of CPUs needed for a given installation. Much of this is dependent on what Zeek scripts and Suricata signatures are enabled. However, a good rule of thumb is:

Two Workers for every 200Mbps, one Zeek worker and one Suricata worker. The CPU count is therefore calculated by the number of workers + 1, where the remaining CPU is used for KERNEL and Userland operations.

| Throughput | CPUs | Suricata/Zeek Worker Threads |
|------------|------|------------------------------|
| 200 Mbps   | 3    | 2                            |
| 400 Mbps   | 5    | 4                            |
| 600 Mbps   | 7    | 6                            |
| 800 Mbps   | 9    | 8                            |
| 1Gbps      | 11   | 10                           |
