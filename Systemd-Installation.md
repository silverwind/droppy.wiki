This is an example on how to configure a [systemd service](https://www.freedesktop.org/software/systemd/man/systemd.service.html) to run droppy through its own user and on system startup. All commands shall be run as root. `/srv/droppy` will be used to store data and configuration in this example.

#### Install droppy
```sh
npm install -g droppy
```

#### Add user and group
```sh
groupadd -r droppy
useradd -r -s /bin/false -d /srv/droppy -g droppy droppy
mkdir -p /srv/droppy/config /srv/droppy/files
chown -R droppy:droppy /srv/droppy
chmod 755 /srv/droppy
```

#### Create the service file
```sh
$EDITOR /etc/systemd/system/droppy.service
```
```ini
[Unit]
Description=droppy
After=network.target

[Service]
ExecStart=/usr/bin/droppy start -c /srv/droppy/config -f /srv/droppy/files
WorkingDirectory=/srv/droppy
Environment="NODE_ENV=production"
Restart=always
User=droppy
Group=droppy
SyslogIdentifier=droppy
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Note that `/usr/bin/droppy` might differ, depending on how npm is set up. When in doubt, run `which droppy` and use that path.

#### Allow node to listen on priviledged ports as regular user

This is optional and only required when directly listening on a port < 1024 as non-root.

```sh
setcap 'cap_net_bind_service=+ep' $(which node)
```

#### Edit the config, enable the service and start the server
```sh
su droppy -c 'droppy --home /srv/droppy config'
systemctl daemon-reload
systemctl enable droppy
systemctl start droppy
```