# When and where
Test Driven Development workshops start on 11.12.2020 and are recurring each month. Due to current pandemic all workshops will be online using zoom platform.

# Goal
Participants will gain more practical knowledge on Test Driven Development (TDD) that can be applied on any project and in any phase.

# Agenda
1. Introduction to the used concepts and tools of the session
1. Live coding example that applies mentioned concepts and tools
1. A host of the meeting will present the task that should be implemented by participants for the workshop. It will contain multiple steps from basic and intermediate to advanced level
1. participants are split into teams consisted of 2-3 members using breakout rooms. Ideally members should be consisted of mixed seniority and more important from different teams in order to distribute the knowledge throughout the company
1. each team picks a presenter to:
    1. start the screen share
    1. fork and clone the repository
    1. import the project into eclipse (or other IDE)
    1. implement a failing test
    1. implement a feature in order to pass the tests
    1. `once participants gain more knowledge in TDD then implementing a failing test and implementing a feature in order to pass the test will be implemented by different team member` :)
1. after each step (or after 20 minutes) each team should replace a presenter using round robin strategy so that all team members have a chance to share their skills
1. at the end of the session, all teams should push their changes to forked repositories in order to share their solutions with other participants

# Topics
Topics can be split by test types and used tools, e.g.:
## Test pyramid
Why are there different types of tests in test pyramid and who should implement them:
1. (j)unit tests
1. what's the difference between unit and integration tests? Mockito?
1. who implements end-to-end tests (FE or BE dev, QA?)
Useful link: https://miro.medium.com/max/2444/1*Tcj3OsK8Kou7tCMQgeeCuw.png

## Tools
1. mockito library for writing unit tests. Due it's complexity can be split into following segments:
    1. basic: mock, spy
    1. intermediate 1: argument matchers, answers, verification
    1. intermediate 2: mockito extension (aka runner in junit 4) for injecting mocks in tests class
    1. advanced: mockito-inline: static mocking, constructor mocking...
1. parameterized tests
1. junit rules
1. implementing own [hamcrest](http://hamcrest.org/JavaHamcrest/) matchers for reuse in test classes and using them in [assertj](https://joel-costigliola.github.io/assertj/) or [rest-assured](https://rest-assured.io/) libraries

## Tasks
Some examples of tasks that can be implemented on workshops:
1. array sort
1. (multi-dimensional) array sum
1. converting Roman numerals to Arabic numbers: [link](https://www.periodni.com/roman_numerals_converter.html)
1. string manipulation: parsing, converting json into xml
1. tic tac toe: [link](https://www.google.com/search?client=firefox-b-d&q=tic+tac+toe)
1. game of life: [link](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) and [link](https://youtu.be/C2vgICfQawE)
1. ... any suggestion from you?

# Bonus
1. how to implement (simple) performance tests

# Used technology stack and services
1. jdk8
1. maven
1. junit 5
1. mockito
1. github