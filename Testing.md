## Front-end
We implemented some user interface front end automation to test for functionality and page layout. To do this, we used Cucumber and Selenium with ChromeDriver. This automation code repository can be found under `project2020-automation` in the EfficientElephants organization, and runs its checks against the beta version of our application so we can ensure all is working well before we push our code to production.

We utilized LambdaTest, a 3rd party testing service to host our automation and run our tests. We chose to use this service because of its easy implementation of Cucumber tests with NodeJS. When logged onto our LambdaTest dashboard, we can see all of the tests we've ran and are able to go back and watch our automation execute on a virtual desktop interface so we can identify exactly where our code is failing and keep track of the status of our tests. 

To run these tests, clone down the project2020-automation repository, supply a .env file with LamdaTest access credentials, and run the command ```$ SCENARIO={filename.feature} npm run scenario``` to run your desired automation scenario.

## Back-end
For our backend testing, we used Mocha as our framework. We also added Chai to use as our assertion library. Our tests are set up to check all aspects of our API framework. 

To run the tests, type `npm run test` which then will run 

    NODE_ENV=test nyc --reporter=html --reporter=text mocha --exit

`NODE_ENV=test` which forces the node environment to switch to the test environment. `nyc --reporter=html --reporter=text` is the code that creates the reports on code coverage. `mocha --exit` tells npm to use the mocha framework, and to exit after finishing the tests.

The tests are executed in `tests/tests.js`. `tests.js` begins by connecting to the MongoDB database, and then running each test file located in `tests/testing_files`. Each test, `*.test.js` will clear the correct database collection before running the test file. 