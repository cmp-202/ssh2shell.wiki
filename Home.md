## Change log:

**v1.2.0** Added nested hosts for better SSH tunnelling. 
* Added sshObj.hosts array to store nested host configuration objects.
* Removed sshObj.server.sudoPassword 
* Added ssh command to core code instead of manually adding it to sshObj.commands array and handling it in onCommandProcessing. 
* Added sshObj.debug boolean setting to output process information and password info for failed authentication.
  
**v1.1.0** Added authentication failure handling for sudo.

**v1.0.0** Initial release of ssh2 shell handling code as a class weapper.