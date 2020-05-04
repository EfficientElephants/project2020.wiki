## Front-end

## Back-end
For our backend testing, we used Mocha as our framework. We also added Chai to use as our assertion library. Our tests are set up to check all aspects of our API framework. 

To run the tests, type `npm run test` which then will run 

    NODE_ENV=test nyc --reporter=html --reporter=text mocha --exit

`NODE_ENV=test` which forces the node environment to switch to the test environment. `nyc --reporter=html --reporter=text` is the code that creates the reports on code coverage. `mocha --exit` tells npm to use the mocha framework, and to exit after finishing the tests.

The tests are executed in `tests/tests.js`. `tests.js` begins by connecting to the MongoDB database, and then running each test file located in `tests/testing_files`. Each test, `*.test.js` will clear the correct database collection before running the test file. 