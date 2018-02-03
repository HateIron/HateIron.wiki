#<center>centos configure</center>

<span id='jump'></span>

[TOC]

## 一、CentOS IP 配置

```shell
#vi /etc/sysconfig/network-script/ifcfg-eth0
DEVICE=eth0
BOOTPROTO=static
HWADDR=;#这里是相应网卡的物理地址，通常如果检查到网卡的话就不用输入了
ONBOOT=yes
IPADDR=192.168.1.123
NETRMASK=255.255.255.0
NETWORK=192.168.1.0
BROADCAST=192.168.1.255
GATEWAY=192.168.1.254
```

##二、重启网络

```shell
#/sbin/service network restart
#/etc/init.d/network reload
```

##三、一句话配置IP

```shell
# ifconfig eth0 192.168.1.12 netmask 255.255.255.0 up
```

##四、网关修改

```shell
# route add default gw 192.168.1.2
# route del default gw 192.168.32.1
```

##五、打开/关闭网关

```shell
# ifconfig eth0 up
# ifconfig eth0 down
```

##六、编辑DNS

```shell
# vi /etc/resolv.conf
# nameserver 61.147.37.1
# nameserver 61.177.7.1
```

##七、编辑网关

```shell
# vi /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=vmlinux
GATEWAY=192.168.1.254
```

##八、[smb.conf](http://hateiron.coding.me/2017-12/smb.conf) 标准配置

```shell
 
[global]
dos charset = GB2312
unix charset = GB2312
display charset = GB2312
directory mask = 0777
force directory mode = 0777
directory security mask = 0777
force directory security mode = 0777
create mask = 0777
force create mode = 0777
security mask = 0777
force security mode = 0777
workgroup = homedir
netbios = homedir
server string = linux samba server
security = user
username map = /etc/samba/smbusers

[WishCell]
    path = /home/WishCell
    browseable = yes
    security = share
    writeable = yes
    valid users = WishCell
    create mode = 0777
    force create mode = 0777
    force directory mode = 0777
```

##九、关闭防火墙，重启 samba

```shell
# setenforce 0
# sudo systemctl stop firewall.service && sudo systemctl disable firewall.service
# systemctl status smb.service
```

##十、创建新用户，并为其设置 samba

```shell
# useradd WishCell   //如果不满意，删除之：userdel WishCell
# passwd WishCell    //设置密码
# smbpasswd -a WishCell //设置 samba
# 然后编辑 /etc/samba/smb.conf
```



## 十一、vsfptd 配置

```shell

```









