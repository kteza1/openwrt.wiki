 
####PROCD UBUS CALLS
---

```
ubus call service set "{ \"name\": \"procd_dummy\", \"instances\": { \"instance1\": { \"command\": [ \"\/sbin\/procd_dummy\" ], \"respawn\": [\"3600\", \"5\", \"5\"] } } }"
ubus call service delete "{ \"name\": \"procd_dummy\"}"
ubus call service list "{ \"name\": \"procd_dummy\"}"
ubus call service event "{ \"type\": \"config.change\", \"data\": { \"package\": \"network\" }}" /*network is the uci filename registered in service-triggers*/
```

####PROCD STARTUP SCRIPT
---

```
#!/bin/sh /etc/rc.common
# keep this in /etc/init.d

USE_PROCD=1

start_service() {
	echo start_service
	procd_open_instance
	procd_set_param command /tmp/home_daemon
	procd_set_param respawn
	procd_close_instance
}

reload_service() {
	echo reload_service
}

stop_service() {
	echo stop_service
	return 0;
}

service_running() {
	echo service_running

}

service_triggers()
{
	echo service_triggers
	procd_add_reload_trigger "network"
}

restart() {
	echo restart
	sleep 1
	trap '' TERM
	stop "$@"
	start "$@"
}

shutdown() {
	stop
}
```