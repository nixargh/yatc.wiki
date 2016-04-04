Tested on:
* Ubuntu 14.04.3 x86

HowTo:
* Download network install image:  
[x86](http://archive.ubuntu.com/ubuntu/dists/trusty-updates/main/installer-i386/current/images/netboot/mini.iso)
* Install Ubuntu with only OpenSSH server option.
* Login to the system and switch to root.
* Download post-install script from github:  
`cd /tmp`  
`wget https://raw.githubusercontent.com/nixargh/yatc/master/sysconf/post-install.sh`
* Run it:
  * freerdp: `bash ./post-install.sh freerdp`
  * 2xclient: `bash ./post-install.sh 2xclient`
* Wait while script setuping thin client.
* Use.