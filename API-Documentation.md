windVentory uses the following API Routes

### Authentication
* GET /api/auth/
* POST /api/auth/login
* GET /api/auth/logout
* POST /api/auth/signup
* GET /api/auth/unauthorized

### Users
* PUT /api/users/:userId

### Team Routes
* GET /api/teams/
* GET /api/teams/:teamId
* POST /api/teams/
* PUT /api/teams/:teamId
* DELETE /api/teams/:teamId
* PATCH /api/teams/:teamId/add
* PATCH /api/teams/:teamId
* PATCH /api/teams/:teamId/leave
* PATCH /api/teams/:teamId/remove/:userId
* GET /api/teams/:teamId/jobsite
* GET /api/teams/:teamId/notes
* GET /api/teams/:teamId/events
* GET /api/teams/:teamId/chat

### Job Site Routes

* GET /api/jobsites/
* POST /api/jobsites/
* GET /api/jobsites/:jobsiteId
* GET /api/jobsites/:jobsiteId/members
* GET /api/jobsites/:jobsiteId/chat
* GET /api/jobsites/:jobsiteId/towers
* GET /api/jobsites/:jobsiteId/towers/:towerId
* POST /api/jobsites/:jobsiteId/towers/:towerId/join
