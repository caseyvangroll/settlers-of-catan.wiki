***
# **Server**
#### **Static**
- Serve entry page, game, and logs

#### **Socket**
- Receive & validate commands
- Send to game, and broadcast responses
  
***
# **Game**
- Receive all commands from sockets.js
   -  Attempt to perform, and return new game state (and error if any)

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