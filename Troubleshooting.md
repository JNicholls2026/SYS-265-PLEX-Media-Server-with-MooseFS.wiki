# The first attempts of the project 


### Preliminary OpenAFS Links: 

https://bobcares.com/blog/openafs-with-ubuntu-installation-howto/ 
https://www.openafs.org/
https://wiki.linux.njit.edu/index.php/Installing_an_OpenAFS_Client_on_Ubuntu 
https://github.com/openafs-contrib/ansible-openafs 
https://docs.openafs.org/index.html 
https://wiki.openafs.org/ 


### Preliminary Puppet Notes: 

https://www.puppet.com/docs/puppet/7/install_puppet.html 
https://www.puppet.com/docs/puppet/7/file_serving
https://forge.puppet.com/modules/vholer/openafs/readme 
https://github.com/ncsa/puppet-openafs > Puppet Module to install and configure OpenAFS  
[Puppet Overview](https://www.puppet.com/docs/puppet/8/puppet_overview.html?_gl=1*sy5ohg*_ga*MTAxMjM2MjI5MS4xNzExOTAzNjE0*_ga_7PSYLBBJPT*MTcxMTkwMzYxMy4xLjEuMTcxMTkwMzYzMC40My4wLjA.)

### First attempts in running [OpenAFS with Ubuntu](https://bobcares.com/blog/openafs-with-ubuntu-installation-howto/)

```
sudo apt update

sudo apt upgrade 

sudo systemctl reboot 

sudo apt-get install openafs-dbserver openafs-fileserver openafs-client
```

![image](https://github.com/JNicholls2026/SYS-265-Puppet-Automation-with-OpenAFS/assets/113251856/9aa16e4a-0a00-4c34-a87a-17a08b1ab5a2)

We realized early on that this would not work for us, as we didn’t want to include Kerberos, which is a protocol for authenticating service requests between hosts in an untrusted network, which is too much work when trying to balance two more services. There are also issues with Kerberos regarding configuration, clock skew (when the same clock signal arrives at different components at different times from delay), any network issues, or password changes. 


