GET /
Response: The list of all courses in the database

***

GET /search/<string:text>
Request parameters:
text (type - string): name of the course to search in the database

Response: The course with the name provided in request

***

GET /datefilter/<int:date1>/<int:date2>
GET /<int:id>
POST /add
POST /update/<int:id>
DELETE /delete/<int:id>