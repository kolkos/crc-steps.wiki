# Provide remote access to your CRC Cluster
In this chapter I will describe how to configure your cluster so that remote access is available. 

I've combined the sources below to one configuration.

## Sources
* https://www.openshift.com/blog/accessing-codeready-containers-on-a-remote-server/
* https://gist.github.com/tmckayus/8e843f90c44ac841d0673434c7de0c6a
* https://access.redhat.com/documentation/en-us/red_hat_codeready_containers/1.19/html-single/getting_started_guide/index#setting-up-remote-server_gsg

## Prerequisites
The following steps have to be taken before following this page:
1. Install CRC [[Installation|Installing CRC]]
2. Configured & Started CRC [[Installation|Installing CRC]]

> I am using a Fedore 33 Server installation. Please note that the steps can be different for you 

## Step 1: Install HA Proxy
> Follow these steps on your **CRC** host

Just run the following command:

```
sudo dnf -y install haproxy policycoreutils-python-utils
```

## Step 2: Configure your firewall
> Follow these steps on your **CRC** host

Run the following commands to open ports on the firewall:

```
# Start the firewall
sudo systemctl start firewalld
# Open port 80, 6443 and 443
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=6443/tcp --permanent
sudo firewall-cmd --add-port=443/tcp --permanent
# Restart the firewall
sudo systemctl restart firewalld
# Map port for SELinux
sudo semanage port -a -t http_port_t -p tcp 6443

## Step 3: Configure HA Proxy
> Follow these steps on your **CRC** host

