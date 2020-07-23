# Backend Routes

## HTML
 * `GET /StaticPagesController #root`

## API Endpoints
## `users`
 * `GET  /api/users` - shows a whole list of users
 * `SHOW /api/users/:id` - returns information about their reputation and descriptions 
 * `POST /api/users` - sign up
 * `PATCH /api/users/:id` - updates an user's credentials

## `session`
 * `POST /api/session` - login
 * `DELETE /api/session` - logout

## `questions`
 * `GET /api/questions` - returns index of questions
 * `SHOW /api/questions/:id` - returns a particular question
 * `GET /api/user/questions` - returns index of questions from user
 * `POST /api/user/questions` - creates a question
 * `PATCH /api/user/questions/:id` - updates a question based on id
 * `DELETE /api/user/questions/:id` - deletes a questions

## `answers`
 * `SHOW /api/answers/:questionId` - returns answers for particular question
 * `POST /api/answers/:questionId` - post a new answer for a question
 * `PATCH /api/answers/:questionId/:id` - updates an based on particular answer
 * `DELETE /api/answers/:id` - deletes an answer

## `tags`
 * `GET /api/tags` - returns index of tags
 * `POST /api/tags/` - creates a new tag
 * `PATCH /api/tags/:id` - updates a tag
 * `SHOW /api/tags/:id` - returns a particular tag
 * `DELETE /api/tags/:id` - deletes a tag

## `associations`
 * `SHOW /api/associations/:tagId` - returns a list of questions based on tags
 * `POST /api/associations/:tagId` - adds a question to the association (or tag)
 * `PATCH /api/associations/:tagId` - updates association (maybe add or remove a question from a tag)

## `comments`
 * `SHOW /api/comments/:answerId` - returns a list of comments from an answer
 * `SHOW /api/comments/:questionId` - returns a list of comments from a question
 * `POST /api/comments/:id/` - post a comment (from a question or answer)
 * `DELETE /api/comments/:id` - delete a comment (from a question or answer)
 * `PATCH /api/comments/:id` -  updates a comment

## `upvotes`
 * `SHOW /api/upvotes/:questionId` - returns a list of users that upvoted a particular question
 * `SHOW /api/upvotes/:answerId` - returns a list of users that upvoted a particular answer
 * `SHOW /api/upvotes/:commentId` - returns a list of users that upvoted a particular comment
 * `POST /api/upvotes` - adds an upvote
 * `DELETE /api/upvotes/:id` - deletes an upvote (decreases a upvote number)

## `downvotes`
 * `SHOW /api/downvotes/:questionId` - returns a list of users that downvoted a particular question
 * `SHOW /api/downvotes/:answerId` - returns a list of users that downvoted a particular answer
 * `SHOW /api/downvotes/:commentId` - returns a list of users that downvoted a particular comment
 * `POST /api/downvotes` - adds an downvote
 * `DELETE /api/downvotes/:id` - deletes an downvote (decreases a downvote, increasing voting number)
