## `/questions` - All Questions & Top Questions Page
includes:
- list of questions
- question's tags
- each question's brief details
- vote counter
- answer counter
- author's name
- `Ask a Question` button

## `/questions/:question_id` - Question details page
includes:
- question's title
- question's tags
- question's details
- question's expectation
- vote counter
- answer counter
- comments on the question
- comments on the answer
- text area to input answer
- `Post Your Answer` button if logged in
- `edit` button for answer if logged in 
   AND author of the answer
- `Signup` and `Login` button if not logged in
- `Ask a Question` button

## `/questions/new` - New Question Form
includes:
- input field for `Title`
- input field for `Details`
- input field for `Expectations`
- input field for `Tags`
- max of 5 tags are allowed

## `/questions/:question_id/edit` - Edit an existing question
- requires user to be logged in AND be the author of the question
- you are able to edit any info

includes:
- `Title` field is populated W/ current title
- `Details` field is populated W/ current details
- `expectations` field is populated W/ current expectation
- `Tags` are populated W/ current tags

## `/user/saves` - Saves page W/ user's saved questions & answers
- requires user to be logged in
- view all user's saved questions & answers

includes:
- User's username displayed on top
- `Saved Question` counter

     includes:
     - question's title
     - question's tags
     - question's author
     - `Unsave` button
     - vote counter
     - answer counter

- `Saved Answer` counter

     includes:
     - answer's text
     - answer's author
     - question the answer relates to
     - `Unsave` button
     - vote counter
     - comment counter

## `user/questions` - user's asked questions
- requires user to be logged in
- AND be the author of these questions

includes:
- question counter
- question's title
- `edit` button to edit the question
- `delete` button to delete the question
- vote counter
- answer counter



