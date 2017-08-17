***
# **Server**
#### **Static**
- Serve entry page, game, and logs

#### **Socket**
- Receive & validate command
- Save state in database, execute
  - Failure - return error, restore state
  - Success - return success, save & broadcast new state  
***
# **Game**
- Receive all commands from clients - authenticate - validate form - issue to server - return response
- Broadcast game updates to all clients
***
# **Client**
-  Connect (REST)
   -  If JSONWebToken exists client-side, redirect to game.html, secure socket is opened
   -  If none exists or token is missing in database, redirect to enter.html
            - Choose nickname, token is created in cookie client-side, redirect to game.html, secure socket is opened
-  Socket
   -  Issue commands based on GUI interaction
            - Update GUI client-side, revert on error with message
    - Chat
            - Don't bother updating client-side (so small), send message to server and wait for broadcast
***