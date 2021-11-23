# Automated testing with Postman

Postman allows you to reuse your test suites to create a CI/CD pipeline so you can test at every push. Postman instances can be integrated with Jenkins to create own CI/CD ( pipeline or add it to your existing pipeline as a build step.

Tests are written in JavaScript.

There are 3 collections of automated tests uploaded to this repository that can be found in [Postman tests] (https://github.com/Modersohn16/gymmator/tree/main/Postman%20tests) folder. Collections consist of approximately 150 tests in total.
Tests check whether there is a correct status code, whether response time of each request is less than 400ms, content-type header is present and is of appropriate type.

![](https://github.com/Modersohn16/gymmator/blob/cfd1913e706c383911874fbf48fca2617da0572a/Pictures%20for%20documentation/Testing.jpg)
