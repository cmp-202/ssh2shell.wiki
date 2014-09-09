## SSH Tunnelling: Understanding the underlying process

Here is the logic flow for SSH tunnelling:

1. The primary host object is passed to the constructor function of the class when a new instance is created and set as this.sshObj where 'this' is the class instance.
2. When the connect function of the class is called the this.sshObj.server properties are used by the class to establish the first connection using ssh2().connect.
3. All the this.sshObj events messages are set and the this.sshObj.commands are processed and command handlers for the host object used.
4. On completion of all commands, the current sessionText (full output from the current session) is stored in this.sshObj.sessionText.
5. The this.sshObj.hosts array is checked and the first host object is shifted off the array if any are found.
 * If no hosts are found the connection is closed and the this.sshObj.onEnd callback is triggered.
6. The current this.sshObj object is stored in this._connections array for using after the connection to the next host is closed.
7. The next host object is set as the current this.sshObj host object.
8. The <ssh -oStrictHostKeyChecking=no this.sshObj.server.userName@this.sshObj.server.host> command is set as the next command and run.
9. The class handles the ssh authentication required using the new host this.sshObj.server parameters if required and then begins processing the new set of this.sshObj.commands in the new host object.
10. As each command completes it builds up the this.sshObj.sessionText of the current host object for handling by the this.sshObj.onEnd callback when the connection to this host is closed.
11. Once all the commands are complete the this.sshObj.hosts array is checked and the process from step 5 repeats again until the full depth of nested hosts has been reached along this host path.
12. If the this.sshObj.hosts array is empty the current connection is closed by sending all the exit commands required to close the connection to the current host. 
13. At this point the this.sshObj.onEnd callback for this host is called and the this.sshObj.sessionText for this hosts session is available for processing.
14. The previous host stored in this._connections is popped off the array and set as the current this.sshObj. The host that was just closed is overwritten and so destroyed.
15. Once again this.sshObj.hosts array is checked and the process from step 5 repeats. As each connection is closed its onEnd callback is processed and the previous connection is loaded until there are no previous connections left.
16. Once the last connection (the first primary host) is reloaded with no more hosts to connect to the final exit command is processed to close the connection. The primary host onEnd callback is processed with the sessionText from the primary host session without the other hosts session content and the process terminates.

##Limits of nesting hosts
In the way the class is coded there are no limits to the complexity of nesting conceptually. Practically the limits would be caused by the resources the process uses on the server running your app. It is not the number of hosts but the depth of nesting and the amount of data (sessionText, other host objects) stored for each connection saved in this._connections (previous connections yet to be closed). 

###Things to consider:
* A flatter structure will limit the number of stored connections and subsequent data for each connection. Each new connection will be closed and destroyed before the next connection is made to hosts in the same hosts array. Looking at each hosts array would be something like this:
  `host.hosts = [ host2.hosts = [], host3.hosts = [], host4.hosts = [], host5.hosts = [] ]` 
* A deeper nesting will increase resource usage. 
  `host.hosts = [ host2.hosts = [host3.hosts = [ host4.hosts = [host5.hosts = []]]]` 
  Each previous host object and data is stored until the last host (host5) has completed all its commands and then the connections are closed in reverse.

How mush resources that uses depends the complexity of each connection and its output.