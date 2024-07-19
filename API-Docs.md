## Auth
### Signup
- endpoint: `/api/auth/signup`
- method: `POST`
- body: `True`

### Login
- endpoint: `/api/auth/login`
- method: `POST`
- body: `True`

### Logout
- endpoint: `/api/auth/logout`
- method: `GET`
- body: `False`

## User

### Get all Users
- endpoint: `/api/users/`
- method: `GET`
- body: `False`

### Get a User by Id
- endpoint: `/api/users/<int:id>`
- method: `GET`
- body: `False`

## Questions
### Get all Questions
- endpoint: `/api/questions`
- method: `GET`
- body: `False`

### Get all Questions created by User
- endpoint: `/api/questions/current`
- method: `GET`
- body: `False`

### Get all Questions saved by User
- endpoint: `/api/questions/saves`
- method: `GET`
- body: `False`

### Get details of a Question by Id
- endpoint: `/api/questions/<int:question_id>`
- method: `GET`
- body: `False`

### Create a Question
- endpoint: `/api/questions`
- method: `POST`
- body: `True`

### Update a Question
- endpoint: `/api/questions/<int:question_id>`
- method: `PUT`
- body: `True`

### Delete a Question
- endpoint: `/api/questions/<int:question_id>`
- method: `DELETE`
- body: `False`

## Answers
### Get all Answers
- endpoint: `/api/answers`
- method: `GET`
- body: `False`

### Create an Answer
- endpoint: `/api/answers`
- method: `POST`
- body: `True`

### Update an Answer
- endpoint: `/api/answers/<int:answer_id>`
- method: `PUT`
- body: `True`

### Delete an Answer
- endpoint: `/api/answers/<int:answer_id>`
- method: `DELETE`
- body: `False`

## Comments
### Get all Comments
- endpoint: `/api/comments`
- method: `GET`
- body: `False`

### Get all comments on a question
- endpoint: `/api/questions/<int:question_id>/comments`
- method: `GET`
- body: `False`

### Get all comments on a answer
- endpoint: `/api/answers/<int:answer_id>/comments`
- method: `GET`
- body: `False`

### Create a Comment on a Question
- endpoint: `/api/questions/<int:question_id>/comments`
- method: `POST`
- body: `True`

### Create a Comment on an Answer
- endpoint: `/api/answers/<int:answer_id>/comments`
- method: `POST`
- body: `True`

### Update a Comment
- endpoint: `/api/comments/<int:comment_id>`
- method: `PUT`
- body: `True`

### Delete a Comment
- endpoint: `/api/comments/<int:comment_id>`
- method: `DELETE`
- body: `False`

## Save/Follow

### Save a Question
- endpoint: `/api/questions/<int:question_id>/save`
- method: `POST`
- body: `False`

### Unsave a Question
- endpoint: `/api/questions/<int:question_id>/save`
- method: `DELETE`
- body: `False`

### Save an answer
- endpoint: `/api/answers/<int:answer_id>/save`
- method: `POST`
- body: `False`

### Unsave an answer
- endpoint: `/api/answers/<int:answer_id>/save`
- method: `DELETE`
- body: `False`

