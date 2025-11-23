# Centralized Logging and Monitoring System (ELK Stack)


## Quick Overview
Implement a centralized log aggregation system.

Collect and index logs from multiple servers using Elastic Beats.

Visualize logs and metrics in Kibana dashboards.

Enable proactive alerting for system performance anomalies.

Improve infrastructure observability and troubleshooting.


## Installation

```bash
System Update

sudo apt update && sudo apt upgrade -y
 ```
 ![system update](screenshots/system_update.png)

##
## Add GPG Key and Repository

curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
sudo apt install apt-transport-https -y
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elasticsearch-7.x.list
sudo apt update
##

## Install Elasticsearch
```bash
Install Elasticsearch
sudo apt install elasticsearch -y
 ```
 ![Install Elasticsearch](screenshots/install_elasticsearch.png)
 ##


## Start Service
```bash
sudo systemctl enable elasticsearch.service
```
![start service](screenshots/start_service.png)
##

## test
```bash
curl -X GET "localhost:9200/"
```
![test service](screenshots/test.png)
##


## Step 3: Install Kibana
```bash
sudo apt install kibana
```
![install kibana](screenshots/kibana_installation.png)
##


## configure kibana
```bash
sudo nano /etc/kibana/kibana.yml
#server.port: 5601 #server.name: “your-hostname”
#elasticsearch.hosts: [“http://localhost:9200"]
```

![configure kibana](screenshots/kibana_configuration.png)
## Save the file by CTRL + X then Y and then press enter.
##


## start kibana 
```bash
service kibana restart
```
![start kibana](screenshots/start_kibana.png)
##



## open port for Kibana in iptables
```bash

sudo ufw allow 5601/tcp

```
## Now to check installation of Kibana we go to http://localhost:5601.
![open port kibana](screenshots/port_kibana.png)
##


## step 4: Install Logstash
```bash
sudo apt install logstash
```
![install logstash](screenshots/install_logstash.png)
##

## Generating SSL Certificates
```bash

 sudo mkdir -p /etc/pki/tls/certs
 sudo mkdir /etc/pki/tls/private
 sudo vi /etc/ssl/openssl.cnf
 ```
![generate certificates](screenshots/generate_certificates.png)
##

## generate the SSL certificate and private key in the appropriate locations (/etc/pki/tls/)
```bash
$ cd /etc/pki/tls
$ sudo openssl req -config /etc/ssl/openssl.cnf -x509 -days 3650 -batch -nodes -newkey rsa:2048 -keyout private/logstash-forwarder.key -out certs/logstash-forwarder.crt
 ```
![generate SSL certificates](screenshots/generate_SSLcertificates.png)
## 

## Configuring Logstash
```bash

$ sudo vi /etc/logstash/conf.d/01-lumberjack-input.conf
$ sudo vi /etc/logstash/conf.d/30-lumberjack-output.conf
$ sudo service logstash restart
$ sudo service logstash status

 ```
![configure logstash](screenshots/configure_logstash.png)
##

## Logstash Forwarder Setup on Client Server
Installing Logstash Forwarder on Client
```bash

$ echo 'deb http://packages.elastic.co/logstashforwarder/debian stable main' | sudo tee /etc/apt/sources.list.d/logstashforwarder.list
$ wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
$ sudo apt-get update
 ```
![setup server](screenshots/setup_server.png)


## Configuring Logstash Forwarder
```bash
$ sudo vi /etc/logstash-forwarder.conf
$ sudo service logstash-forwarder restart
$ sudo service logstash-forwarder status
 ```
![setup forwarder](screenshots/setup_forwarder.png)
