
***

## To Do
### YATC
* USB scanner redirection option.
* Mount USB drives not detected as 'removable'.

### System Config
* Add support for new version of 2xclient (3417).
* Check installation on x64.

### BUGS

***

## Done

### YATC
* Sound redirection option. Using [PulseAudio](https://en.wikipedia.org/wiki/PulseAudio).  
* CDROM redirection option.
* Re-ask before reboot and shutdown.
* Keep config through upgrade procedure.
* Write current YATC version to `~/.yatc/version` file at startup.
* Add "2X RDP client" as RDP backend.
* Option to shutdown the system after RDP inactivity. Threshold is configurable.
* Write some stuff for USB devices mount and get rid of autofs.

### System Config
* Add `puppet agent --enable` to postinstall script.
* Upgrade script for YATC and FreeRDP.
* Add "2X RDP client" installation.
* Change link on 2xclient from latest to particular version (http://www.2x.com/downloads/builds/applicationserver/14.0.3213/2XClient.deb).
* Check installation on Ubuntu 14.04.3.

### BUGS
* Endless scroll in MS Excel after multiple cells selection. Server: MS Windows 2008 R2.
Fixed by adding 2X RDP client as RDP backend at YATC v0.9.3. 