### HTML
* GET / StaticPagesController#root

## API Endpoints
###  users
* GET /api/user - returns the user
* POST /api/user - sign up
###session
* POST /api/session - log in
* DELETE /api/session - log out
### questions
* GET /api/questions - returns all question
* GET /api/questions/:id - returns a question with given id
* POST /api/questions - creates a question
* PATCH /api/questions/:id - edit a question
* DELETE /api/questions/:id - remove a question
### answers
* POST /api/questions/:question_id/answers - answers a question
* DELETE /api/questions/:question_id/answers - removes an answer from a question