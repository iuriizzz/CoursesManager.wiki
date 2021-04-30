GET /

Response: The list of all courses in the database

***

GET /search/<string:text>

**Request parameters:** text (type - string): name of the course to search in the database


**Response:** The course with the name provided in request

***

GET /datefilter/<int:date1>/<int:date2>
**Request parameters:**
**Response:**

***


GET /<int:id>
**Request parameters:**
**Response:**

***
POST /add
**Request parameters:**
**Response:**

***
POST /update/<int:id>
**Request parameters:**
**Response:**

***
DELETE /delete/<int:id>
**Request parameters:**
**Response:**

***