# Welcome to the puppet-show!

## Troubleshooting

### Chromium won't launch
By default the Puppeteer library will download it's own instance of Chromium, and it might not run on your server.  To determine whether you have this issue you can attempt to manually launch Chromium from _node_modules/puppeteer/.local-chromium_.
See the following resources for solutions: 
   * [Puppeteer Troubleshooting Guide](https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md)
   * [Puppeteer Chromium Sandbox Issue on Debian Linux](https://github.com/Googlechrome/puppeteer/issues/290)

## Linux Server Setup Notes

### Systemd
It is generally desirable to manage server applications as services using systemd on Linux.  As an example you can create a file at _/lib/systemd/system/puppet-show.service_ with the following contents:

```bash
[Unit]
Description=Puppet Show web service
After=syslog.target network.target

[Service]
Type=simple
Environment=CHROME_DEVEL_SANDBOX=/opt/nodejs/v10.1.0/lib/node_modules/puppet-show/node_modules/puppeteer/.local-chromium/linux-555668/chrome-linux/chrome_sandbox
ExecStart=/opt/nodejs/v10.1.0/bin/node /opt/nodejs/v10.1.0/lib/node_modules/puppet-show/bin/www
User=nodejs
Group=nodejs

[Install]
WantedBy=multi-user.target
```
This example assumes you need the CHROME_DEVL_SANDBOX environment variable as a workaround to Chromium sandbox issues and also assumes nodejs is installed at _/opt/nodejs/v10.1.0_ and puppet-show was installed globally (-g option).  You should probably run this service with a dedicated service account with limited privileges, the example uses user _nodejs_.  Now execute the following to start the service and ensure it starts on machine boot:

```bash
systemctl enable puppet-show
systemctl start puppet-show
systemctl status puppet-show
```

### Apache HTTPD Reverse Proxy
It is generally desirable to use standard ports 80 and 443.  One way to achieve this on Linux machines where only root can bind to port 80 and 443 is to reverse proxy via Apache httpd.  Here is an example mod_proxy configuration:

```bash
ProxyPass /puppet-show http://localhost:3000/puppet-show disableReuse=On
ProxyPassReverse /puppet-show http://localhost:3000/puppet-show
```