# Iteration 3 Plan

## Features

1. anyone can view the list of polls or poll results
2. only an authenticated user can submit a vote
3. a user can vote again on a poll, and it replaces his previous vote. He can only resubmit during a poll’s voting period.
4. if a user selects a poll he already voted for, it’s highly desirable that the list of choices show his previous selection
5. add logging of the following events:
    - user login or logout. An “info” level log message, including username and IP address.
    - unsuccessful login attempt (username or password incorrect). a “warning” log message, including username entered and IP address.
    - user submits a vote for a poll. “info” log message including username and poll id voted on (but not choice id).
    - all log messages should include the date and time (that’s done by the formatter).
    - log to the console, like Django does.
    - use loggers, not print statements!

## Tasks

All tasks should be recorded on [Project Board for Iteration 3](https://github.com/Bheem6005/ku-polls/projects/3).

1. Create a task board on Github for this iteration, and enter tasks.
2. Create Authentication.
3. Implement Authentication.
4. Implement User features.
5. Create User log.
6. Write Unit Tests.
7. Refactoring tests.

## Evaluation Criteria

1. Authentication works correctly.
2. Poll Application works correctly with authenticated user.
3. User logging works correctly.
5. Application passes all unit tests.
6. All code committed to Github on iteration3 branch and merged into master.

## Retrospective and TA Suggestions

to be added.