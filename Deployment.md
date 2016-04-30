# Deployment

The site can be deployed for availability on the Internet for viewing the website and reports remotely.  It is also optimized for viewing in a mobile phone which is a nice option for keeping track of your website availability on the go. There are a number of options for deploying it and one of these will be reviewed here.

## Hosting
There are many hosting options but if you don't already have one available it is recommended to use a VPS or cloud VM if you don't already have one available.  I've successfully deployed the application on a [Digital Ocean](https://www.digitalocean.com/pricing/) 512MB 1 Core VPS ($5 per month).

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


