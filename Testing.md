# Automated testing with Postman

Postman allows you to reuse your test suites to create a CI/CD pipeline so you can test at every push. Postman instances can be integrated with Jenkins to create own CI/CD (Continuous Integration / Continuous Delivery) pipeline or add it to your existing pipeline as a build step.

Tests are written in JavaScript.

There are 3 collections of automated tests uploaded to this repository that can be found in [PostmanTests](https://github.com/Modersohn16/gymmator/tree/main/Postman%20tests) folder. Collections consist of approximately 150 tests in total.
Tests check whether there is a correct status code, whether response time of each request is less than 400ms, content-type header is present and is of appropriate type.

![](https://github.com/Modersohn16/gymmator/blob/cfd1913e706c383911874fbf48fca2617da0572a/Pictures%20for%20documentation/Testing.jpg)

# Testing Serilog (logging system) with Webhook.site.
Information about each failed and successful request is saved and send to specified URL address. For test purposes Webhook.site was used to check whether log information is successfully send.

![](https://github.com/Modersohn16/gymmator/blob/cfd1913e706c383911874fbf48fca2617da0572a/Pictures%20for%20documentation/LogsTest.jpg)  

![](https://github.com/Modersohn16/gymmator/blob/cfd1913e706c383911874fbf48fca2617da0572a/Pictures%20for%20documentation/LogsTest2.jpg)

# Testing reset password endpoint
A functional email address was created for a user in order to check user's ability to reset password via email.
![](https://github.com/Modersohn16/gymmator/blob/cfd1913e706c383911874fbf48fca2617da0572a/Pictures%20for%20documentation/password%20reset%20mail.jpg)
