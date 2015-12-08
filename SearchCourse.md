# Search Course

<p>Any user, whether they have an account or not, can search a course using the search form on the navigation bar.  A user is required to at least provide a course, professor, or school in order to search for the course of interest;  The more fields that they fill out, the more specific will the search results be.  The server will take the search input and query for any course that may match the information.  If any course or courses are found, it is then sent back to the client, which then appears a dynamic list of the courses found in the search.  For each course that appears on the list, a server call is made with a the course id for retrieving stats for that specific course: average grade, average difficulty, and after hours.  The stat information is then printed for each course module on the list, providing users a summary of the course.</p>

### Search Form
![](https://github.com/ethanln/curso/blob/master/WebApp/wiki/images/Search_.jpg?raw=true)

### Search Results
![](https://github.com/ethanln/curso/blob/master/WebApp/wiki/images/CourseResult_.jpg?raw=true)

### Review Results
![](https://github.com/ethanln/curso/blob/master/WebApp/wiki/images/ReviewResult_.jpg?raw=true)