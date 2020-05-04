## Why MongoDB?

We chose MongoDB because it is well documented, flexible to change, easy to interface the schemas, and it worked will with React, Node, and Express.

## Schema

Our database contains 3 different collections:
* goals
* transactions
* users

### Goals
The goal schema consists of:
* userId--must be a string and is required
* category--is required and must be one of the following:
  * Income
  * Housing
  * Food
  * Social
  * Healthcare
  * Transportation
  * Personal Spending
  * Education
  * Utilities
  * Misc.
* goalAmount--must be a number and required
* spentAmount--must be a number and required
* monthYearId--must be a string and is required
* metGoal--must be a bool and is required
* createdAt--must be a Date
* updatedAt--must be a Date

### Transactions
The transaction schema consists of:
* userId--must be a string and is required
* date--must be a date and is required
* item--must be a string and is required
* price--must be a number and is required
* category--is required and must be one of the following:
  * Income
  * Housing
  * Food
  * Social
  * Healthcare
  * Transportation
  * Personal Spending
  * Education
  * Utilities
  * Misc.
* transactionType--must be a string and one of the following:
  * expense
  * income
* monthYearId--must be a string and is required
* createdAt--must be a Date
* updatedAt--must be a Date

### Users
The user schema consists of:
* firstName--must be a string and is required
* lastName--must be a string and is required
* email--must be a string, required, and in email format
* resetPasswordToken--must be a string
* password--must be a string and is required