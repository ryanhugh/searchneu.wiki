
# The Scrapers

This is where it all starts: getting the data. All the code for the scrapers live in `searchneu/backend/scrapers`. Node.js works really well for high-performance web scraping because it can handle a very large number of simultaneous connections. All of the scraping is done with raw HTTP requests using the request library. This is a lot faster than using a headless browser to scrape because you don't have to load or process the CSS, images, or any other files. [Cheerio](https://cheerio.js.org/) is used to parse the HTML. It has a API that is pretty similar to jQuery which lets us quickly scan through HTML elements and parse info from them. Some of the older parsers use domutils and htmlparser2, which is not as widely used or as easy to understand as cheerio. Right now, there are two main data sources - employees and classes. 

All the logs from all the scrapers are public on travis here. All the ones with the cron tag that took about 17 minutes to run are the scrapers. The scrapers download just over 1GB of HTML and send out just over 100,000 HTTP requests. There are about 6,000 sections and 7,000 scraped every day. 

# The cache

In order to speed up the development of the scrapers we added a cache to save the HTTP response for every request made in the Search NEU scrapers. In production mode, the cache is skipped and all the requests will always be sent to the server. There is a small wrapper around the npm [request](https://github.com/request/request) library that checks to see if the response already exists locally on your computer. The code for this is here. If it does, the code just returns the cached content of the request. If it dosen't, the request is made, saved locally, and returned to the code that made the request. Loading from the files is a lot faster than hitting the server which helps a lot when developing/making tweaks to the scrapers. When the cache is present, all the data from Northeastern's site can be processed in about 4 or 5 minutes vs the 17-18 minutes it takes to in production mode. Additionally, using the cache means it is possible to develop the scrapers without internet.  Right now it will run in development mode when running locally and production mode if `process.env.CI` or `process.env.PROD` are present. Overall it works really well, the only gotcha is if you are running it with cache enabled and are wondering why it isn't downloading the latest data from the server. If this happens, just delete the cache and try again. 


# Classes
The code for scraping the classes lives in `searchneu/backend/scrapers/classes`. All the class data is being scraped from MyNEU's Banner system. The first URL requested by the scrapers can be found [here](https://wl11gp.neu.edu/udcprod8/bwckschd.p_disp_dyn_sched). From this page onward, the scrapers select all the recent terms, and then all the subjects in those terms, and then all the classes in those subjects, etc. There is a different file in the codebase to process each type of page on Banner. For instance, this first page is parsed by a file called [ellucianTermsParser.js](https://github.com/ryanhugh/searchneu/blob/master/backend/scrapers/classes/parsers/ellucianTermsParser.js). This file loads the page, parses it, find the urls for the next pages, and then calls into other files to which repeat the process for the other pages. 

Really cool note about the class scrapers: 1000s of colleges use the same registration system that Northeastern uses to keep track of classes (Banner). Because of this, these scrapers will work for any one of these colleges. For instance, Brown, Bucknell, GW, Swarthmore, Purdue, Drexel, Temple, Villanova, etc, can all easily be scraped with these scrapers. Many of these colleges' URLs are listed in [differentCollegeUrls.js](https://github.com/ryanhugh/searchneu/blob/master/backend/scrapers/classes/differentCollegeUrls.js).

See the individual pages for information on specific scraper files.


# Employees

The employee information is scraped from a bunch of different data sources. The code for the employee scrapers are in `matchEmployees.js` There are scrapers for the general Northeastern employee directory (link), the CCIS employee page (link), the COE employee page (link), and a bunch of other ones. After all the data is scraped, the employees information is matched with the same employee's information from other data sources. This occurs in [matchEmployees.js](https://github.com/ryanhugh/searchneu/blob/master/backend/scrapers/employees/matchEmployees.js). After they are matched, they are saved to `public/data/employees.json`.

# Other data sources

We are definitely open to adding new data sources and have started scrapers for a few others. Scraper for 
 buildings and student organizations at northeastern have been started but are not finished. Eventually these may be added to Search NEU. 


to add: schemas, the two types of cache, processors vs parsers, why no database, singletons