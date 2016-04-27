This is an example on how to configure a systemd service to run droppy as its own user and on system startup. Automatic restarts are handled by Systemd. The instance will use `/srv/droppy` as base directory. All commands require root.

####Add a user
```bash
groupadd -r droppy
useradd -s /bin/sh -d /srv/droppy -g droppy droppy
mkdir -p /srv/droppy/config
mkdir -p /srv/droppy/files
chown -R droppy:droppy /srv/droppy
chmod 755 /srv/droppy
```
####Create the service file
```bash
vim /etc/systemd/system/droppy.service
```
```ini
[Unit]
Description=droppy
After=network.target

[Service]
ExecStart=/usr/bin/env droppy start --configdir /srv/droppy/config --filesdir /srv/droppy/files
Environment="NODE_ENV=production"
Restart=always
StandardOutput=syslog
User=droppy
Group=droppy
SyslogIdentifier=droppy

[Install]
WantedBy=multi-user.target
```
####Enable the service
```bash
systemctl daemon-reload
systemctl enable droppy
```
#### Allow node to directly listen on ports < 1024 (optional)
````bash
setcap 'cap_net_bind_service=+ep' $(which node)
````
####Edit the config and start the server
```bash
su droppy -c 'droppy --home /srv/droppy config'
systemctl start droppy
```