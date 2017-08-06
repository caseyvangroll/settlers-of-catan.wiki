***
# TODO
-  Figure out way to authenticate users - IP? User/pass combo? Session cookie?
   -  Think about disconnects
***
## Server
#### Static
- Serve index and logs

#### Socket
- Receive command from gate
- Try to execute command
  - Failure - return error, restore state
  - Success - return success, save & broadcast new state  
***
## Gate
- Receive all commands from clients - authenticate - validate form - issue to server - return response
- Broadcast game updates to all clients
***
## Client
-  Issue commands to Gate
   -  Include authentication
***