# Beliefs of organizing code

One of the big beliefs with adding new features, designs, and functionality to Search NEU is that everything should be super simple, easy to understand, and "Just Work". This enables more people to understand both the site, the codebase, and just get up to speed with everything in general!

# The Tech stack

The entire site is written in JavaScript: React is used for the Frontend and Node.js is used on the backend. The site itself runs on Amazon Web Services. The scrapers run as a daily cron job on Travis-CI, scrape a ton of data from many different parts of Northeastern's website. The data is first stored as static files on Travis ([Why not a database?](https://google.com)). After the scrapers run, the files are uploaded to the AWS instance and the production server is updated. The production server itself is really lighweight, and only does two things: serve static files (build frontend code and the data files) and process search queries. The server itself is sitting behind CloudFlare which provides free https and helps with caching. The frontend is built with React and Webpack, and follow the standard React development patterns. 




