# Write a Review
[< BACK](https://github.com/ethanln/curso/wiki)

<p>A user that is logged in can write a review for a course.  If a user has an account and is logged in, the option of writing a review is available on the navigation bar or on the course review page.  Users are required to provide information in all the fields of the review form: course name, professor, school, weekly hours, difficulty, grade, and a review description.  When a user submits a review, the server will take the call and first authenticate the user, after which will process the review (if all requirements are meant in the data that was sent).  When a review is processed, the server will check to see if the course currently exists, if it doesn't, a new course is stored in the database after which the review is stored in the database; if the course already exists, then store the review in the database. </p>

Write Review Form
![](https://github.com/ethanln/curso/blob/master/WebApp/wiki/images/WriteReview_.jpg?raw=true)