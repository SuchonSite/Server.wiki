## Total 37 test cases (updated 24 Oct)
* Pass 36
* Fail 1

## Test Approach
* Unit testing with JEST - see more detail in ```src/test/helper.test.js```
* BBD with Cucumber - here is an example of Gherkin code
```
Feature: Priority

Scenario: Assign priority to each user

Given user who was born on 2000-10-20
When user is a teacher
Then user have been assigned to priority level 3
```
see more ```priority.feature``` and ``` steps.js``` both file are in ```features```

## Run test

* JEST - ```yarn test```
* Cucumber - ```npx cucumber-js```

## Test Information

* [Test Plan](Test%20Plan%20for%20iteration%201)
* [Test Case Listing](Test%20Cases)
* [Requirement Traceability Matrix](Requirement%20Traceability%20Matrix)
* [Test Report](Test%20Report)