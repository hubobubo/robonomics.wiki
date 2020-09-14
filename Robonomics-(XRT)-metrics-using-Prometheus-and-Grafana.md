# Robonomics + Prometheus + Grafana

### Introduction
To better monitor and maintain Robonomics node(s) it's good to setup a monitoring based on Prometheus Server and Grafana. This doc will show how to configure each one of it to fully monitor your node.

###  Prerequisites
* Install and configure prometheus and node_exporter using [THIS](https://www.digitalocean.com/community/tutorials/how-to-install-prometheus-on-ubuntu-16-04) tutorial
* Make sure you have robonomics.service working on your machine and port 9615 is reachable 

### Adding Robonomic build in node_exporter 
After successfully installed Prometheus and node_exporter we will have to use build in prometheus exporter in every substrate project. To make this happen we have to add additional entry to `/etc/prometheus/prometheus.yml`, follow the steps below: 

1.  `sudo nano /etc/prometheus/prometheus.yml`
2. 

### Setting up Grafana
After successfully installed Prometheus and node_exporter 