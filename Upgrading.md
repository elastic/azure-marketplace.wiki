Here is a guide that can be used to upgrade your existing cluster that was setup using the arm templates.


# Elasticsearch:
For each node, one by one:
1. Follow Step 1 (disable shard allocation) and, optionally, Step 2 (perform a synced flush) of the guide located here for upgrades: https://www.elastic.co/guide/en/elasticsearch/reference/current/rolling-upgrades.html
2. Stop the elastic service (make sure you disabled shard allocation!)

Change `{ES_VERSION}` with the version you wish to install.

**NOTE**: the `monit` commands might return `/etc/monit/monitrc:290: Include failed -- Success '/etc/monit/conf-enabled/*'` this can be ignored.

```
sudo monit stop elasticsearch
wget -q "https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-{ES_VERSION}.deb" -O elasticsearch.deb
sudo dpkg -i elasticsearch.deb
```

when prompted for jvm.options file override press `N` to keep the current file.

Reinstall any plugin that you had already installed on the old version e.g

```
sudo /usr/share/elasticsearch/bin/elasticsearch-plugin remove x-pack
sudo /usr/share/elasticsearch/bin/elasticsearch-plugin install x-pack --batch
```

When you are ready to bring the node up.

```
sudo monit start elasticsearch
```

# Kibana

Change `{KIBANA_VERSION}` to the version you wish to install.

```
sudo service kibana stop
wget -q "https://artifacts.elastic.co/downloads/kibana/kibana-{KIBANA_VERSION}-amd64.deb" -O kibana.deb
sudo dpkg -i kibana.deb
```
**NOTE:** `Unpacking kibana (X) over (Y) ...` might take a couple of minutes.

When prompted to override `kibana.yml` press `N`

Reinstall any plugin that you had already installed on the old version e.g
```
sudo /usr/share/kibana/bin/kibana-plugin remove x-pack
sudo /usr/share/kibana/bin/kibana-plugin install x-pack
```

**NOTE:**  `Optimizing and caching browser bundles...` might take a couple of minutes

When you are ready to bring the kibana server back up:

```
sudo service kibana start
```




