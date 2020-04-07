Component organisation
* `Root`
    * `App`
        * `NavBar`
        * `Main` component
        * `Footer`

`Main` component routes
* `/`
    * question
* `/login`
    * SessionForm
* `/Signup`
    * Presenter
        * SessionForm
    * Participant
        * SessionForm
* `/questions`
    * questionIndex
        * questionIndexItem

* `/users/:userId`
    * ProfileComponent
    * questionIndex
        * questionIndexItem

* `/question/new`
    * questionForm

* `/question/:questionId`
    * questionShow

* `/question/:questionId/edit`
    * questionsForm
