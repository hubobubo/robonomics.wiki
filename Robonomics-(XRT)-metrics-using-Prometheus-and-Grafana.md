# Robonomics + Prometheus + Grafana

### Introduction
To better monitor and maintain Robonomics node(s) it's good to setup a monitoring based on Prometheus Server and Grafana. This doc will show how to configure each one of it to fully monitor your node.

###  Prerequisites
* Install and configure prometheus and node_exporter using [THIS](https://www.digitalocean.com/community/tutorials/how-to-install-prometheus-on-ubuntu-16-04) tutorial
* Make sure you have robonomics.service working on your machine and port 9615 is reachable 

### Adding Robonomic build in node_exporter 
After successfully installed Prometheus and node_exporter we will have to use build in prometheus exporter in every substrate project. To make this happen we have to add additional entry to `/etc/prometheus/prometheus.yml`, follow the steps below: 

1.  `sudo nano /etc/prometheus/prometheus.yml`
2.  add additional entry
``` - job_name: 'robonomics_exporter'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9615']
```

3. Save the file and exit your text editor.

Your Prometheus config file should look like this:

```
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9090']
  - job_name: 'node_exporter'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9100']
  - job_name: 'robonomics_exporter'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9615']
```
4. `sudo systemctl restart prometheus`

### Setting up Grafana
The last step is to connect Prometheus as a Data Source in Grafana. For purpose of this tutorial we will use free cloud-based grafana which allow to have up to 5 dashboards.

Go to [grafana.com](https://grafana.com/)