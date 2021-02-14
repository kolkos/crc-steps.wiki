# Provide remote access to your CRC Cluster
In this chapter I will describe how to configure your cluster so that remote access is available. 

I've combined the sources below to one configuration.

- [Provide remote access to your CRC Cluster](#provide-remote-access-to-your-crc-cluster)
  - [Sources](#sources)
  - [Prerequisites](#prerequisites)
  - [Step 1: Install HA Proxy](#step-1-install-ha-proxy)
  - [Step 2: Configure your firewall](#step-2-configure-your-firewall)
  - [Step 3: Configure HA Proxy](#step-3-configure-ha-proxy)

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
# For SELinux, allow listening to TCP port 6443
sudo semanage port -a -t http_port_t -p tcp 6443
```

## Step 3: Configure HA Proxy
> Follow these steps on your **CRC** host

The following steps are used to configure HA Proxy.

Get the CRC IP address as a variable (CRC_IP)
```
export CRC_IP=$(crc ip)
```

Create a copy of the original HA Proxy configuration:
```
sudo cp /etc/haproxy/haproxy.cfg{,.bak}
```

Now create a new configuration with Tee
```
sudo tee /etc/haproxy/haproxy.cfg &>/dev/null <<EOF
global
    debug

defaults
    log global
    mode http
    timeout connect 0
    timeout client 0
    timeout server 0

frontend apps
    bind 0.0.0.0:80
    option tcplog
    mode tcp
    default_backend apps

frontend apps_ssl
    bind 0.0.0.0:443
    option tcplog
    mode tcp
    default_backend apps_ssl

backend apps
    mode tcp
    balance roundrobin
    server webserver1 $CRC_IP:80 check

backend apps_ssl
    mode tcp
    balance roundrobin
    option ssl-hello-chk
    server webserver1 $CRC_IP:443 check

frontend api
    bind 0.0.0.0:6443
    option tcplog
    mode tcp
    default_backend api

backend api
    mode tcp
    balance roundrobin
    option ssl-hello-chk
    server webserver1 $CRC_IP:6443 check
EOF
```

The timeout is set to 0 to prevent the 'Unexpected end of file' errors. This isn't ideal, but for your home lab it is good enough. 

Next step is to enable the HA Proxy service
```
sudo systemctl enable haproxy
```

And finally start HA Proxy
```
sudo systemctl start haproxy
``` 