# Robonomics + Prometheus + Grafana

### Introduction
To better monitor and maintain Robonomics node(s) it's good to setup a monitoring based on Prometheus Server and Grafana. This doc will show how to configure each one of it to fully monitor your node.

### Prerequisites
Before following this tutorial make sure you have:
* robonomics.service is working and 9615 port is reachable

## Step 1 — Creating Service Users

For security purposes, we’ll begin by creating two new user accounts, prometheus and node_exporter. We’ll use these accounts throughout the tutorial to isolate the ownership on Prometheus’ core files and directories.

Create these two users, and use the --no-create-home and --shell /bin/false options so that these users can’t log into the server.

`sudo useradd --no-create-home --shell /bin/false prometheus`

`sudo useradd --no-create-home --shell /bin/false node_exporter`

Before we download the Prometheus binaries, create the necessary directories for storing Prometheus’ files and data. Following standard Linux conventions, we’ll create a directory in /etc for Prometheus’ configuration files and a directory in /var/lib for its data.

`sudo mkdir /etc/prometheus`

`sudo mkdir /var/lib/prometheus`

Now, set the user and group ownership on the new directories to the prometheus user.

`sudo chown prometheus:prometheus /etc/prometheus`

`sudo chown prometheus:prometheus /var/lib/prometheus`

With our users and directories in place, we can now download Prometheus and then create the minimal configuration file to run Prometheus for the first time.

## Step 2 — Downloading Prometheus and node_exporter

First, download and unpack the current stable version of Prometheus and node_exporter into your home directory. You can find the latest binaries on the [Prometheus download page.](https://prometheus.io/download/)

`wget https://github.com/prometheus/prometheus/releases/download/v2.21.0/prometheus-2.21.0.linux-amd64.tar.gz`

Now, unpack the downloaded archive.

`tar xvf prometheus-2.21.0.linux-amd64.tar.gz`

Copy the binaries to the _/usr/local/bin_ directory.

`sudo cp prometheus-2.21.0.linux-amd64/prometheus /usr/local/bin/`

`sudo cp prometheus-2.21.0.linux-amd64/promtool /usr/local/bin/`

Set the user and group ownership on the binaries to the **_prometheus **_user created in Step 1.
`sudo chown prometheus:prometheus /usr/local/bin/prometheus`

`sudo chown prometheus:prometheus /usr/local/bin/promtool`

Copy the consoles and console_libraries directories to /etc/prometheus.

`sudo cp -r prometheus-2.21.0.linux-amd64/consoles /etc/prometheus`

`sudo cp -r prometheus-2.21.0.linux-amd64/console_libraries /etc/prometheus`

Set the user and group ownership on the directories to the **_prometheus **_user. Using the -R flag will ensure that ownership is set on the files inside the directory as well.

`sudo chown -R prometheus:prometheus /etc/prometheus/consoles`

`sudo chown -R prometheus:prometheus /etc/prometheus/console_libraries`

## Step 3 — Downloading node_exporter

To expand Prometheus beyond metrics about itself only, we’ll install an additional exporter called Node Exporter. Node Exporter provides detailed information about the system, including CPU, disk, and memory usage.
`wget https://github.com/prometheus/node_exporter/releases/download/v1.0.1/node_exporter-1.0.1.linux-amd64.tar.gz`

Now, unpack the downloaded archive.

`tar xvf node_exporter-1.0.1.linux-amd64.tar.gz`

Copy the binary to the _**/usr/local/bin**_ directory and set the user and group ownership to the node_exporter user that you created in Step 1.

`sudo cp node_exporter-1.0.1.linux-amd64.tar.gz/node_exporter /usr/local/bin`

`sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter`

## Step 4 — Configuring Prometheus

In the _**/etc/prometheu**_s directory, use nano or your favorite text editor to create a configuration file named _**prometheus.yml**_. For now, this file will contain just enough information to run Prometheus for the first time.

`sudo nano /etc/prometheus/prometheus.yml`

In the global settings, define the default interval for scraping metrics. Note that Prometheus will apply these settings to every exporter unless an individual exporter’s own settings override the globals.

> global:
>   scrape_interval: 15s`

This scrape_interval value tells Prometheus to collect metrics from its exporters every 15 seconds, which is long enough for most exporters.

Now, add Prometheus itself to the list of exporters to scrape from with the following scrape_configs directive:

...
scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9090']

Prometheus uses the _**job_name**_ to label exporters in queries and on graphs, so be sure to pick something descriptive here.

And, as Prometheus exports important data about itself that you can use for monitoring performance and debugging, we’ve overridden the global _**scrape_interval**_ directive from 15 seconds to 5 seconds for more frequent updates.

Lastly, Prometheus uses the _**static_configs**_ and _**targets**_ directives to determine where exporters are running. Since this particular exporter is running on the same server as Prometheus itself, we can use _**localhost **_instead of an IP address along with the default port, _**9090**_.

Your configuration file should now look like this:

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9090']


Save the file and exit your text editor.

Now, set the user and group ownership on the configuration file to the prometheus user created in Step 1.

sudo chown prometheus:prometheus /etc/prometheus/prometheus.yml
With the configuration complete, we’re ready to test Prometheus by running it for the first time.