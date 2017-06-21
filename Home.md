## City Population Site
### About:
Create a CPS web application to search and display population details by city. And, add update functionality to modify city’s population.

### Requirement:
Create a site to search and display population data by city.
Add Read/Write permission to population data to modify.
Use the JSON file as a data source.
Add 1 Unit Test case to verify.

### Environment used:
C#.Net, Web API, LINQ, .NET Framework 4.7, Visual Studio 2017, Java Script, JQuery, AJAX, Html, CSS, Bootstrap, GitHub.

### Details:
Create 2 controllers to handle data source calls and rich UI.
## Home Controller:
•	Home controller used to implement single page web application using JQuery, AJAX, Java Script, Html, and CSS.
•	Two html containers created for to display data like Grid View and for Population edit functionality.
•	Added “city-populations” java script to load initial data, getting detail view, and updating population.
•	AJAX used for ASYNC call to interact with APIs.
•	Bootstrap JS and CSS files used for page and form layouts.
•	Grid View supports Search functionality and Display records count limitations.

## Populations Controller:
•	Web API controller created to access data from JSON data source.
•	4 public API methods created to GET, POST, and Search population records from JSON data source.
•	Added JSON file in to App Data folder to act as a data source.
•	Search by city name added to filter records in a view.
•	Population class added to maintain data structure.

### Populations APIs:

GET api/Populations/Get

GET api/Populations/GetPopulation/{id}

POST api/Populations/Post

GET api/Populations/SearchCity?count={count}&filter={filter}

GET api/Populations

GET api/Populations/{id}

POST api/Populations

GET api/Populations?count={count}&filter={filter}


### API Details:

# GET api/Populations/Get
Request Information
URI Parameters
None.
Body Parameters
None.
Response Information
Resource Description
 Collection of Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
[
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  },
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  }
]
application/xml, text/xml
Sample:
<ArrayOfPopulation xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
</ArrayOfPopulation>

# GET api/Populations/GetPopulation/{id}
Request Information
URI Parameters
Name	Type	Additional information
id	string	Required
Body Parameters
None.
Response Information
Resource Description
Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
{
  "city": "sample string 1",
  "loc": [
    1.1,
    2.1
  ],
  "pop": 2,
  "state": "sample string 3",
  "_id": "sample string 4"
}
application/xml, text/xml
Sample:
<Population xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <_id>sample string 4</_id>
  <city>sample string 1</city>
  <loc xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <d2p1:double>1.1</d2p1:double>
    <d2p1:double>2.1</d2p1:double>
  </loc>
  <pop>2</pop>
  <state>sample string 3</state>
</Population>

# POST api/Populations/Post
Request Information
URI Parameters
None.
Body Parameters
Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Request Formats
application/json, text/json
Sample:
{
  "city": "sample string 1",
  "loc": [
    1.1,
    2.1
  ],
  "pop": 2,
  "state": "sample string 3",
  "_id": "sample string 4"
}
application/xml, text/xml
Sample:
<Population xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <_id>sample string 4</_id>
  <city>sample string 1</city>
  <loc xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <d2p1:double>1.1</d2p1:double>
    <d2p1:double>2.1</d2p1:double>
  </loc>
  <pop>2</pop>
  <state>sample string 3</state>
</Population>
application/x-www-form-urlencoded
Sample:
Failed to generate the sample for media type 'application/x-www-form-urlencoded'. Cannot use formatter 'JQueryMvcFormUrlEncodedFormatter' to write type 'Population'.
Response Information
Resource Description
Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
{
  "city": "sample string 1",
  "loc": [
    1.1,
    2.1
  ],
  "pop": 2,
  "state": "sample string 3",
  "_id": "sample string 4"
}
application/xml, text/xml
Sample:
<Population xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <_id>sample string 4</_id>
  <city>sample string 1</city>
  <loc xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <d2p1:double>1.1</d2p1:double>
    <d2p1:double>2.1</d2p1:double>
  </loc>
  <pop>2</pop>
  <state>sample string 3</state>
</Population>

# GET api/Populations/SearchCity?count={count}&filter={filter}
Request Information
URI Parameters
Name	Type
count	integer
filter	string
Body Parameters
None.
Response Information
Resource Description
Collection of Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
[
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  },
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  }
]
application/xml, text/xml
Sample:
<ArrayOfPopulation xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
</ArrayOfPopulation>

# GET api/Populations
Request Information
URI Parameters
None.
Body Parameters
None.
Response Information
Resource Description
Collection of Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
[
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  },
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  }
]
application/xml, text/xml
Sample:
<ArrayOfPopulation xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
</ArrayOfPopulation>

# GET api/Populations/{id}
Request Information
URI Parameters
Name	Type
id	string
Body Parameters
None.
Response Information
Resource Description
Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
{
  "city": "sample string 1",
  "loc": [
    1.1,
    2.1
  ],
  "pop": 2,
  "state": "sample string 3",
  "_id": "sample string 4"
}
application/xml, text/xml
Sample:
<Population xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <_id>sample string 4</_id>
  <city>sample string 1</city>
  <loc xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <d2p1:double>1.1</d2p1:double>
    <d2p1:double>2.1</d2p1:double>
  </loc>
  <pop>2</pop>
  <state>sample string 3</state>
</Population>

# POST api/Populations
Request Information
URI Parameters
None.
Body Parameters
Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Request Formats
application/json, text/json
Sample:
{
  "city": "sample string 1",
  "loc": [
    1.1,
    2.1
  ],
  "pop": 2,
  "state": "sample string 3",
  "_id": "sample string 4"
}
application/xml, text/xml
Sample:
<Population xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <_id>sample string 4</_id>
  <city>sample string 1</city>
  <loc xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <d2p1:double>1.1</d2p1:double>
    <d2p1:double>2.1</d2p1:double>
  </loc>
  <pop>2</pop>
  <state>sample string 3</state>
</Population>
application/x-www-form-urlencoded
Sample:
Failed to generate the sample for media type 'application/x-www-form-urlencoded'. Cannot use formatter 'JQueryMvcFormUrlEncodedFormatter' to write type 'Population'.
Response Information
Resource Description
Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
{
  "city": "sample string 1",
  "loc": [
    1.1,
    2.1
  ],
  "pop": 2,
  "state": "sample string 3",
  "_id": "sample string 4"
}
application/xml, text/xml
Sample:
<Population xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <_id>sample string 4</_id>
  <city>sample string 1</city>
  <loc xmlns:d2p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <d2p1:double>1.1</d2p1:double>
    <d2p1:double>2.1</d2p1:double>
  </loc>
  <pop>2</pop>
  <state>sample string 3</state>
</Population>

# GET api/Populations?count={count}&filter={filter}
Request Information
URI Parameters
Name	Type
count	integer
filter	string
Body Parameters
None.
Response Information
Resource Description
Collection of Population
Name	Type
city	string
loc	Collection of decimal number
pop	integer
state	string
_id	string
Response Formats
application/json, text/json
Sample:
[
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  },
  {
    "city": "sample string 1",
    "loc": [
      1.1,
      2.1
    ],
    "pop": 2,
    "state": "sample string 3",
    "_id": "sample string 4"
  }
]
application/xml, text/xml
Sample:
<ArrayOfPopulation xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/CityPopulation.Models">
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
  <Population>
    <_id>sample string 4</_id>
    <city>sample string 1</city>
    <loc xmlns:d3p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
      <d3p1:double>1.1</d3p1:double>
      <d3p1:double>2.1</d3p1:double>
    </loc>
    <pop>2</pop>
    <state>sample string 3</state>
  </Population>
</ArrayOfPopulation>



Thanks,
Created by: Kamal Suriyakumar
Created Date: 06/21/2017
