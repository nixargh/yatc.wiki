
***

## To Do
### YATC
* USB scanner redirection option.
* Option to shutdown the system after 10 minutes without RDP session.

### System Config

### BUGS
* Endless scroll in web browser after selection by mouse. Server: MS Windows 2008 R2.

***

## Done

### YATC
* Sound redirection option. Using [PulseAudio](https://en.wikipedia.org/wiki/PulseAudio).  
* CDROM redirection option.
* Re-ask before reboot and shutdown.
* Keep config through upgrade procedure.
* Write current YATC version to `~/.yatc/version` file at startup.

### System Config
* Add `puppet agent --enable` to postinstall script.
* Upgrade script for YATC and FreeRDP.

### BUGS
* Endless scroll in MS Excel after multiple cells selection. Server: MS Windows 2008 R2. Fixed at YATC v0.8.4.