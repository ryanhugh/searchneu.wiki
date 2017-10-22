# This documentation is still under development and will probably change a lot before it is finished! Feel free to email us at hey@searchneu.com or send Ryan an FB message at https://m.me/ryanhughez if you have any questions. 

# Beliefs of organizing code

One of the big beliefs with adding new features, designs, and functionality to Search NEU is that everything should be super simple, easy to understand, and "Just Work". This enables more people to understand both the site, the codebase, and just get up to speed with everything in general!

# The Tech stack

The entire site is written in JavaScript: React is used for the Frontend and Node.js is used on the backend. The site itself runs on Amazon Web Services. The scrapers run as a daily cron job on Travis-CI, scrape a ton of data from many different parts of Northeastern's website. The data is first stored as static files on Travis ([More info](https://google.com)). After the scrapers run, the files are uploaded to the AWS instance and the production server is updated. The production server itself is really lighweight, and only does two things: serve static files (build frontend code and the data files) and process search queries. The server itself is sitting behind CloudFlare which provides free https and helps with caching. The frontend is built with React and Webpack, and follow the standard React development patterns. Redux isn't used yet but may be added in the future. 

# Setting up Search NEU on your computer

We recommend that you use yarn to install and manage the npm packages. Yarn is an alternate to the npm client that was developed by Facebook. 

```
git clone git@github.com:ryanhugh/searchneu.git
cd searchneu
sudo npm install -g yarn
yarn
yarn start
```

Or if you want to use npm to install the node.js packages:
```
git clone git@github.com:ryanhugh/searchneu.git
cd searchneu
npm install
npm run start
```

### Start the server

This will start Search NEU in development mode locally. It will listen on port 5000. If you make any changes to the frontend code while the server is running, webpack will automatically recompile the code and send the updates to the browser. Most of the time, the changes should appear in the browser without needing to reloading the page (Thanks HMR!). Sometimes this will fail and a message will appear asking you to reload the page to see the changes. 

```
yarn start # or npm run start
```

### Run the tests

There is halfway decent code coverage in the codebase. The scrapers in the backend have a lot of tests and the frontend tests are still under development. Jest works great for tests and has a really cool feature called Snapshot testing. This allows us to test a function by specifying that the output should be the same as the output was when the test was written. [More details here](https://google.com). A lot of the functions in the scrapers take in an HTML string, parse it, and output a js object. Snapshot testing it used to make sure the object dosen't change. When you push a branch, travis will run all the tests and make sure they all pass.

``` 
jest --watch
```

### Run the scrapers

Running this command will run all the scrapers. If you want to run an individual scraper file, you can directly run any file in `searchneu/backend/scrapers` with `babel-node`. For instance: `babel-node ellucianTermsParser.js`.

```
yarn scrape
```

### Build the code for production

This command will build the frontend and backend for production. This will transform the ES6 to ES5 so it will run in `node` directly, (without `babel-node`) and in many different browsers. When you push a branch, travis will make sure that `yarn build` works. 

```
yarn build
yarn build_frontend # build only the frontend
yarn build_backend # build only the backend

```

### Linting

(almost) all of the code follows the ESLint config. Right now it is not required that code pass the linting but it may be required in the future. 

```
yarn lint
```

# Git branches, Travis, and deploying to production

The master branch is the main branch for all the development. When you push master, or any other branch, travis will build the code for production and run the unit tests. When making a PR, request to merge it into the master branch. 

When the production branch is updated, travis will deploy the code after the building and testing. First, it will ssh into the production server and upload the latest code. It will also update the searchneu npm package [here](https://www.npmjs.com/package/searchneu) too. 

# The Scrapers

This is where it all starts: getting the data. All the code for the scrapers live in `searchneu/backend/scrapers`. Node.js works really well for high-performance web scraping because it can handle a very large number of simultaneous connections. All of the scraping is done with raw HTTP requests using the request library. This is a lot faster than using a headless browser to scrape because you don't have to load or process the CSS, images, or any other files. (Cheerio)[https://google.com] is used to parse the HTML. It has a API that is pretty similar to jQuery which lets us quickly scan through HTML elements and parse info from them. Some of the older parsers use domutils and htmlparser2, which is not as widely used or as easy to understand as cheerio. Right now, there are two main data sources - employees and classes. 

All the logs from all the scrapers are public on travis here. All the ones with the cron tag that took about 17 minutes to run are the scrapers. The scrapers download just over 1GB of HTML and send out just over 100,000 HTTP requests. There are about 6,000 sections and 7,000 scraped every day. 

# The cache

In order to speed up the development of the scrapers we added a cache to save the HTTP response for every request made in the Search NEU scrapers. In production mode, the cache is skipped and all the requests will always be sent to the server. There is a small wrapper around the [request](https://google.com) library that checks to see if the response already exists locally on your computer. The code for this is here. If it does, the code just returns the cached content of the request. If it dosen't, the request is made, saved locally, and returned to the code that made the request. Loading from the files is a lot faster than hitting the server which helps a lot when developing/making tweaks to the scrapers. When the cache is present, all the data from Northeastern's site can be processed in about 4 or 5 minutes vs the 17-18 minutes it takes to in production mode. Additionally, using the cache means it is possible to develop the scrapers without internet.  Right now it will run in development mode when running locally and production mode if `process.env.CI` or `process.env.PROD` are present. Overall it works really well, the only gotcha is if you are running it with cache enabled and are wondering why it isn't downloading the latest data from the server. If this happens, just delete the cache and try again. 


# Classes
The code for scraping the classes lives in `searchneu/backend/scrapers/classes`. All the class data is being scraped from MyNEU's Banner system. The first URL requested by the scrapers can be found [here](https://wl11gp.neu.edu/udcprod8/bwckschd.p_disp_dyn_sched). From this page onward, the scrapers select all the recent terms, and then all the subjects in those terms, and then all the classes in those subjects, etc. There is a different file in the codebase to process each type of page on Banner. For instance, this first page is parsed by a file called [ellucianTermsParser.js](https://google.com). This file loads the page, parses it, find the urls for the next pages, and then calls into other files to which repeat the process for the other pages. 

Really cool note about the class scrapers: 1000s of colleges use the same registration system that Northeastern uses to keep track of classes (Banner). Because of this, these scrapers will work for any one of these colleges. For instance, Brown, Bucknell, GW, Swarthmore, Purdue, Drexel, Temple, Villanova, etc, can all easily be scraped with these scrapers. Many of these colleges' URLs are listed in [differentCollegeUrls.js](https://google.com).

to talk about: the cache, schemas, some of the raw numbers about scraping neu (#s of classes/section, data, time, travis cron job link), what is domutils, the two types of cache, how to deploy (master vs prod)





List of the different data sources that are currently being scraped and what is being scraped from them:


# Employees

The employee information is scraped from a bunch of different data sources. The code for the employee scrapers are in `matchEmployees.js` There are scrapers for the general Northeastern employee directory (link), the CCIS employee page (link), the COE employee page (link), and a bunch of other ones. After all the data is scraped, the employees information is matched with the same employee's information from other data sources. This occurs in [matchEmployees.js](https://google.com). After they are matched, they are saved to `public/employees.json`


# to be continued.....

