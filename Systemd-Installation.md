This is an example on how to configure a [Systemd service](https://www.freedesktop.org/software/systemd/man/systemd.service.html) to run droppy through its own user and on system startup. All commands shall be run as root. `/srv/droppy` will be used to store data and configuration in this example.

#### Install droppy
````bash
npm install -g droppy
````

#### Add user and group
```bash
groupadd -r droppy
useradd -r -s /bin/false -d /srv/droppy -g droppy droppy
mkdir -p /srv/droppy/config /srv/droppy/files
chown -R droppy:droppy /srv/droppy
chmod 755 /srv/droppy
```
#### Create the service file
```bash
$EDITOR /etc/systemd/system/droppy.service
```
```ini
[Unit]
Description=droppy
After=network.target

[Service]
ExecStart=/usr/bin/env droppy start -c /srv/droppy/config -f /srv/droppy/files
WorkingDirectory=/srv/droppy
Environment="NODE_ENV=production"
Restart=always
User=droppy
Group=droppy
SyslogIdentifier=droppy

[Install]
WantedBy=multi-user.target
```
#### Enable the service
```bash
systemctl daemon-reload
systemctl enable droppy
```
#### Allow node to directly listen on ports < 1024 (optional)
````bash
setcap 'cap_net_bind_service=+ep' $(which node)
````
#### Edit the config and start the server
```bash
su droppy -c 'droppy --home /srv/droppy config'
systemctl start droppy
```