## The NetBase Library

Netbase, short for [Network Baseliner](https://github.com/pmphry/netbase) is a Zeek framework for recording quantitative observations about network device activity. It uses an entity-based approach for capturing observations that are aggregated over a pre-defined time interval. At the end of the interval, an observation record for each monitored IP address is written to the NetBase log stream.

Devices considered monitored are configurable by redefining the Netbase::monitoring_mode variable and optionally by specifying subnets in the Netbase::critical_assets variable. Any IP address belonging to a subnet defined in Netbase::critical_assets will always be monitored, regardless of the monitoring mode selected. In addition, the following monitoring modes are available.

- PRIVATE_NETS - Record observations for any IP within a non-routable RFC 1918 address range
- LOCAL_NETS - Record observations for any IP within a Site::local_nets subnet
- LOCAL_AND_NEIGHBORS - Record observations for any IP within a Site:local_nets or Site::local_neighbors subnets

## Baselining Dashboards

DynamiteNSM provides a set of Kibana Dashboards that take advantage of the observations gathered by the NetBase scripts.