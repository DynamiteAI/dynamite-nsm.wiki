Determining the best way to deploy DynamiteNSM depends largely on what you want to monitor. As a general rule, if you are monitoring more than a few machines you should consider deploying the monitoring components on dedicated hardware. Practically speaking this means install Logstash, Elasticsearch, and Kibana each on their own instance.

If you, however, do not expect above 2500 events-per-second then installing the above components on a single instance (a monitor) is perfectly acceptable.

Either way, suggest reading our sizing guides for both [monitors](Monitor-Deployment-Considerations) and [agents](Monitor-Deployment-Considerations) before proceeding. 