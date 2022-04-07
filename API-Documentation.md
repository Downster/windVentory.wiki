windVentory uses the following API Routes

### Authentication
* GET /auth/
* POST /auth/login
* GET /auth/logout
* POST /auth/signup
* GET /auth/unauthorized

### Users
* PUT /users/:userId

### Job Site Routes

* GET /jobsites/
* POST /jobsites/
* GET /jobsites/:jobsiteId
* GET /jobsites/:jobsiteId/members
* GET /jobsites/:jobsiteId/chat
* GET /jobsites/:jobsiteId/notes
* GET /jobsites/:jobsiteId/events
* GET /jobsites/:jobsiteId/towers
* GET /jobsites/:jobsiteId/towers/:towerId
* GET /jobsites/:jobsiteId/weather

### Team Routes
* GET /teams/
* GET /teams/:teamId
* POST /teams/
* PUT /teams/:teamId
* DELETE /teams/:teamId
* PATCH /teams/:teamId/add
* PATCH /teams/:teamId
* PATCH /teams/:teamId/leave
* PATCH /teams/:teamId/remove/:userId
* GET /teams/:teamId/notes
* GET /teams/:teamId/events
* GET /teams/:teamId/chat
* GET /teams/:teamId/members
* GET /teams/:teamId/inventory

### Documentation Routes


### Notes Routes


### Events Routes


### Chat Routes
* POST /chats


