The following guide will install a CentOS 6.7 VM on a local machine for development use
 
0. Download and install VirtualBox

https://www.virtualbox.org/wiki/Downloads

1. Create a new VM
- Name
- Linux
- Red Hat 64 bit
- specify the memory, disk, cpu, etc

2. Download the "centOS 6.7 minimal" install

http://isoredirect.centos.org/centos/6/isos/x86_64/

3. Start the VM and select the CentOS installation ISO
- "Install system with basic video driver"
- Accept the defaults

4. Enable the eth0 interface:
vi /etc/sysconfig/network-scripts/ifcfg-eth0
set:
ONBOOT=yes
NM_CONTROLLED=no

/etc/init.d/network restart

5. Enable SSH
vi /etc/ssh/sshd_config
set:
Port 22
AddressFamily any
ListenAddress 0.0.0.0
ListenAddres ::
PermitRootLogin yes

/etc/init.d/sshd restart

test that SSH is working:
netstat -natp | grep sshd | grep LISTEN


6. Enable Access from Host:

option 1:
Port Forward
TCP 127.0.0.1:2022 to the guest (eg 10.0.2.15:22)
 
option 2 (only tested on VMWare):
change to bridged
/etc/init.d/network restart
This will require checking the IP each time to connect
7. once logged into the system
a) vi /etc/yum.repos.d/docker.repo

[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/6
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg

b) yum install docker-engine -y

c) service docker start

d) yum update -y

e) sudo chkconfig docker on
