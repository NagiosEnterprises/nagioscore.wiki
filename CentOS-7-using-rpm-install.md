#  CentOS 7 OS prep
* WHAT: This is for Centos 7.6 and upward only.
* WHY : To simply the "if-then-else" cases.
##  Nagios server OS info
* Create "pi" account for building rpm.
* Create nagios account for running Nagios server software.
*  Network
```
[pi@zabbixts01 ~]$ ip a
<snipped>
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:b2:77:1c brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.111/24 brd 192.168.1.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 2601:248:100:18:250:56ff:feb2:771c/64 scope global mngtmpaddr dynamic
       valid_lft 252461sec preferred_lft 252461sec
    inet6 fe80::250:56ff:feb2:771c/64 scope link
       valid_lft forever preferred_lft forever
[pi@zabbixts01 ~]$

[pi@zabbixts01 ~]$ cat /etc/redhat-release
CentOS Linux release 7.6.1810 (Core)
[pi@zabbixts01 ~]$
```
* End
## build environment
## Depended software 
# clone the src
## which branch to build ?
## configure
## making rpm
# install 
## check 
# post install
## create nagiosadmin nagios account for web access
```
[pi@zabbixts01 nagios]$ grep nagiosadmin *.cfg
cgi.cfg:authorized_for_system_information=nagiosadmin
cgi.cfg:authorized_for_configuration_information=nagiosadmin
cgi.cfg:authorized_for_system_commands=nagiosadmin
cgi.cfg:authorized_for_all_services=nagiosadmin
cgi.cfg:authorized_for_all_hosts=nagiosadmin
cgi.cfg:authorized_for_all_service_commands=nagiosadmin
cgi.cfg:authorized_for_all_host_commands=nagiosadmin
[pi@zabbixts01 nagios]$  sudo htpasswd -c -b htpasswd.users nagiosadmin nagiosadmin

```


# Access the test server

# end