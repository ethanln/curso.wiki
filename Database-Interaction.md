# Database Interaction
[< BACK](https://github.com/ethanln/curso/wiki)

<p>For every review that is written, the server will process the review by examining whether or not the course information provided in the review data already exists in the database.  If a course does not exist, a new course is stored in the database.  After examining the course information, the server will then process the review information and store it in the database with the related course_id.</p>

<p>For any user that registers, the server will take a registration request and determine if the username already exists in the database.  If a username already exists, a notification is sent back to the client notifiying the user that the name is already in use.  If the username is unique, registration information is stored in the database as a user with the provided password hashed. </p>