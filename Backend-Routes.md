**HTML**
+ GET / StaticPagesController#Root

** API Endpoints**

-------------------

**Users**

+ GET /api/users/:id -request user information
+ POST /api/users -create new user
+ PATCH /api/users/:id -update user information

**Session**

+ POST /api/session -login user
+ DELETE /api/session -logout user

**Messages**

+ GET /api/messages -retrieve all messages
+ POST /api/messages -new message
+ PATCH /api/messages/:id -edit message
+ SHOW /api/messages/:id -retrieve one message
+ DELETE /api/messages/:id -delete message

**Channels**
+ GET /api/channels -retrieve all channels
+ SHOW /api/channels/:id -retrieve one channel
+ POST /api/channels -create a new channel
+ DELETE /api/channels/:id -delete a channel

**Workspace**
+ GET /api/workspaces -retrieve all workspaces
+ SHOW /api/workspaces/:id -retrieve one workspace
+ POST /api/workspaces -create new workspace
+ DELETE /api/workspaces/:id -delete workspace
