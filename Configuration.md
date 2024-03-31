# `MooseFS | Build and Install and Test`  

## Group Members:
* Savannah Ciak

* Lily Pouliot

* James Nicholls 

## Description


## Building 

Below are the VM boxes that are going to be used for the project. Make sure to include snapshots and that they are all configured to the correct LAN. 

Five CentOS 7 Servers:  
* One Controller Server - Web01 (10.0.5.200)
* One Metalogger Server - Nmon01 (10.0.5.10) 
* Two Chunk Servers - Chunk01 & Chunk02 (
* One Client Server - 

Other important information for configuration
* Gateway - 10.0.5.2
* DNS - 10.0.5.5
* Domain Name - (name).local ex: lily.local 

***

## Setup CentOS7 Controller

```
# Installing MooseFS Controller 

curl "https://repository.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS

curl "http://repository.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

yum install moosefs-master moosefs-cgi moosefs-cgiserv moosefs-cli

vi /etc/hosts
# Add this line: 10.0.5.200 mfsmaster

systemctl enable moosefs-master
systemctl start moosefs-master
systemctl enable moosefs-cgiserv
systemctl start moosefs-cgiserv

firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-port=9425/tcp --permanent
firewall-cmd --zone=public --add-port=9419/tcp --permanent
firewall-cmd --zone=public --add-port=9420/tcp --permanent
firewall-cmd --zone=public --add-port=9421/tcp --permanent
firewall-cmd --zone=public --add-port=9422/tcp --permanent
firewall-cmd --reload
```

MooseFS: [MooseFS: Build and Installation Guide – Burnham Forensics](https://burnhamforensics.com/2019/04/06/moosefs-build-and-installation-guide/) 
* Had to change the link that we were curling from since we got an error stating “file contains no section headers.” Got a new link to Curl from the CentOS section of [Download current version of MooseFS](https://moosefs.com/download/) 
* Additionally, must edit the /etc/hosts file to list mfsmaster as a service on our controller machine (learned this from web and app security class)
