This is a guide to make the greenhouse web service automatically start on a Raspberry Pi after booting.

Before starting the steps below, ensure that the web service can be started manually. This often requires running `sudo make install` within the web service directory, and may additionally require [installing NodeJS](http://weworkweplay.com/play/raspberry-pi-nodejs/).

To automatically start the web service:

Using your favorite editor, open `/etc/inittab` (this will require root permission to modify the file).

```sh
sudo vi /etc/inittab
```

Find the line that says

```
1:2345:respawn:/sbin/getty 115200 tty1
```

Comment that line out and add the following:

```
1:2345:respawn:/bin/login -f pi tty1 </dev/tty1 >/dev/tty1 2>&1
```

This section of the file should now look like:

```
# 1:2345:respawn:/sbin/getty 115200 tty1
1:2345:respawn:/bin/login -f pi tty1 </dev/tty1 >/dev/tty1 2>&1
```

At this point, you should be able to restart the Raspberry Pi and have it login without asking for credentials.

Create a file in /home/pi called .greenhouserc

```sh
vi /home/pi/.greenhouserc
```

Write the following to the file (ensuring that `$GREENHOUSE_HOME` is set correctly):

```sh
#!/bin/bash

export GREENHOUSE_HOME=[PATH TO GREENHOUSE WEBSERVICE DIRECTORY]

ps aux | grep "setup.py server" | grep -v "grep" > /dev/null
if [ $? -ne 0 ]; then
    pushd $GREENHOUSE_HOME >& /dev/null
    make server >& server.log &
    popd >& /dev/null
fi
```

Next, add the following lines to the file `/etc/rc.local` just before the exit 0

```sh
. /home/pi/.greenhouserc
```

Restart the Pi, and the web service should start as well!