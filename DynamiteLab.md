DynamiteLab provides the ability to work directly with your network data through a simple Python SDK. The lab has two major components:

- JupyterHub which provides an environment for creating new notebooks.
- DynamiteSDK which allows you to easily retrieve events ElasticSearch as `pandas.Dataframes.`

### Installation

It is recommended that you install the lab environment on the same machine as ElasticSearch. This reduces latency, resulting in faster query time.

`dynamite install lab`

If you choose to install on an instance that doesn't also host ElasticSearch, you will need to specify the `--es-host`.

`dynamite install lab --es-host $ES_HOST`

### Configuration

DynamiteLab relies on a very simple configuration file located in `/etc/dynamite/dynamite_sdk/config.cfg`. It has the following configuration options:

```
[AUTHENTICATION]
elasticsearch_url = http://localhost:9200
elasticsearch_user = elastic
elasticsearch_password = changeme

[SEARCH]
timeout = 60
max_results = 20000
```

#### Authentication
- *elasticsearch_url*: The full URL string to the ElasticSearch instance.
- *elasticsearch_user*: The user, used to login to ElasticSearch; DynamiteNSM automatically sets up the `elastic` user for this purpose.
- *elasticsearch_password*: The password for the given user.

#### Search
- *timeout*: The max number of seconds to wait for a query to complete before cutting it short. 
- *max_results*: The max number of results to return in a single `pandas.Dataframe` (or `results` array).

### First Usage
Once installed DynamiteLab can be started with the following command:
`dynamite start lab`

Ensure that it is running and configured properly.
`dynamite profile lab`

If it is, the lab will now be accessible at `127.0.0.1:8000`. You should be able to login with the `jupyter` user and the password you defined during installation.