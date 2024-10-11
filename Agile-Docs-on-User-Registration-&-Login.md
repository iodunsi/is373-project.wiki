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


