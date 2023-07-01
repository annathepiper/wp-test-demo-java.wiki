Here's what I hope to demonstrate from my skillset with this project.

## Use of properties files
I use properties files in my project to set test-specific strings like ID numbers, titles, and names.

## Use of Unirest
I use the [[Unirest]](https://github.com/Kong/unirest-java) ibrary to hit the service endpoints

## Processing JSON paylods
I use the org.json classes to process JSON payloads.

## Using TestNG
For running the test suite in general, I use TestNG. This includes annotation of test methods as appropriate.

## Use of a POM file
I use POM.XML for two purposes:

1. Setting Maven dependencies
2. Run the test suite via Maven as well as TestNG, which can be useful for running tests in Jenkins

## Use of Docker
The Wordpress site the tests run against sits in a [[Docker]](https://www.docker.com) container.

## Use of Log4j
I use Log4j to do basic logging.

## Negative tests
Any good QA Engineer or SDET knows that it's not enough to just test for expected behavior. You also need to do negative testing, to verify that you fail gracefully when things are broken. I attempt to demonstrate that here for the various endpoints I test.