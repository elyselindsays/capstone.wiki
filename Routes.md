### Frontend Routes
* `/` - Desktop (either logged in or logged out)
* `/journals/:journalId` - Open selected Journal
* `/journals/:journalId/:pageId` - Turn to selected Page


### Backend Routes

* `/api/session` 
   * GET - restore session user
   * POST - login 
   * DELETE - logout 

* /api/users 
   * POST - sign up

* /api/journals/ 
   * GET - Get all user journals 
   * POST - Create journal

* /api/journals/:journalId/pages 
   * GET - get all journal pages 
   * POST - add page to journal 

Remove content from page 

Get specific page by id




