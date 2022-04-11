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
* GET /jobsites/:jobsiteId/teams
* GET /jobsites/:jobsiteId/notes
* GET /jobsites/:jobsiteId/events
* GET /jobsites/:jobsiteId/towers
* GET /jobsites/:jobsiteId/weather
* GET /jobsites/:jobsiteId/rooms

### Tower Routes
* POST /towers/
* PUT /towers/:towerId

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
* GET /documentations/bladeservices
* GET /documentations/safety
* GET /documentations/windcorps
* GET /documentations/bladeservices/:docId
* GET /documentations/safety/:docId
* GET /documentations/windcorps/:docId


### Notes Routes
* GET /notes
* GET /notes/:noteId
* POST /notes/
* PATCH /notes/:noteId
* DELETE /notes/:noteId



### Chat Routes
* POST /chats


### Room Routes
* GET /rooms/:roomId
* POST /rooms/
* PATCH /rooms/:roomId
* DELETE /rooms/:roomId
* GET /rooms/:roomId/chats

### Event Routes
* POST /events
* DELETE /events/:eventId
* PUT /events/:eventId

