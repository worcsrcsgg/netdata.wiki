Welcome to the netdata wiki!


```
--- Start netdata ---
[/Users/chunshao.rcs/Desktop/work/github/netdata]$ stop_all_netdata
 OK

[/Users/chunshao.rcs/Desktop/work/github/netdata]$ /Users/chunshao.rcs/opt/netdata/usr/sbin/netdata
 OK

OK. NetData Started!


-------------------------------------------------------------------------------

Downloading default configuration from netdata...
[/Users/chunshao.rcs/Desktop/work/github/netdata]$ curl -s -o /Users/chunshao.rcs/opt/netdata/etc/netdata/netdata.conf.new http://localhost:19999/netdata.conf
 OK

[/Users/chunshao.rcs/Desktop/work/github/netdata]$ mv /Users/chunshao.rcs/opt/netdata/etc/netdata/netdata.conf.new /Users/chunshao.rcs/opt/netdata/etc/netdata/netdata.conf
 OK

 OK  New configuration saved for you to edit at /Users/chunshao.rcs/opt/netdata/etc/netdata/netdata.conf

[/Users/chunshao.rcs/Desktop/work/github/netdata]$ chmod 0664 /Users/chunshao.rcs/opt/netdata/etc/netdata/netdata.conf
 OK

 --- Check version.txt ---
 --- Generate netdata-uninstaller.sh ---
 --- Basic netdata instructions ---

netdata by default listens on all IPs on port 19999,
so you can access it with:

  http://this.machine.ip:19999/

To stop netdata run:

  killall netdata

To start netdata run:

  /Users/chunshao.rcs/opt/netdata/usr/sbin/netdata


Uninstall script generated: ./netdata-uninstaller.sh
Update script generated   : ./netdata-updater.sh

netdata-updater.sh can work from cron. It will trigger an email from cron
only if it fails (it does not print anything when it can update netdata).

 --- We are done! ---

  ^
  |.-.   .-.   .-.   .-.   .-.   .  netdata                          .-.   .-
  |   '-'   '-'   '-'   '-'   '-'   is installed and running now!  -'   '-'
  +----+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+--->

  enjoy real-time performance and health monitoring...
```