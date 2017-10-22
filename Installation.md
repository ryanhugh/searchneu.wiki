
# Setting up Search NEU on your computer

We recommend that you use yarn to install and manage the npm packages. Yarn is an alternate to the npm client that was developed by Facebook. Follow the instructions here to install yarn: https://yarnpkg.com/lang/en/docs/install/

```
git clone git@github.com:ryanhugh/searchneu.git
cd searchneu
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

It is also possible to lint all the files in a folder or just an individual folder with 
```
eslint frontend
eslint backend/scrapers/employees/employees.js
```

Eslint has an autofix feature that will fix many of the errors it finds. You can run that with the `--fix` flag:

```
eslint --fix frontend
eslint --fix backend/scrapers/employees/employees.js
```
