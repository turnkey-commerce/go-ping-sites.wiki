# Deployment

The site can be deployed for availability on the Internet for viewing the website and reports remotely.  It is also optimized for viewing in a mobile phone which is a nice option for keeping track of your website availability on the go. There are a number of options for deploying it and one of these will be reviewed here.

## Hosting
There are many hosting options but if you don't already have one available it is recommended to use a VPS or cloud VM if you don't already have one available.  I've successfully deployed the application on a [DigitalOcean](https://www.digitalocean.com/pricing/) 512MB 1 Core VPS ($5 per month).

## Web Server
Apache and NGINX are good options for serving the website and the app can also serve itself by configuring the port that is used (config.toml).  Since the application involves login it is recommended to set up a certificate for serving over https. The [Caddy web server](https://caddyserver.com/) can take care of this concern by automatically setting up a free https certificate. Following is an example caddyfile configuration for GoPingsites:

```
yourwebsite.com {
    root /home/caddy/www/yourwebsite.com
}

gopingsites.yourwebsite.com {
    proxy / localhost:8000
}
```

The proxy directive above redirects requests to the subdomain gopingsites to the GoPingSites application running on port 8000.

## Running as a Service
It is recommended to run the GoPingSites application and Caddy web server (if applicable) as a service so that it will restart when the machine reboots. In the DigitalOcean and Caddy scenario described above I was able to use the Upstart System on a Centos 6 server as described in this article by DenBeke [Running Caddy as a service with Upstart](https://denbeke.be/blog/servers/running-caddy-server-as-a-service/).  In the examples below the services are set up to run as less-privileged users (caddy and gopingsites) rather than the root user for improved security.

Below are the contents of the upstart configuration file **/etc/init/go-ping-sites.conf** for running as a local user named **gopingsites**:

```
# Upstart Configuration

description     "Go Ping Sites"
author          "James Culbertson"

start on runlevel [2345] 
stop on runlevel [!2345]

respawn

script
   cd /home/gopingsites/go-ping-sites
   exec su -s /bin/sh -c 'exec "$0" "$@"' gopingsites -- /home/gopingsites/go-ping-sites
end script
```

Below are the contents of the upstart configuration file **/etc/init/caddy.conf** for running as a local user named **caddy**:

```
# Upstart Configuration

description     "Caddy"
author          "James Culbertson"

start on runlevel [2345] 
          
stop on runlevel [!2345]

respawn

script
   cd /home/caddy
   exec su -s /bin/sh -c 'exec "$0" "$@"' caddy -- /home/caddy/caddy
end script
```

After those have been setup, the services can be restarted with:

```
sudo initctl restart go-ping-sites
sudo initctl restart caddy
```

To make sure the lesser user can bind to port 80 to renew, etc:

```
setcap 'cap_net_bind_service=+ep' /home/caddy/caddy
```