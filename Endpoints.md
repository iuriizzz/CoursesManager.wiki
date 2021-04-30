GET /

**Response**: The list of all courses in the database

***

GET /search/<<string:text>>

**Request parameters:** text (type - string): name of the course to search in the database

**Response:** The course with the name provided in the request

***

GET /datefilter/<<int:date1>>/<<int:date2>>

**Request parameters:** date1 (type - integer) - the start date of the course in the Unix time format; date2 (type - integer) - the end date of the course in the Unix time format
**Response:** All courses with the start time after the <date1> and end time before <date2>

***

GET /<<int:id>>

**Request parameters:** ID (type - integer): ID of the course
**Response:** Details of the course according to the provided ID

***
POST /add

**Request parameters:**
```
	{ 
	"Course Name": "Text", 
	"Date start": "dd/mm/yyyy", 
	"Date end": "dd/mm/yyyy", 
	"Number of lectures": Integer 
	}
```
All fields are required

**Response:** Adds new course to the database

***
POST /update/<<int:id>>

**Request parameters:** ID (type - integer): ID of the course
```
	{ 
	"Course Name": "Text", 
	"Date start": "dd/mm/yyyy", 
	"Date end": "dd/mm/yyyy", 
	"Number of lectures": Integer 
	}
```
At least 1 attribute have to be provided

**Response:** Updates course according to the provided ID

***
DELETE /delete/<<int:id>>

**Request parameters:** ID (type - integer): ID of the course

**Response:** Deletes the course according to the provided ID

***