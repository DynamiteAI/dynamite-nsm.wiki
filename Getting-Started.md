Determining the best way to deploy DynamiteNSM depends largely on what you want to monitor. As a general rule, if you are monitoring more than a few machines you should consider deploying the monitoring components on dedicated hardware. Practically speaking this means install Logstash, Elasticsearch, and Kibana each on their own instance.

If you, however, do not expect above 2500 events-per-second then installing the above components on a single instance (a monitor) is perfectly acceptable.

Either way, suggest reading our sizing guides for both [monitors](Monitor-Deployment-Considerations) and [agents](Monitor-Deployment-Considerations) before proceeding. 

Also be sure that your operating system is [supported](Supported-Operating-Systems).

## Installing the Monitor

![Monitor Install](https://github.com/DynamiteAI/dynamite-nsm/raw/feature/jupyterhub_integration/img/screenshots/dynamite-nsm-monitor-install.png)

**Become root user**
```
sudo -i
```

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

> If you open up any of the Kibana dashboards and are greeted with errors, know that this is expected behavior when no events have been received yet. 

## Installing the Agent

The Dynamite agent should be installed once your monitor is up and running.

> We recommend that agents be deployed on separate hardware than the monitor instance.

Before getting started **become root user**.

```
sudo -i
```

Firstly, ensure that your agent machine can contact the monitor.

```
nmap -p 5044 $MONITOR_IP
```

Before you can begin the installation, prepare the agent machine. This downloads needed requirements and linux-development-kernel-headers for your distribution. 

`dynamite prepare agent`

Once preparation is complete, **reboot**. This step is absolutely required for installation to be a success. 

```
reboot
```

If the above is the case you're ready to install your agent. So for example, if your monitor is hosted on `192.168.0.221` with a `mon0` interface use the below command

```
dynamite install agent --interface mon0 --ls-host 192.168.0.221 --agent-label LAN-SEG1
```

![Agent Install](https://github.com/DynamiteAI/dynamite-nsm/raw/feature/jupyterhub_integration/img/screenshots/dynamite-nsm-agent-install.png)

> Note that you can add additional interfaces later on if needed.

> Agent installation can take a while, you may wish to do several in parallel once you get the hang of it.

> Adding a `--debug` flag can help you identify issues with installation.

Towards the end of the installation process, you will enter into several configurations TUIs. You can use these interfaces to select which signatures and rules you would like to enable. 

![Zeek Script Configure](https://github.com/DynamiteAI/dynamite-nsm/raw/feature/jupyterhub_integration/img/screenshots/dynamite-nsm-zeek-script.configure.png) 

The configurations will also provide the ability to select additional network interfaces to monitor. 

![Zeek Node Configure](https://github.com/DynamiteAI/dynamite-nsm/raw/feature/jupyterhub_integration/img/screenshots/dynamite-nsm-zeek-configure.png) 

You can access these configurations at any time via `dynamite agent configure` and specifying an interface flag.

```
--zeek-cluster
--zeek-script
--suricata-instance
--suricata-rules
```

Some advanced users may also wish to further configure Zeek via `zeekctl`. We've created a shorthand command for accessing this shell.

```
dynamite configure agent --zeek-shell
```

If at anytime the IP address of the monitor changes, you can "re-point" the agent via the `point` command.

```
dynamite point agent --ls-host $NEW_IP_ADDRESS --ls-port 5044
```

## Validating the Agent Installation

Once installed run `dynamite profile agent` to validate all components installed correctly.

If they did you can start the agent.

```
dynamite start agent
```

Relevant logs are:

- Zeek Current Log Directory: `/opt/dynamite/zeek/logs/current/`
- Suricata Log Directory `/var/log/dynamite/suricata/`
- Filebeat Log: `/opt/dynamite/filebeat/logs/filebeat`