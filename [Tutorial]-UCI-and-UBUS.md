Many programs have their own configuration files lying around somewhere, like /etc/network/interfaces, /etc/exports, /etc/dnsmasq.conf or /etc/samba/smb.conf and they often use different syntaxes. With OpenWrt, you don't have to bother with any of them and need to change only the UCI configuration file(s).

Not all programs are uci compatible. **Necessary programs are made uci compatible by making its init script read from relevant uci configuration file and write it to actual config file. E.g. netifd**

Thus, when starting a daemon with such a UCI-compatible initialization script, you should be aware that the program's original configuration file gets overwritten. For example, in the case of Samba/CIFS, the file **/etc/samba/smb.conf** is overwritten with UCI settings from the UCI configuration file **/etc/config/samba** when running **/etc/init.d/samba** start. In addition, the application's configuration file is often stored in RAM instead of in flash, because it does not need to be stored in non-volatile memory and it is rewritten after every change, based on the UCI file.

---

##### HOW TO CHANGE CONFIG

OpenWrt's central configuration is split into several files located in the **/etc/config/** directory. Each file relates roughly to the part of the system it configures. You can edit the configuration files with a text editor or modify them with the command line utility program uci. UCI configuration files are also modifiable through various programming APIs (like Shell, Lua and C), which is also how web interfaces like LuCI make changes to the UCI files.

Upon changing a UCI configuration file, whether through a text editor or the command line, the services or executables that are affected must be (re)started (or, in some cases, simply reloaded) by an init.d call, such that the **updated UCI configuration is applied to --> actual config file --> program --> system**.

```
uci set netwok.lan.ipaddr=192.168.0.1
uci commit
/etc/init.d/network restart (or) ubus call network reload

NOTE: By setting ipaddress using ifconfig. You are applying directly to system. The new changes won't be reflected in any config file.

Changes that are applied to the system through a different path than uci, will not be be reflected in config files. Also daemons (usually) won't write to config files. Config files are just for input.
```

COMMANDS

```
uci set network.lan.ipaddr=192.168.0.1   --> not applied to /etc/config/network yet
uci commit (or) uci commit network       --> applied to network config file. Not applied to system yet. netifd should be reloaded
```

