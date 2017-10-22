# This documentation is still under development and will probably change a lot before it is finished! Feel free to email us at hey@searchneu.com or send Ryan an FB message at https://m.me/ryanhughez if you have any questions. 

# Search NEU

One of the big beliefs with adding new features, designs, and functionality to Search NEU is that everything should be super simple, easy to understand, and "Just Work". This enables more people to understand the site, the codebase, and just get up to speed with everything in general!

# The Tech stack

The entire site is written in JavaScript: React is used for the Frontend and Node.js is used on the backend. The site itself runs on Amazon Web Services. The scrapers run as a daily cron job on Travis-CI, scrape a ton of data from many different parts of Northeastern's website. The data is first stored as static files on Travis ([More info](https://google.com)). After the scrapers run, the files are uploaded to the AWS instance and the production server is updated. The production server itself is really lighweight, and only does two things: serve static files (build frontend code and the data files) and process search queries. The server itself is sitting behind CloudFlare which provides free https and helps with caching. The frontend is built with React and Webpack, and follow the standard React development patterns. Redux isn't used yet but may be added in the future. 

# Git branches, Travis, and deploying to production

The master branch is the main branch for all the development. When you push master, or any other branch, travis will build the code for production, run the unit tests, and send you an email if anything fails. When making a PR, request to merge it into the master branch. 

When changes are pushed to the production branch, travis will deploy the code after the building and testing. It will ssh into the production server and upload the latest code. It will also update the searchneu npm package [here](https://www.npmjs.com/package/searchneu) too. 


# to be continued.....

