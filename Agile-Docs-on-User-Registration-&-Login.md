# Initiative: As a user, I want to be able to login and register for the website

## Epic 1: As an user, I need to be able to register

* **Story:** As an user I need to be able to enter my email address
  * **Acceptance Criteria:**
    * There should be a HTML field to enter the email of type email
    * There should be client and server side validates on the format of email (Format: having a characters, then a @, then domain, then TLD)
    * The email should be unique and not already in the database
    * There should be user feedback based on what went wrong
    * If all fields are valid, store into the database

* **Story:** As an user I need to be able to enter my username
  * **Acceptance Criteria:**
    * There should be a HTML field to enter the username
    * There should be a format check on client side and server side; (Format: min length = 5, max length = 10)
    * The username should be unique and not already in the database 
    * There should be user feedback based on what went wrong
    * If all fields are valid, store into the database

* **Story:** As an user I need to be able to enter my password
  * **Acceptance Criteria:**
    * There should be a HTML field to enter the password, that hides the password
    * There should be a format check on client and server side; (Format: min length=5, has a special character/symbol, has a number, has a upper and lowercase letter)

* **Story:** As an user I need to be able to enter my confirm password
  * **Acceptance Criteria:**
    * There should be a HTML field to enter the confirm password, that hides the password
    * Make sure confirm password matches the actual password
    * Make sure it has server side and client side format checks same as the actual password
    * On submission, if everything is valid, the password should be hashed and encrypted before storing to database


## Epic 2: As a user, I need to be able to login.

* **Story:** As a user I need to be able to enter my email or username.

* **Acceptance Criteria:** 
There should be an input field that allows the user to enter their email address or username.
The system should accept both formats, and recognize both formats.
An error message should be displayed if the input field is left empty.


* **Story:** As a user I need to be able to enter my password.

* **Acceptance Criteria:** 
There should be a password input field that masks input with asterisks as password is being typed for security purposes.
System should check for the minimum length for the password (ex. At least 8 characters)
Error message should be displayed if the password left empty
If the password is incorrect, an error message should let the user know the password is invalid.


* **Story:** As a user, I want the option to remember my login credentials.

* **Acceptance Criteria:** 
There should be a checkbox labeled "Remember Me" on the login page.
If the user selects this option, their email/username and password should be securely stored in the browser's local storage for future sessions.
The next time the user visits the login page, their email/username and password should be pre-filled, but the password field should remain masked.
The user should be able to uncheck this option to clear the stored credentials.



