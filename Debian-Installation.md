This is an example on how to configure a Debian-based system to run droppy as its own user and on system startup. Needless to say, all commands require root.

Add a user and create its home directory:
```bash
useradd -s /bin/sh -d /srv/droppy droppy
mkdir -p /srv/droppy
chown droppy:droppy /srv/droppy
chmod 755 /srv/droppy
```
Create a init script for droppy:
```bash
vim /etc/init.d/droppy
```
```bash
#!/bin/sh

### BEGIN INIT INFO
# Provides:          droppy
# Required-Start:    $network $remote_fs $local_fs
# Required-Stop:     $network $remote_fs $local_fs
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: droppy
# Description:       droppy
### END INIT INFO

PROCESS="droppy"
RUNAS="droppy:droppy"
CMD="$(which node) $(which droppy) start"

do_start() {
    start-stop-daemon --start --background -c $RUNAS --name $PROCESS --exec $CMD 
}

do_stop() {
    start-stop-daemon --stop --name $PROCESS
}

case "$1" in
  start)
    do_start
  ;;
  stop)
    do_stop
  ;;
  restart)
    do_stop
    do_start
  ;;
  *)
    echo "Usage: "$1" {start|stop|restart}"
    exit 1
  ;;
esac

exit 0
```
Make the script exectuable and set droppy to start at boot:
```bash
chmod 755 /etc/init.d/droppy
update-rc.d droppy defaults
```
Finally, start the server, edit the config, and start back up:
```bash
service droppy start
droppy config
service droppy restart
```