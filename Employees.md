
# Employees

The employee information is scraped from a bunch of different data sources. All of these data sources are available to the public and don't require a login to access). The scraping code behind the scrapers for the employees lives in

```
searchneu/backend/scrapers/employees
```

Just like the scrapers for the classes, there are two main parts to scraping this data: the parsing and the processing. Currently information about employees are scraped from five different parts of Northeastern's website. Each one of these data sources provides different amounts of information about different amounts of Northeastern employees. 

- Employees
- CCIS
- COE
- CSSH
- CAMD

Many of the employees have information listed on multiple data sources. After all the information is scraped, the information from the different data sources is merged and de-duplicated. 

### Employees scrapers

This data source provides a little bit of information about every employee at Northeastern. The scraping code for the employee data source lives here.

```
searchneu\backend\scrapers\employees\employees.js
```

The data is scraped from here: https://prod-web.neu.edu/wasapp/employeelookup/public/main.action

As of November of 2017 it includes about 6363 people. The following information is saved for each person:

```javascript
{
  // Name of the employee
  name: "Ben Lerner",

  // The first name of the employee
  firstName: "Ben",

  // The last name of the employee
  lastName: "Lerner",

  // The id of the employee, according to Northeastern's system. 
  id: "001906884",
  
  // The phone number of the employee
  phone: "6173732462",

  // A list of the employee's emails
  emails: [
      "be.lerner@northeastern.edu"
  ],

  // The primary role of the employee
  primaryRole: "Assistant Teaching Professor",

  // The department that the employee works in
  primaryDepartment: "CCIS"
}
```

### CCIS Scrapers

This data source provides a lot of information about all the employees in CCIS. The scraping code for the employee data source lives here.

```
searchneu\backend\scrapers\employees\ccis.js
```

The data is scraped from here: http://www.ccis.northeastern.edu/people-view-all/

As of November of 2017 it includes about 6363 people. The following information is saved for each person:

```
{

  // The name of the employee. This may be slightly different than other data sources. 
  // See the name matching section for more details. 
  "name": "Benjamin Lerner",

  // The first name of the employee.
  "firstName": "Benjamin",

  // The last name of the employee.
  "lastName": "Lerner",

  // The URL to their CCIS profile. 
  "url": "http://www.ccis.northeastern.edu/people/benjamin-lerner/",

  // The primary role of this employee
  "primaryRole": "Assistant Teaching Professor",

  // A list of the employee's emails
  "emails": [
      "blerner@ccs.neu.edu"
  ],

  "phone": "6173732462",
  "officeRoom": "314 West Village H",
  "officeStreetAddress": "440 Huntington Avenue",
  "personalSite": "http://www.ccs.neu.edu/home/blerner/",
  "bigPictureUrl": "http://www.ccis.northeastern.edu/wp-content/uploads/2016/02/Benjamin-Lerner-hero-image.jpg"
}
```

The code for the employee scrapers are in `matchEmployees.js` There are scrapers for the general Northeastern employee directory (link), the CCIS employee page (link), the COE employee page (link), and a bunch of other ones. After all the data is scraped, the employees information is matched with the same employee's information from other data sources. This occurs in [matchEmployees.js](https://github.com/ryanhugh/searchneu/blob/master/backend/scrapers/employees/matchEmployees.js). After they are matched, they are saved to `public/data/employees.json`.