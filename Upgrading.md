Here is a guide that can be used to upgrade your existing cluster that was setup using the arm templates.

1. Follow the guide located here for upgrades: https://www.elastic.co/guide/en/elasticsearch/reference/current/rolling-upgrades.html
2. Stop the elastic service after disabling shard allocation.
```
sudo monit stop elasticsearch
```
3. Install [Debian package sources](https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html)
4. After apt sources have been updated upgrade the existing packages
```
sudo apt-get update && sudo apt-get upgrade
```

5. Upgrade any existing plugins
```
cd /usr/share/elasticsearch/
bin/elasticsearch-plugin remove x-pack
bin/elasticsearch-plugin remove mapper-size
bin/elasticsearch-plugin remove repository-azure

bin/elasticsearch-plugin install x-pack --batch
bin/elasticsearch-plugin install mapper-size
bin/elasticsearch-plugin install repository-azure
```
6. Restart the service
```
monit monitor all
monit status elasticsearch
monit start elasticsearch
```