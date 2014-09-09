## Change log:

**v1.2.3** Added command idle time out.
* Closes the connection when a command requires a response from the session that is not handled causing it to wait indefinitely. When triggered the onEnd callback is called with the command response added to the sessionText so you can see what caused the time out.  

**v1.2.0** Added nested hosts for better SSH tunnelling. 
* Added sshObj.hosts array to store nested host configuration objects.
* Removed sshObj.server.sudoPassword 
* Added ssh command to core code instead of manually adding it to sshObj.commands array and handling it in onCommandProcessing. 
* Added sshObj.debug boolean setting to output process information and password info for failed authentication.
  
**v1.1.0** Added authentication failure handling for sudo.

**v1.0.0** Initial release of ssh2 shell handling code as a class weapper.