# Using a diffrent java version

The script is made to use the java version installed on the operating system. If you wish to change the java version used by a specific instance (for thix example we will use the instance name ex01) you can do so by creating an override file for the systemd service file for the instance. Do mind 

For the normal service:
```
systemctl --user edit mcrsv@ex01
```

For the tmpfs service:
```
systemctl --user edit mcrsv-tmpfs@ex01
```

This will create a override.conf file and open it in a editor. 

```
### Editing /srv/avnsrv/.config/systemd/user/avnsrv@ex01.service.d/override.conf
### Anything between here and the comment below will become the new contents of the file



### Lines below this comment will be discarded

### /srv/avnsrv/.config/systemd/user/avnsrv@.service
```

To change the java version or any other parameters you need to add an empty ExecStart line, then the modified ExecStart line you wish to use. For example this is what I use for my forge server with java version 8:

```
### Editing /srv/avnsrv/.config/systemd/user/avnsrv@ex01.service.d/override.conf
### Anything between here and the comment below will become the new contents of the file

[Service]
ExecStart=
ExecStart=/usr/bin/tmux -f /tmp/%u-%i-tmux.conf -L %u-%i-tmux.sock new-session -d -s AvnSrv '/usr/lib/jvm/java-8-openjdk/bin/java -server -XX:+UseG1GC -Xmx6G -Xms1G -Dsun.rmi.dgc.server.gcInterval=2147483646 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M -Dfml.ignorePatchDiscrepancies=true -Dfml.ignoreInvalidMinecraftCertificates=true -jar $(ls -v /srv/avnsrv/server/%i | grep -i "forge" | grep -i ".jar" | head -n 1)'

### Lines below this comment will be discarded

### /srv/avnsrv/.config/systemd/user/avnsrv@.service
```

The diffrence between the normal and my modified command is the path to the java executable, in this case `/usr/lib/jvm/java-8-openjdk/bin/java`. You can also use this method to start other tools with the server like for example bots.

-------------------------
