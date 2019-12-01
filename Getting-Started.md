Determining the best way to deploy DynamiteNSM depends largely on what you want to monitor. As a general rule, if you are monitoring more than a few machines you should consider deploying the monitoring components on dedicated hardware. Practically speaking this means install Logstash, Elasticsearch, and Kibana each on their own instance.

If you, however, do not expect above 2500 events-per-second then installing the above components on a single instance (a monitor) is perfectly acceptable.

Either way, suggest reading our sizing guides for both [monitors](Monitor-Deployment-Considerations) and [agents](Monitor-Deployment-Considerations) before proceeding. 

## Installing the Monitor

![Monitor Install](https://github.com/DynamiteAI/dynamite-nsm/raw/feature/jupyterhub_integration/img/screenshots/dynamite-nsm-monitor-install.png)

For the purposes of simplicity, we will assume that we are installing all the monitor components on the same machine.

This can be accomplished by running the following commands on a properly sized machine. Note that the order does matter in this case.

```
dynamite install elasticsearch
dynamite install logstash
dynamite install kibana
```

Because this configuration is so common we built a shorthand for it.
```
dynamite install monitor
```

## Validating the Monitor installation.

Once installed you can run the below command to make sure everything went as expected.
```
dynamite profile monitor
```

If all components installed without issue, start the monitor.

```
dynamite start monitor
```

> Logstash takes a very long time to start on the initial run. If you have already pointed agents at your monitoring instance it may take between 7-10 minutes before you begin to see them populate.

If you are curious about the status of any of the monitoring components you can run the following command to ensure everything is still functioning.

```
dynamite status monitor
```

Additionally, if you suspect an issue, be sure to check the relevant log locations.

- Elasticsearch - `/var/dynamite/elasticsearch/dynamite-cluster.log`
- Logstash - `/var/dynamite/logstash/logstash-plain.log`
- Kibana - `/var/log/dynamite/kibana/kibana.log`

Once started relevant services will be available at the below locations (unless overridden during installation):

| Application                 | URL                   | Username |
|-----------------------------|-----------------------|----------|
| Elasticsearch               | http://localhost:9200 | elastic  |
| Kibana                      | http://localhost:5601 | elastic  |
| Logstash (Agent Pipeline)   | tcp://localhost:5044  | N/A      |
| Logstash (NetFlow Pipeline) | tcp://localhost:2055  | N/A      |

> Be sure that any firewall rules have been created to allow the above services to be accessible. 