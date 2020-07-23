# Frontend Routes
Our components are organized as follows:
## Components
* App
  * NavBar
  * SideBar
  * (Main components)
  * Footer

The following routes, defined in App, will render components between SideBar and Footer

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/questions`
  * `QuestionIndex`
    * `QuestionIndexItem`

* `/questions/ask`
  * `QuestionForm`

* `/users/:userId/profile`
  * `ProfileComponent`
  * `UserQuestionIndex`
    * `UserQuestionItem`

* `/users/:userId/edit`
  * `ProfileForm`

* `/tags`
  * `TagComponent`
