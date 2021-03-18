## Problem statement

Build the UI of a web application that does the following:

* user uploads a csv file containing people name and emails in three columns: first name, last name, and email
* if the column names don't match predefined field names first_name, last_name, and email then the user needs to match the columns from the csv file with the column names
* Extra: match by default the email field based on the data format
* display a preview of the parsed csv in a data table limited to the first 10 records
* display errors if any
* allow for various line terminators, quotes, and field separators
* Allow the user to submit the parsed fields to a server. The request is a POST with a JSON containing a collection of fields {first_name: 'John', last_name: 'Doe', email: 'john.doe@anonymous.com}. We don't worry about the server, just want to send the right format.

## Design Study

You can easily use this problem as a kata. To make it a design study, you would need to implement it in different ways (or to study different solutions submitted by other people) and compare its design qualities:

* clarity of the code
* changeability
* performance
* testability

## Variations


Here are some possible implementations that would allow us to compare different designs:

* Plain Javascript - not even jquery
* Javascript + jQuery
* Material design components, without any extras
* React
* Vue.js
* Angular.js

To these variations, we can add variation in the way we write tests:
* Jasmine
* Ava
* Tape
* Mocha
* Jest
* Puppeteer

Reference: [a review of javascript unit test libraries in 2020](https://raygun.com/blog/javascript-unit-testing-frameworks/)

Or, if you prefer, add options for deployment: turn the application into a mobile or a progressive web app.

## Useful

To simplify the implementation, I suggest using the [Papa parse library](https://www.papaparse.com/) for csv files.
# Implementations

If this sounds interesting to you, then: pick one of the options, implement the UI and send the url to your repo so that we can list it here. A write-up of a comparison between different solutions is also interesting - so submit that as well.

More than anything, Have Fun!