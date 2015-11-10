## About VM Image 
Webida Server VM Image is built on Ubuntu 14.04.3 from VirtualBox. 
 
* root password : (unset) 
* shell account : webida-adm / webida
* MySQL Root password : webida

Most configurations are using default. Quota support is enabled via XFS (/home partition is the XFS partition) Read [[Prerequisites]] and [[Installation]] guide first what's done in the image. 

** Since VM is not so well-tuned and and has very limited disk size, you should not use the VM for a real service. The VM image is provided for test, development & short demonstration purpose only ** 


## First step

Even though VM is ready, there's no free lunch. Log-in with SSH or virtualbox console with shell account webida-adm and do configure your VM first. 

First of all, stop webida service. ``` $ sudo stop webida ``` and read [[Configuration]] guide carefully. You have some tasks before launching service again. First job is to configure networking of your VM & webida LXC container

## Network configuration 

Using virtualbox, you should enable NAT networking via virtual box manager and should set port-forwarding to the VM.  

* VM is configured to use 10.0.2.6 IP statically, not via DHCP. Edit /etc/network/interfaces to be suitable for your virtualbox config. 
* You should also edit LXC network configuration. VM assigns LXC networks to 10.0.3.* ; If you want to change the IP range (not to conflict with your 10.x VM networks) change LXC networking configuration first. 
* Enable port-forwarding to VM with virtual box manager. If your VM has IP 10.0.2.6
  * 0.0.0.0:2222 -> 10.0.2.6:22
  * 0.0.0.0:5001 -> 10.0.2.6:5001
  * 0.0.0.0:5002 -> 10.0.2.6:5002
  * 0.0.0.0:5003 -> 10.0.2.6:5003
  * 0.0.0.0:5004 -> 10.0.2.6:5004
  * 0.0.0.0:5008 -> 10.0.2.6:5008
  * 0.0.0.0:5010 -> 10.0.2.6:5010
  * 0.0.0.0:5011 -> 10.0.2.6:5011
  * 0.0.0.0:5090 -> 10.0.2.6:5090
 * If you specified some other ports in conf.js, then you shuold change port-forwarding configurations, too. 

After setting complete, Run '''lxc-execute -f /home/webida/lxc/webida/config -n webida-test''' and test container can access external networks via git or curl. 


## Mandatory configurations

* If you have changed LXC network configuration, then edit conf.service.fs.container.lxc.network also

 
After changing conf.js, always run ``` node conf.js ``` to check 
