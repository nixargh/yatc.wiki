
***

## To Do
### YATC
* USB scanner redirection option.

### System Config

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

### System Config
* Add `puppet agent --enable` to postinstall script.
* Upgrade script for YATC and FreeRDP.
* Add "2X RDP client" installation.

### BUGS
* Endless scroll in MS Excel after multiple cells selection. Server: MS Windows 2008 R2.
Fixed by adding 2X RDP client as RDP backend at YATC v0.9.3. 