This is an example on how to configure a systemd service to run droppy as its own user and on system startup. Needless to say, all commands require root.

Add a user and create its home directory:
```bash
useradd -s /bin/sh -d /srv/droppy droppy
mkdir -p /srv/droppy
chown droppy:droppy /srv/droppy
chmod 755 /srv/droppy
```
Create a service file for droppy:
```bash
vim /etc/systemd/system/droppy.service
```
```ini
# systemd service file for droppy
[Unit]
Description=droppy
After=network.target

[Service]
ExecStart=/bin/env droppy start
Restart=always
StandardOutput=syslog
User=droppy
Group=droppy
SyslogIdentifier=droppy

[Install]
WantedBy=multi-user.target
```
Enable the service:
```bash
systemctl daemon-reload
systemctl enable droppy
```
Finally, start the server, edit the config, and start back up:
```bash
systemctl start droppy
droppy config
systemctl restart droppy
```