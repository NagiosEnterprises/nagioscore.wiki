#  CentOS 7 OS prep
* WHAT: This is for Centos 7.6 and upward only.
* WHY : To simply the "if-then-else" cases across OS distributions.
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
* doxygen and xrdp so we can use RDP to login zabbixts01.
```
sudo yum install -y doxygen* xrdp
```
# clone the src
## clone upstream just for rpm building
* clone git repot under github folder.
```
[pi@zabbixts01 github]$ pwd
/home/pi/github
[pi@zabbixts01 github]$ git clone https://github.com/NagiosEnterprises/nagioscore.git
```
* branches
```
[pi@zabbixts01 nagioscore]$ git branch -a
* master                         <--- master is current stable version which is 4.4.4
  remotes/origin/HEAD -> origin/master
  remotes/origin/avail-downtime-fixes
  remotes/origin/experimental-disable-debugging
  remotes/origin/maint
  remotes/origin/master
  remotes/origin/nagios-4.5.0   <-- this is upcoming version 4.5.0
  remotes/origin/nv5dev
  remotes/origin/runcmd-revert
[pi@zabbixts01 nagioscore]$

```
## which branch to build ?
* build latest stable serversion
```
[pi@zabbixts01 nagioscore]$ ./update-version
Usage: ./update-version <version number | "newdate"> [revision date]
<snipped>
Current version=4.4.4
Current Modification date=2019-07-29
[pi@zabbixts01 nagioscore]$

```
* build upcoming version 4.5.0
```
[pi@zabbixts01 nagioscore]$ ./update-version 4.5.0 2019-08-03
[pi@zabbixts01 nagioscore]$ ./update-version
Usage: ./update-version <version number | "newdate"> [revision date]

Run this script with the name of the new version (i.e "2.0b1") to
update version number and modification date in files.
Use the "newdate" argument if you want to keep the current version
number and just update the modification date.

Current version=4.5.0
Current Modification date=2019-08-03

[pi@zabbixts01 nagioscore]$

```
* And run ./configure again to generated Makefiles. 
## Create local rpms

* configure
```
[pi@zabbixts01 nagioscore]$ pwd
/home/pi/github/nagioscore
[pi@zabbixts01 nagioscore]$ ./configure
*** Configuration summary for nagios 4.4.4 2019-07-29 ***:

 General Options:
 -------------------------
        Nagios executable:  nagios
        Nagios user/group:  nagios,nagios
       Command user/group:  nagios,nagios
             Event Broker:  yes
        Install ${prefix}:  /usr/local/nagios
    Install ${includedir}:  /usr/local/nagios/include/nagios
                Lock file:  /run/nagios.lock
   Check result directory:  /usr/local/nagios/var/spool/checkresults
           Init directory:  /lib/systemd/system
  Apache conf.d directory:  /etc/httpd/conf.d
             Mail program:  /usr/sbin/sendmail
                  Host OS:  linux-gnu
          IOBroker Method:  epoll

 Web Interface Options:
 ------------------------
                 HTML URL:  http://localhost/nagios/
                  CGI URL:  http://localhost/nagios/cgi-bin/
 Traceroute (used by WAP):  /usr/bin/traceroute


Review the options above for accuracy.  If they look okay,
type 'make all' to compile the main program and CGIs.

[pi@zabbixts01 nagioscore]$

```
* making rpm
```
[pi@zabbixts01 nagioscore]$ cd contrib/
[pi@zabbixts01 contrib]$ make rpm

[pi@zabbixts01 contrib]$ pwd;ls -lrt |grep rpm
/home/pi/github/nagioscore/contrib
drwxrwxr-x 8 pi pi    4096 Aug  3 08:19 rpmbuild
-rw-rw-r-- 1 pi pi 1978072 Aug  3 08:19 nagios-4.4.4-2.el7.x86_64.rpm
-rw-rw-r-- 1 pi pi   74024 Aug  3 08:19 nagios-devel-4.4.4-2.el7.x86_64.rpm
-rw-rw-r-- 1 pi pi   25308 Aug  3 08:19 nagios-contrib-4.4.4-2.el7.x86_64.rpm
-rw-rw-r-- 1 pi pi  140008 Aug  3 08:19 nagios-debuginfo-4.4.4-2.el7.x86_64.rpm
[pi@zabbixts01 contrib]$

```
* 
# install 
* remove nagios-common-4.4.3 if installed.
```
 sudo rpm -e --nodeps   nagios-common-4.4.3-1.el7.x86_64
```
* install rpms we just created.
```
[pi@zabbixts01 contrib]$ sudo rpm -ivh nagios-4.4.4-2.el7.x86_64.rpm \
nagios-devel-4.4.4-2.el7.x86_64.rpm nagios-contrib-4.4.4-2.el7.x86_64.rpm \
 nagios-debuginfo-4.4.4-2.el7.x86_64.rpm
```
## check 
# post install
* create nagiosadmin account in htpasswd.users file.
```
[pi@zabbixts01 contrib]$ sudo htpasswd -c -b htpasswd.users nagiosadmin nagiosadmin
[pi@zabbixts01 contrib]$ tail /etc/nagios/htpasswd.users
nagiosadmin:$apr1$3bDZcuMA$qKMwiH.3wbo.Vkowci7PE.
[pi@zabbixts01 contrib]$

```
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